### 3.3 Technical Design: Xử lý Điều kiện kích hoạt (Debounce & Cooldown)

**Mục tiêu:** Loại bỏ hiện tượng "spam" thông báo hoặc phát âm thanh liên tục khi tín hiệu GPS bị nhiễu (drift) hoặc người dùng đứng ngay tại ranh giới (border) của vùng Geofence.

#### 1. Khái niệm Kỹ thuật

* **Debounce (Độ trễ ổn định):** Chỉ xác nhận trạng thái "Enter" nếu người dùng duy trì vị trí bên trong bán kính POI liên tục trong một khoảng thời gian $X$ (ví dụ: 3-5 giây). Nếu tín hiệu GPS nhảy ra ngoài rồi nhảy vào lại trong khoảng này, bộ đếm thời gian sẽ reset.
* **Cooldown (Thời gian hồi):** Sau khi một POI đã được kích hoạt thành công, hệ thống sẽ bỏ qua mọi sự kiện "Enter" tiếp theo của chính POI đó trong khoảng thời gian $Y$ (ví dụ: 15-30 phút), tránh việc người dùng đi ra đi vào liên tục gây phiền nhiễu.

#### 2. Core Implementation Logic (.NET MAUI)

**A. Quản lý trạng thái (State Management)**
* **Service:** `ITriggerFilterService` (Singleton).
* **Data Structures:**
    * `ConcurrentDictionary<Guid, DateTime> _lastTriggeredTimes`: Lưu mốc thời gian cuối cùng POI được phát (phục vụ Cooldown).
    * `ConcurrentDictionary<Guid, CancellationTokenSource> _debounceTokens`: Lưu các task đang chờ để xác nhận "Enter" (phục vụ Debounce).

**B. Flow xử lý trong `ProcessFilter(Guid poiId, bool isInside)`**
1.  **Nếu nhận sự kiện `isInside == true` (Yêu cầu ENTER):**
    * **Bước 1 (Check Cooldown):** Kiểm tra `_lastTriggeredTimes`. Nếu `Now - LastTrigger < POI.CooldownMinutes`, hủy bỏ xử lý.
    * **Bước 2 (Check Debounce):** * Nếu đã có một token đang đợi cho `poiId`, không làm gì thêm.
        * Nếu chưa, tạo một `CancellationTokenSource` và chạy `Task.Delay(POI.DebounceSeconds)`.
        * Nếu sau khoảng delay, task không bị cancel -> Thực hiện kích hoạt `NarrationEngine` và cập nhật `_lastTriggeredTimes = Now`.
2.  **Nếu nhận sự kiện `isInside == false` (Yêu cầu EXIT):**
    * Tìm và gọi `Cancel()` trên token debounce hiện tại của `poiId` (nếu có). Điều này ngăn chặn việc kích hoạt POI nếu user chỉ vô tình lướt qua ranh giới trong tích tắc.

#### 3. Sequence Diagram: Luồng Lọc Spam (Debounce & Cooldown)

```mermaid
sequenceDiagram
    autonumber
    participant Engine as GeofenceEngine
    participant Filter as TriggerFilterService
    participant Narrate as NarrationEngine
    participant Storage as _lastTriggeredTimes (Dict)

    Engine->>Filter: Request: ProcessFilter(Poi_A, isInside=true)
    activate Filter
    
    Filter->>Storage: Kiểm tra Cooldown
    alt Đang trong thời gian Cooldown
        Storage-->>Filter: Còn hạn
        Filter-->>Engine: Ignore (Bỏ qua)
    else Hết Cooldown
        Storage-->>Filter: Hợp lệ
        Filter->>Filter: Khởi tạo Task.Delay (Debounce 3-5s)
        
        Note over Filter: Chờ tín hiệu ổn định...
        
        alt User thoát khỏi vùng trước khi hết Delay
            Engine->>Filter: Request: ProcessFilter(Poi_A, isInside=false)
            Filter->>Filter: Cancel Debounce Task
        else User ở lại vùng đến hết Delay
            Filter->>Narrate: Trigger: PlayAudio(Poi_A)
            Filter->>Storage: Update: LastTrigger = Now
        end
    end
    deactivate Filter
```

#### 4. Activity Diagram: Thuật toán quyết định kích hoạt

```mermaid
flowchart TD
    Start(["Nhận tín hiệu từ GeofenceEngine"]) --> CheckType{"Trạng thái mới?"}
    
    %% Nhánh EXIT
    CheckType -- EXIT --> CancelDebounce["Hủy bỏ Task Debounce đang chờ (nếu có)"]
    CancelDebounce --> End([Kết thúc chu kỳ])
    
    %% Nhánh ENTER
    CheckType -- ENTER --> CheckCooldown{"Check Cooldown: <br/> Now - LastTrigger < Cooldown?"}
    
    CheckCooldown -- Yes (Spam) --> End
    
    CheckCooldown -- No (Hợp lệ) --> CheckDebounceRunning{"Đã có task Debounce <br/> đang chạy cho POI này?"}
    
    CheckDebounceRunning -- Yes --> End
    
    CheckDebounceRunning -- No --> StartDebounce["Bắt đầu Task.Delay(X giây)"]
    StartDebounce --> Wait{"Hết thời gian Delay?"}
    
    Wait -- Bị Cancel do EXIT --> End
    Wait -- Thành công --> Trigger["Gửi tín hiệu tới NarrationEngine"]
    Trigger --> UpdateCooldown["Cập nhật mốc thời gian LastTrigger"]
    UpdateCooldown --> End
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Mobile đã có lớp guard để lọc trigger:

- `TriggerGuardService`
  - Theo dõi thời điểm POI bắt đầu vào vùng (`_enteredAtByPoiId`)
  - Theo dõi lần kích hoạt gần nhất (`_lastTriggeredAtByPoiId`)
  - Áp dụng:
    - `DebounceDuration` (mặc định 8 giây)
    - `CooldownMinutes` theo từng POI (fallback 5 phút nếu thiếu dữ liệu)

Luồng áp dụng trong `MainMapPage`:

- `EvaluateAutoTriggerAsync()` lấy candidate từ `GeofenceEngineService`
- Gọi `_triggerGuardService.CanTrigger(candidate, DateTimeOffset.UtcNow)`
- Chỉ phát narration khi guard trả về `true`

#### 6. Đồng bộ dữ liệu cooldown vào local cache

Đã bổ sung field `CooldownMinutes` xuyên suốt:

- Model mobile: `PointOfInterest`
- SQLite local: `LocalPoiRecord`
- DTO sync mobile: `SyncPoiDto`
- Mapping:
  - `PoiApiService`
  - `PoiRepository`
  - `PoiCacheService`

Mục tiêu:

- Cooldown không còn hard-code toàn cục.
- Mỗi POI có thể có thời gian hồi riêng theo dữ liệu CMS/API.
