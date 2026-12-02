# Bài 2: Bật "Radar" cho Spring Boot với Actuator + Prometheus

## 1. Mục tiêu

Dự án Java Backend (Spring Boot, **Gradle**) cần phơi bày metrics như CPU, Heap Memory, GC, thread, HTTP request... theo **định dạng Prometheus**, để Prometheus thu thập qua `/actuator/prometheus`. Đồng thời phải **đóng các endpoint nguy hiểm**.

## 2. Thêm dependency vào `build.gradle`

Phần cần thêm vào khối `dependencies`:

```groovy
dependencies {
    // 1. Actuator: tạo các endpoint giám sát /actuator/*
    implementation 'org.springframework.boot:spring-boot-starter-actuator'

    // 2. Micrometer Prometheus registry: xuất metrics theo định dạng Prometheus
    runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
}
```

File đầy đủ: [`build.gradle`](./build.gradle).

- **Không cần ghi version**: plugin `io.spring.dependency-management` của Spring Boot tự chọn version tương thích.
- `runtimeOnly` là đủ vì code không gọi trực tiếp class của registry. Nếu cần tạo metric tùy chỉnh bằng API Prometheus thì đổi sang `implementation`.

Nếu project dùng **Kotlin DSL** (`build.gradle.kts`):

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    runtimeOnly("io.micrometer:micrometer-registry-prometheus")
}
```

Tải lại dependency:

```bash
./gradlew clean build
./gradlew dependencies --configuration runtimeClasspath | grep micrometer
```

## 3. Cấu hình `application.yml`

File [`application.yml`](./application.yml):

```yaml
spring:
  application:
    name: ecommerce-backend

management:
  endpoints:
    web:
      exposure:
        # Chỉ mở đúng các endpoint cần thiết (whitelist)
        include: health,info,prometheus
        # Chặn tường minh các endpoint nguy hiểm (exclude luôn thắng include)
        exclude: shutdown,env,heapdump,threaddump,configprops,beans,mappings,loggers

  endpoint:
    health:
      show-details: never        # không lộ thông tin DB, disk... ra ngoài
    shutdown:
      enabled: false             # tắt hẳn khả năng tắt app qua HTTP (mặc định đã false)
                                 # Spring Boot 3.4+: dùng "access: none" thay cho "enabled: false"
    env:
      enabled: false             # tắt hẳn endpoint lộ biến môi trường / mật khẩu
    prometheus:
      enabled: true

  # Gắn nhãn chung cho mọi metric, để lọc trên Prometheus/Grafana
  metrics:
    tags:
      application: ${spring.application.name}
```

### Giải thích

| Cấu hình | Ý nghĩa |
|---|---|
| `exposure.include: health,info,prometheus` | **Whitelist**: chỉ 3 endpoint này được mở qua HTTP |
| `exposure.exclude: shutdown,env,...` | **Blacklist** tường minh. Khi một endpoint có ở cả hai danh sách, `exclude` thắng |
| `endpoint.shutdown.enabled: false` | Tắt hẳn endpoint (bean không được tạo), không chỉ ẩn khỏi HTTP |
| `endpoint.env.enabled: false` | Tương tự cho `/env` |
| `health.show-details: never` | `/actuator/health` chỉ trả `{"status":"UP"}`, không lộ chi tiết hạ tầng |
| `metrics.tags.application` | Thêm label `application="ecommerce-backend"` vào mọi metric |

**Hai lớp bảo vệ:** `exposure` quyết định endpoint có được **phơi ra HTTP** hay không; `enabled` (hoặc `access` từ 3.4) quyết định endpoint có **tồn tại** hay không. Endpoint nguy hiểm nên bị chặn ở cả hai lớp.

> **Tuyệt đối không dùng** `include: "*"` trên production: mọi endpoint nguy hiểm sẽ bị mở cùng lúc.

### Vì sao các endpoint này nguy hiểm

| Endpoint | Rủi ro |
|---|---|
| `/actuator/shutdown` | Một lệnh `POST` là **tắt toàn bộ ứng dụng**: tấn công từ chối dịch vụ (DoS) tức thì |
| `/actuator/env` | Lộ biến môi trường, cấu hình: URL database, tên người dùng, đôi khi lộ cả secret |
| `/actuator/heapdump` | Tải về toàn bộ bộ nhớ heap: có thể chứa **mật khẩu, token, dữ liệu khách hàng** ở dạng rõ |
| `/actuator/configprops`, `/beans`, `/mappings` | Lộ cấu trúc nội bộ, danh sách API ẩn, giúp kẻ tấn công trinh sát |
| `/actuator/loggers` | Cho phép đổi log level lúc chạy: có thể bị lợi dụng để ghi log tràn đĩa |

## 4. Bẫy: Thiếu dependency kết nối Prometheus

### Dependency còn thiếu: **`io.micrometer:micrometer-registry-prometheus`**

Kiến trúc metrics của Spring Boot gồm hai lớp:

```
Ứng dụng ──► Micrometer (lớp trừu tượng, có sẵn trong Actuator)
                 │
                 ├─ micrometer-registry-prometheus ──► /actuator/prometheus (text Prometheus)
                 ├─ micrometer-registry-datadog    ──► Datadog
                 └─ micrometer-registry-...        ──► hệ thống khác
