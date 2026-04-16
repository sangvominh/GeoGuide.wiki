Dưới đây là tài liệu thiết kế kỹ thuật (TDD) cho **Task 1.3: Quản lý tài nguyên Media & Đa ngôn ngữ**. Tài liệu tập trung vào kiến trúc tách rời (Decoupled) giữa Storage và Database, đồng thời xử lý logic dọn rác (Garbage Collection) khi Admin ghi đè/xóa file Audio cũ.

Bạn copy toàn bộ phần dưới đây vào Wiki.

---

### 1.3 Technical Design: Module Quản lý Media & Đa ngôn ngữ (Audio/TTS)

#### 1. Core Endpoints & Payloads

Hệ thống tách biệt việc upload file vật lý và cập nhật meta-data để dễ scale và reuse.

**A. API Upload File Độc lập**
* **Endpoint:** `POST /api/v1/media/upload`
* **Content-Type:** `multipart/form-data` (Payload: `IFormFile file`)
* **Controller:** `MediaController.UploadAsync`
* **Response (200 OK):** `{ "url": "https://storage.domain/file.mp3", "sizeBytes": 1024500, "format": "audio/mpeg" }`

**B. API Cập nhật Nội dung Đa ngôn ngữ (Upsert)**
* **Endpoint:** `PUT /api/v1/pois/{poiId}/contents`
* **Content-Type:** `application/json`
* **Payload:**
  ```json
  {
    "contents": [
      {
        "languageCode": "vi",
        "contentType": 1, // Enum: 1 = AudioFile, 2 = TTS
        "audioUrl": "https://storage.domain/file.mp3",
        "ttsContent": null
      },
      {
        "languageCode": "en",
        "contentType": 2,
        "audioUrl": null,
        "ttsContent": "Welcome to the central museum..."
      }
    ]
  }
  ```

#### 2. Core Implementation Logic

* **Service:** `IPoiContentService`, `IStorageService`, `AppDbContext`.
* **Flow xử lý trong `IPoiContentService.UpsertPoiContentsAsync(Guid poiId, List<PoiContentDto> dtos)`:**
    1. Check tồn tại: `_dbContext.POIs.AnyAsync(x => x.Id == poiId)`. Throw `NotFoundException` nếu False.
    2. Load dữ liệu cũ: Fetch `var existingContents = await _dbContext.PoiAudios.Where(x => x.PoiId == poiId).ToListAsync()`.
    3. Tạo danh sách `orphanedMediaUrls = new List<string>()` để chứa URL của các file cần xóa khỏi Storage (nếu bị ghi đè hoặc đổi từ Audio sang TTS).
    4. **Vòng lặp Upsert (So sánh dtos và existingContents):**
        * Nếu `languageCode` đã tồn tại: Update record. Nếu `existing.AudioUrl != dto.AudioUrl` (có file mới) hoặc đổi type sang TTS, add `existing.AudioUrl` vào `orphanedMediaUrls`.
        * Nếu `languageCode` chưa có: Tạo mới instance `PoiAudio` -> `_dbContext.PoiAudios.Add(newRecord)`.
        * Các `languageCode` có trong DB nhưng KHÔNG có trong `dtos`: Đánh dấu `IsDeleted = true` (Soft delete DB) VÀ add `AudioUrl` vào `orphanedMediaUrls`.
    5. `await _dbContext.SaveChangesAsync()`.
    6. **Post-Processing (Cleanup):** Gọi `Task.WhenAll` mapping `_storageService.DeleteAsync(url)` cho toàn bộ list `orphanedMediaUrls` để giải phóng dung lượng Storage. (Chạy nền/Fire-and-forget hoặc BackgroundJob để không block HTTP Response).

#### 3. Sequence Diagram: Implementation level cho Luồng Upsert Content

Sơ đồ mô tả quá trình cập nhật nội dung đa ngôn ngữ và cơ chế dọn dẹp file vật lý bị thừa (Orphaned Files).

```mermaid
sequenceDiagram
    autonumber
    participant Client as Web Client
    participant Ctrl as PoiController
    participant Svc as PoiContentService
    participant DB as AppDbContext
    participant Storage as BackgroundJob / IStorageService

    Client->>Ctrl: PUT /api/v1/pois/{id}/contents (JSON Payload)
    Ctrl->>Svc: UpsertPoiContentsAsync(id, dtos)
    activate Svc
    
    Svc->>DB: Get POI & existing PoiAudios
    DB-->>Svc: List (existingContents)
    
    Svc->>Svc: Xác định Insert, Update, Delete logic <br/> Xác định danh sách orphanedMediaUrls
    
    Svc->>DB: Apply Changes (Add, Modify, Remove)
    Svc->>DB: SaveChangesAsync()
    
    alt Success
        DB-->>Svc: Returns rows affected
        Svc-->>Ctrl: 204 No Content
        Ctrl-->>Client: 204 No Content
        
        opt Cleanup rác Storage (Fire & Forget)
            Svc--)Storage: DeleteAsync(List orphanedMediaUrls)
        end
    else DbUpdateException
        DB-->>Svc: Throw DbUpdateException
        Svc-->>Ctrl: Throw Exception
        Ctrl-->>Client: 500 Error Response
    end
    
    deactivate Svc
```

#### 4. Activity Diagram: Logic so sánh và Upsert từng Language Item

Mô tả thuật toán xử lý dữ liệu cho từng bản ghi ngôn ngữ truyền lên từ Frontend.

```mermaid
flowchart TD
    Start(["Lặp qua từng item trong Payload dtos"]) --> FindExisting["Tìm existingRecord theo languageCode"]
    
    FindExisting --> CheckExist{"Có tồn tại?"}
    
    %% Nhánh Insert
    CheckExist -- False --> ValidateInsert{"Validate Type?"}
    ValidateInsert -- "Audio nhưng thiếu URL" --> ThrowError["Throw ValidationException"]
    ValidateInsert -- Hợp lệ --> CreateNew["Tạo mới PoiAudio entity <br/> DB.Add(entity)"]
    
    %% Nhánh Update
    CheckExist -- True --> CheckUrlChange{"AudioUrl thay đổi? <br/> Hoặc đổi từ Audio -> TTS?"}
    CheckUrlChange -- True --> MarkOrphan["Add existingRecord.AudioUrl <br/> vào list orphanedMediaUrls"]
    CheckUrlChange -- False --> UpdateFields["Cập nhật TtsContent, AudioUrl, Type"]
    MarkOrphan --> UpdateFields
    
    CreateNew --> NextItem(["Tiếp tục vòng lặp"])
    UpdateFields --> NextItem
    
    %% Post loop
    NextItem --> CheckMissing["Quét các languageCode có trong DB <br/> nhưng không có trong Payload"]
    CheckMissing --> SoftDeleteMissing["Soft Delete entity <br/> Add URL vào orphanedMediaUrls"]
    SoftDeleteMissing --> SaveDB["DB.SaveChangesAsync()"]
    
    SaveDB --> TriggerCleanup["Kích hoạt Background Job xóa Physical Files <br/> từ list orphanedMediaUrls"]
```