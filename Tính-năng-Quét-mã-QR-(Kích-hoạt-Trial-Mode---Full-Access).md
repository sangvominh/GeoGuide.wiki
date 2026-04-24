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
    participant QR as "QrSessionsAdminController.Index()"
    participant Client as "MainMapPage"
    participant Device as "DeviceIdentityService"
    participant Access as "AccessModeService / ApiBaseUrlService"
    participant ApiClient as "PoiApiService"
    participant API as "SessionsV1Controller / PlaybackLogsV1Controller"
    participant DB as "PostgreSQL"
    participant Admin as "AnalyticsAdminController"

    Client->>QR: Quét mã hoặc mở landing URL
    QR-->>Client: JoinUrl / payload sessionToken + mode
    Client->>Access: HandleJoinPayloadAsync() -> TryActivateFromQrPayload()
    Client->>Device: GetOrCreateDeviceId()
    Client->>ApiClient: JoinCurrentSessionAsync() -> JoinSessionAsync()
    ApiClient->>API: POST /api/v1/sessions/join
    API->>DB: SessionsV1Controller.Join()
    API-->>Client: session accepted

    Client->>ApiClient: NarrationService.TryLogPlaybackAsync()
    ApiClient->>API: POST /api/v1/logs/playback
    API->>DB: PlaybackLogsV1Controller.Create()

    Admin->>API: GET /api/v1/analytics/dashboard?sessionToken=...
    API->>DB: Query joins + playback logs
    API-->>Admin: device count + listening history
```

## 9.1. Sequence - Mobile quét QR và tham gia session

```mermaid
sequenceDiagram
    autonumber
    participant User as "Người dùng"
    participant Mobile as "MainMapPage"
    participant Scanner as "QrScannerPage"
    participant Access as "AccessModeService"
    participant ApiBase as "ApiBaseUrlService"
    participant ApiClient as "PoiApiService"
    participant API as "SessionsV1Controller"
    participant DB as "PostgreSQL"

    User->>Mobile: OnQrActivateTapped()
    Mobile->>Scanner: WaitForResultAsync()
    Scanner-->>Mobile: payload QR
    Mobile->>ApiBase: TryUpdateFromPayload()
    Mobile->>Access: TryActivateFromQrPayload()
    Access-->>Mobile: sessionToken + accessMode
    Mobile->>ApiClient: JoinCurrentSessionAsync() -> JoinSessionAsync()
    ApiClient->>API: POST /api/v1/sessions/join
    API->>DB: SessionsV1Controller.Join()
    API-->>Mobile: SessionJoinResponseDto
    Mobile->>Mobile: UpdateAccessModeUiState()
```

## 9.2. Activity - Luồng xử lý QR trên mobile

```mermaid
flowchart TD
    Start(["MainMapPage.OnQrActivateTapped()"]) --> Scan["QrScannerPage.WaitForResultAsync() đọc payload"]
    Scan --> Parse{"AccessModeService.TryActivateFromQrPayload() hợp lệ?"}

    Parse -- "Không" --> Invalid["HandleJoinPayloadAsync(): DisplayAlert lỗi"]
    Parse -- "Có" --> SaveLocal["ApiBaseUrlService.TryUpdateFromPayload() + lưu access state"]

    SaveLocal --> JoinApi["JoinCurrentSessionAsync() -> PoiApiService.JoinSessionAsync()"]
    JoinApi --> JoinOk{"SessionsV1Controller.Join() thành công?"}

    JoinOk -- "Không" --> JoinFail["HandleJoinPayloadAsync(): báo chưa đồng bộ server"]
    JoinOk -- "Có" --> Ready["UpdateAccessModeUiState() và thiết bị sẵn sàng gửi playback log"]
```

## 9.3. Sequence - Thiết bị mới quét bằng camera mặc định

```mermaid
sequenceDiagram
    autonumber
    participant User as "Người dùng mới"
    participant Camera as "Camera điện thoại"
    participant Landing as "JoinController.Index() / Views/Join/Index.cshtml"
    participant Android as "MainActivity.HandleDeepLink()"
    participant App as "MainMapPage.OnDeepLinkReceived()"
    participant Api as "SessionsV1Controller"

    User->>Camera: Quét QR từ poster hoặc màn CMS
    Camera-->>Landing: mở join URL
    Landing->>App: BuildDeepLink() -> geoguide://join?session=...&mode=...
    alt Máy đã có app
        App->>Android: Intent.ActionView
        Android->>App: DeepLinkActivationService.Publish()
        App->>Api: JoinCurrentSessionAsync() -> POST /api/v1/sessions/join
        Api-->>App: session accepted
    else Máy chưa có app
        Landing-->>User: hiển thị nút tải APK Android
    end