```

- `spring-boot-starter-actuator` chỉ mang theo **Micrometer core**, tức "bộ đo" metrics, nhưng **chưa có định dạng xuất ra Prometheus**.
- Khi thiếu registry:
  - Endpoint `/actuator/prometheus` **không tồn tại** (trả **404**), dù đã ghi `prometheus` trong `include`.
  - Chỉ có `/actuator/metrics`, trả về **JSON** dành cho người đọc, từng metric một:

```json
{
  "name": "jvm.memory.used",
  "measurements": [{ "statistic": "VALUE", "value": 1.2345E8 }],
  "availableTags": [{ "tag": "area", "values": ["heap", "nonheap"] }]
}
```

- Prometheus **không đọc được JSON này**, nên target báo lỗi.

Khi có `micrometer-registry-prometheus`, `/actuator/prometheus` trả về **định dạng text chuẩn Prometheus** (exposition format):

```
# HELP jvm_memory_used_bytes The amount of used memory
# TYPE jvm_memory_used_bytes gauge
jvm_memory_used_bytes{application="ecommerce-backend",area="heap",id="G1 Eden Space"} 2.5165824E7
# HELP process_cpu_usage The "recent cpu usage" for the Java Virtual Machine process
# TYPE process_cpu_usage gauge
process_cpu_usage{application="ecommerce-backend"} 0.0123
```

## 5. Kiểm chứng

```bash
./gradlew bootRun
```

```bash
# Endpoint Prometheus: phải trả text, Content-Type text/plain
curl -i http://localhost:8080/actuator/prometheus | head -20

# Các metric quan trọng mà DevOps yêu cầu
curl -s http://localhost:8080/actuator/prometheus | grep -E "^process_cpu_usage|^jvm_memory_used_bytes\{.*area=\"heap\""

# Danh sách endpoint đang mở: chỉ thấy health, info, prometheus
curl -s http://localhost:8080/actuator

# Endpoint nguy hiểm phải bị chặn (404)
curl -i http://localhost:8080/actuator/env
curl -i -X POST http://localhost:8080/actuator/shutdown
```

| Metric | Ý nghĩa |
|---|---|
| `process_cpu_usage` | % CPU ứng dụng Java đang dùng |
| `system_cpu_usage` | % CPU của toàn máy |
| `jvm_memory_used_bytes{area="heap"}` | Heap đang dùng |
| `jvm_memory_max_bytes{area="heap"}` | Heap tối đa, so sánh để phát hiện sắp tràn |
| `jvm_gc_pause_seconds` | Thời gian dừng do Garbage Collection |
| `http_server_requests_seconds` | Số lượng và độ trễ của HTTP request |

Cấu hình Prometheus tương ứng:

```yaml
scrape_configs:
  - job_name: 'backend'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```

## 6. Khuyến nghị bảo mật thêm (production)

Tách Actuator sang **cổng quản trị riêng**, chỉ mở trong mạng nội bộ:

```yaml
management:
  server:
    port: 8081          # Actuator chạy ở 8081, API chính vẫn ở 8080
```

Sau đó dùng firewall hoặc Nginx chỉ cho phép Prometheus truy cập cổng 8081. Có thể thêm Spring Security để yêu cầu xác thực cho `/actuator/**` (trừ `health`).

## 7. Tóm tắt

| Yêu cầu | Lời giải |
|---|---|
| Dependency (Gradle) | `spring-boot-starter-actuator` + `micrometer-registry-prometheus` |
| Mở endpoint Prometheus | `management.endpoints.web.exposure.include: health,info,prometheus` |
| Đóng endpoint nguy hiểm | `exclude: shutdown,env,heapdump,...` + `endpoint.shutdown/env.enabled: false` |
| Dependency còn thiếu (bẫy) | `io.micrometer:micrometer-registry-prometheus`: thiếu thì không có `/actuator/prometheus`, chỉ còn `/actuator/metrics` dạng JSON |
