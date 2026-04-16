### 6.3 Technical Design: Xử lý & Hiển thị Thống kê (Analytics Dashboard & Heatmap)

**Mục tiêu:** Cung cấp các API truy xuất dữ liệu tổng hợp từ bảng `UserLog` trên Server cho Web Admin CMS. Tối ưu hóa các câu truy vấn phức tạp (Aggregation) và giảm thiểu payload cho bản đồ nhiệt (Heatmap).

#### 1. API Endpoints & DTOs (Backend .NET Core)

**A. API Thống kê Tổng quan & Top POI**
* **Endpoint:** `GET /api/v1/analytics/dashboard?startDate={date}&endDate={date}`
* **Response:**
  ```json
  {
    "totalUsers": 1250,
    "totalListens": 5430,
    "averageDurationSeconds": 145,
    "topPois": [
      { "poiId": "guid", "name": "Bảo tàng", "listenCount": 1200, "avgDuration": 180 }
    ]
  }
  ```

**B. API Dữ liệu Bản đồ nhiệt (Heatmap)**
* **Endpoint:** `GET /api/v1/analytics/heatmap?startDate={date}&endDate={date}`
* **Logic Tối ưu:** Thay vì trả về hàng trăm ngàn tọa độ rời rạc, Backend sẽ gom nhóm (Cluster) các tọa độ gần nhau bằng cách làm tròn số thập phân (Rounding) của `Lat`/`Lng` xuống 4 chữ số (khoảng 11 mét) và tính tổng `Weight` (mật độ).
* **Response:**
  ```json
  [
    { "lat": 10.7769, "lng": 106.7009, "weight": 45 },
    { "lat": 10.7770, "lng": 106.7010, "weight": 12 }
  ]
  ```

#### 2. Core Implementation Logic (.NET Core)

* **Service:** `IAnalyticsDashboardService`.
* **Flow xử lý `GetDashboardMetricsAsync`:**
    1. Lấy Base Query: `var query = _dbContext.UserLogs.Where(x => x.TriggeredAt >= startDate && x.TriggeredAt <= endDate);`
    2. Đếm số User Unique: `await query.Select(x => x.DeviceId).Distinct().CountAsync();`
    3. Thống kê Top POI:
       ```csharp
       var topPois = await query.Where(x => x.PoiId != null && x.EventType == 2) // 2: AudioCompleted
           .GroupBy(x => x.Poi)
           .Select(g => new TopPoiDto {
               Name = g.Key.Name,
               ListenCount = g.Count(),
               AvgDuration = (int)g.Average(x => x.DurationSeconds)
           })
           .OrderByDescending(x => x.ListenCount)
           .Take(10)
           .ToListAsync();
       ```
* **Flow xử lý `GetHeatmapDataAsync`:**
    1. Base Query lấy dữ liệu vị trí: `var query = _dbContext.UserLogs.Where(x => x.EventType == 0 || x.EventType == 1);`
    2. **Aggregation:**
       ```csharp
       var heatmap = await query
           .GroupBy(x => new {
               Lat = Math.Round(x.TriggeredLat, 4), // Gom nhóm các điểm cách nhau ~11m
               Lng = Math.Round(x.TriggeredLng, 4)
           })
           .Select(g => new HeatmapPointDto {
               Lat = g.Key.Lat,
               Lng = g.Key.Lng,
               Weight = g.Count() // Mật độ càng cao, màu càng nóng (đỏ)
           })
           .ToListAsync();
       ```

#### 3. Sequence Diagram: Luồng trích xuất dữ liệu Heatmap

