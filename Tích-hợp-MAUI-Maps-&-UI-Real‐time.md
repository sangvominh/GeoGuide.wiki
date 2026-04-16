### 5.1 Technical Design: Tích hợp MAUI Maps & UI Real-time

**Mục tiêu:** Hiển thị bản đồ tương tác, biểu diễn vị trí người dùng theo thời gian thực và quản lý các Marker (Pin) của POI. Đặc biệt xử lý logic thay đổi trạng thái hiển thị (Highlight) của POI gần nhất dựa trên dữ liệu từ Geofence Engine.

#### 1. UI & ViewModel Structure (.NET MAUI)

* **View:** `MainMapView.xaml` sử dụng `Microsoft.Maui.Controls.Maps.Map`.
* **ViewModel:** `MapViewModel.cs` kế thừa `BaseViewModel`.
* **Data Structures:**
    * `ObservableCollection<Pin> MapPins`: Chứa danh sách các điểm POI.
    * `MapSpan CurrentRegion`: Quản lý khu vực hiển thị và mức Zoom.
    * `CustomPin` (Kế thừa `Pin`): Bổ sung thuộc tính `PoiId` và `State` (Normal, Highlighted) để tùy biến Icon qua Mapper/Handler.

#### 2. Core Implementation Logic

**A. Khởi tạo và Hiển thị POI**
1.  **Load Data:** Khi View xuất hiện (`OnAppearing`), ViewModel lấy dữ liệu từ `LocalAppDbContext`.
2.  **Mapping:** Chuyển đổi `LocalPoi` sang `CustomPin`. 
3.  **Optimization:** Nếu số lượng POI > 100, sử dụng thuật toán lọc theo **Bounding Box** của `VisibleRegion` để chỉ thêm các Pin nằm trong tầm nhìn vào `MapPins`, tránh lag UI.

**B. Cập nhật vị trí Real-time (User Tracking)**
1.  Đăng ký nhận `LocationReceivedMessage` từ `GeolocationService`.
2.  Cập nhật thuộc tính `UserLocation` trong ViewModel.
3.  Nếu chế độ "Follow User" bật: Cập nhật `Map.MoveToRegion()` để tâm bản đồ luôn đi theo người dùng.

**C. Logic Highlight POI gần nhất**
1.  **Trigger:** Nhận `PoiEnteredMessage` từ `GeofenceEngine`.
2.  **Xử lý:**
    * Tìm Pin cũ đang có trạng thái `Highlighted` -> Chuyển về `Normal`.
    * Tìm Pin có `PoiId` khớp với Message -> Chuyển sang `Highlighted`.
    * **Native Customization:** Sử dụng `Microsoft.Maui.Handlers.MapHandler` để thay đổi màu sắc hoặc Icon của Pin trên Android (`Marker.SetIcon`) và iOS (`MKAnnotationView.Image`).

#### 3. Sequence Diagram: Implementation level cho Map Update Flow

Sơ đồ mô tả luồng cập nhật UI khi có sự thay đổi về vị trí hoặc trạng thái POI.

```mermaid
sequenceDiagram
    autonumber
    participant Engine as Geofence/GPS Engine
    participant Msg as WeakReferenceMessenger
    participant VM as MapViewModel
    participant UI as MapView (XAML)
    participant Native as MapHandler (Android/iOS)

    Engine->>Msg: Send(LocationReceivedMessage)
    Msg->>VM: Receive(Location)
    VM->>UI: Update MyLocation / Camera
    
    Note over Engine,Native: Khi User đi vào bán kính POI
    
    Engine->>Msg: Send(PoiEnteredMessage)
    Msg->>VM: Receive(PoiId, Distance)
    
    VM->>VM: Find CustomPin(PoiId)
    VM->>VM: Set pin.State = Highlighted
    
    VM->>Native: Invalidate Pin State
    Native->>Native: Marker.SetIcon(HighLightIcon)
    Native-->>UI: Re-render Pin màu nổi bật
```

#### 4. Activity Diagram: Logic hiển thị Pin theo Viewport

Mô tả cơ chế tối ưu hóa render để bản đồ hoạt động mượt mà.

```mermaid
flowchart TD
    Start(["Bản đồ thay đổi VisibleRegion"]) --> GetBounds["Lấy tọa độ 4 góc (Bounding Box)"]
    
    GetBounds --> QueryLocal["Truy vấn SQLite: Lọc POIs nằm trong Box"]
    
    QueryLocal --> Diff["So sánh với MapPins hiện tại"]
    
    Diff --> NewItems{"Có POI mới?"}
    NewItems -- Yes --> AddPins["Tạo CustomPin -> Thêm vào MapPins"]
    NewItems -- No --> CheckOld["Xóa các Pin nằm ngoài Box?"]
    
    CheckOld -- Yes --> RemovePins["_mapPins.Remove(oldPin)"]
    
    RemovePins --> HighlightCheck["Check Nearest POI"]
    AddPins --> HighlightCheck
    
    HighlightCheck --> IsNearest{"PoiId == CurrentNearestId?"}
    IsNearest -- Yes --> ApplyStyle["Set Custom Icon/Color (Highlight)"]
    IsNearest -- No --> NormalStyle["Set Default Icon"]
    
    NormalStyle --> End(["Hoàn thành Render"])
    ApplyStyle --> End
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Mobile đã có map real-time hoạt động trên `Mapsui` với các điểm chính:

- Render vị trí người dùng theo tick location.
- Render POI marker và tô nổi POI gần nhất.
- Hỗ trợ chọn marker trên bản đồ để mở action phát thuyết minh.

#### 6. Bổ sung mới ở chức năng 5.1

Đã bổ sung các control tương tác map:

- `Follow user` switch:
  - bật: camera bám theo vị trí user mỗi lần location update.
  - tắt: camera đứng yên theo thao tác người dùng.
- Nút `Focus nearest POI`:
  - đưa camera tới POI gần nhất đang tính bởi geofence snapshot.

File chính:

- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml`
- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`

#### 7. Ghi chú triển khai

- Bản 5.1 hiện tại ưu tiên ổn định luồng map thời gian thực + tương tác cơ bản.
- Cụm tối ưu viewport/bounding-box nâng cao có thể bổ sung ở nhịp tối ưu hiệu năng sau.