```

## 9.4. Ánh xạ sequence sang code triển khai hiện tại

### 9.4.1. CMS tạo landing page và deep link

Sequence:

- `Camera -> Landing page /join`
- `Landing page -> App bằng deep link`

Code tương ứng:

- CMS controller tạo landing page:
  - `src/GeoGuide.Cms/Controllers/JoinController.cs`
  - action: `Index(string session, string? mode = null)`
- Hàm tạo deep link:
  - `JoinController.BuildDeepLink(string sessionToken, string accessMode, string apiBaseUrl)`
- View landing page:
  - `src/GeoGuide.Cms/Views/Join/Index.cshtml`

Trách nhiệm:

- nhận `session` và `mode` từ URL
- dựng `JoinUrl`
- dựng `DeepLinkUrl`
- đưa người dùng sang app bằng `geoguide://join?...`

### 9.4.2. CMS tạo QR công khai theo session

Sequence:

- `Admin -> QR Session page`
- `QR Session page -> sinh QR từ Join URL`

Code tương ứng:

- controller:
  - `src/GeoGuide.Cms/Controllers/QrSessionsAdminController.cs`
  - action: `Index(string? sessionToken = null, string? accessMode = null, string? publicBaseUrl = null)`
- view:
  - `src/GeoGuide.Cms/Views/QrSessionsAdmin/Index.cshtml`

Trách nhiệm:

- xác định `sessionToken` đang quản lý
- dựng `JoinUrl`
- dựng `DeepLinkUrl`
- dựng `QrImageUrl`
- tải danh sách thiết bị đã tham gia session

### 9.4.3. Mobile nhận deep link hoặc payload QR

Sequence:

- `Scanner -> Mobile`
- `Mobile -> AccessModeService`
- `Mobile -> lưu session cục bộ`

Code tương ứng:

- màn hình chính xử lý đầu vào QR/deep link:
  - `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`
- các hàm chính:
  - `OnQrActivateTapped`
  - `OnDeepLinkReceived`
  - `HandleJoinPayloadAsync`
- parse payload và lưu access state:
  - `src/GeoGuide.Mobile/Services/AccessModeService.cs`
  - hàm: `TryActivateFromQrPayload`
- lưu base URL API lấy từ QR/deep link:
  - `src/GeoGuide.Mobile/Services/ApiBaseUrlService.cs`
  - hàm: `TryUpdateFromPayload`

Trách nhiệm:

- nhận payload từ QR scanner hoặc deep link
- parse `sessionToken`
- parse `accessMode`
- parse `apiBaseUrl`
- lưu các giá trị này vào local preferences

### 9.4.4. Android chuyển deep link vào MAUI app

Sequence:

- `Landing page -> geoguide://join?...`
- `Android OS -> MainActivity`
- `MainActivity -> DeepLinkActivationService`

Code tương ứng:

- Android entry point:
  - `src/GeoGuide.Mobile/Platforms/Android/MainActivity.cs`
- hàm chính:
  - `HandleDeepLink(Intent? intent)`
- service trung gian:
  - `src/GeoGuide.Mobile/Services/DeepLinkActivationService.cs`

Trách nhiệm:

- nhận `Intent.ActionView`
- lấy `DataString`
- publish URI sang phần MAUI UI layer

### 9.4.5. Mobile join session lên CMS API

Sequence:

- `Mobile -> POST /api/v1/sessions/join`
- `CMS API -> DB`

Code tương ứng:

- nơi tạo request join:
  - `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`
  - hàm: `JoinCurrentSessionAsync`
- service gọi API:
  - `src/GeoGuide.Mobile/Services/PoiApiService.cs`
  - hàm: `JoinSessionAsync`
- request/response model:
  - `src/GeoGuide.Mobile/Services/SyncApiModels.cs`
  - `SessionJoinRequest`
  - `SessionJoinResponse`
- backend API:
  - `src/GeoGuide.Cms/Controllers/Api/V1/SessionsV1Controller.cs`
  - action: `Join([FromBody] SessionJoinRequestDto request)`

