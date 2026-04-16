### 2.1 Technical Design: Khởi tạo SQLite Local Database (Offline-First)

#### 1. Data Models (EF Core - SQLite Local)

Cấu trúc CSDL Local trên Mobile được thiết kế tối ưu cho tốc độ đọc (Read-heavy) và loại bỏ các trường không cần thiết từ Server. Bổ sung thêm các bảng tracking đồng bộ và lưu cache.

* **`LocalPoi`**
    * `Id` (Guid) - PK
    * `Name` (string)
    * `Latitude`, `Longitude` (double) - Cần tạo Index cho các truy vấn không gian.
    * `TriggerRadius` (double)
    * `CooldownMinutes` (int)
    * `Priority` (int)
* **`LocalPoiContent`**
    * `Id` (Guid) - PK
    * `PoiId` (Guid) - FK -> `LocalPoi`
    * `LanguageCode` (string)
    * `ContentType` (int)
    * `LocalFilePath` (string) - **Lưu ý:** Khác với Server, trường này lưu đường dẫn vật lý trên device (vd: `appdata/media/audio_123.mp3`).
    * `TtsContent` (string)
* **`LocalTour` & `LocalTourMapping`**
    * Cấu trúc tương tự Server, lưu meta-data của tuyến tham quan.
* **`SyncMetadata` (Bảng quản lý đồng bộ)**
    * `Key` (string) - PK (VD: "LastSyncTime_POI")
    * `Value` (string) - Lưu giá trị Timestamp dạng ISO 8601.
* **`OfflineAnalyticLog` (Bảng hàng đợi gửi lên Server)**
    * `Id` (Guid) - PK
    * `PoiId` (Guid) - Nullable
    * `Lat`, `Lng` (double)
    * `DurationSeconds` (int)
    * `Timestamp` (DateTime)
    * `SyncStatus` (int) - 0: Pending, 1: Processing, 2: Failed.

#### 2. Core Implementation Logic (.NET MAUI)

**A. Cấu hình EF Core DbContext**
* **Package:** `Microsoft.EntityFrameworkCore.Sqlite`.
* **Class:** `LocalAppDbContext : DbContext`
* **File Path Strategy:** Lưu file SQLite tại thư mục an toàn của HĐH thông qua `FileSystem.AppDataDirectory`.

**B. Khởi tạo & Migration (App Startup)**
* **Service:** `IDatabaseInitializer.InitializeAsync()`
* **Flow xử lý trong `MauiProgram.cs` & `DatabaseInitializer`:**
    1. Lấy đường dẫn: `var dbPath = Path.Combine(FileSystem.AppDataDirectory, "tour_offline.db3");`
    2. Inject DbContext: `builder.Services.AddDbContext<LocalAppDbContext>(opt => opt.UseSqlite($"Filename={dbPath}"));`
    3. Móc vào quá trình khởi động App (trong `App.xaml.cs` hoặc file Host): Gọi `DatabaseInitializer.InitializeAsync()`.
    4. Trong hàm `InitializeAsync()`:
        * Thực thi `await _dbContext.Database.MigrateAsync()` để tự động tạo schema hoặc apply các thay đổi cấu trúc bảng.
        * **Exception Handling:** Bọc try-catch `SqliteException`. Nếu DB file bị corrupt do crash, thực hiện xóa file vật lý `File.Delete(dbPath)` và gọi lại `MigrateAsync()`, sau đó reset bảng `SyncMetadata` để ép hệ thống tải lại toàn bộ data từ đầu.

#### 3. Sơ đồ Thực thể (Local SQLite ERD)

```mermaid
erDiagram
    LocalPoi ||--o{ LocalPoiContent : "1 - N"
    LocalPoi ||--o{ LocalTourMapping : "1 - N"
    LocalTour ||--o{ LocalTourMapping : "1 - N"

    LocalPoi {
        string Id PK
        string Name
        real Latitude "Index"
        real Longitude "Index"
        real TriggerRadius
        int CooldownMinutes
        int Priority
    }

    LocalPoiContent {
        string Id PK
        string PoiId FK
        string LanguageCode
        int ContentType
        string LocalFilePath
        string TtsContent
    }

    LocalTour {
        string Id PK
        string Name
    }

    LocalTourMapping {
        string TourId PK, FK
        string PoiId PK, FK
        int OrderIndex
    }

    SyncMetadata {
        string Key PK
        string Value
    }

    OfflineAnalyticLog {
        string Id PK
        string PoiId
        real Lat
        real Lng
        int DurationSeconds
        datetime Timestamp
        int SyncStatus "Index"
    }
```

#### 4. Sơ đồ Hoạt động (Activity Diagram): Logic Khởi tạo DB khi mở App

```mermaid
flowchart TD
    Start(["Mở ứng dụng (App.xaml.cs)"]) --> SetupDI["MauiProgram: Đăng ký LocalAppDbContext <br/> với UseSqlite(dbPath)"]
    SetupDI --> ResolveService["Resolve IDatabaseInitializer"]
    ResolveService --> InitTask["Gọi InitializeAsync()"]
    
    InitTask --> TryMigrate["Try: DB.Database.MigrateAsync()"]
    
    TryMigrate --> CheckSuccess{"Thành công?"}
    
    CheckSuccess -- True --> Ready["SQLite DB Sẵn sàng"]
    
    CheckSuccess -- False (SqliteException) --> LogError["Ghi log lỗi Corrupted DB"]
    LogError --> DeleteFile["File.Delete(dbPath)"]
    DeleteFile --> ReMigrate["Gọi lại MigrateAsync() để tạo file mới"]
    ReMigrate --> ResetMeta["Reset SyncMetadata <br/> (Ép trigger Full Sync)"]
    ResetMeta --> Ready
```

#### 5. Checklist test thực tế (bổ sung)

Áp dụng cho code hiện tại để kiểm tra nhanh chức năng tạo local DB:

1. Mở app và vào hẳn màn hình chính.
   - Kỳ vọng: app không crash.
2. Tìm file SQLite local bằng PowerShell:

```powershell
Get-ChildItem "$env:LOCALAPPDATA" -Recurse -Filter geoguide-local.db3 -ErrorAction SilentlyContinue |
Sort-Object LastWriteTime -Descending |
Select-Object -First 5 FullName, LastWriteTime
```

   - Kỳ vọng: có file `geoguide-local.db3`.
   - Ví dụ đường dẫn: `C:\Users\<user>\AppData\Local\User Name\com.companyname.mauiapp1\Data\geoguide-local.db3`.
3. Test offline:
   - Mở app 1 lần khi CMS/API bật để có cache.
   - Tắt CMS/API, mở lại app.
   - Kỳ vọng: app vẫn hiển thị POI từ local DB.
4. Test cập nhật cache:
   - Bật lại CMS/API, thêm/sửa 1 POI, mở lại app.
   - Kỳ vọng: POI mới/sửa xuất hiện.
