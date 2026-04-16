### 1.1 Technical Design: Database Schema & EF Core Models

#### 1. Data Models (EF Core Entities)

Hệ thống sử dụng mô hình cơ sở dữ liệu quan hệ (RDBMS). Các model dưới đây kế thừa từ một `BaseEntity` dùng chung chứa các trường audit (`Id`, `CreatedAt`, `UpdatedAt`, `IsDeleted`).

* **`PointOfInterest` (Bảng trung tâm)**
    * `Id` (Guid) - PK
    * `Name` (nvarchar(255))
    * `Latitude` (double) - Index phục vụ query tọa độ
    * `Longitude` (double) - Index phục vụ query tọa độ
    * `TriggerRadius` (double) - Bán kính kích hoạt (mét)
    * `CooldownMinutes` (int) - Thời gian debounce chống spam sự kiện
    * `Priority` (int) - Độ ưu tiên phát nếu user đứng giữa 2 vùng giao nhau
    * *Navigation Properties:* `ICollection<PoiAudio>`, `ICollection<TourPoiMapping>`, `ICollection<UserLog>`

* **`PoiAudio` (Lưu trữ nội dung đa ngôn ngữ & Media)**
    * `Id` (Guid) - PK
    * `PoiId` (Guid) - FK -> `PointOfInterest`
    * `LanguageCode` (varchar(10)) - VD: 'vi', 'en', 'ja'
    * `ContentType` (enum) - `AudioFile` (1), `TtsScript` (2)
    * `AudioUrl` (nvarchar(max)) - NULLable, URL file vật lý trên Storage
    * `TtsContent` (nvarchar(max)) - NULLable, đoạn text để sinh TTS

* **`Tour` (Nhóm các tuyến tham quan)**
    * `Id` (Guid) - PK
    * `Name` (nvarchar(255))
    * `Description` (nvarchar(max))
    * `ThumbnailUrl` (nvarchar(max))
    * *Navigation Properties:* `ICollection<TourPoiMapping>`

* **`TourPoiMapping` (Junction Table: N-M)**
    * `TourId` (Guid) - FK -> `Tour`
    * `PoiId` (Guid) - FK -> `PointOfInterest`
    * `OrderIndex` (int) - Thứ tự của POI trong Tour

* **`UserLog` (Dữ liệu Analytics - Append Only)**
    * `Id` (Guid) - PK
    * `DeviceId` (nvarchar(100)) - Định danh user ẩn danh
    * `PoiId` (Guid) - FK -> `PointOfInterest` (Nullable nếu log tọa độ tự do)
    * `TriggeredLat` (double)
    * `TriggeredLng` (double)
    * `DurationSeconds` (int) - Thời lượng user nghe/ở lại POI
    * `TriggeredAt` (DateTime) - Timestamp phát sinh event

#### 2. Fluent API Configuration & Constraints (`AppDbContext.cs`)

* **Global Query Filter:** Áp dụng `modelBuilder.Entity<T>().HasQueryFilter(x => !x.IsDeleted);` cho tất cả entities trừ `UserLog` để tự động lọc dữ liệu Soft Delete.
* **Indexing:** * Tạo Composite Index trên `PointOfInterest`: `modelBuilder.Entity<PointOfInterest>().HasIndex(p => new { p.Latitude, p.Longitude });` để tối ưu truy vấn bounding box / khoảng cách.
    * Tạo Composite Key cho Junction Table: `modelBuilder.Entity<TourPoiMapping>().HasKey(x => new { x.TourId, x.PoiId });`
* **Delete Behavior:** * `PointOfInterest` -> `PoiAudio`: Cascade Delete (Xóa POI thì các audio con cũng bay theo).
    * `PointOfInterest` -> `UserLog`: Restrict/SetNull (Xóa POI không làm mất lịch sử Analytics).
    * `Tour` -> `TourPoiMapping`: Cascade.

#### 3. Entity Relationship Diagram (ERD)

Sơ đồ thể hiện cấu trúc các bảng và mối quan hệ (Cardinality) trong CSDL.

```mermaid
erDiagram
    PointOfInterest ||--o{ PoiAudio : "1 - N (Contains)"
    PointOfInterest ||--o{ TourPoiMapping : "1 - N (Mapped in)"
    PointOfInterest ||--o{ UserLog : "1 - N (Generates)"
    Tour ||--o{ TourPoiMapping : "1 - N (Contains)"

    PointOfInterest {
        uniqueidentifier Id PK
        nvarchar Name
        double Latitude "Index"
        double Longitude "Index"
        double TriggerRadius
        int CooldownMinutes
        int Priority
        bit IsDeleted
    }

    PoiAudio {
        uniqueidentifier Id PK
        uniqueidentifier PoiId FK
        varchar LanguageCode
        int ContentType "Enum: Audio/TTS"
        nvarchar AudioUrl
        nvarchar TtsContent
    }

    Tour {
        uniqueidentifier Id PK
        nvarchar Name
        nvarchar Description
        nvarchar ThumbnailUrl
        bit IsDeleted
    }

    TourPoiMapping {
        uniqueidentifier TourId PK, FK
        uniqueidentifier PoiId PK, FK
        int OrderIndex
    }

    UserLog {
        uniqueidentifier Id PK
        nvarchar DeviceId
        uniqueidentifier PoiId FK "Nullable"
        double TriggeredLat
        double TriggeredLng
        int DurationSeconds
        datetime TriggeredAt
    }
```