Trách nhiệm:

- mobile gửi `sessionToken`, `deviceId`, `clientType`, `accessMode`, `joinedAt`
- backend upsert bản ghi `DeviceSessionJoin`
- backend trả session đã được chấp nhận

### 9.4.6. Mobile ghi log quét QR và log nghe

Sequence:

- `Mobile -> lưu offline analytics`
- `Mobile -> POST /api/v1/logs/playback`

Code tương ứng:

- offline log service:
  - `src/GeoGuide.Mobile/Services/OfflineAnalyticsLogService.cs`
  - hàm:
    - `LogQrScannedAsync`
    - `LogAudioStartedAsync`
    - `LogAudioCompletedAsync`
    - `SyncPendingLogsAsync`
- narration hoàn tất thì gửi playback log:
  - `src/GeoGuide.Mobile/Services/NarrationService.cs`
  - hàm:
    - `ProcessQueueAsync`
    - `CreateLogEntry`
    - `TryLogPlaybackAsync`
- backend nhận playback log:
  - `src/GeoGuide.Cms/Controllers/Api/V1/PlaybackLogsV1Controller.cs`
  - action: `Create([FromBody] PlaybackLogRequestDto request)`

Trách nhiệm:

- lưu event quét QR xuống local SQLite
- khi narration hoàn tất thì gửi `PlaybackLogEntry`
- backend tạo `PlaybackLog`
- nếu có `sessionToken` thì backend cũng cập nhật `DeviceSessionJoin`

### 9.4.7. Device identity

Sequence:

- `Mobile -> lấy device_id`
- `device_id` được gắn vào join và playback log

Code tương ứng:

- service:
  - `src/GeoGuide.Mobile/Services/DeviceIdentityService.cs`

Trách nhiệm:

- tạo `device_id` cục bộ một lần
- tái sử dụng cùng `device_id` cho các lần join và log sau đó

## 9.5. Sequence - Device ID được tạo, lưu và dùng ở đâu

```mermaid
sequenceDiagram
    autonumber
    participant UI as "MainMapPage.HandleJoinPayloadAsync()"
    participant Device as "DeviceIdentityService.GetOrCreateDeviceId()"
    participant Prefs as "Preferences.Default"
    participant ApiClient as "PoiApiService.JoinSessionAsync()"
    participant Api as "SessionsV1Controller.Join()"
    participant DB as "device_session_joins"

    UI->>Device: GetOrCreateDeviceId()
    Device->>Prefs: Preferences.Default.Get('mobile_device_id')
    alt đã có device_id
        Prefs-->>Device: existing device_id
    else chưa có device_id
        Device->>Device: Guid.NewGuid().ToString('N')
        Device->>Prefs: Preferences.Default.Set('mobile_device_id', created)
        Prefs-->>Device: created device_id
    end
    Device-->>UI: device_id
    UI->>ApiClient: JoinCurrentSessionAsync(device_id)
    ApiClient->>Api: POST /api/v1/sessions/join
    Api->>DB: SessionsV1Controller.Join()
```

## 9.6. Sequence - Session token được parse, lưu và đọc lại

```mermaid
sequenceDiagram
    autonumber
    participant UI as "MainMapPage.HandleJoinPayloadAsync()"
    participant Access as "AccessModeService.TryActivateFromQrPayload()"
    participant Parse as "TryParseJoinUrl() / TryParseJoinPayload()"
    participant Prefs as "Preferences.Default"
    participant State as "AccessModeService.GetState()"
    participant Join as "MainMapPage.JoinCurrentSessionAsync()"

    UI->>Access: TryActivateFromQrPayload(payload)
    Access->>Parse: TryParseJoinUrl() / TryParseJoinPayload()
    Parse-->>Access: sessionToken + mode
    Access->>Prefs: Save() -> Set('access_mode_session_token', sessionToken)
    Access->>Prefs: Set('access_mode', mode)
    Access-->>UI: success
    UI->>Join: JoinCurrentSessionAsync()
    Join->>State: GetState()
    State->>Prefs: Get('access_mode_session_token')
    Prefs-->>State: sessionToken
    State-->>Join: AccessModeState.SessionToken
```

## 9.7. Sequence - API base URL được lấy từ QR/deep link

