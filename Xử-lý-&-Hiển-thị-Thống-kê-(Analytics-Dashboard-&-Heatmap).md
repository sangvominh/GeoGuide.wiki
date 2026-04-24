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
- `device_session_joins`
- `behavior_events`

Vai trò từng nguồn:

- `playback_logs`: đo hành vi nghe hoàn tất theo POI
- `device_session_joins`: đo thiết bị nào đã tham gia session và thời điểm online gần nhất
- `behavior_events`: đo vị trí, quét QR, audio start, audio complete để phân tích hành trình và điểm dừng

## 3. Chỉ số bắt buộc

### 3.1. Tổng lượt nghe

Tổng số playback log hợp lệ trong khoảng lọc.

### 3.2. Số thiết bị duy nhất

Số `device_id` distinct trong tập log hoặc trong tập join của session.

Triển khai hiện tại:

- tính trong `AnalyticsQueryService.BuildSnapshotAsync()`
- gán vào biến `totalDevices`

### 3.2.1. Số thiết bị đang hoạt động

Số `device_id` distinct có `LastSeenAt` còn nằm trong cửa sổ hoạt động gần nhất.

Triển khai hiện tại:

- tính trong `AnalyticsQueryService.BuildSnapshotAsync()`
- gán vào biến `activeDevices`
- dữ liệu lấy từ `device_session_joins.LastSeenAt`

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

### 3.7. Hành trình và điểm dừng

Dashboard phải truy xuất được:

- số sự kiện hành vi theo thiết bị
- số điểm dừng lâu
- thời lượng dừng trung bình
- hành trình POI tiêu biểu của từng thiết bị

### 3.8. Top POI có khách dừng lâu

Hệ thống phải nhóm các điểm dừng đủ dài và ánh xạ về POI gần nhất trong bán kính hợp lệ để trả ra:

- `visitCount`
- `averageDwellSeconds`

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

Response triển khai hiện tại mở rộng thêm:

- `activeDevices`
- `totalSessionJoins`
- `totalBehaviorEvents`
- `totalStops`
- `averageStopDurationSeconds`
- `topVisitedPois`
- `devices[].behaviorEventCount`
- `devices[].stopCount`
- `devices[].longestStopSeconds`
- `devices[].routeSummary`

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

### 5.5. Tổng hợp hành trình

Thiết kế hiện tại dùng `behavior_events` loại `position` để gom thành cụm dừng theo quy tắc:

- khoảng cách giữa hai điểm liên tiếp không vượt quá `25m`
- khoảng ngắt giữa hai điểm không vượt quá `5 phút`
- chỉ cụm có thời lượng từ `60 giây` trở lên mới được tính là một điểm dừng lâu

Điểm dừng lâu sau đó được ánh xạ về POI gần nhất nếu khoảng cách nằm trong:

- `trigger_radius_meters` của POI
- hoặc tối thiểu `40m` cho mục đích demo

## 6. Heatmap

### 6.1. Mục tiêu

Heatmap dùng để hiển thị mật độ hoạt động di chuyển và nghe.

### 6.2. Quy tắc gom cụm

Backend ưu tiên dùng tọa độ thật từ `behavior_events` loại `position`. Nếu chưa có log vị trí, hệ thống mới fallback về tọa độ POI trong `playback_logs`.

Khi gom cụm, backend làm tròn tọa độ:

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
    participant Client as "Mobile App"
    participant LocalLog as "OfflineAnalyticsLogService"
    participant ApiClient as "PoiApiService"
    participant Api as "BehaviorLogsV1Controller / PlaybackLogsV1Controller"
    participant Query as "AnalyticsQueryService"
    participant DB as "PostgreSQL"
    participant Admin as "AnalyticsAdminController"

    Client->>LocalLog: OnLocationUpdated() -> LogPositionUpdateAsync()
    LocalLog->>ApiClient: SyncPendingLogsAsync() -> PostBehaviorEventAsync()
    ApiClient->>Api: POST /api/v1/logs/behavior
    Api->>DB: BehaviorLogsV1Controller.Create()
    Api->>DB: Upsert DeviceSessionJoin.LastSeenAt

    Client->>LocalLog: NarrationService.ProcessQueueAsync() -> LogAudioCompletedAsync()
    LocalLog->>ApiClient: SyncPendingLogsAsync() -> PostPlaybackLogAsync()
    ApiClient->>Api: POST /api/v1/logs/playback
    Api->>DB: PlaybackLogsV1Controller.Create()

    Admin->>Query: AnalyticsAdminController.Index() -> BuildSnapshotAsync()
    Query->>DB: Query behavior_events + playback_logs + device_session_joins
    Query-->>Admin: AnalyticsSnapshot
    Admin-->>Client: AnalyticsDashboardViewModel / HTML
