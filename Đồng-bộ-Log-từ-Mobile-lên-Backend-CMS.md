### 6.2 Technical Design: Đồng bộ Log từ Mobile lên Backend CMS

**Mục tiêu:** Đảm bảo toàn bộ dữ liệu Analytics được lưu trữ cục bộ (từ Task 6.1) được đẩy lên máy chủ một cách tin cậy. Sử dụng cơ chế **Batching** (gửi theo lô) để tối ưu băng thông và xử lý trạng thái **Idempotency** (chống trùng lặp dữ liệu) trên Server.

#### 1. API Specification (Backend - .NET Core)

* **Endpoint:** `POST /api/v1/analytics/bulk-logs`
* **Payload:** `List<AnalyticsLogDto>`
* **Logic xử lý tại Backend:**
    1.  Nhận danh sách log.
    2.  Sử dụng thư viện `EFCore.BulkExtensions` hoặc `SqlBulkCopy` để insert hàng loạt vào bảng `UserLogs`.
    3.  **Idempotency Check:** Mỗi bản ghi Log có một `Id` (Guid) duy nhất sinh ra từ Mobile. Server sử dụng `Id` này làm khóa chính hoặc kiểm tra `AnyAsync(x => x.Id == log.Id)` trước khi insert để tránh log bị lặp nếu Mobile gửi lại do mất kết nối giữa chừng.
* **Response:** `200 OK` (Thành công) hoặc `400/500` (Thất bại).

#### 2. Core Implementation Logic (.NET MAUI)

**A. Trigger & Scheduling**
* **Service:** `ISyncAnalyticsService` (Singleton).
* **Trình kích hoạt:**
    1.  Khi có kết nối mạng (`Connectivity.ConnectivityChanged`).
    2.  Định kỳ (Timer) mỗi 15 phút nếu app đang mở.
    3.  Khi app đóng (`OnSleep` - thực hiện một lượt cuối nếu được OS cho phép).

**B. Logic xử lý `SyncLogsAsync()`**
1.  **Lấy dữ liệu:** Truy vấn SQLite lấy tối đa 50 bản ghi có `SyncStatus == 0` (Pending).
    `var logsToSync = await _dbContext.OfflineLogs.Where(x => x.SyncStatus == 0).Take(50).ToListAsync();`
2.  **Đánh mã trạng thái tạm thời:** Cập nhật `SyncStatus = 1` (Processing) cho 50 bản ghi này để tránh các thread sync khác gửi trùng.
3.  **Gửi dữ liệu:** Gọi `HttpClient.PostAsJsonAsync(url, logsToSync)`.
4.  **Xử lý kết quả:**
    * **Thành công (200 OK):** Thực hiện **Hard Delete** các bản ghi này khỏi SQLite để giải phóng dung lượng bộ nhớ máy.
    * **Thất bại (Timeout/Network Error):** Reset `SyncStatus = 0` (Pending) để lần sau gửi lại.
5.  **Vòng lặp:** Nếu số lượng log còn lại > 0, tiếp tục đệ quy gọi lại hàm cho đến khi sạch hàng đợi.

#### 3. Sequence Diagram: Luồng Đồng bộ Log (Mobile to CMS)

```mermaid
sequenceDiagram
    autonumber
    participant Net as IConnectivity
    participant Svc as SyncAnalyticsService
    participant LocalDB as SQLite (Local)
    participant API as Analytics API (Server)
    participant ServerDB as SQL Database

    Net->>Svc: Event: Internet Available
    activate Svc
    
    Svc->>LocalDB: Query: Take(50) WHERE SyncStatus == 0
    LocalDB-->>Svc: List<OfflineLog> (logs)
    
    Svc->>LocalDB: Update SyncStatus = 1 (Processing)
    
    Svc->>API: POST /api/v1/analytics/bulk-logs (JSON)
    activate API
    
    API->>ServerDB: Check Idempotency & Bulk Insert
    ServerDB-->>API: Success
    API-->>Svc: 200 OK
    deactivate API
    
    alt Thành công
        Svc->>LocalDB: Hard Delete (logs)
    else Lỗi (Timeout/500)
        Svc->>LocalDB: Reset SyncStatus = 0
    end
    
    Svc->>Svc: Check for more logs...
    deactivate Svc
```

#### 4. Activity Diagram: Thuật toán xử lý Batching và Retry

```mermaid
flowchart TD
    Start(["Bắt đầu SyncLogsAsync"]) --> CheckNet{"Có Internet?"}
    
    CheckNet -- Không --> End([Thoát])
    CheckNet -- Có --> FetchLogs["Truy vấn 50 logs (SyncStatus=0)"]
    
    FetchLogs --> HasLogs{"Có log cần gửi?"}
    HasLogs -- Không --> End
    
    HasLogs -- Có --> MarkProc["Đánh dấu SyncStatus=1 (Processing)"]
    MarkProc --> SendAPI["Gửi POST Request tới Server"]
    
    SendAPI --> CheckStatus{"HTTP 200 OK?"}
    
    %% Thành công
    CheckStatus -- Có --> DeleteLocal["Xóa vĩnh viễn logs khỏi SQLite"]
    DeleteLocal --> Repeat["Tiếp tục lấy lô tiếp theo"]
    Repeat --> FetchLogs
    
    %% Thất bại
    CheckStatus -- Không --> ResetStatus["Reset SyncStatus=0 (Pending)"]
    ResetStatus --> Backoff["Tạm dừng (Wait for next trigger)"]
    Backoff --> End
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Mobile đã có luồng đồng bộ log offline thực tế:

- Service: `OfflineAnalyticsLogService.SyncPendingLogsAsync(batchSize)`
- Nguồn dữ liệu: bảng `offline_logs` (lọc `SyncStatus = 0`)
- Trigger hiện tại:
  - chạy khi warmup app (`StartupWarmupService.SyncAndPrefetchNearbyAsync`)

#### 6. Cách đồng bộ ở bản hiện tại

Vì backend hiện có endpoint `POST /api/v1/logs/playback`, luồng sync áp dụng:

- Chỉ gửi log loại `AudioCompleted` có `PoiId` hợp lệ (GUID).
- Các log không tương thích endpoint (PositionUpdate, QrScanned, AudioStarted) được đánh dấu `SyncStatus = 2` (Skipped).
- Gửi thành công -> `SyncStatus = 1` (Synced).
- Nếu gửi lỗi mạng/API -> giữ pending để retry lần sau.

#### 7. File triển khai chính

- `src/GeoGuide.Mobile/Services/OfflineAnalyticsLogService.cs`
- `src/GeoGuide.Mobile/Services/LocalDatabaseService.cs`
- `src/GeoGuide.Mobile/Services/StartupWarmupService.cs`

#### 8. Ghi chú triển khai

- Bản 6.2 hiện tại bám endpoint backend có sẵn để đi nhanh.
- Khi backend có endpoint bulk analytics chuyên dụng, service này có thể nâng cấp sang gửi batch đầy đủ mà không đổi luồng lưu log 6.1.
