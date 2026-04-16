### 4.2 Technical Design: Native Text-to-Speech (TTS) Integration

**Mục tiêu:** Sử dụng API bản địa của hệ điều hành (Android/iOS) để đọc chuỗi văn bản (TtsContent) thành âm thanh. Đây là phương án chính nếu không có kinh phí thu âm, hoặc là phương án dự phòng (Fallback) khi thiết bị mất mạng và chưa kịp tải file Audio.

#### 1. Abstraction & Cấu hình (MAUI Essentials)

Hệ thống bọc (wrap) thư viện `Microsoft.Maui.Media.TextToSpeech` để dễ dàng Mock khi Unit Test và quản lý tham số cấu hình chung.

* **`ITtsService`**:
    * `Task SpeakAsync(string text, string languageCode, CancellationToken ct)`
    * `Task<IEnumerable<Locale>> GetAvailableLanguagesAsync()`
    * `void Cancel()`
* **`TtsSettings` (Lưu trong Preferences):** `Pitch` (float: 0.0 - 2.0), `Volume` (float: 0.0 - 1.0), `Speed` (float: 0.0 - 2.0).

#### 2. Core Implementation Logic (.NET MAUI)

**A. Mapping Ngôn ngữ (Locale Matching)**
Hệ điều hành có danh sách giọng đọc (Voice/Locale) riêng. Cần mapping `languageCode` từ CMS (VD: 'vi', 'en') sang `Locale` chuẩn của OS.
* Hàm `GetLocaleAsync(string langCode)`:
    1. Gọi `TextToSpeech.GetLocalesAsync()`.
    2. Dùng LINQ: `locales.FirstOrDefault(x => x.Language.StartsWith(langCode, StringComparison.OrdinalIgnoreCase))`.
    3. Nếu trả về `null`, sử dụng giọng đọc mặc định của máy.

**B. Tích hợp vào Luồng `NarrationEngine.ProcessQueueAsync()`**
Đoạn code định tuyến âm thanh (từ Task 4.1) sẽ được mở rộng thêm nhánh TTS:
1. Kiểm tra ưu tiên 1: `File.Exists(LocalPath)` -> Dùng `IAudioPlayer`.
2. Kiểm tra ưu tiên 2: `!string.IsNullOrEmpty(AudioUrl) && HasInternet` -> Dùng `IAudioPlayer`.
3. Kiểm tra ưu tiên 3 (Fallback): `!string.IsNullOrEmpty(TtsContent)`:
    * Khởi tạo cấu hình `SpeechOptions` (Pitch, Volume kéo từ Cache).
    * Map ngôn ngữ: `var locale = await GetLocaleAsync(poiLanguage)`.
    * Đính kèm `Locale` vào `SpeechOptions`.
    * Thực thi phát: `await _ttsService.SpeakAsync(payload.TtsContent, options, _playbackCts.Token)`.
4. Bắt Exception `OperationCanceledException` khi user ngắt (Ví dụ: đi sang POI khác ưu tiên cao hơn, `_playbackCts.Cancel()` được gọi). Native TTS sẽ lập tức im lặng.

#### 3. Sequence Diagram: Luồng Fallback và Khởi chạy TTS

Sơ đồ mô tả cách Narration Engine gọi TTS Service khi không tìm thấy nguồn file Audio vật lý.

