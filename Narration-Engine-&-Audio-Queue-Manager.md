### 4.1 Technical Design: Narration Engine & Audio Queue Manager

**Mục tiêu:** Xử lý đầu ra âm thanh độc lập, hỗ trợ cả file vật lý (Offline) và streaming (Online). Cốt lõi là hệ thống Hàng đợi (Queue) chống phát đè (overlap) khi người dùng di chuyển qua nhiều vùng POI liên tiếp hoặc bấm thủ công.

#### 1. Data Models & Abstractions

* **`AudioPayload`**: `PoiId` (Guid), `AudioUrl` (string - Online), `LocalPath` (string - Offline), `Priority` (int), `IsManualTrigger` (bool).
* **`IAudioPlayerService`**: Wrapper bọc thư viện native (ví dụ: `Plugin.Maui.Audio` hoặc `MediaElement`).
    * `Task PlayAsync(string pathOrUrl, CancellationToken ct)`
    * `void Stop()`
    * `event EventHandler PlaybackEnded`
* **`INarrationEngine`**: Service quản lý vòng đời phát thanh (Singleton).

#### 2. Core Implementation Logic (.NET MAUI)

**A. Quản lý Hàng đợi (Queue Management)**
* Sử dụng `PriorityQueue<AudioPayload, int> _audioQueue` để lưu các track đang chờ. Mức ưu tiên (Priority) được đánh số nhỏ nhất = cao nhất (Ví dụ: `IsManualTrigger` = 0, POI quan trọng = 1, POI thường = 2).
* Trạng thái hiện tại: `AudioPayload _currentPlaying` và `CancellationTokenSource _playbackCts`.
* Sử dụng `SemaphoreSlim(1)` để lock thread khi xử lý Dequeue, đảm bảo tính Thread-Safe.

**B. Logic xử lý `EnqueueAudioAsync(AudioPayload payload)`**
1.  **Check Trùng lặp (Duplicate Check):** Quét trong `_audioQueue` và `_currentPlaying`. Nếu `payload.PoiId` đã tồn tại, return (bỏ qua).
2.  **Đẩy vào Queue:** `_audioQueue.Enqueue(payload, payload.Priority)`.
3.  **Check Preemption (Cắt ngang):**
    * Nếu `_currentPlaying != null` VÀ `payload.Priority < _currentPlaying.Priority` (Ví dụ: User bấm quét QR thủ công, ưu tiên cao hơn GPS tự động).
    * Gọi `_playbackCts.Cancel()` để ngắt ngay audio hiện tại.
4.  Gọi `TriggerProcessQueueAsync()`.

**C. Logic xử lý `ProcessQueueAsync()`**
1.  Gọi `await _semaphore.WaitAsync()`.
2.  Kiểm tra `_currentPlaying != null`. Nếu đang phát, release semaphore và return (Hệ thống sẽ tự gọi lại khi trigger event `PlaybackEnded`).
3.  Lấy item tiếp theo: `_audioQueue.TryDequeue(out var nextAudio, out _)`.
4.  Gán `_currentPlaying = nextAudio`, khởi tạo lại `_playbackCts = new CancellationTokenSource()`.
5.  **Định tuyến Source (Local vs Online):**
    * Nếu `File.Exists(nextAudio.LocalPath)` -> Gọi `_audioPlayer.PlayAsync(nextAudio.LocalPath)`.
    * Nếu False -> Gọi `_audioPlayer.PlayAsync(nextAudio.AudioUrl)`.
6.  **Exception Handling:**
    * Bắt `OperationCanceledException` (do bị cắt ngang). Bỏ qua lỗi này.
    * Bắt `HttpRequestException` (lỗi stream online). Bắn Event thông báo lỗi UI, gán `_currentPlaying = null`, gọi đệ quy `ProcessQueueAsync()` để phát bài tiếp theo.

#### 3. Sequence Diagram: Implementation level cho Audio Playback Flow

Sơ đồ mô tả tương tác từ lúc nhận Message đến khi định tuyến đường dẫn âm thanh và xử lý Event chuyển bài.