```

## 7.1.1. Sequence - Tính số thiết bị đang hoạt động

```mermaid
sequenceDiagram
    autonumber
    participant Mobile as "Mobile App"
    participant MainMap as "MainMapPage"
    participant LocalLog as "OfflineAnalyticsLogService"
    participant ApiClient as "PoiApiService"
    participant SessionsApi as "SessionsV1Controller"
    participant BehaviorApi as "BehaviorLogsV1Controller"
    participant PlaybackApi as "PlaybackLogsV1Controller"
    participant DB as "PostgreSQL"
    participant Query as "AnalyticsQueryService"
    participant Admin as "AnalyticsAdminController"

    Mobile->>MainMap: HandleJoinPayloadAsync()
    MainMap->>MainMap: JoinCurrentSessionAsync()
    MainMap->>ApiClient: JoinSessionAsync()
    ApiClient->>SessionsApi: POST /api/v1/sessions/join
    SessionsApi->>DB: Join(...)
    SessionsApi->>DB: Upsert DeviceSessionJoin.LastSeenAt = now

    Mobile->>LocalLog: LogPositionUpdateAsync()
    LocalLog->>ApiClient: SyncPendingLogsAsync() -> PostBehaviorEventAsync()
    ApiClient->>BehaviorApi: POST /api/v1/logs/behavior
    BehaviorApi->>DB: Create(...)
    BehaviorApi->>DB: Update DeviceSessionJoin.LastSeenAt = occurredAt

    Mobile->>LocalLog: LogAudioCompletedAsync()
    LocalLog->>ApiClient: SyncPendingLogsAsync() -> PostPlaybackLogAsync()
    ApiClient->>PlaybackApi: POST /api/v1/logs/playback
    PlaybackApi->>DB: Create(...)
    PlaybackApi->>DB: Update DeviceSessionJoin.LastSeenAt = playedAt

    Admin->>Query: Index(...)
    Query->>Query: BuildSnapshotAsync(...)
    Query->>DB: Query DeviceSessionJoins where LastSeenAt >= now - 2 minutes
    Query->>Query: activeDevices = distinct device_id count
    Query-->>Admin: AnalyticsSnapshot.ActiveDevices
```

## 7.2. Activity - Tổng hợp dashboard theo session

```mermaid
flowchart TD
    Start(["AnalyticsAdminController.Index() hoặc AnalyticsV1Controller.Dashboard()"]) --> Snapshot["AnalyticsQueryService.BuildSnapshotAsync()"]
    Snapshot --> Filter["Lọc joins, behavior_events, playback_logs theo session và thời gian"]
    Filter --> CountDevices["BuildSnapshotAsync(): totalDevices = union device_id từ 3 nguồn"]
    CountDevices --> CountActive["BuildSnapshotAsync(): activeDevices = distinct device_id có LastSeenAt trong 2 phút gần nhất"]
    CountActive --> CountListens["BuildSnapshotAsync(): đếm playback log và duration trung bình"]
    CountListens --> CountBehavior["BuildSnapshotAsync(): đếm behavior_events"]
    CountBehavior --> BuildStops["BuildDeviceJourneys() -> BuildStops()"]
    BuildStops --> GroupPoi["BuildSnapshotAsync(): nhóm TopPois và TopVisitedPois"]
    GroupPoi --> Heatmap["BuildHeatmap()"]
    Heatmap --> BuildVm["Controller map AnalyticsSnapshot -> ViewModel/DTO"]
    BuildVm --> Return["Trả Razor view hoặc JSON"]
