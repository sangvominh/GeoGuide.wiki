# Chức năng 6.3: Xử lý và hiển thị thống kê

## 1. Mục đích

Tài liệu này định nghĩa cách hệ thống tổng hợp dữ liệu analytics từ hành vi sử dụng thực tế của client.

Phạm vi triển khai hiện tại:

- dashboard tổng quan
- thống kê theo thiết bị
- thống kê theo POI
- heatmap
- thống kê theo session khi nhiều thiết bị cùng tham gia bằng QR

## 2. Nguồn dữ liệu chuẩn

Nguồn dữ liệu chuẩn hiện tại là:

- `playback_logs`

Nguồn dữ liệu mở rộng trong thiết kế session:

- `device session join event`
- hoặc bảng join riêng nếu được bổ sung sau

## 3. Chỉ số bắt buộc

### 3.1. Tổng lượt nghe

Tổng số playback log hợp lệ trong khoảng lọc.

### 3.2. Số thiết bị duy nhất

Số `device_id` distinct trong tập log hoặc trong tập join của session.

### 3.3. Thời lượng nghe trung bình

Giá trị trung bình của `duration_seconds`.

### 3.4. Top POI

Xếp hạng POI theo số lượt nghe.

### 3.5. Heatmap

Gom cụm các điểm vị trí theo tọa độ làm tròn để giảm kích thước dữ liệu trả về.

### 3.6. Thống kê theo session

Khi chức năng QR session được triển khai, dashboard phải truy xuất được:

- session có bao nhiêu thiết bị tham gia
- mỗi thiết bị đã nghe những POI nào
- mỗi thiết bị đã nghe tổng cộng bao lâu

## 4. API contract mục tiêu

### 4.1. Dashboard tổng quan

`GET /api/v1/analytics/dashboard?startDate={date}&endDate={date}&sessionToken={token?}`

Response mục tiêu:

```json
{
  "totalDevices": 3,
  "totalListens": 12,
  "averageDurationSeconds": 95,
  "topPois": [
    {
      "poiId": "guid",
      "name": "Bảo tàng",
      "listenCount": 5,
      "avgDuration": 102
    }
  ]
}
```

### 4.2. Heatmap

`GET /api/v1/analytics/heatmap?startDate={date}&endDate={date}&sessionToken={token?}`

### 4.3. Session devices

`GET /api/v1/analytics/sessions/{sessionToken}/devices`

Response mục tiêu:

```json
[
  {
    "deviceId": "a1b2c3d4",
    "clientType": "mobile",
    "joinedAt": "2026-04-24T10:15:00Z",
    "listenCount": 4,
    "totalDurationSeconds": 320,
    "lastPoiName": "Chợ Bến Thành"
  }
]
```

## 5. Quy tắc tổng hợp dữ liệu

### 5.1. Tổng hợp theo device

Thiết bị được nhận diện bằng `device_id`.

Trong thiết kế session:

- mỗi dòng thống kê theo thiết bị phải gắn với một `session_token`
- dashboard không được chỉ hiển thị log rời rạc không có ngữ cảnh phiên

### 5.2. Tổng hợp theo POI

Log phải được nhóm theo:

- `poi_id`
- tên POI

### 5.3. Tổng hợp theo khoảng thời gian

Mọi API analytics phải hỗ trợ lọc theo khoảng ngày hoặc timestamp.

### 5.4. Tổng hợp theo session

Khi `session_token` có mặt:

- số liệu phải được tính trong phạm vi session đó
- cùng một `device_id` ở hai session khác nhau phải được xem là hai lượt tham gia khác nhau về mặt báo cáo session

## 6. Heatmap

### 6.1. Mục tiêu

Heatmap dùng để hiển thị mật độ hoạt động nghe hoặc di chuyển.

### 6.2. Quy tắc gom cụm

Backend làm tròn tọa độ:

- `lat`
- `lng`

ở mức 4 chữ số thập phân để gom nhóm điểm gần nhau.

### 6.3. Kết quả trả về

Mỗi điểm heatmap gồm:

- `lat`
- `lng`
- `weight`

## 7. Quan hệ với chức năng QR session

Analytics là nơi hiển thị kết quả cuối cùng của QR multi-device.

Khi 3 thiết bị quét cùng một mã QR và cùng vào một session:

- dashboard phải hiện được đủ 3 thiết bị
- dashboard phải hiện được thiết bị nào đã nghe POI nào
- dashboard phải hiện được thời lượng nghe của từng thiết bị

Nếu dashboard chưa lọc hoặc tổng hợp được theo session, chức năng QR multi-device chưa hoàn chỉnh.

## 7.1. Sequence - Ghi nhận log nghe theo session

```mermaid
sequenceDiagram
    autonumber
    participant Client as Mobile Client
    participant API as CMS API
    participant DB as PostgreSQL
    participant Admin as Analytics Dashboard

    Client->>API: POST /api/v1/logs/playback (sessionToken, deviceId, poiId, duration)
    API->>DB: Insert playback_log
    API->>DB: Update last_seen session join
    API-->>Client: Accepted

    Admin->>API: GET /api/v1/analytics/dashboard?sessionToken=...
    API->>DB: Aggregate logs by session
    API-->>Admin: totals + top POI + unique devices
```

## 7.2. Activity - Tổng hợp dashboard theo session

```mermaid
flowchart TD
    Start(["Nhận request analytics theo session"]) --> Filter["Lọc playback_logs theo session token và khoảng thời gian"]
    Filter --> CountDevices["Đếm device_id distinct"]
    CountDevices --> CountListens["Đếm tổng playback log"]
    CountListens --> AvgDuration["Tính duration_seconds trung bình"]
    AvgDuration --> GroupPoi["Group theo poi_id để lấy top POI"]
    GroupPoi --> LoadDevices["Load danh sách thiết bị đã join session"]
    LoadDevices --> BuildVm["Tạo response/view model analytics"]
    BuildVm --> Return["Trả JSON hoặc render dashboard"]
```

## 8. Hiện trạng triển khai

Hiện tại hệ thống đã có:

- `POST /api/v1/logs/playback`
- dashboard analytics cơ bản
- heatmap cơ bản
- thống kê thiết bị duy nhất dựa trên `device_id`

Hiện tại hệ thống chưa có đầy đủ:

- `session_token` trong playback log contract
- analytics theo session
- danh sách thiết bị theo phiên
- phân loại client type trong dashboard

## 9. Thứ tự triển khai bắt buộc

1. thêm khái niệm `session_token` vào luồng sự kiện
2. đảm bảo client gửi log có `device_id`
3. bổ sung API analytics theo session
4. bổ sung dashboard theo thiết bị trong session
5. sau cùng mới tối ưu realtime nếu cần

## 10. Kết luận chuẩn hóa

Analytics của GeoGuide không chỉ dừng ở tổng số lượt nghe.

Thiết kế chuẩn của hệ thống phải hỗ trợ:

- theo dõi theo thiết bị
- theo dõi theo POI
- theo dõi theo session QR nhiều thiết bị
- hiển thị được dữ liệu đó trên CMS/Admin dashboard