```mermaid
sequenceDiagram
    autonumber
    participant UI as Geofence / UI
    participant Engine as NarrationEngine
    participant Queue as PriorityQueue
    participant Player as IAudioPlayerService

    UI->>Engine: EnqueueAudioAsync(payload)
    activate Engine
    
    Engine->>Queue: Check Duplicate & Enqueue(payload)
    Engine->>Engine: TriggerProcessQueueAsync()
    
    alt _currentPlaying == null
        Engine->>Queue: TryDequeue()
        Queue-->>Engine: nextAudio
        
        Engine->>Engine: Định tuyến (Check File.Exists)
        
        Engine->>Player: PlayAsync(localPath | onlineUrl, ct)
        activate Player
        Note right of Player: Đang phát âm thanh...
        
    else _currentPlaying != null (Đang phát bài khác)
        alt payload.Priority < current.Priority (Cắt ngang)
            Engine->>Player: Stop() / ct.Cancel()
            Player-->>Engine: Throw OperationCanceledException
            Engine->>Engine: Gán _currentPlaying = null
            Engine->>Engine: Gọi lại ProcessQueueAsync() -> Phát bài mới
        else Không đủ quyền cắt ngang
            Note over Engine,Player: Item nằm chờ trong Queue
        end
    end
    deactivate Engine
    
    %% Xử lý khi bài hát kết thúc tự nhiên
    Player-->>Engine: Event: PlaybackEnded
    deactivate Player
    activate Engine
    Engine->>Engine: Gán _currentPlaying = null
    Engine->>Engine: TriggerProcessQueueAsync() -> Bắt đầu phát item tiếp theo
    deactivate Engine
```

#### 4. Activity Diagram: Logic định tuyến và chống phát đè (Overlap)

Sơ đồ thuật toán quyết định xem một Audio Payload mới sẽ được xử lý như thế nào khi đi vào hệ thống.

```mermaid
flowchart TD
    Start(["Nhận Yêu cầu phát: AudioPayload"]) --> CheckDup{"Payload.PoiId đang phát <br/> hoặc đã có trong Queue?"}
    
    CheckDup -- True --> Drop(["Drop (Bỏ qua request)"])
    
    CheckDup -- False --> PushQueue["Enqueue(Payload, Priority)"]
    
    PushQueue --> CheckPlaying{"_currentPlaying != null?"}
    
    %% Đang rảnh
    CheckPlaying -- False --> PopAndPlay["TryDequeue() <br/> _currentPlaying = Payload"]
    
    %% Đang bận
    CheckPlaying -- True --> ComparePriority{"Payload.Priority < <br/> _currentPlaying.Priority?"}
    
    ComparePriority -- False (Ưu tiên thấp hơn) --> WaitQueue(["Giữ trong Queue, chờ bài hiện tại xong"])
    
    ComparePriority -- True (Ưu tiên cao hơn) --> CancelCurrent["_playbackCts.Cancel() <br/> Ngắt bài hiện tại ngay lập tức"]
    CancelCurrent --> PopAndPlay
    
    %% Logic phát nhạc
    PopAndPlay --> CheckLocal{"File.Exists(LocalPath)?"}
    
    CheckLocal -- True --> PlayLocal["_audioPlayer.PlayAsync(LocalPath)"]
    CheckLocal -- False --> PlayOnline["_audioPlayer.PlayAsync(AudioUrl)"]
    
    PlayLocal --> WaitEnd{"Đợi hoàn thành <br/> hoặc Canceled"}
    PlayOnline --> WaitEnd
    
    WaitEnd --> ResetState["_currentPlaying = null"]
    ResetState --> CheckNext{"Queue còn bài?"}
    CheckNext -- True --> PopAndPlay
    CheckNext -- False --> End(["Trạng thái chờ (Idle)"])
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Mobile đã triển khai hàng đợi phát thuyết minh ở tầng service:

- `NarrationService` quản lý:
  - Priority queue cho request phát
  - Chống trùng theo `PoiId` (đang phát hoặc đã nằm trong queue)
  - Preemption: request thủ công có thể hủy request tự động đang phát
- API sử dụng từ UI:
  - `EnqueueAsync(poi, triggerType, isManualTrigger, playAudioAsync)`
- Trạng thái phát trả về UI qua event:
  - `PlaybackChanged` với các state: `Queued`, `Started`, `Completed`, `Failed`

`MainMapPage` đã chuyển từ phát trực tiếp sang enqueue:

- `PlayNarrationAsync(...)` chỉ xếp hàng phát
- UI mini player cập nhật theo event từ `NarrationService`

#### 6. Định tuyến nguồn phát (local/online/TTS)

Trong mỗi item queue:

1. Nếu có audio và đã cache local -> phát file local.
2. Nếu có audio online -> phát URL online.
3. Nếu không có audio -> fallback TTS.

Sau khi phát xong:

- Gửi playback log về API v1 (`/api/v1/logs/playback`) theo luồng sẵn có.

#### 7. File triển khai chính

- `src/GeoGuide.Mobile/Services/NarrationService.cs`
- `src/GeoGuide.Mobile/Pages/MainMapPage.xaml.cs`
