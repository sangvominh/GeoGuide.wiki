### 3.1 Technical Design: Tích hợp GPS Tracking (Foreground & Background Service)

**Mục tiêu:** Đảm bảo hệ thống nhận tọa độ liên tục ngay cả khi ứng dụng bị thu nhỏ hoặc khóa màn hình (Background), phục vụ cho việc tính toán Geofence thời gian thực.

#### 1. Abstraction & Interface (`IGeolocationService`)
Để đảm bảo tính linh hoạt giữa Android và iOS, hệ thống sử dụng **Dependency Service** pattern.

* **`TrackingOptions`**: `IntervalMS` (long), `FastestIntervalMS` (long), `MinDistanceMeters` (float), `Accuracy` (enum: High, Balanced, Low).
* **`IGeolocationService`**:
    * `Task<bool> CheckAndRequestPermissionsAsync()`: Xử lý `LocationWhenInUse`, `LocationAlways` và `BackgroundLocation`.
    * `void StartTracking(TrackingOptions options)`: Khởi chạy service nền.
    * `void StopTracking()`: Giải phóng tài nguyên.
    * **Event:** `EventHandler<LocationEventArgs> LocationReceived`: Bắn dữ liệu tọa độ về `GeofenceEngine`.

#### 2. Platform Implementation Detail

**A. Android (Foreground Service & FusedLocationProvider)**
* **Component:** Native `Android.App.Service`.
* **Mechanism:**
    1.  Khởi chạy `StartForeground(NOTIFICATION_ID, notification)` để tránh bị OS kill.
    2.  Sử dụng `FusedLocationProviderClient` với `LocationRequest`.
    3.  **Config:** `SetPriority(Priority.HighAccuracy)` và `SetSmallestDisplacement(minDistance)`.
    4.  **Callback:** `LocationCallback.OnLocationResult` nhận `Location`, thực hiện Map sang `LocationDto` và dùng `WeakReferenceMessenger` để gửi dữ liệu về MAUI layer.

**B. iOS (CLLocationManager & Background Modes)**
* **Component:** `CLLocationManager`.
* **Configuration:**
    1.  `AllowsBackgroundLocationUpdates = true`.
    2.  `PausesLocationUpdatesAutomatically = false`.
    3.  `ShowsBackgroundLocationIndicator = true` (Hiển thị viên thuốc xanh trên thanh status).
    4.  `DistanceFilter = minDistance`.
    5.  **Delegate:** Ghi đè `LocationsUpdated` để nhận mảng tọa độ mới nhất.

#### 3. Sequence Diagram: Implementation level cho Luồng GPS Tracking

Sơ đồ thể hiện tương tác giữa MAUI Service và Native OS Service.

```mermaid
sequenceDiagram
    autonumber
    participant Engine as GeofenceEngine (MAUI)
    participant Svc as GeolocationService (MAUI)
    participant Native as NativeService (Android/iOS)
    participant OS as OS Location Provider

    Engine->>Svc: StartTracking(options)
    activate Svc
    
    Svc->>Svc: CheckAndRequestPermissionsAsync()
    
    alt Quyền được cấp (Always / Background)
        Svc->>Native: StartForegroundService / StartUpdates
        activate Native
        
        Native->>Native: Build Notification (Android)
        Native->>OS: RequestLocationUpdates(options)
        
        loop Định kỳ (Interval / Distance)
            OS-->>Native: OnLocationResult / LocationsUpdated
            Native->>Svc: Invoke LocationReceived Event
            Svc->>Engine: ProcessLocation(newLocation)
        end
        
    else Quyền bị từ chối
        Svc-->>Engine: Stop & Notify User
    end
    
    deactivate Native
    deactivate Svc
```

#### 4. Activity Diagram: Logic Kiểm tra Quyền & Khởi động Service

Mô tả luồng kiểm tra permissions phức tạp (đặc biệt là Android 10+ và iOS 13+).

```mermaid
flowchart TD
    Start(["StartTracking()"]) --> PermInUse{"Quyền 'WhenInUse'?"}
    
    PermInUse -- No --> RequestInUse["Yêu cầu quyền Location"]
    RequestInUse --> CheckInUse{"Người dùng cấp?"}
    
    CheckInUse -- No --> EndStatus(["Báo lỗi: Thiếu quyền GPS"])
    
    CheckInUse -- Yes --> PermAlways{"Quyền 'Always' <br/> (Background)?"}
    PermInUse -- Yes --> PermAlways
    
    PermAlways -- No --> RequestAlways["Yêu cầu quyền Background Location"]
    RequestAlways --> CheckAlways{"Người dùng cấp?"}
    
    CheckAlways -- No --> RunForegroundOnly["Chạy Tracking chế độ Foreground <br/> (Sẽ bị dừng nếu app đóng)"]
    
    CheckAlways -- Yes --> StartNative["Khởi chạy Native Background Service"]
    PermAlways -- Yes --> StartNative
    
    StartNative --> AndroidCheck{Is Android?}
    AndroidCheck -- Yes --> StartFore["StartForegroundService() <br/> với Notification"]
    AndroidCheck -- No --> IOSConfig["CLLocationManager: <br/> AllowsBackgroundLocationUpdates = true"]
    
    StartFore --> Tracking(["Bắt đầu nhận Callback tọa độ"])
    IOSConfig --> Tracking
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Phần dưới đây phản ánh code hiện tại của Mobile:

- `LocationService` đã có luồng tracking liên tục:
  - `StartTrackingAsync(interval, accuracy)`
  - `StopTrackingAsync()`
  - event `LocationUpdated`
- Màn hình bản đồ (`MainMapPage`) đã subscribe `LocationUpdated` để:
  - cập nhật vị trí người dùng theo thời gian thực
  - tính lại khoảng cách POI
  - gọi lại auto-trigger narration khi cần
- Quyền vị trí đã nâng lên luồng background-ready:
  - thêm `RequestBackgroundLocationPermissionAsync()` trong `LocationService`
  - gọi luồng này ở `SplashPermissionPage` và `MainMapPage`

File chính:

- `src/GeoGuide.Mobile/Services/LocationService.cs`
- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`
- `src/GeoGuide.Mobile/Pages/SplashPermissionPage.xaml.cs`

#### 6. Cấu hình nền tảng đã bổ sung

**Android Manifest**

- `ACCESS_BACKGROUND_LOCATION`
- `FOREGROUND_SERVICE`
- `FOREGROUND_SERVICE_LOCATION`

File:

- `src/GeoGuide.Mobile/Platforms/Android/AndroidManifest.xml`

**iOS Info.plist**

- `NSLocationWhenInUseUsageDescription`
- `NSLocationAlwaysAndWhenInUseUsageDescription`
- `UIBackgroundModes` với `location`

File:

- `src/GeoGuide.Mobile/Platforms/iOS/Info.plist`

#### 7. Ghi chú triển khai

- Bản 3.1 hiện tại là **background-ready foundation** cho MAUI layer.
- Chưa thêm native foreground service Android riêng (class Service độc lập); sẽ bổ sung ở nhịp tối ưu sâu nếu cần.
- Mục tiêu hiện tại: bảo đảm pipeline lấy vị trí liên tục và không phá các luồng đã có.