```mermaid
sequenceDiagram
    autonumber
    participant AdminUI as Web Admin (React/Vue)
    participant Ctrl as AnalyticsController
    participant Svc as DashboardService
    participant DB as AppDbContext (SQL)

    AdminUI->>Ctrl: GET /heatmap?startDate=X&endDate=Y
    activate Ctrl
    
    Ctrl->>Svc: GetHeatmapDataAsync(X, Y)
    activate Svc
    
    Svc->>DB: Query UserLogs (Lọc ngày & EventType)
    activate DB
    DB-->>Svc: IQueryable
    
    Svc->>DB: GroupBy(Math.Round(Lat, 4), Math.Round(Lng, 4))
    Svc->>DB: Select(Count as Weight)
    
    DB-->>Svc: List<HeatmapPointDto>
    deactivate DB
    
    Svc-->>Ctrl: Returns List
    deactivate Svc
    
    Ctrl-->>AdminUI: 200 OK (JSON)
    deactivate Ctrl
    
    AdminUI->>AdminUI: Đổ dữ liệu vào Google Maps HeatmapLayer <br/> (Hoặc leaflet.heat)
```

#### 4. Activity Diagram: Logic tối ưu hóa Payload của API Heatmap

```mermaid
flowchart TD
    Start(["Nhận Request /heatmap"]) --> ValidateDate{"Validate Start/End Date"}
    
    ValidateDate -- Lỗi --> Return400["Throw BadRequestException"]
    
    ValidateDate -- Hợp lệ --> QueryRaw["Truy vấn bảng UserLogs <br/> WHERE Date BETWEEN Start AND End"]
    
    QueryRaw --> Rounding["Gom nhóm: Làm tròn Lat/Lng xuống 4 chữ số thập phân"]
    
    Rounding --> CountWeight["Tính tổng Count() cho mỗi nhóm -> Gán vào trường 'Weight'"]
    
    CountWeight --> FilterLow{"Lọc bỏ điểm nhiễu?"}
    
    FilterLow -- Có --> RemoveNoise["WHERE Weight > 1 <br/> (Loại bỏ các điểm user chỉ lướt qua 1 lần)"]
    FilterLow -- Không --> BuildJSON["Tạo List<HeatmapPointDto>"]
    
    RemoveNoise --> BuildJSON
    
    BuildJSON --> CheckSize{"Kích thước List > 10.000?"}
    
    CheckSize -- Có (Quá nặng) --> Downsample["Downsampling: Cắt bớt hoặc chỉ lấy Top 10.000 điểm có Weight cao nhất"]
    CheckSize -- Không --> ReturnData["Trả về HTTP 200 OK"]
    
    Downsample --> ReturnData
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

CMS đã có đầy đủ phần API + Web Admin cho Analytics:

- API v1:
  - `GET /api/v1/analytics/dashboard`
  - `GET /api/v1/analytics/heatmap`
- Web Admin:
  - Trang `Analytics` hiển thị:
    - Thiết bị duy nhất
    - Tổng lượt nghe
    - Thời lượng nghe trung bình
    - Top POI
    - Bảng dữ liệu heatmap (lat/lng/weight)

#### 6. Cách tính dữ liệu ở bản hiện tại

- Nguồn dữ liệu: bảng `playback_logs`.
- Heatmap:
  - join `playback_logs` với `pois`
  - gom nhóm theo `Math.Round(lat, 4)` + `Math.Round(lng, 4)`
  - `weight = count`
- Dashboard:
  - `TotalUsers` = số `DeviceId` distinct
  - `TotalListens` = tổng log trong khoảng thời gian lọc
  - `AverageDurationSeconds` = trung bình `DurationSeconds`
  - `TopPois` = group theo POI, sắp xếp theo lượt nghe

#### 7. File triển khai chính

- `src/GeoGuide.Cms/Controllers/Api/V1/AnalyticsV1Controller.cs`
- `src/GeoGuide.Cms/Controllers/AnalyticsAdminController.cs`
- `src/GeoGuide.Cms/Views/AnalyticsAdmin/Index.cshtml`
- `src/GeoGuide.Cms/Models/Api/AnalyticsDashboardDto.cs`
- `src/GeoGuide.Cms/Models/Api/HeatmapPointDto.cs`
- `src/GeoGuide.Cms/Models/AnalyticsDashboardViewModel.cs`

#### 8. Ghi chú triển khai

- Bản 6.3 đã đáp ứng hiển thị thống kê + heatmap trên Web Admin để demo.
- Khi có bảng analytics chuyên dụng trong tương lai, controller có thể chuyển nguồn query mà không đổi contract API.
