### 1.2 Technical Design: Module Quản lý POI & Tour (CRUD)

> Trang thai cap nhat:
>
> Ban code hien tai da chon cach tan dung module `PoisAdmin` san co va mo rong thay vi viet lai.
>
> Cac module admin dang duoc trien khai theo huong:
>
> * `PoisAdminController`
>   * CRUD POI
>   * bo sung `CooldownMinutes`
>   * soft delete
> * `ToursAdminController`
>   * CRUD Tour
> * `TourPoiMappingsAdminController`
>   * gan POI vao Tour
>   * cap nhat `OrderIndex`
>   * go bo POI khoi Tour
> * `PoiContentsAdminController`
>   * quan ly media/noi dung da ngon ngu theo POI

#### 1. Data Models & Relationships (EF Core)
* **`PointOfInterest`**: `Id` (GUID), `Name`, `Latitude`, `Longitude`, `Radius` (double), `AudioUrl` (string), `IsDeleted` (bool - Soft delete flag).
* **`Tour`**: `Id` (GUID), `Name`, `IsDeleted`.
* **`TourPoiMapping`**: `TourId`, `PoiId`, `OrderIndex` (int). (Mục đích: Một Tour có nhiều POI, một POI có thể thuộc nhiều Tour, có thứ tự).

#### 2. Core Implementation Logic

**A. Logic Tạo mới POI (Kèm Media)**
* **Endpoint:** `POST /api/v1/pois` (Content-Type: `multipart/form-data`)
* **Controller:** `PoiController.CreatePoi(CreatePoiRequest dto)`
* **Service:** Inject `IPoiService`, `IStorageService`, `AppDbContext`.
* **Flow xử lý trong `IPoiService.CreatePoiAsync`:**
    1.  Validate bằng `FluentValidation` (Check Lat/Lng, file size).
    2.  Gọi `IStorageService.UploadAsync(dto.AudioFile)` -> nhận `audioUrl`.
    3.  Khởi tạo `using var transaction = await _dbContext.Database.BeginTransactionAsync()`.
    4.  Insert entity `PointOfInterest` -> `await _dbContext.SaveChangesAsync()`.
    5.  `CommitAsync()`.
    6.  **Exception Handling:** Trong catch block (`DbUpdateException`, `Exception`), bắt buộc gọi `transaction.RollbackAsync()` VÀ `IStorageService.DeleteAsync(audioUrl)` để dọn rác physical file.

**B. Logic Xóa POI (Dependency Check & Soft Delete)**
* **Endpoint:** `DELETE /api/v1/pois/{id}`
* **Service Flow:** `IPoiService.DeletePoiAsync(Guid id)`
    1.  Query kiểm tra foreign key: `_dbContext.TourPoiMappings.AnyAsync(x => x.PoiId == id)`.
    2.  Nếu `true`: Throw `ConflictException` -> Trả về HTTP 409. Frontend bắt mã này hiển thị Popup yêu cầu gỡ POI khỏi Tour trước.
    3.  Nếu `false`: Update `IsDeleted = true` -> `SaveChangesAsync()`. (Sử dụng Global Query Filter `HasQueryFilter` trong EF Core để tự động ẩn khỏi các query Get sau này).

#### 3. Sequence Diagram: Implementation level cho `CreatePoiAsync`

```mermaid
sequenceDiagram
    autonumber
    participant Client as Web Client
    participant Ctrl as PoiController
    participant Svc as PoiService
    participant Storage as IStorageService
    participant DB as AppDbContext

    Client->>Ctrl: POST /api/v1/pois
    Ctrl->>Svc: CreatePoiAsync(request)
    activate Svc
    
    Svc->>Storage: UploadAsync(request.AudioFile)
    activate Storage
    Storage-->>Svc: Returns audioUrl
    deactivate Storage
    
    Svc->>DB: Database.BeginTransactionAsync()
    activate DB
    
    Svc->>DB: POIs.AddAsync(newPoi)
    Svc->>DB: SaveChangesAsync()
    
    alt Success
        DB-->>Svc: Returns rows affected
        Svc->>DB: CommitTransactionAsync()
        Svc-->>Ctrl: Returns PoiDto
        Ctrl-->>Client: 201 Created
    else Exception
        DB-->>Svc: Throw DbUpdateException
        Svc->>DB: RollbackTransactionAsync()
        Svc->>Storage: DeleteAsync(audioUrl)
        Svc-->>Ctrl: Throw Exception
        Ctrl-->>Client: 500 / 400 Error Response
    end
    
    deactivate DB
    deactivate Svc
```

#### 4. Activity Diagram: Logic check ràng buộc khi `DeletePoiAsync`

```mermaid
flowchart TD
    Start(["Client gọi DELETE /api/v1/pois/{id}"]) --> FindPOI["DB.POIs.FindAsync(id)"]
    
    FindPOI --> CheckExist{"Entity != null?"}
    CheckExist -- False --> Return404["Throw NotFoundException <br/> -> HTTP 404"]
    
    CheckExist -- True --> CheckMap["DB.TourPoiMappings.AnyAsync(PoiId == id)"]
    
    CheckMap --> HasRelation{"Count > 0?"}
    HasRelation -- True --> Return409["Throw ConflictException <br/> -> HTTP 409"]
    
    HasRelation -- False --> SoftDel["entity.IsDeleted = true <br/> entity.UpdatedAt = DateTime.UtcNow"]
    SoftDel --> SaveDB["DB.SaveChangesAsync()"]
    
    SaveDB --> Return204["HTTP 204 No Content"]
```