```

## 7.3. Ánh xạ sequence analytics sang code triển khai hiện tại

### 7.3.1. Ghi behavior event từ mobile

Sequence:

- `Mobile -> POST /api/v1/logs/behavior`
- `CMS API -> insert behavior_events`

Code tương ứng:

- mobile service tạo log local:
  - `src/GeoGuide.Mobile/Services/OfflineAnalyticsLogService.cs`
  - hàm:
    - `LogPositionUpdateAsync`
    - `LogAudioStartedAsync`
    - `LogAudioCompletedAsync`
    - `LogQrScannedAsync`
    - `TriggerBackgroundSync`
    - `SyncPendingLogsAsync`
- mobile gọi API:
  - `src/GeoGuide.Mobile/Services/PoiApiService.cs`
  - hàm: `PostBehaviorEventAsync`
- backend nhận log:
  - `src/GeoGuide.Cms/Controllers/Api/V1/BehaviorLogsV1Controller.cs`
  - action: `Create([FromBody] BehaviorEventRequestDto request)`

Trách nhiệm:

- mobile ghi event cục bộ vào `offline_logs`
- background sync đẩy `position`, `audio_started`, `audio_completed`, `qr_scanned` lên CMS
- backend insert `BehaviorEvent`
- backend cập nhật `DeviceSessionJoin.LastSeenAt`

### 7.3.2. Ghi playback log từ mobile

Sequence:

- `Mobile -> POST /api/v1/logs/playback`
- `CMS API -> insert playback_logs`

Code tương ứng:

- mobile service tạo playback log:
  - `src/GeoGuide.Mobile/Services/NarrationService.cs`
  - hàm:
    - `ProcessQueueAsync`
    - `CreateLogEntry`
    - `TryLogPlaybackAsync`
- mobile gọi API:
  - `src/GeoGuide.Mobile/Services/PoiApiService.cs`
  - hàm: `PostPlaybackLogAsync`
- backend nhận log:
  - `src/GeoGuide.Cms/Controllers/Api/V1/PlaybackLogsV1Controller.cs`
  - action: `Create([FromBody] PlaybackLogRequestDto request)`

Trách nhiệm:

- mobile chỉ gửi log khi narration hoàn tất
- request có `poiId`, `playedAt`, `durationSeconds`, `deviceId`, `sessionToken`, `clientType`
- backend insert `PlaybackLog`
- backend cập nhật hoặc tạo `DeviceSessionJoin` nếu request có `sessionToken`

### 7.3.3. Ghi session join

Sequence:

- `Mobile -> POST /api/v1/sessions/join`
- `CMS API -> upsert device_session_join`

Code tương ứng:

- mobile:
  - `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`
  - hàm: `JoinCurrentSessionAsync`
- mobile API service:
  - `src/GeoGuide.Mobile/Services/PoiApiService.cs`
  - hàm: `JoinSessionAsync`
- backend API:
  - `src/GeoGuide.Cms/Controllers/Api/V1/SessionsV1Controller.cs`
  - action: `Join([FromBody] SessionJoinRequestDto request)`

Trách nhiệm:

- khi thiết bị quét QR thành công, mobile gọi join API
- backend ghi `DeviceSessionJoin`
- bảng này là nguồn dữ liệu để biết thiết bị nào đã tham gia, kể cả chưa nghe POI

### 7.3.4. Dashboard analytics CMS

Sequence:

- `Admin -> GET /AnalyticsAdmin`
- `Controller -> AnalyticsQueryService`
- `View -> render card, table, heatmap`

Code tương ứng:

- controller MVC:
  - `src/GeoGuide.Cms/Controllers/AnalyticsAdminController.cs`
  - action: `Index(DateTimeOffset? startDate = null, DateTimeOffset? endDate = null, string? sessionToken = null)`
- service tổng hợp:
  - `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs`
  - hàm:
    - `BuildSnapshotAsync`
    - `BuildHeatmap`
    - `BuildDeviceJourneys`
    - `BuildStops`
- view model:
  - `src/GeoGuide.Cms/Models/AnalyticsDashboardViewModel.cs`
- Razor view:
  - `src/GeoGuide.Cms/Views/AnalyticsAdmin/Index.cshtml`

Trách nhiệm:

- chuẩn hóa khoảng ngày bằng `NormalizeRange`
- lọc theo `sessionToken`
- union `device_id` từ `device_session_joins`, `behavior_events`, `playback_logs`
- tính `ActiveDevices` từ `device_session_joins.LastSeenAt`
- tính `TotalSessionJoins`
- tính `TotalListens`
- tính `TotalBehaviorEvents`
- tính `TotalStops`
- group `PlaybackLogs` để lấy top nghe
- group stop clusters để lấy top dừng
- dựng `SessionDevices` kèm route summary
- render heatmap trên bản đồ

### 7.3.5. JSON API analytics

Sequence:

- `Dashboard frontend hoặc client khác -> GET /api/v1/analytics/...`

Code tương ứng:

- API controller:
- `src/GeoGuide.Cms/Controllers/Api/V1/AnalyticsV1Controller.cs`
- action:
  - `Dashboard(...)`
  - `Heatmap(...)`
  - `SessionDevices(string sessionToken)`
- response models:
- `src/GeoGuide.Cms/Models/Api/AnalyticsDashboardDto.cs`
- `src/GeoGuide.Cms/Models/Api/HeatmapPointDto.cs`
- `src/GeoGuide.Cms/Models/Api/SessionDeviceDto.cs`

Trách nhiệm:

- trả JSON cho dashboard tổng
- trả JSON heatmap
- trả JSON danh sách thiết bị của một session

### 7.3.6. Heatmap trên bản đồ

Sequence:

- `AnalyticsAdmin view -> đọc Model.HeatmapPoints`
- `Leaflet -> render tile map`
- `Leaflet -> overlay hotspot`

Code tương ứng:

- Razor view:
  - `src/GeoGuide.Cms/Views/AnalyticsAdmin/Index.cshtml`
- dữ liệu heatmap trong model:
  - `AnalyticsDashboardViewModel.HeatmapPoints`
- nguồn dữ liệu:
  - `AnalyticsAdminController.Index(...)`
  - `AnalyticsV1Controller.Heatmap(...)`

Trách nhiệm:

- backend chỉ trả `lat`, `lng`, `weight`
- frontend CMS dùng Leaflet để vẽ map
- mỗi hotspot dùng `weight` để xác định màu và kích thước

### 7.3.7. Số thiết bị đang hoạt động

Sequence:

- `Mobile -> POST /api/v1/sessions/join`
- `Mobile -> POST /api/v1/logs/behavior`
- `Mobile -> POST /api/v1/logs/playback`
- `CMS API -> update DeviceSessionJoin.LastSeenAt`
- `AnalyticsQueryService.BuildSnapshotAsync(...) -> count activeDevices`

Code tương ứng:

- mobile join flow:
  - `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`
  - hàm:
    - `HandleJoinPayloadAsync(...)`
    - `JoinCurrentSessionAsync()`
- mobile API service:
  - `src/GeoGuide.Mobile/Services/PoiApiService.cs`
  - hàm:
    - `JoinSessionAsync(...)`
    - `PostBehaviorEventAsync(...)`
    - `PostPlaybackLogAsync(...)`
- backend join API:
  - `src/GeoGuide.Cms/Controllers/Api/V1/SessionsV1Controller.cs`
  - action: `Join(...)`
- backend behavior API:
  - `src/GeoGuide.Cms/Controllers/Api/V1/BehaviorLogsV1Controller.cs`
  - action: `Create(...)`
- backend playback API:
  - `src/GeoGuide.Cms/Controllers/Api/V1/PlaybackLogsV1Controller.cs`
  - action: `Create(...)`
- backend analytics service:
  - `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs`
  - hàm: `BuildSnapshotAsync(...)`

Trách nhiệm:

- `Join(...)` tạo hoặc cập nhật `DeviceSessionJoin.LastSeenAt`
- `BehaviorLogsV1Controller.Create(...)` cập nhật `DeviceSessionJoin.LastSeenAt`
- `PlaybackLogsV1Controller.Create(...)` cập nhật `DeviceSessionJoin.LastSeenAt`
- `BuildSnapshotAsync(...)` lọc:
  - `LastSeenAt >= DateTimeOffset.UtcNow.AddMinutes(-2)`
- kết quả được gán vào biến `activeDevices`

### 7.3.8. Điều chỉnh công thức card demo

Nếu cần thay đổi công thức của một card để demo hoặc kiểm thử, vị trí chuẩn để sửa là:

- file: `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs`
- hàm: `BuildSnapshotAsync(...)`

Ví dụ các biến hiện tại:

- `totalDevices`
- `activeDevices`
- `totalSessionJoins`
- `totalListens`
- `totalBehaviorEvents`

Ví dụ thay đổi công thức:

- muốn thử `Thiết bị duy nhất x2`:
  - sửa ngay sau khi tạo `totalDevices`
  - ví dụ: `totalDevices *= 2;`
- muốn thử `Thiết bị đang hoạt động x2`:
  - sửa ngay sau khi tạo `activeDevices`
  - ví dụ: `activeDevices *= 2;`

Lưu ý nghiệp vụ:

- sửa kiểu `x2` chỉ làm thay đổi số hiển thị trên card và JSON API
- không tạo thêm thiết bị thật trong database
- bảng danh sách thiết bị trong session sẽ không tự tăng số dòng

## 7.4. Bảng đối chiếu sequence -> code

| Bước nghiệp vụ | Thành phần | File | Method / Action |
| --- | --- | --- | --- |
| Ghi position log local | Mobile | `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs` | `OnLocationUpdated(...)` |
| Tạo/sync behavior event | Mobile | `src/GeoGuide.Mobile/Services/OfflineAnalyticsLogService.cs` | `LogPositionUpdateAsync(...)`, `SyncPendingLogsAsync(...)` |
| Gọi API behavior | Mobile | `src/GeoGuide.Mobile/Services/PoiApiService.cs` | `PostBehaviorEventAsync(...)` |
| Nhận behavior event | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/BehaviorLogsV1Controller.cs` | `Create(...)` |
| Gửi playback log | Mobile | `src/GeoGuide.Mobile/Services/NarrationService.cs` | `TryLogPlaybackAsync(...)` |
| Gọi API playback | Mobile | `src/GeoGuide.Mobile/Services/PoiApiService.cs` | `PostPlaybackLogAsync(...)` |
| Nhận playback log | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/PlaybackLogsV1Controller.cs` | `Create(...)` |
| Join session | Mobile | `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs` | `JoinCurrentSessionAsync()` |
| Nhận join session | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/SessionsV1Controller.cs` | `Join(...)` |
| Tổng hợp analytics | CMS | `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs` | `BuildSnapshotAsync(...)` |
| Tính totalDevices | CMS | `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs` | `BuildSnapshotAsync(...)` |
| Tính activeDevices | CMS | `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs` | `BuildSnapshotAsync(...)` với `DeviceSessionJoin.LastSeenAt >= now - 2 minutes` |
| Gom điểm dừng | CMS | `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs` | `BuildStops(...)` |
| Dựng hành trình thiết bị | CMS | `src/GeoGuide.Cms/Services/AnalyticsQueryService.cs` | `BuildDeviceJourneys(...)` |
| Render dashboard MVC | CMS | `src/GeoGuide.Cms/Controllers/AnalyticsAdminController.cs` | `Index(...)` |
| Trả JSON dashboard | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/AnalyticsV1Controller.cs` | `Dashboard(...)` |
| Trả JSON heatmap | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/AnalyticsV1Controller.cs` | `Heatmap(...)` |
| Trả JSON thiết bị theo session | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/AnalyticsV1Controller.cs` | `SessionDevices(...)` |
| Render heatmap trên map | CMS View | `src/GeoGuide.Cms/Views/AnalyticsAdmin/Index.cshtml` | script Leaflet trong view |

## 8. Hiện trạng triển khai

Hiện tại hệ thống đã có:

- `POST /api/v1/logs/behavior`
- `POST /api/v1/logs/playback`
- dashboard analytics cơ bản
- heatmap cơ bản
- heatmap ưu tiên vị trí thật từ thiết bị
- thống kê thiết bị duy nhất dựa trên `device_id`
- `POST /api/v1/sessions/join`
- danh sách thiết bị theo session
- phân tích điểm dừng lâu theo thiết bị
- top POI có khách dừng lâu
- route summary theo từng thiết bị
- heatmap hiển thị trực tiếp trên nền bản đồ trong CMS
- card `Lượt vào session`

Hiện tại hệ thống chưa có đầy đủ:

- realtime push bằng SignalR hoặc websocket
- phân cụm heatmap theo tile / zoom level
- dashboard riêng cho web client khi web app được triển khai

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
