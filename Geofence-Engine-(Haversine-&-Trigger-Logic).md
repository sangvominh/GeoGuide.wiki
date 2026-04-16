### 3.2 Technical Design: Geofence Engine (Haversine & Trigger Logic)

#### 1. Core Implementation Logic (.NET MAUI)

**A. Quản lý Trạng thái & Memory Cache**
Geofence Engine phải chạy với tần suất cao (mỗi khi có GPS tick), do đó tuyệt đối không query DB liên tục.
* **Service:** `IGeofenceEngine` (Singleton).
* **Memory Cache:** `List<LocalPoi> _cachedPois` (Load 1 lần khi khởi động hoặc khi Sync xong).
* **State Tracker:** `ConcurrentDictionary<Guid, bool> _activeGeofences` (Lưu trạng thái `PoiId` -> `IsInside`).

**B. Thuật toán Haversine (Tính khoảng cách cầu)**
* Hàm tĩnh tối ưu toán học để tính khoảng cách (mét) giữa 2 điểm Lat/Lng.
```csharp
public static double CalculateHaversineDistance(double lat1, double lon1, double lat2, double lon2)
{
    const double R = 6371e3; // Bán kính trái đất (mét)
    var phi1 = lat1 * Math.PI / 180;
    var phi2 = lat2 * Math.PI / 180;
    var deltaPhi = (lat2 - lat1) * Math.PI / 180;
    var deltaLambda = (lon2 - lon1) * Math.PI / 180;

    var a = Math.Sin(deltaPhi / 2) * Math.Sin(deltaPhi / 2) +
            Math.Cos(phi1) * Math.Cos(phi2) *
            Math.Sin(deltaLambda / 2) * Math.Sin(deltaLambda / 2);
    
    var c = 2 * Math.Atan2(Math.Sqrt(a), Math.Sqrt(1 - a));
    return R * c; // Trả về số mét
}
```

**C. Flow xử lý trong `ProcessLocationUpdate(Location currentLocation)`**
1. **Pre-filter (Tối ưu hiệu năng):** Lọc nhanh các POI nằm ngoài Bounding Box (± ~2km) bằng phép tính đơn giản `Math.Abs(poi.Lat - current.Lat)` để loại bỏ sớm các POI quá xa trước khi đưa vào hàm Haversine nặng nề.
2. **Quét danh sách POI:** Vòng lặp `foreach (var poi in _filteredPois)`.
3. Gọi `CalculateHaversineDistance(currentLocation, poi)`.
4. **State Machine Check:** So sánh `distance <= poi.TriggerRadius`.
   * **Trường hợp ENTER:** Nếu `distance <= radius` VÀ `_activeGeofences[poi.Id] == false` (hoặc chưa có key).
     -> Set state = `true`.
     -> Bắn event `WeakReferenceMessenger.Default.Send(new PoiEnteredMessage(poi.Id, distance))`.
   * **Trường hợp EXIT:** Nếu `distance > radius` VÀ `_activeGeofences[poi.Id] == true`.
     -> Set state = `false`.
     -> Bắn event `WeakReferenceMessenger.Default.Send(new PoiExitedMessage(poi.Id))`.

#### 2. Sequence Diagram: Implementation level cho Geofence Engine

Sơ đồ mô tả luồng dữ liệu từ lúc nhận GPS tick cho đến khi kích hoạt sự kiện vòng ngoài.

```mermaid
sequenceDiagram
    autonumber
    participant GPS as GeolocationService
    participant Engine as GeofenceEngine
    participant Math as HaversineHelper
    participant State as _activeGeofences (Dict)
    participant Msg as WeakReferenceMessenger

    GPS->>Engine: Event: LocationReceived (Lat, Lng)
    activate Engine
    
    Engine->>Engine: Lọc Bounding Box loại bỏ POI quá xa
    
    loop Đối với từng POI gần
        Engine->>Math: CalculateHaversineDistance(current, poi)
        activate Math
        Math-->>Engine: distance (meters)
        deactivate Math
        
        alt distance <= poi.TriggerRadius
            Engine->>State: Check(poi.Id)
            alt Was Outside (false / null)
                Engine->>State: Update(poi.Id, true)
                Engine->>Msg: Send(PoiEnteredMessage)
            else Was Inside (true)
                Engine->>Engine: Bỏ qua (Đã trigger trước đó)
            end
        else distance > poi.TriggerRadius
            Engine->>State: Check(poi.Id)
            alt Was Inside (true)
                Engine->>State: Update(poi.Id, false)
                Engine->>Msg: Send(PoiExitedMessage)
            end
        end
    end
    
    deactivate Engine
```

