# Chức năng 5.2: Quét mã QR và tham gia phiên dùng chung trên nhiều thiết bị

## 1. Mục đích

Chức năng này định nghĩa cơ chế để nhiều thiết bị cùng tham gia một phiên sử dụng chung bằng mã QR.

Phạm vi triển khai hiện tại:

- mobile app MAUI trên máy thật

Phạm vi mở rộng về sau:

- web app chạy trên trình duyệt điện thoại

Mục tiêu nghiệp vụ:

- nhiều thiết bị có thể quét cùng một mã QR
- mỗi thiết bị được gắn định danh riêng
- máy chủ ghi nhận được thiết bị nào đã tham gia
- máy chủ ghi nhận được thiết bị đã nghe POI nào và thời lượng nghe

## 2. Quyết định thiết kế

Thiết kế chuẩn của chức năng này là:

- QR dùng để đưa client vào một `session` dùng chung
- mỗi thiết bị có `device_id` riêng
- server là nguồn tổng hợp trạng thái thiết bị và log nghe
- client không đồng bộ trạng thái với nhau theo kiểu peer-to-peer
- mọi dữ liệu cần theo dõi đều được gửi về CMS API

Chức năng này không còn được hiểu theo hướng chính là:

- mở khóa trial cục bộ
- mở khóa full access cục bộ không có ngữ cảnh phiên dùng chung

## 3. Mô hình nghiệp vụ

### 3.1. Session

`Session` là một phiên sử dụng dùng chung cho nhiều thiết bị trong cùng một buổi demo hoặc cùng một lượt khách.

Ví dụ:

- `demo-20260424-morning`
- `event-vinh-khanh-01`

### 3.2. Device

Mỗi thiết bị tham gia session phải có `device_id` riêng.

Nguồn `device_id`:

- mobile app: lưu trong local preferences
- web app: lưu trong `localStorage` khi giai đoạn web được triển khai

### 3.3. Join bằng QR

QR phải chứa đủ thông tin để client tham gia session.

Thiết kế chuẩn chấp nhận một trong hai dạng:

- URL:
  - `https://host/join?session=demo-20260424&mode=full`
- payload text:
  - `GEOGUIDE:JOIN:demo-20260424:FULL`

Trong giai đoạn hiện tại, payload text là định dạng triển khai chính cho mobile app.

## 4. Kiến trúc tổng thể

```mermaid
flowchart LR
    QR["QR Join Session"] --> ClientA["Mobile App A"]
    QR --> ClientB["Mobile App B"]
    QR --> ClientC["Mobile App C"]

    ClientA --> API["GeoGuide CMS API"]
    ClientB --> API
    ClientC --> API

    API --> DB["PostgreSQL"]
    API --> Dashboard["Analytics Admin"]
```

## 5. Dữ liệu cần theo dõi

Để đáp ứng bài toán nhiều thiết bị cùng vào, hệ thống phải theo dõi tối thiểu ba nhóm dữ liệu.

### 5.1. Join event

Thông tin khi thiết bị tham gia session:

- `session_token`
- `device_id`
- `client_type`
- `joined_at`

### 5.2. Playback event

Thông tin khi thiết bị phát xong nội dung:

- `session_token`
- `device_id`
- `poi_id`
- `played_at`
- `duration_seconds`
- `trigger_type`

### 5.3. Device catalog trong phiên

Server phải truy xuất được:

- session có bao nhiêu thiết bị
- thiết bị nào thuộc session nào
- thiết bị nào đã phát nội dung nào

## 6. Quyết định dữ liệu backend

### 6.1. Giai đoạn MVP

Ở mức MVP, hệ thống có thể triển khai theo hướng tối giản:

- thêm `session_token` vào log hoặc request log
- dùng log làm nguồn dữ liệu chính để thống kê theo phiên

### 6.2. Giai đoạn chuẩn hóa hơn

Nếu cần tách rõ hơn, backend sẽ có thêm một thực thể `device_session_joins` hoặc tương đương để lưu join event độc lập.

Thiết kế chuẩn cho tương lai:

- `device_session_joins`
  - `id`
  - `session_token`
  - `device_id`
  - `client_type`
  - `joined_at`
  - `last_seen_at`

Tuy nhiên, ở mức demo gần, hướng MVP là đủ nhanh hơn.

## 7. API contract mục tiêu

### 7.1. Join session

`POST /api/v1/sessions/join`

Payload:

```json
{
  "sessionToken": "demo-20260424",
  "deviceId": "a1b2c3d4",
  "clientType": "mobile",
  "joinedAt": "2026-04-24T10:15:00Z"
}
```

Response:

```json
{
  "sessionToken": "demo-20260424",
  "deviceId": "a1b2c3d4",
  "accessMode": "full",
  "serverTime": "2026-04-24T10:15:01Z"
}
```

### 7.2. Playback log

`POST /api/v1/logs/playback`

Payload mục tiêu:

```json
{
  "sessionToken": "demo-20260424",
  "deviceId": "a1b2c3d4",
  "poiId": "guid",
  "playedAt": "2026-04-24T10:18:00Z",
  "triggerType": "qr",
  "durationSeconds": 83
}
```

## 8. Trách nhiệm của từng client

### 8.1. Mobile app

Mobile app chịu trách nhiệm:

- đọc QR hoặc nhận payload join
- tạo hoặc lấy `device_id`
- gọi API join session
- lưu `session_token` cục bộ
- gửi playback log về server