```mermaid
sequenceDiagram
    autonumber
    participant UI as "MainMapPage.HandleJoinPayloadAsync()"
    participant ApiBase as "ApiBaseUrlService.TryUpdateFromPayload()"
    participant Prefs as "Preferences.Default"
    participant ApiClient as "PoiApiService.BuildUri()"
    participant State as "ApiBaseUrlService.GetBaseUrl()"

    UI->>ApiBase: TryUpdateFromPayload(payload)
    ApiBase->>ApiBase: Uri.TryCreate(payload)
    ApiBase->>ApiBase: ParseQuery(uri.Query)
    alt payload có apiBaseUrl
        ApiBase->>Prefs: SetBaseUrl(explicit apiBaseUrl)
    else chỉ có join URL
        ApiBase->>Prefs: SetBaseUrl(uri.Scheme + '://' + uri.Authority + '/')
    end
    UI->>ApiClient: JoinSessionAsync() / PostPlaybackLogAsync()
    ApiClient->>State: GetBaseUrl()
    State->>Prefs: Get('poi_api_base_url')
    Prefs-->>State: baseUrl
    State-->>ApiClient: normalized baseUrl
```

## 9.8. Bảng đối chiếu sequence -> method

| Bước nghiệp vụ | Thành phần | File | Method / Action |
| --- | --- | --- | --- |
| Mở QR session | CMS | `src/GeoGuide.Cms/Controllers/QrSessionsAdminController.cs` | `Index(...)` |
| Sinh landing page | CMS | `src/GeoGuide.Cms/Controllers/JoinController.cs` | `Index(...)` |
| Sinh deep link | CMS | `src/GeoGuide.Cms/Controllers/JoinController.cs` | `BuildDeepLink(...)` |
| Nhận deep link Android | Mobile | `src/GeoGuide.Mobile/Platforms/Android/MainActivity.cs` | `HandleDeepLink(...)` |
| Chuyển URI sang UI | Mobile | `src/GeoGuide.Mobile/Services/DeepLinkActivationService.cs` | `Publish(...)` / `ConsumePendingUri()` |
| Parse QR payload | Mobile | `src/GeoGuide.Mobile/Services/AccessModeService.cs` | `TryActivateFromQrPayload(...)` |
| Parse join URL | Mobile | `src/GeoGuide.Mobile/Services/AccessModeService.cs` | `TryParseJoinUrl(...)` |
| Parse join payload | Mobile | `src/GeoGuide.Mobile/Services/AccessModeService.cs` | `TryParseJoinPayload(...)` |
| Lưu API host từ QR | Mobile | `src/GeoGuide.Mobile/Services/ApiBaseUrlService.cs` | `TryUpdateFromPayload(...)` |
| Đọc API host hiện tại | Mobile | `src/GeoGuide.Mobile/Services/ApiBaseUrlService.cs` | `GetBaseUrl()` |
| Lấy hoặc tạo device_id | Mobile | `src/GeoGuide.Mobile/Services/DeviceIdentityService.cs` | `GetOrCreateDeviceId()` |
| Đọc session đang lưu | Mobile | `src/GeoGuide.Mobile/Services/AccessModeService.cs` | `GetState()` |
| Xử lý QR ở UI | Mobile | `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs` | `HandleJoinPayloadAsync(...)` |
| Join session | Mobile | `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs` | `JoinCurrentSessionAsync()` |
| Gọi API join | Mobile | `src/GeoGuide.Mobile/Services/PoiApiService.cs` | `JoinSessionAsync(...)` |
| Ghi join vào DB | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/SessionsV1Controller.cs` | `Join(...)` |
| Gửi playback log | Mobile | `src/GeoGuide.Mobile/Services/NarrationService.cs` | `TryLogPlaybackAsync(...)` |
| Nhận playback log | CMS API | `src/GeoGuide.Cms/Controllers/Api/V1/PlaybackLogsV1Controller.cs` | `Create(...)` |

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

Hiện trạng đã triển khai:

- mobile có `AccessModeService`
- mobile có `ApiBaseUrlService`
- mobile có `device_id` cục bộ
- backend đã có `POST /api/v1/sessions/join`
- backend đã có `POST /api/v1/logs/playback`
- backend đã có `DeviceSessionJoin`
- CMS đã có trang `QrSessionsAdmin`
- analytics đã có lọc theo `sessionToken`

Những phần chưa triển khai đầy đủ:

- web app client hoàn chỉnh cho trình duyệt điện thoại
- realtime push dashboard
- quản lý nhiều QR công khai theo tenant / event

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