#### 3. Activity Diagram: Thuật toán quét và kích hoạt Geofence

Mô tả thuật toán xử lý của Engine trên mỗi chu kỳ nhận tọa độ, bao gồm cả kỹ thuật tối ưu Bounding Box.

```mermaid
flowchart TD
    Start(["Nhận CurrentLocation từ GPS"]) --> LoadCache["Lấy danh sách _cachedPois"]
    
    LoadCache --> PreFilter["Tối ưu: Áp dụng Bounding Box Filter <br/> (Chỉ giữ POI chênh lệch Lat/Lng < 0.02 độ)"]
    PreFilter --> LoopStart["Lặp qua các POI đã lọc"]
    
    LoopStart --> Calc["Tính HaversineDistance(CurrentLocation, POI)"]
    Calc --> CheckRadius{"Distance <= TriggerRadius?"}
    
    %% Trạng thái Đang ở TRONG vùng
    CheckRadius -- True --> CheckStateIn{"_activeGeofences[Id] == true?"}
    CheckStateIn -- True --> NextItem(["Bỏ qua (Vẫn đang ở trong)"])
    CheckStateIn -- False --> UpdateStateIn["_activeGeofences[Id] = true"]
    UpdateStateIn --> FireEnter["Publish: PoiEnteredMessage"]
    FireEnter --> NextItem
    
    %% Trạng thái Đang ở NGOÀI vùng
    CheckRadius -- False --> CheckStateOut{"_activeGeofences[Id] == true?"}
    CheckStateOut -- True --> UpdateStateOut["_activeGeofences[Id] = false"]
    UpdateStateOut --> FireExit["Publish: PoiExitedMessage"]
    FireExit --> NextItem
    CheckStateOut -- False --> NextItem
    
    NextItem --> LoopEnd{"Hết danh sách?"}
    LoopEnd -- False --> LoopStart
    LoopEnd -- True --> End(["Chờ GPS tick tiếp theo"])
```

#### 4. Hiện trạng code đã triển khai (cập nhật)

Mobile đã có Geofence Engine bản nền tảng, tách riêng service:

- `GeofenceEngineService`
  - `CalculateDistanceMeters(...)` dùng công thức Haversine.
  - `BuildRankedSnapshot(...)` tính khoảng cách cho danh sách POI và sắp xếp theo khoảng cách + ưu tiên.
  - `SelectNearest(...)` chọn POI gần nhất.
  - `SelectTriggerCandidate(...)` chọn POI đủ điều kiện kích hoạt (`distance <= TriggerRadiusMeters`).

Đã tích hợp vào `MainMapPage`:

- `RecalculatePoiDistances()` dùng engine thay vì tự tính rải rác trong page.
- `EvaluateAutoTriggerAsync()` dùng `SelectTriggerCandidate()` của engine.

Đăng ký DI:

- `MauiProgram` đã thêm `builder.Services.AddSingleton<GeofenceEngineService>();`

File chính:

- `src/GeoGuide.Mobile/Services/GeofenceEngineService.cs`
- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`
- `src/GeoGuide.Mobile/MauiProgram.cs`

#### 5. Ghi chú triển khai

- Bản 3.2 hiện tại ưu tiên tách engine + chuẩn hóa công thức tính khoảng cách.
- State machine Enter/Exit chi tiết và debounce/cooldown nâng cao sẽ nối tiếp ở chức năng 3.3.
