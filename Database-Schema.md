### 1.1 Technical Design: Database Schema & EF Core Models

> Trang thai cap nhat:
> 
> Ban code hien tai KHONG viet lai schema tu dau. CMS dang duoc tien hoa tren entity `Poi` hien co, sau do bo sung `PoiAudio`, `Tour`, `TourPoiMapping`.
> 
> Cac field `AudioUrl`, `TtsScript`, `LanguageCode` tren `Poi` van duoc giu tam thoi de tuong thich voi mobile MVP, trong khi `PoiAudio` duoc them vao lam model da ngon ngu/media dung huong cho Phase 1.

#### 1. Data Models (EF Core Entities)

Hệ thống sử dụng mô hình cơ sở dữ liệu quan hệ (RDBMS). Các model dưới đây kế thừa từ một `BaseEntity` dùng chung chứa các trường audit (`Id`, `CreatedAt`, `UpdatedAt`, `IsDeleted`).

* **`PointOfInterest` / `Poi` (Bảng trung tâm)**
    * `Id` (Guid) - PK
    * `Name` (nvarchar(255))
    * `Latitude` (double) - Index phục vụ query tọa độ
    * `Longitude` (double) - Index phục vụ query tọa độ
    * `TriggerRadius` (double) - Bán kính kích hoạt (mét)
    * `CooldownMinutes` (int) - Thời gian debounce chống spam sự kiện
    * `Priority` (int) - Độ ưu tiên phát nếu user đứng giữa 2 vùng giao nhau
    * `CreatedAt` / `UpdatedAt`
    * `IsDeleted` - Soft delete
    * *Navigation Properties hien tai:* `ICollection<PoiAudio>`, `ICollection<TourPoiMapping>`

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

* **`UserLog` / `PlaybackLog` (Dữ liệu Analytics - Append Only)**
    * `Id` (Guid) - PK
    * `DeviceId` (nvarchar(100)) - Định danh user ẩn danh
    * `PoiId` (Guid) - FK -> `PointOfInterest`
    * `PlayedAt` (DateTimeOffset)
    * `TriggerType` (gps | qr | manual)
    * `DurationSeconds` (int)

Ghi chu thuc te:

* Code hien tai van dung `PlaybackLog`, chua nang cap thanh `UserLog` tong quat
* `TriggeredLat` / `TriggeredLng` chua duoc dua vao schema Phase 1 hien tai

#### 2. Fluent API Configuration & Constraints (`AppDbContext.cs`)

Trang thai thuc te hien tai:

* `Poi`, `PoiAudio`, `Tour` da theo huong soft delete
* `TourPoiMapping` dung composite key
* `PlaybackLog` van duoc giu rieng, chua doi ten thanh `UserLog`

* **Global Query Filter:** Áp dụng `modelBuilder.Entity<T>().HasQueryFilter(x => !x.IsDeleted);` cho tất cả entities trừ `UserLog` để tự động lọc dữ liệu Soft Delete.
* **Indexing:** * Tạo Composite Index trên `PointOfInterest`: `modelBuilder.Entity<PointOfInterest>().HasIndex(p => new { p.Latitude, p.Longitude });` để tối ưu truy vấn bounding box / khoảng cách.
    * Tạo Composite Key cho Junction Table: `modelBuilder.Entity<TourPoiMapping>().HasKey(x => new { x.TourId, x.PoiId });`
* **Delete Behavior:**
    * `PointOfInterest` -> `PoiAudio`: Cascade Delete
    * `Tour` -> `TourPoiMapping`: Cascade
    * `PointOfInterest` -> `PlaybackLog`: quan he bat buoc va dang la Cascade trong code hien tai

Ghi chu thuc te:

* `Poi` dang dung soft delete, nen `PlaybackLog` khong bi xoa vat ly trong luong xoa POI binh thuong
* EF tools van canh bao ve query filter cua `Poi` va quan he bat buoc voi `PlaybackLog`; day la no ky thuat duoc giu tam o Phase 1 de tranh vo luong MVP cu

#### 3. Entity Relationship Diagram (ERD)

Sơ đồ thể hiện cấu trúc các bảng và mối quan hệ (Cardinality) trong CSDL.

```mermaid
erDiagram
    PointOfInterest ||--o{ PoiAudio : "1 - N (Contains)"
    PointOfInterest ||--o{ TourPoiMapping : "1 - N (Mapped in)"
    PointOfInterest ||--o{ PlaybackLog : "1 - N (Generates)"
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

    PlaybackLog {
        uniqueidentifier Id PK
        nvarchar DeviceId
        uniqueidentifier PoiId FK
        int DurationSeconds
        datetime PlayedAt
    }
```
