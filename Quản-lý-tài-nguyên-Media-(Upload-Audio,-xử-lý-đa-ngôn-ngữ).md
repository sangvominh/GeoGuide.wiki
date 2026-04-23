# Chức năng 1.3: Quản lý tài nguyên Media và đa ngôn ngữ

## 1. Mục đích

Tài liệu này định nghĩa chuẩn nghiệp vụ và triển khai cho dữ liệu nội dung phát của POI.

Phạm vi bao gồm:

- file audio
- nội dung TTS
- quản lý theo ngôn ngữ
- upload file trong CMS

## 2. Quyết định thiết kế

Nội dung phát của POI được chuẩn hóa theo cấu trúc sau:

- thông tin địa điểm nằm ở bảng `pois`
- nội dung phát nằm ở bảng `poi_audios`

Một POI có thể có nhiều bản ghi nội dung phát theo:

- ngôn ngữ
- loại nội dung

## 3. Phạm vi nghiệp vụ của `poi_audios`

Tên kỹ thuật hiện tại là `poi_audios`.  
Ý nghĩa nghiệp vụ chuẩn của bảng này là:

- nội dung phát thuyết minh của POI

Bảng này không chỉ lưu file audio.  
Bảng này cũng lưu nội dung TTS.

## 4. Mô hình dữ liệu

### 4.1. Bảng `poi_audios`

| Cột | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `id` | UUID | Có | Khóa chính |
| `poi_id` | UUID | Có | Khóa ngoại đến `pois` |
| `language_code` | varchar(10) | Có | Mã ngôn ngữ |
| `content_type` | integer | Có | Loại nội dung phát |
| `audio_url` | text | Không | Đường dẫn file audio |
| `tts_content` | text | Không | Nội dung văn bản TTS |
| `created_at` | timestamp with time zone | Có | Thời điểm tạo |
| `updated_at` | timestamp with time zone | Có | Thời điểm cập nhật gần nhất |
| `is_deleted` | boolean | Có | Cờ xóa mềm |

### 4.2. Miền giá trị `content_type`

| Giá trị | Tên enum | Ý nghĩa |
| --- | --- | --- |
| `1` | `AudioFile` | Phát từ file audio |
| `2` | `TtsScript` | Phát từ nội dung TTS |

## 5. Ràng buộc nghiệp vụ

- mỗi bản ghi `poi_audios` phải thuộc về đúng một `poi_id`
- nếu `content_type = AudioFile` thì phải có `audio_url` hoặc file upload hợp lệ
- nếu `content_type = TtsScript` thì phải có `tts_content`
- xóa nội dung trong CMS hiện tại là xóa mềm qua `is_deleted`

## 6. Hành vi triển khai hiện tại

### 6.1. Upload file

Triển khai hiện tại dùng upload trực tiếp trong CMS:

- controller xử lý: [PoiContentsAdminController.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Controllers/PoiContentsAdminController.cs)
- thư mục lưu file: `wwwroot/uploads/poi-audios`

Khi upload thành công:

- file được lưu trong thư mục web root
- `audio_url` nhận giá trị đường dẫn web nội bộ

Ví dụ:

- `/uploads/poi-audios/{file-name}.mp3`

### 6.2. CRUD trong CMS

Triển khai hiện tại hỗ trợ:

- tạo nội dung phát
- sửa nội dung phát
- xóa mềm nội dung phát
- liệt kê nội dung phát theo từng POI

### 6.3. Tích hợp với mobile

Mobile không thao tác trực tiếp với bảng `poi_audios`.  
Mobile nhận dữ liệu đã được API biểu diễn lại theo contract phù hợp với app.

## 7. Nguồn kiểm chứng triển khai

- [PoiAudio.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Models/PoiAudio.cs)
- [PoiContentType.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Models/PoiContentType.cs)
- [PoiContentsAdminController.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Controllers/PoiContentsAdminController.cs)
- [Index.cshtml](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Views/PoiContentsAdmin/Index.cshtml)
- [_Form.cshtml](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Views/PoiContentsAdmin/_Form.cshtml)

## 8. Sai khác kỹ thuật hiện tại được chấp nhận

### 8.1. Tên bảng chưa phản ánh đầy đủ phạm vi nghiệp vụ

Tên `poi_audios` là tên kỹ thuật hiện hành.  
Ý nghĩa nghiệp vụ chuẩn là nội dung phát của POI.

### 8.2. Chưa có storage abstraction

Hệ thống hiện tại chưa tách riêng service lưu trữ media.  
Upload đang được xử lý trực tiếp ở tầng controller CMS.

### 8.3. Chưa có cơ chế dọn file orphan hoàn chỉnh

Khi sửa hoặc xóa nội dung, hệ thống chưa có garbage collection hoàn chỉnh cho các file vật lý cũ.

## 9. Kết luận chuẩn hóa

Tài liệu này chốt các điểm sau:

- media của POI được quản lý qua `poi_audios`
- `poi_audios` chứa cả audio file và nội dung TTS
- CMS hiện tại triển khai CRUD và upload cục bộ cho dữ liệu này
- mọi màn hình, tên gọi và triển khai liên quan phải hiểu đúng `poi_audios` là bảng nội dung phát, không chỉ là bảng file audio