### 8.2. CMS / Admin dashboard

CMS chịu trách nhiệm:

- tạo hoặc hiển thị QR theo session
- hiển thị số thiết bị đã tham gia
- hiển thị log nghe theo session và theo thiết bị

## 9. Sequence chính

```mermaid
sequenceDiagram
    autonumber
    participant QR as QR Join Code
    participant Client as Mobile Client
    participant API as CMS API
    participant DB as PostgreSQL
    participant Admin as Analytics Admin

    Client->>QR: Quét mã
    QR-->>Client: sessionToken + mode
    Client->>Client: Tạo hoặc lấy device_id
    Client->>API: POST /api/v1/sessions/join
    API->>DB: Lưu hoặc cập nhật join event
    API-->>Client: session accepted

    Client->>API: POST /api/v1/logs/playback
    API->>DB: Lưu playback log

    Admin->>API: GET analytics by session
    API->>DB: Query joins + playback logs
    API-->>Admin: device count + listening history
```

## 9.1. Sequence - Mobile quét QR và tham gia session

```mermaid
sequenceDiagram
    autonumber
    participant User as Người dùng
    participant Mobile as Mobile App
    participant Scanner as QR Scanner
    participant Access as AccessModeService
    participant API as CMS API
    participant DB as PostgreSQL

    User->>Mobile: Mở chức năng quét QR
    Mobile->>Scanner: Bật camera quét mã
    Scanner-->>Mobile: Payload QR
    Mobile->>Access: Parse payload / URL
    Access-->>Mobile: sessionToken + accessMode
    Mobile->>API: POST /api/v1/sessions/join
    API->>DB: Upsert device_session_join
    API-->>Mobile: session accepted
    Mobile->>Mobile: Lưu sessionToken cục bộ
```

## 9.2. Activity - Luồng xử lý QR trên mobile

```mermaid
flowchart TD
    Start(["Người dùng bấm quét QR"]) --> Scan["Camera quét và đọc payload"]
    Scan --> Parse{"Payload hợp lệ?"}

    Parse -- "Không" --> Invalid["Hiển thị lỗi mã QR không hợp lệ"]
    Parse -- "Có" --> SaveLocal["Lưu access mode + session token vào local state"]

    SaveLocal --> JoinApi["Gọi API /api/v1/sessions/join"]
    JoinApi --> JoinOk{"Join thành công?"}

    JoinOk -- "Không" --> JoinFail["Hiển thị lỗi kết nối hoặc join thất bại"]
    JoinOk -- "Có" --> Ready["Thiết bị đã thuộc session và sẵn sàng gửi playback log"]
```

## 9.3. Sequence - Thiết bị mới quét bằng camera mặc định

```mermaid
sequenceDiagram
    autonumber
    participant User as Người dùng mới
    participant Camera as Camera điện thoại
    participant Landing as Landing page /join
    participant App as Ứng dụng GeoGuide
    participant Api as CMS API

    User->>Camera: Quét QR từ poster hoặc màn CMS
    Camera-->>Landing: Mở join URL
    Landing->>App: Deep link geoguide://join?session=...&mode=...
    alt Máy đã có app
        App->>Api: POST /api/v1/sessions/join
        Api-->>App: session accepted
    else Máy chưa có app
        Landing-->>User: Hiện nút tải APK Android
    end
```

## 10. Yêu cầu vận hành khi dùng `dotnet run`

Hệ thống vẫn hỗ trợ demo nhiều thiết bị khi backend chạy bằng `dotnet run`.

Điều kiện bắt buộc:

- backend phải lắng nghe trên IP LAN hoặc hostname mà thiết bị khác truy cập được
- không dùng `localhost` khi truy cập từ điện thoại thật
- tất cả thiết bị phải gọi về cùng một backend instance

Ví dụ:

- máy chạy backend: `192.168.1.10`
- CMS/API: `http://192.168.1.10:5005`

Khi đó:

- 3 điện thoại hoặc thiết bị có thể cùng join
- log từ cả 3 thiết bị đều được ghi vào cùng một database

## 11. Hiện trạng code hiện tại

Hiện trạng hệ thống đã có một phần nền để triển khai chức năng này:

- mobile có `AccessModeService`
- mobile có `device_id` cục bộ
- backend đã có `POST /api/v1/logs/playback`
- backend đã có analytics đọc từ `playback_logs`

Những phần chưa có đầy đủ:

- `POST /api/v1/sessions/join`
- session token trong playback log contract
- admin view theo dõi session và danh sách thiết bị tham gia
- web app client dành cho trình duyệt điện thoại

## 12. Thứ tự triển khai bắt buộc

Thứ tự triển khai chuẩn của chức năng này là:

1. chốt contract join session
2. chốt dữ liệu session trên backend
3. thêm `session_token` vào luồng log
4. cập nhật dashboard admin theo session
5. triển khai web app client khi mở sang giai đoạn tiếp theo

## 13. Kết luận chuẩn hóa

Chức năng QR của hệ thống được chốt theo hướng:

- QR để tham gia phiên dùng chung
- nhiều thiết bị có thể cùng vào một session
- server theo dõi thiết bị và log nghe theo session
- mobile app MAUI là client triển khai trước và đầy đủ nhất trong giai đoạn hiện tại
- web app là hướng mở rộng kế tiếp, chưa thuộc phạm vi thực thi của vòng này
