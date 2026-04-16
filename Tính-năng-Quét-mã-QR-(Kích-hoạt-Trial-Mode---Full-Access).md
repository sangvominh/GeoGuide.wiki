### 5.2 Technical Design: Tính năng Quét mã QR (Kích hoạt Trial Mode / Full Access)

**Mục tiêu:** Cho phép người dùng quét mã QR được cung cấp tại quầy vé/sự kiện để kích hoạt chế độ dùng thử (Trial) hoặc mở khóa toàn bộ tính năng của App trong một khoảng thời gian nhất định (Mở khóa tính năng đồng bộ Offline, nghe toàn bộ âm thanh không giới hạn).

#### 1. Data Models & API Endpoint

* **QR Code Format:** Chứa chuỗi Token định danh (VD: `geoapp://trial?token=ABC-123-XYZ`).
* **API Xác thực (Backend):** * `POST /api/v1/access/activate-trial`
  * Payload: `{ "qrToken": "ABC-123-XYZ", "deviceId": "..." }`
  * Response (200 OK): `TrialSessionDto { ExpirationDate, UnlockedFeatures[] }`
* **Local State (MAUI):** Lưu trữ trạng thái trong `SecureStorage`.

#### 2. Core Implementation Logic (.NET MAUI)

**A. Xử lý quét và trích xuất Token (`QrScannerViewModel.cs`)**
* Inject `IQrScannerService`, `ITrialAccessService`.
* Khi Camera quét thành công: `var rawData = await _qrScanner.ScanAsync()`.
* Dùng Regex hoặc `Uri` class để parse tham số `token` từ `rawData`.

**B. Logic kích hoạt trong `ITrialAccessService.ActivateTrialAsync(string token)`**
1. **Gọi API Xác thực:** Bắn HTTP POST lên Backend kèm Token và DeviceId (định danh thiết bị để chống share mã QR bừa bãi).
2. **Xử lý Response:**
   * **Thành công (200 OK):** Nhận `TrialSessionDto`.
   * **Thất bại (400/403):** Ném `InvalidQrException` (Mã sai, đã được sử dụng hoặc hết hạn).
3. **Lưu State xuống Local:**
   * `await SecureStorage.SetAsync("TrialToken", token);`
   * `await SecureStorage.SetAsync("TrialExpiration", dto.ExpirationDate.ToString("O"));`
4. **Cập nhật Global State (Memory):** Gán biến tĩnh `App.IsPremiumUnlocked = true`.
5. **Bắn Event:** Gọi `WeakReferenceMessenger.Default.Send(new AppStateChangedMessage(Unlock))`. Các luồng khác như `SyncEngine` (Task 2.2) hoặc UI Map sẽ bắt event này để:
   * Cho phép tải trước file Audio (Vượt qua check paywall).
   * Hiển thị danh sách Tour/POI đầy đủ.
   * Chuyển hướng người dùng về trang chủ (HomeView).

#### 3. Sequence Diagram: Luồng Xác thực QR và Mở khóa App

```mermaid
sequenceDiagram
    autonumber
    participant UI as QrScannerView
    participant Scanner as Camera/ZXing
    participant Logic as TrialAccessService
    participant API as Backend API
    participant Storage as SecureStorage
    participant Event as Messenger / AppState

    UI->>Scanner: Mở Camera quét QR
    activate Scanner
    Scanner-->>UI: rawData ("geoapp://trial?token=XYZ")
    deactivate Scanner
    
    UI->>Logic: ActivateTrialAsync("XYZ")
    activate Logic
    
    Logic->>API: POST /api/v1/access/activate-trial
    activate API
    
    alt Token Hợp lệ
        API-->>Logic: 200 OK (TrialSessionDto)
        Logic->>Storage: Lưu Token & ExpirationDate
        Logic->>Event: Set App.IsPremiumUnlocked = true
        Logic->>Event: Send(AppStateChangedMessage)
        Logic-->>UI: Trả về Success
        UI->>UI: Navigate to HomeView <br/> (Hiển thị Full tính năng)
    else Token Lỗi / Hết hạn
        API-->>Logic: 400 Bad Request / 403 Forbidden
        Logic-->>UI: throw InvalidQrException
        UI->>UI: Hiển thị Popup lỗi: "Mã QR không hợp lệ"
    end
    
    deactivate API
    deactivate Logic
```

#### 4. Activity Diagram: Logic Middleware kiểm tra quyền (Client-Side)

Sau khi quét QR thành công, hệ thống cần một cơ chế (Middleware/Interceptor) ở Client để chặn các thao tác gọi tính năng nếu Trial bị hết hạn. Sơ đồ này mô tả logic chạy nền trước khi thực thi bất kỳ Action nào (VD: Tải Offline).

```mermaid
flowchart TD
    Start(["User bấm 'Tải Offline' / Nghe Audio"]) --> CheckMem["Check App.IsPremiumUnlocked == true?"]
    
    CheckMem -- True --> GetDate["Đọc TrialExpiration từ SecureStorage"]
    
    GetDate --> CheckExpire{"TrialExpiration > DateTime.UtcNow?"}
    
    %% Hợp lệ
    CheckExpire -- True --> Execute["Thực thi tính năng (Cho phép tải/nghe)"]
    
    %% Hết hạn
    CheckExpire -- False --> ClearData["Xóa dữ liệu Trial trong SecureStorage"]
    ClearData --> UpdateState["App.IsPremiumUnlocked = false <br/> Bắn Event LockApp"]
    UpdateState --> BlockAction["Block tính năng <br/> Hiển thị Popup: 'Phiên dùng thử đã hết hạn'"]
    
    %% Chưa kích hoạt bao giờ
    CheckMem -- False --> BlockAction
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Mobile đã có luồng kích hoạt QR dạng MVP (manual input để mô phỏng scanner):

- `AccessModeService`
  - parse payload QR
  - lưu trạng thái access vào `Preferences`
  - trả trạng thái `Trial` hoặc `Full`
- Payload hỗ trợ:
  - `GEOGUIDE:TRIAL:<token>`
  - `GEOGUIDE:FULL:<token>`

#### 6. Tích hợp vào Main Map

`MainMapPage` đã có:

- Nút QR trên header (`OnQrActivateTapped`)
- Badge trạng thái truy cập: `TRIAL MODE` / `FULL ACCESS`
- Rule access:
  - Trial: khóa auto narration theo vị trí
  - Full: mở auto narration bình thường

File chính:

- `src/GeoGuide.Mobile/Services/AccessModeService.cs`
- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml`
- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`

#### 7. Ghi chú triển khai

- Bản 5.2 hiện tại ưu tiên hoàn chỉnh luồng nghiệp vụ access mode.
- Tích hợp camera scan QR thật (ZXing/CameraBarcodeReaderView) có thể nối vào cùng `AccessModeService` ở bước tối ưu UI sau.
