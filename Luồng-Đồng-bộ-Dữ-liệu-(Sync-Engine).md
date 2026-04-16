### 2.2 Technical Design: Luồng Đồng bộ Dữ liệu (Sync Engine)

#### 1. Core Implementation Logic (.NET MAUI)

**A. Khởi tạo & Điều kiện kích hoạt**
* **Service:** `ISyncService` (Dependency Injection dưới dạng Singleton/Transient tùy luồng vòng đời).
* **Trigger Points:** 1. `App.OnStart()` (Khởi động app).
  2. Sự kiện `Connectivity.ConnectivityChanged` (MAUI Essentials - Khi có mạng trở lại).
  3. User nhấn nút "Đồng bộ thủ công" trên UI.

**B. Logic xử lý trong `ISyncService.ExecuteSyncAsync()`**
1. **Kiểm tra kết nối:** Gọi `Connectivity.NetworkAccess`. Nếu `!= NetworkAccess.Internet`, return và không làm gì cả.
2. **Lấy mốc thời gian:** Lấy giá trị `LastSyncTime_POI` từ bảng `LocalSyncMetadata`.
3. **Gọi API:** Sử dụng `HttpClient` (hoặc `Refit`) gọi `GET /api/v1/sync/delta?lastSyncAt={LastSyncTime_POI}`.
4. Nhận `SyncResponseDto` (chứa `serverTime`, list `pois`, list `tours`).
5. **Khởi tạo Transaction DB Local:** `using var transaction = await _localDbContext.Database.BeginTransactionAsync()`.
6. **Xử lý Upsert/Delete POIs (Tombstone Pattern):**
   * Lặp qua `dto.pois`.
   * Nếu `item.IsDeleted == true`: Tìm trong `LocalPoi` bằng `Id` và xóa (Hard delete dưới Local DB để nhẹ máy: `_localDbContext.LocalPois.Remove(entity)`). Bắt buộc xóa cả `LocalPoiContent` liên quan.
   * Nếu `item.IsDeleted == false`: Kiểm tra `Any()` trong Local. Nếu có -> Update các field. Nếu chưa -> Insert mới.
7. **Xử lý Upsert/Delete Tours:** (Logic tương tự POI).
8. **Cập nhật Metadata:** Update record `LastSyncTime_POI` thành `dto.serverTime`.
9. `await _localDbContext.SaveChangesAsync()`.
10. `await transaction.CommitAsync()`.
11. **Exception Handling:**
    * Bắt `HttpRequestException`, `TaskCanceledException` (Timeout): Ghi log ẩn danh, bỏ qua sync, đợi lần trigger sau. Gọi `transaction.RollbackAsync()`.
    * Phát ra event (Messenger/EventAggregator) báo cho UI biết Sync thành công hay thất bại để ẩn/hiện icon Loading.

#### 2. Sequence Diagram: Implementation level cho Luồng Sync

```mermaid
sequenceDiagram
    autonumber
    participant App as App Lifecycle / UI
    participant Net as MAUI Connectivity
    participant SyncSvc as SyncService
    participant API as Backend CMS (API)
    participant LocalDB as LocalAppDbContext

    App->>SyncSvc: ExecuteSyncAsync()
    activate SyncSvc
    
    SyncSvc->>Net: Check NetworkAccess
    alt No Internet
        Net-->>SyncSvc: None
        SyncSvc-->>App: Return (Bỏ qua)
    else Has Internet
        Net-->>SyncSvc: Internet
        SyncSvc->>LocalDB: Lấy Metadata (LastSyncTime)
        LocalDB-->>SyncSvc: timestamp (VD: 2026-04-10)
        
        SyncSvc->>API: GET /api/v1/sync/delta?lastSyncAt=timestamp
        activate API
        API-->>SyncSvc: 200 OK (SyncResponseDto)
        deactivate API
        
        SyncSvc->>LocalDB: BeginTransactionAsync()
        activate LocalDB
        
        SyncSvc->>SyncSvc: Process POIs (Upsert / Delete Tombstones)
        SyncSvc->>SyncSvc: Process Tours (Upsert / Delete Tombstones)
        
        SyncSvc->>LocalDB: Update SyncMetadata (Value = Dto.ServerTime)
        SyncSvc->>LocalDB: SaveChangesAsync()
        
        alt Save Thành công
            LocalDB-->>SyncSvc: Success
            SyncSvc->>LocalDB: CommitAsync()
            SyncSvc-->>App: Bắn Event: SyncCompleted
        else SQLite Exception (Database Locked/Corrupt)
            LocalDB-->>SyncSvc: throw SqliteException
            SyncSvc->>LocalDB: RollbackAsync()
            SyncSvc-->>App: Bắn Event: SyncFailed (Kèm Error Log)
        end
        deactivate LocalDB
    end
    deactivate SyncSvc
```

#### 3. Activity Diagram: Thuật toán Upsert & Xử lý Tombstone (Client Side)

Mô tả thuật toán duyệt mảng dữ liệu trả về từ API và đối chiếu với SQLite Local.

```mermaid
flowchart TD
    Start(["Nhận list POIs từ SyncResponseDto"]) --> LoopStart["Lặp qua từng poiDto"]
    
    LoopStart --> CheckStatus{"poiDto.IsDeleted == true?"}
    
    %% Nhánh Delete (Tombstone)
    CheckStatus -- True (Xóa) --> FindLocalForDel["Tìm existingPoi trong Local DB theo Id"]
    FindLocalForDel --> HasLocalDel{"Tồn tại dưới Local?"}
    HasLocalDel -- True --> RemoveEntity["_localDbContext.Remove(existingPoi) <br/> (Hard Delete Local)"]
    HasLocalDel -- False --> NextItem(["Bỏ qua, Next Item"])
    RemoveEntity --> NextItem
    
    %% Nhánh Upsert
    CheckStatus -- False (Cập nhật) --> FindLocalForUp["Tìm existingPoi trong Local DB theo Id"]
    FindLocalForUp --> HasLocalUp{"Tồn tại dưới Local?"}
    
    HasLocalUp -- True (Update) --> UpdateFields["Cập nhật properties (Name, Lat, Lng...) <br/> từ poiDto sang existingPoi"]
    UpdateFields --> MapContents["Map lại mảng PoiContents (Insert/Update/Delete)"]
    MapContents --> NextItem
    
    HasLocalUp -- False (Insert) --> AddEntity["Khởi tạo new LocalPoi <br/> _localDbContext.Add(newPoi)"]
    AddEntity --> NextItem
    
    NextItem --> LoopCheck{"Hết danh sách?"}
    LoopCheck -- False --> LoopStart
    LoopCheck -- True --> SaveDB["_localDbContext.SaveChangesAsync()"]
```