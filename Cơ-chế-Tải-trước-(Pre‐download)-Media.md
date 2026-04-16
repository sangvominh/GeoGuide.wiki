### 2.3 Technical Design: Cơ chế Tải trước (Pre-download) Media

#### 1. Core Implementation Logic (.NET MAUI)

**A. Quản lý Hàng đợi & Trạng thái**
Cơ chế tải file được thiết kế để chạy ngầm (Background) và kiểm soát đồng thời (Concurrency) để tránh nghẽn RAM/Băng thông thiết bị.

* **Service:** `IMediaDownloadService` (Singleton).
* **Dependencies:** `IHttpClientFactory`, `LocalAppDbContext`, `IFileSystem`.
* **Cấu hình:** Sử dụng `SemaphoreSlim(3)` để giới hạn tải tối đa 3 file cùng lúc.

**B. Logic xử lý trong `IMediaDownloadService.ExecutePreDownloadAsync(CancellationToken ct)`**
1. **Truy vấn Database:** Lấy danh sách cần tải.
   `var pendingItems = await _dbContext.LocalPoiContents.Where(x => x.ContentType == 1 && string.IsNullOrEmpty(x.LocalFilePath) && !string.IsNullOrEmpty(x.ServerAudioUrl)).ToListAsync(ct);`
2. **Khởi tạo thư mục:**
   `var mediaFolder = Path.Combine(FileSystem.AppDataDirectory, "OfflineMedia");`
   `Directory.CreateDirectory(mediaFolder);`
3. **Thực thi tải song song (Bounded Concurrency):**
   * Lặp qua `pendingItems`, gọi `await semaphore.WaitAsync(ct)`.
   * Sử dụng `Task.Run` thực thi hàm `DownloadSingleFileAsync(item, mediaFolder, ct)`.
4. **Logic chi tiết `DownloadSingleFileAsync`:**
   * **B1:** Lấy đuôi file từ URL (VD: `.mp3`). Tạo tên file nội bộ: `var fileName = $"{item.Id}{extension}";`
   * **B2:** Đường dẫn đích: `var destinationPath = Path.Combine(mediaFolder, fileName);`
   * **B3:** Gọi `HttpClient.GetAsync(item.ServerAudioUrl, HttpCompletionOption.ResponseHeadersRead)`. (Chỉ đọc Header trước để tránh tràn RAM).
   * **B4:** Đọc Stream và ghi file vật lý:
     ```csharp
     using var networkStream = await response.Content.ReadAsStreamAsync(ct);
     using var fileStream = new FileStream(destinationPath, FileMode.Create, FileAccess.Write, FileShare.None, 8192, true);
     await networkStream.CopyToAsync(fileStream, ct);
     ```
   * **B5:** Lưu DB: Mở một DbContext scope mới (vì chạy đa luồng không dùng chung 1 DbContext instance được).
     `item.LocalFilePath = destinationPath;` -> `dbContext.Update(item)` -> `SaveChangesAsync()`.
   * **B6:** Gửi Event Update Progress (qua `WeakReferenceMessenger`) để UI hiển thị thanh phần trăm.
5. **Exception Handling & Rollback (Cực kỳ quan trọng):**
   * Catch `IOException` (Tràn bộ nhớ disk), `TaskCanceledException` (User hủy hoặc mất mạng).
   * **Rollback:** Trong catch block, phải kiểm tra `if (File.Exists(destinationPath))` thì gọi `File.Delete(destinationPath)` để xóa file rác/file tải dở dang. Không cập nhật DB. Bỏ qua item đó và nhường thread cho item khác.

#### 2. Sequence Diagram: Implementation level cho Luồng Pre-download

Sơ đồ thể hiện tiến trình từ lúc kích hoạt tải, quản lý đa luồng, cho đến khi ghi file thành công và update UI.

```mermaid
sequenceDiagram
    autonumber
    participant App as App / SyncService
    participant Svc as MediaDownloadService
    participant DB as LocalAppDbContext
    participant HTTP as HttpClient
    participant IO as IO.FileStream
    participant UI as UI (Progress Bar)

    App->>Svc: ExecutePreDownloadAsync()
    activate Svc
    
    Svc->>DB: Query: Get contents where LocalFilePath IS NULL
    activate DB
    DB-->>Svc: List<LocalPoiContent> (pendingItems)
    deactivate DB
    
    Svc->>Svc: Init SemaphoreSlim(3)
    
    loop Đối với mỗi item trong pendingItems
        Svc->>HTTP: GET / URL (HttpCompletionOption.ResponseHeadersRead)
        activate HTTP
        HTTP-->>Svc: HttpResponseMessage (Headers)
        deactivate HTTP
        
        Svc->>IO: Create FileStream(destinationPath)
        activate IO
        Svc->>HTTP: ReadAsStreamAsync()
        HTTP-->>IO: CopyToAsync() (Streaming data)
        IO-->>Svc: Success / Done
        deactivate IO
        
        alt Ghi file thành công
            Svc->>DB: Update LocalFilePath = destinationPath
            DB-->>Svc: SaveChangesAsync()
            Svc--)UI: Publish Message (Downloaded 1/N)
        else Exception (Network Lost / Disk Full)
            Svc->>IO: File.Delete(destinationPath) (Xóa file rác tải dở)
            Svc--)UI: Publish Message (Lỗi tải file ID...)
        end
        
        Svc->>Svc: semaphore.Release()
    end
    
    Svc-->>App: Task Completed
    deactivate Svc
```

#### 3. Activity Diagram: Logic xử lý độc lập cho 1 tác vụ `DownloadSingleFileAsync`

Mô tả thuật toán xử lý lỗi (Try-Catch flow) và cơ chế Stream của từng file audio.

```mermaid
flowchart TD
    Start(["Nhận Task tải 1 Audio File"]) --> SetupPath["Tạo destinationPath <br/> appdata/OfflineMedia/{Id}.mp3"]
    
    SetupPath --> CheckExist{"File đã tồn tại <br/> trên disk chưa?"}
    
    CheckExist -- True --> ReturnSuccess["Bỏ qua tải, gọi DB Update luôn"]
    
    CheckExist -- False --> SendHttp["HttpClient.GetAsync <br/> (Chỉ lấy Headers)"]
    SendHttp --> CheckHttpCode{"StatusCode == 200?"}
    
    CheckHttpCode -- False (404/403) --> LogError["Ghi Log Server Error"] --> ReleaseThread(["Giải phóng Thread"])
    
    CheckHttpCode -- True --> TryBlock["Try: Mở FileStream & copy NetworkStream"]
    
    TryBlock --> CatchBlock{"Có Exception? <br/> (Mất mạng, Tràn Disk)"}
    
    %% Nhánh Lỗi
    CatchBlock -- True --> DeleteCorrupt["File.Delete(destinationPath)"]
    DeleteCorrupt --> LogException["Ghi Log Exception"] --> ReleaseThread
    
    %% Nhánh Thành công
    CatchBlock -- False --> UpdateDB["Mở DbContext Scope <br/> Cập nhật item.LocalFilePath = destinationPath"]
    UpdateDB --> SaveDB["SaveChangesAsync()"]
    SaveDB --> Broadcast["Bắn Event cập nhật UI <br/> (Progress++)"] --> ReleaseThread
    
    ReturnSuccess --> UpdateDB
```