```mermaid
sequenceDiagram
    autonumber
    participant Engine as NarrationEngine
    participant TTS as TtsService
    participant OS as Native OS (Android/iOS)
    
    Engine->>Engine: Lấy item từ Hàng đợi (nextAudio)
    
    Note over Engine: Kiểm tra LocalFile (Lỗi) <br/> Kiểm tra OnlineURL (Không có mạng)
    
    Engine->>TTS: Yêu cầu Fallback: SpeakAsync(TtsContent, "vi", ct)
    activate TTS
    
    TTS->>OS: TextToSpeech.GetLocalesAsync()
    activate OS
    OS-->>TTS: List<Locale>
    deactivate OS
    
    TTS->>TTS: Mapping ngôn ngữ "vi" -> vi-VN Locale
    TTS->>TTS: Nạp TtsSettings (Pitch, Speed) vào SpeechOptions
    
    TTS->>OS: TextToSpeech.SpeakAsync(text, options, ct)
    activate OS
    
    alt Đọc xong văn bản bình thường
        OS-->>TTS: Task Completed
        TTS-->>Engine: Task Completed
        Engine->>Engine: Gán _currentPlaying = null <br/> Tiếp tục ProcessQueue
    else Bị cắt ngang do POI ưu tiên cao hơn (Cancel)
        Engine->>TTS: Gọi _playbackCts.Cancel()
        TTS->>OS: Truyền tín hiệu Cancel
        OS-->>TTS: Ngừng phát giọng đọc <br/> Throw OperationCanceledException
        TTS-->>Engine: Throw OperationCanceledException
        Engine->>Engine: Catch Exception (Bỏ qua) <br/> Chuyển sang bài mới
    end
    
    deactivate OS
    deactivate TTS
```

#### 4. Activity Diagram: Thuật toán Match Locale & Xử lý Speech

Sơ đồ thể hiện luồng bắt buộc phải xử lý an toàn khi không tìm thấy ngôn ngữ được hỗ trợ trên thiết bị của người dùng.

```mermaid
flowchart TD
    Start(["Bắt đầu xử lý SpeakAsync(text, langCode)"]) --> GetLocales["Lấy danh sách Locales từ OS"]
    
    GetLocales --> MatchLanguage{"Tìm thấy Locale <br/> khớp với langCode?"}
    
    MatchLanguage -- Có --> SetLocale["Gán options.Locale = foundLocale"]
    
    MatchLanguage -- Không --> FallbackLocale["Bỏ qua Locale (Dùng giọng mặc định OS) <br/> Ghi Log Cảnh báo (Nên nhắc user cài thêm gói ngôn ngữ)"]
    
    SetLocale --> BuildOptions["Tạo SpeechOptions (Kèm Pitch, Volume, Speed)"]
    FallbackLocale --> BuildOptions
    
    BuildOptions --> CallNative["Gọi Native SpeakAsync(text, options, token)"]
    
    CallNative --> CheckToken{"Token bị Cancel?"}
    
    CheckToken -- Đúng (Đang đọc thì bị ngắt) --> StopSpeak["Native OS tự động im lặng"] --> ThrowCancel["Throw OperationCanceledException"]
    
    CheckToken -- Sai (Đọc đến hết) --> Finish(["Hoàn thành Task, Trả Thread về cho Engine"])
```

#### 5. Hiện trạng code đã triển khai (cập nhật)

Mobile đã có tích hợp Native TTS thực tế trong `NarrationService`:

- Khi không có nguồn audio file/url khả dụng, hệ thống fallback sang TTS native.
- Locale được resolve theo:
  1. `TtsSettings.PreferredLanguageCode` (nếu có)
  2. `poi.LanguageCode`
- Nếu thiếu giọng đọc tiếng Việt, hệ thống không throw cứng nữa; sẽ phát bằng giọng mặc định và báo trạng thái mềm.

#### 6. Cấu hình TTS trong app

Đã thêm `TtsSettingsService` để quản lý preferences:

- `tts_preferred_language`
- `tts_pitch`
- `tts_volume`
- `tts_rate` (đã lưu sẵn cho các bước tinh chỉnh UI sau)

File chính:

- `src/GeoGuide.Mobile/Services/TtsSettingsService.cs`
- `src/GeoGuide.Mobile/Services/NarrationService.cs`
- `src/GeoGuide.Mobile/MauiProgram.cs`

#### 7. Ghi chú triển khai

- Bản 4.2 hiện tại hoàn tất lớp tích hợp native TTS và cấu hình nền.
- UI chỉnh giọng đọc/thuộc tính TTS chi tiết sẽ nối tiếp ở chức năng giao diện cài đặt.
