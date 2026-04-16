### 5.3 Technical Design: Giao diện Chi tiết POI & Cài đặt hệ thống

**Mục tiêu:** Cung cấp trải nghiệm tương tác trực tiếp với nội dung POI và cho phép người dùng cá nhân hóa trải nghiệm nghe (giọng đọc, tốc độ, ngôn ngữ).

#### 1. UI & ViewModel Structure (.NET MAUI)

**A. POI Detail (`PoiDetailView.xaml`)**
* **ViewModel:** `PoiDetailViewModel.cs`.
* **Data State:** `LocalPoi CurrentPoi`, `LocalPoiContent SelectedContent` (dựa trên ngôn ngữ máy hoặc cài đặt).
* **Components:**
    * `Image Carousel`: Hiển thị ảnh POI từ `LocalPoi.ImageUrls`.
    * `HtmlContent`: Hiển thị mô tả (dùng `Label` với `TextType="Html"`).
    * `AudioController`: Các nút Play/Pause/Seek liên kết trực tiếp với `NarrationEngine`.

**B. Settings (`SettingsView.xaml`)**
* **ViewModel:** `SettingsViewModel.cs`.
* **Services:** `ITtsService`, `IPreferenceService` (Wrapper cho `Microsoft.Maui.Storage.Preferences`).
* **Observable Properties:**
    * `SelectedLanguage` (string): 'vi', 'en',...
    * `SelectedVoice` (VoiceInfo): Đối tượng giọng đọc cụ thể của OS.
    * `SpeechRate`, `SpeechPitch` (float).

#### 2. Core Implementation Logic

**A. Logic Load Chi tiết POI**
1. **Initialize:** `OnNavigatedTo(Guid poiId)`.
2. **Query:** `_dbContext.LocalPois.Include(x => x.Contents).FirstOrDefault(x => x.Id == poiId)`.
3. **Language Fallback:** * Ưu tiên 1: Ngôn ngữ chọn trong Cài đặt (`Preferences.Get("UserLang")`).
    * Ưu tiên 2: Ngôn ngữ mặc định hệ thống.
    * Ưu tiên 3: Bản ghi đầu tiên trong danh sách `Contents`.

**B. Logic Cấu hình TTS**
1. **Fetch Voices:** Khi thay đổi `SelectedLanguage`, gọi `_ttsService.GetVoicesAsync()`.
2. **Filter:** Lọc danh sách giọng đọc theo `SelectedLanguage`.
3. **Persist:** Lưu các giá trị `Pitch`, `Rate`, `VoiceId` vào `Preferences`. 
4. **Trigger:** Bắn `WeakReferenceMessenger.Default.Send(new TtsSettingsChangedMessage())` để `NarrationEngine` cập nhật tham số ngay lập tức cho các lần phát sau.

#### 3. Sequence Diagram: Luồng cập nhật Cài đặt TTS

```mermaid
sequenceDiagram
    autonumber
    participant UI as SettingsView
    participant VM as SettingsViewModel
    participant Svc as ITtsService
    participant Pref as IPreferenceService
    participant Msg as WeakReferenceMessenger

    UI->>VM: Chọn Ngôn ngữ mới (VI)
    activate VM
    VM->>Svc: GetVoicesAsync()
    Svc-->>VM: List<VoiceInfo>
    VM->>VM: Filter Voices by 'vi-VN'
    VM-->>UI: Cập nhật Picker Voice
    deactivate VM

    UI->>VM: Chọn Giọng đọc & Chỉnh Pitch/Rate
    activate VM
    VM->>Pref: Set("Tts_VoiceId", id)
    VM->>Pref: Set("Tts_Pitch", val)
    VM->>Msg: Send(TtsSettingsChangedMessage)
    Msg-->>VM: Success
    deactivate VM
```

#### 4. Activity Diagram: Logic Khởi tạo POI Detail & Audio Source

```mermaid
flowchart TD
    Start(["Mở PoiDetailView(poiId)"]) --> QueryDB["Truy vấn SQLite: Get POI & Contents"]
    
    QueryDB --> GetPref["Lấy ngôn ngữ ưu tiên từ Preferences"]
    GetPref --> MatchContent{"Có nội dung <br/> khớp ngôn ngữ?"}
    
    MatchContent -- Có --> SetContent["Gán SelectedContent = matched"]
    MatchContent -- Không --> FirstContent["Gán SelectedContent = contents[0]"]
    
    SetContent --> CheckAudio{"Có LocalFilePath?"}
    FirstContent --> CheckAudio
    
    CheckAudio -- Có --> EnableAudio["Hiển thị Player (Source: Local)"]
    CheckAudio -- Không --> CheckTTS{"Có TtsContent?"}
    
    CheckTTS -- Có --> EnableTTS["Hiển thị Player (Source: TTS)"]
    CheckTTS -- Không --> DisablePlayer["Ẩn bộ điều khiển âm thanh"]
    
    EnableAudio --> BindUI["Bind data lên View (Title, Description, Image)"]
    EnableTTS --> BindUI
    DisablePlayer --> BindUI
    
    BindUI --> End(["Hoàn thành hiển thị"])
```