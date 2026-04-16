### 1.4 Technical Design: RESTful API & Sync Engine (Mobile Data Provider)

> Trang thai cap nhat:
>
> Ban code hien tai giu song song 2 lop API:
>
> * Legacy-compatible:
>   * `GET /api/pois`
>   * `GET /api/pois/{id}`
>   * `POST /api/logs/playback`
> * API v1 dang duoc mo rong cho mobile:
>   * `GET /api/v1/pois`
>   * `GET /api/v1/pois/{id}`
>   * `GET /api/v1/pois/{poiId}/contents`
>   * `GET /api/v1/tours`
>   * `GET /api/v1/tours/{id}`
>   * `GET /api/v1/sync/bootstrap`
>   * `GET /api/v1/sync/delta?lastSyncAt=...`
>
> API cu duoc giu de khong pha vo mobile MVP dang chay. Mobile se chuyen dan sang `api/v1`.
>
> Trang thai xac nhan:
>
> * CMS build pass voi bo API hien tai
> * migration va database local da duoc update theo schema Phase 1
> * API v1 hien da co du payload de mobile buoc sau dung cho sync/offline-first

#### 1. Data Transfer Objects (DTOs) & Endpoints

Hệ thống cung cấp API đồng bộ theo cơ chế **Pull-based Delta Sync** (Chỉ tải dữ liệu có sự thay đổi kể từ lần đồng bộ cuối). Dữ liệu trả về áp dụng mô hình **Tombstone** (bao gồm cả các record đã bị Soft Delete) để Mobile App biết và xóa dưới SQLite Local.

**Endpoint: Delta Sync API**
* **Method:** `GET /api/v1/sync/delta`
* **Query Params:** `lastSyncAt` (DateTime? - Nếu null, thực hiện Full Sync).
* **Controller:** `SyncV1Controller.GetDeltaAsync`
* **Response (200 OK):** `SyncResponseDto`
  ```json
  {
    "serverTime": "2026-04-16T15:15:00Z",
    "pois": [
      {
        "id": "guid",
        "name": "Bảo tàng",
        "latitude": 10.7769,
        "longitude": 106.7009,
        "triggerRadius": 50,
        "cooldownMinutes": 15,
        "priority": 1,
        "isDeleted": false,
        "contents": [
          { "languageCode": "vi", "type": 1, "audioUrl": "..." }
        ]
      },
      {
        "id": "guid-deleted",
        "isDeleted": true 
      }
    ],
    "tours": [ ... ]
  }
  ```

Cap nhat implementation:

* `bootstrap` da duoc dung de tra ve toan bo `pois + contents + tours`
* `delta` da theo huong:
  * `IgnoreQueryFilters()`
  * full sync khi `lastSyncAt == null`
  * delta sync khi co `lastSyncAt`
  * tombstone payload toi gian cho record `IsDeleted == true`

#### 2. Core Implementation Logic (.NET Core Backend)

* **Current implementation:** `SyncV1Controller`, `ApplicationDbContext`
* **Cơ chế kỹ thuật cốt lõi:** dùng `IgnoreQueryFilters()` trong Entity Framework Core để lấy được record soft deleted khi sync delta.

* **Flow xử lý trong `ISyncService.GetDeltaDataAsync(DateTime? lastSyncAt)`:**
    1. Lấy thời gian hiện tại của DB Server: `var serverTime = DateTime.UtcNow;`
    2. **Xử lý POIs:**
       ```csharp
       var poiQuery = _dbContext.POIs
           .IgnoreQueryFilters() // Quan trọng: Lấy cả record đã xóa
           .Include(p => p.PoiAudios)
           .AsNoTracking(); // Tối ưu read-only
           
       if (lastSyncAt.HasValue) {
           poiQuery = poiQuery.Where(p => p.UpdatedAt >= lastSyncAt.Value);
       } else {
           poiQuery = poiQuery.Where(p => !p.IsDeleted); // Full sync không cần rác
       }
       ```
    3. **Xử lý Tours & Mappings:** thực hiện logic tương tự cho `Tour`, đồng thời map `TourPoiMapping` sang danh sach `Pois` trong DTO tour.
    4. Cấu trúc lại dữ liệu theo `SyncResponseDto` để giảm thiểu payload size. Đối với các record `IsDeleted == true`, chỉ map `Id` và `IsDeleted` (Bỏ qua Name, Lat, Lng... để tiết kiệm băng thông).
    5. Phase 1 hien tai chua them lop `ISyncService` rieng. Logic nam trong controller de kip tien do, nhung contract API da on dinh de tach service sau.

#### 3. Sequence Diagram: Implementation level cho Luồng Delta Sync

```mermaid
sequenceDiagram
    autonumber
    participant App as Mobile App (Sync Engine)
    participant Ctrl as SyncController
    participant Svc as SyncService
    participant DB as AppDbContext (SQL)

    App->>Ctrl: GET /api/v1/sync/delta?lastSyncAt={timestamp}
    Ctrl->>Svc: GetDeltaDataAsync(lastSyncAt)
    activate Svc
    
    Svc->>DB: Query POIs (IgnoreQueryFilters, AsNoTracking)
    activate DB
    DB-->>Svc: List<PointOfInterest>
    deactivate DB
    
    Svc->>DB: Query Tours & Mappings (IgnoreQueryFilters)
    activate DB
    DB-->>Svc: List<Tour>
    deactivate DB
    
    Svc->>Svc: Map Data sang SyncResponseDto <br/> Tối ưu payload cho IsDeleted = true
    
    alt Thành công
        Svc-->>Ctrl: Returns SyncResponseDto
        Ctrl-->>App: 200 OK (Kèm SyncResponseDto)
        App->>App: Cập nhật SQLite Local <br/> Update LastSyncTime = serverTime
    else DbException / Timeout
        Svc-->>Ctrl: throw Exception
        Ctrl-->>App: 503 Service Unavailable / 500
        App->>App: Ghi log thiết bị, lên lịch Retry sau
    end
    
    deactivate Svc
```

#### 4. Activity Diagram: Logic Filter Dữ liệu trong Database

Sơ đồ mô tả thuật toán truy vấn dữ liệu từ CSDL dựa trên giá trị của `lastSyncAt`.

```mermaid
flowchart TD
    Start(["Nhận Request GetDeltaDataAsync(lastSyncAt)"]) --> CheckTimestamp{"lastSyncAt có giá trị null?"}
    
    %% Nhánh Full Sync
    CheckTimestamp -- Có (Null) --> FullSyncSetup["Khởi tạo Query (Bỏ qua records đã xóa)"]
    FullSyncSetup --> QueryPOIsFull["Select POIs WHERE IsDeleted == false"]
    QueryPOIsFull --> QueryToursFull["Select Tours WHERE IsDeleted == false"]
    QueryToursFull --> MapResult["Map sang SyncResponseDto"]
    
    %% Nhánh Delta Sync
    CheckTimestamp -- Không --> DeltaSyncSetup["Khởi tạo Query (Bao gồm record đã xóa) <br/> Sử dụng IgnoreQueryFilters()"]
    DeltaSyncSetup --> QueryPOIsDelta["Select POIs WHERE UpdatedAt >= lastSyncAt"]
    QueryPOIsDelta --> QueryToursDelta["Select Tours WHERE UpdatedAt >= lastSyncAt"]
    QueryToursDelta --> TrimPayload["Xóa các trường không cần thiết <br/> (Name, Lat, Lng) đối với record IsDeleted == true"]
    TrimPayload --> MapResult
    
    MapResult --> ReturnDTO["Trả về SyncResponseDto <br/> Kèm ServerTime hiện tại"]
```
