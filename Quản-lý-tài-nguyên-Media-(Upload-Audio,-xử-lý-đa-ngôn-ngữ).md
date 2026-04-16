Dưới đây là tài liệu thiết kế kỹ thuật (TDD) cho **Task 1.3: Quản lý tài nguyên Media & Đa ngôn ngữ**. Tài liệu tập trung vào kiến trúc tách rời (Decoupled) giữa Storage và Database, đồng thời xử lý logic dọn rác (Garbage Collection) khi Admin ghi đè/xóa file Audio cũ.

> Trang thai cap nhat:
>
> Ban code hien tai da co media multilingual theo huong toi thieu nhung dung nghiep vu:
>
> * Admin CRUD `PoiAudio` theo tung `LanguageCode`
> * Moi record co the la:
>   * `AudioFile`
>   * `TtsScript`
> * Neu la `AudioFile`, admin co 2 cach:
>   * nhap `AudioUrl` thu cong
>   * upload file audio local, CMS luu vao `wwwroot/uploads/poi-audios`
>
> Chua trien khai trong Phase 1:
>
> * `MediaController` rieng
> * `IStorageService`
> * cloud/object storage
>
> Quyet dinh nay la co y de hoan thanh Phase 1 nhanh, giu don gian va bam sat code CMS hien tai.

Bạn copy toàn bộ phần dưới đây vào Wiki.

---

### 1.3 Technical Design: Module Quản lý Media & Đa ngôn ngữ (Audio/TTS)

#### 1. Core Endpoints & Payloads

Hệ thống tách biệt việc upload file vật lý và cập nhật meta-data để dễ scale và reuse.

**A. Upload File trong Web Admin**
* **Current implementation:** upload truc tiep trong `PoiContentsAdminController`
* **Form:** `multipart/form-data`
* **Storage path:** `wwwroot/uploads/poi-audios`
* **Output:** `AudioUrl` duoc set thanh duong dan web local, vi du `/uploads/poi-audios/{file-name}.mp3`

Ghi chu thuc te:

* Phase 1 KHONG tao them API upload rieng
* local upload trong CMS la du de quan ly media cho mobile va de tranh phuc tap hoa storage qua som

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

Ban code hien tai dang co:

* admin CRUD cho `PoiAudio`
* endpoint doc `GET /api/v1/pois/{poiId}/contents`
* payload ghi theo kieu MVC form truoc, API update chuan hoa se bo sung tiep

#### 2. Core Implementation Logic

* **Current implementation:** `PoiContentsAdminController`, `ApplicationDbContext`.
* **Flow hiện tại:**
    1. Check POI co nam trong scope quan tri hay khong.
    2. Validate theo `ContentType`:
        * `AudioFile` can `UploadFile` hoac `AudioUrl`
        * `TtsScript` can `TtsContent`
    3. Neu co `UploadFile`:
        * tao thu muc `wwwroot/uploads/poi-audios`
        * sinh ten file duy nhat theo `PoiId + Guid`
        * luu file vao local web root
        * gan `AudioUrl` thanh duong dan web
    4. Luu `PoiAudio` vao database.
    5. Delete hien tai la soft delete tren `PoiAudio`.

Ghi chu:

* Chua co garbage collection cho file local da bi ghi de/xoa
* Chua co storage abstraction
* Day la no ky thuat co chu dich, chap nhan duoc trong Phase 1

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
