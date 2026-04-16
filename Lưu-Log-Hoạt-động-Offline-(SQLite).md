### 6.1 Technical Design: Lưu Log Hoạt động Offline (SQLite)

**Mục tiêu:** Ghi lại "dấu chân kỹ thuật số" của người dùng (tọa độ, hành vi nghe, quét QR) vào CSDL cục bộ một cách bền vững. Đảm bảo dữ liệu không bị mất khi ứng dụng bị đóng đột ngột hoặc mất kết nối mạng, phục vụ cho việc phân tích hành vi sau này.

#### 1. Data Model (`LocalAppDbContext`)

Để tối ưu hóa hiệu năng, bảng Log được thiết kế theo dạng **Append-only** (Chỉ thêm, không sửa).

* **`OfflineLog`**:
    * `Id` (Guid) - PK.
    * `DeviceId` (string) - Định danh thiết bị (lấy từ `DeviceInfo.Current.Id`).
    * `PoiId` (Guid?) - ID của điểm quan tâm (Nullable nếu là log vị trí thuần túy).
    * `EventType` (int) - Enum: `PositionUpdate` (0), `AudioStarted` (1), `AudioCompleted` (2), `QrScanned` (3).
    * `Latitude`, `Longitude` (double).
    * `DurationSeconds` (int) - Thời gian thực tế user đã nghe (chỉ dành cho `AudioCompleted`).
    * `Timestamp` (DateTime) - Thời gian thực tế xảy ra sự kiện (UTC).
    * `SyncStatus` (int) - 0: Chưa gửi, 1: Đã gửi lên Server.

#### 2. Core Implementation Logic (.NET MAUI)

**A. Cơ chế Buffering & Bulk Insert**
Việc ghi dữ liệu xuống bộ nhớ flash của điện thoại (Disk I/O) rất tốn tài nguyên. Hệ thống sử dụng cơ chế đệm (Buffering):
* **Service:** `IAnalyticsService` (Singleton).
* **Cơ chế:** Sử dụng `ConcurrentQueue<OfflineLog>` để tạm lưu các bản ghi trong bộ nhớ RAM.
* **Trigger ghi DB:** Khi Queue đạt **10 bản ghi** hoặc sau **30 giây** kể từ bản ghi cuối cùng, thực hiện một lệnh `AddRangeAsync` duy nhất vào SQLite trong một Transaction.

**B. Tính toán thời lượng nghe (Duration Tracking)**
1.  Khi `NarrationEngine` báo hiệu bắt đầu phát: `IAnalyticsService` lưu `DateTime.UtcNow` vào một Dictionary cục bộ kèm theo `PoiId`.
2.  Khi `NarrationEngine` báo hiệu kết thúc hoặc bị ngắt: Lấy thời gian bắt đầu từ Dictionary, tính toán `TotalSeconds` và tạo bản ghi `AudioCompleted`.

#### 3. Sequence Diagram: Luồng Ghi Log từ các Engine

Sơ đồ thể hiện cách các Engine tương tác với Analytics Service để lưu dữ liệu một cách bất đồng bộ.

```mermaid
sequenceDiagram
    autonumber
    participant Engines as GPS / Geofence / Narration
    participant Ana as AnalyticsService (Singleton)
    participant RAM as Memory Queue
    participant DB as LocalAppDbContext (SQLite)

    Engines->>Ana: LogEventAsync(poiId, type, lat, lng)
    activate Ana
    
    Ana->>RAM: Enqueue(logEntry)
    
    alt Queue.Count >= 10 OR Timer >= 30s
        Ana->>DB: BeginTransactionAsync()
        Ana->>DB: AddRangeAsync(Queue.Items)
        DB-->>Ana: SaveChangesAsync()
        Ana->>DB: CommitTransactionAsync()
        Ana->>RAM: Clear Queue
    end
    
    deactivate Ana
```

#### 4. Activity Diagram: Logic xử lý Event và Cấu trúc Log

```mermaid
flowchart TD
    Start(["Sự kiện phát sinh <br/> (Trigger GPS / Play Audio)"]) --> CreateLog["Khởi tạo đối tượng OfflineLog <br/> (Gán DeviceId, Lat, Lng, Timestamp)"]
    
    CreateLog --> CheckType{"Loại sự kiện?"}
    
    %% Xử lý Audio
    CheckType -- AudioStarted --> StoreStart["Lưu StartTime vào Dictionary <br/> [PoiId -> Now]"]
    CheckType -- AudioCompleted --> CalcDur["Lấy StartTime từ Dictionary <br/> Duration = Now - StartTime"]
    CalcDur --> UpdateLog["Gán DurationSeconds vào Log"]
    
    %% Xử lý chung
    StoreStart --> PushQueue["Đưa vào Memory Queue"]
    UpdateLog --> PushQueue
    CheckType -- Khác --> PushQueue
    
    PushQueue --> CheckThreshold{"Đạt ngưỡng ghi? <br/> (10 items / 30s)"}
    CheckThreshold -- No --> End([Chờ sự kiện tiếp theo])
    
    CheckThreshold -- Yes --> WriteDB["Thực thi Bulk Insert vào SQLite <br/> trong Transaction"]
    WriteDB --> SaveDB["SaveChangesAsync()"]
    SaveDB --> End
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Mobile đã có lưu log offline vào SQLite theo hướng append-only:

- Bảng local mới: `offline_logs`
- Model local: `LocalOfflineLogRecord`
- Event type enum:
  - `PositionUpdate`
  - `AudioStarted`
  - `AudioCompleted`
  - `QrScanned`
- Mặc định `SyncStatus = 0` cho log chưa đồng bộ.

Service triển khai:

- `OfflineAnalyticsLogService`
  - `LogPositionUpdateAsync(...)`
  - `LogAudioStartedAsync(...)`
  - `LogAudioCompletedAsync(...)`
  - `LogQrScannedAsync(...)`

Đã tích hợp vào các luồng chính:

- `MainMapPage`:
  - ghi log vị trí khi nhận `LocationUpdated`
  - ghi log quét QR khi kích hoạt mode access
- `NarrationService`:
  - ghi `AudioStarted` khi bắt đầu phát
  - ghi `AudioCompleted` khi phát xong

#### 6. File triển khai chính

- `src/GeoGuide.Mobile/Services/LocalOfflineLogRecord.cs`
- `src/GeoGuide.Mobile/Services/OfflineAnalyticsEventType.cs`
- `src/GeoGuide.Mobile/Services/OfflineAnalyticsLogService.cs`
- `src/GeoGuide.Mobile/Services/LocalDatabaseService.cs`
- `src/GeoGuide.Mobile/Services/NarrationService.cs`
- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`

#### 7. Ghi chú triển khai

- Bản 6.1 hoàn tất nền tảng thu thập log offline cục bộ.
- Bước 6.2 sẽ xử lý đồng bộ các bản ghi `SyncStatus = 0` lên backend.
