# Chức năng 1.1: Database Schema

## 1. Mục đích

Tài liệu này định nghĩa schema dữ liệu nghiệp vụ cho giai đoạn nền tảng CMS và Mobile của GeoGuide.

Schema là cơ sở chuẩn để:

- thiết kế API
- triển khai CMS
- triển khai mobile sync
- triển khai analytics

Mọi triển khai thực tế phải bám theo tài liệu này. Nếu phát hiện điểm chưa hợp lý, tài liệu phải được cập nhật trước, sau đó code được chỉnh theo tài liệu.

## 2. Phạm vi

Tài liệu này áp dụng cho các dữ liệu nghiệp vụ sau:

- POI
- nội dung phát của POI
- tenant quản lý POI
- tour
- liên kết tour - POI
- playback log

Các bảng xác thực CMS của ASP.NET Identity không thuộc phạm vi mô tả nghiệp vụ chính của tài liệu này.

## 2.1. Ràng buộc kiến trúc dữ liệu

Schema này là schema nguồn của CMS và backend API.

Các nguyên tắc bắt buộc:

- mobile không truy cập trực tiếp vào PostgreSQL production schema
- mobile chỉ nhận dữ liệu thông qua CMS API
- database schema có thể được chuẩn hóa theo hướng quản trị dữ liệu
- API có trách nhiệm biểu diễn lại dữ liệu theo contract phù hợp cho mobile

Mọi code mobile đọc trực tiếp bảng PostgreSQL nghiệp vụ đều bị xem là không phù hợp với thiết kế chuẩn.

## 3. Quy ước thuật ngữ

### 3.1. POI

`POI` là viết tắt của `Point Of Interest`, nghĩa là một điểm quan tâm hoặc điểm cần thuyết minh.

### 3.2. Entity code và bảng dữ liệu

Trong hệ thống hiện tại tồn tại đồng thời ba lớp tên gọi:

- tên nghiệp vụ
- tên class trong code
- tên bảng trong database

Ví dụ:

- nghiệp vụ: `Point Of Interest`
- CMS entity: `Poi`
- mobile model: `PointOfInterest`
- database table: `pois`

### 3.3. Navigation Property

`Navigation Property` là thuộc tính điều hướng trong EF Core để mô tả quan hệ giữa các entity.  
Navigation property không phải là cột vật lý trong database.

### 3.4. BaseEntity

`BaseEntity` là khái niệm thiết kế phổ biến dùng để gom các trường dùng chung như `Id`, `CreatedAt`, `UpdatedAt`, `IsDeleted`.  
Hệ thống hiện tại chưa triển khai class `BaseEntity` riêng. Các trường dùng chung đang được khai báo trực tiếp trong từng entity.

## 4. Danh sách bảng nghiệp vụ

Schema nghiệp vụ hiện tại gồm các bảng:

- `poi_tenants`
- `pois`
- `poi_audios`
- `tours`
- `tour_poi_mappings`
- `playback_logs`

## 5. Mô hình quan hệ

```mermaid
erDiagram
    POI_TENANT ||--o{ POI : "owns"
    POI ||--o{ POI_AUDIO : "has"
    TOUR ||--o{ TOUR_POI_MAPPING : "contains"
    POI ||--o{ TOUR_POI_MAPPING : "belongs to"
    POI ||--o{ PLAYBACK_LOG : "produces"

    POI_TENANT {
        uuid id PK
        string name
        string slug
        boolean is_active
        datetime updated_at
    }

    POI {
        uuid id PK
        datetime created_at
        datetime updated_at
        boolean is_deleted
        uuid tenant_id FK
        int approval_status
        string name
        string description
        double latitude
        double longitude
        int trigger_radius_meters
        int cooldown_minutes
        int priority
        string category_key
        string category_label
        string image_url
        string map_url
        boolean is_active
    }

    POI_AUDIO {
        uuid id PK
        uuid poi_id FK
        string language_code
        int content_type
        string audio_url
        string tts_content
        datetime created_at
        datetime updated_at
        boolean is_deleted
    }

    TOUR {
        uuid id PK
        string name
        string description
        string thumbnail_url
        boolean is_active
        boolean is_deleted
        datetime created_at
        datetime updated_at
    }

    TOUR_POI_MAPPING {
        uuid tour_id PK, FK
        uuid poi_id PK, FK
        int order_index
    }

    PLAYBACK_LOG {
        uuid id PK
        uuid poi_id FK
        datetime played_at
        string trigger_type
        int duration_seconds
        string device_id
    }
```

## 6. Đặc tả từng bảng

### 6.1. `poi_tenants`

#### Vai trò

Phân nhóm và quản lý tập POI theo tenant hoặc đơn vị dữ liệu.

#### Cột dữ liệu

| Cột | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `id` | UUID | Có | Khóa chính |
| `name` | text/varchar | Có | Tên tenant |
| `slug` | text/varchar | Có | Mã ngắn duy nhất |
| `is_active` | boolean | Có | Trạng thái hoạt động |
| `updated_at` | timestamp with time zone | Có | Thời điểm cập nhật gần nhất |

#### Ràng buộc

- `slug` phải duy nhất.

### 6.2. `pois`

#### Vai trò

Lưu thông tin lõi của một điểm tham quan hoặc điểm thuyết minh.

#### Cột dữ liệu

| Cột | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `id` | UUID | Có | Khóa chính |
| `created_at` | timestamp with time zone | Có | Thời điểm tạo |
| `updated_at` | timestamp with time zone | Có | Thời điểm cập nhật gần nhất |
| `is_deleted` | boolean | Có | Cờ xóa mềm |
| `tenant_id` | UUID | Không | Tenant sở hữu POI |
| `approval_status` | integer | Có | Trạng thái duyệt nội dung |
| `name` | varchar(200) | Có | Tên POI |
| `description` | text | Có | Mô tả POI |
| `latitude` | double precision | Có | Vĩ độ |
| `longitude` | double precision | Có | Kinh độ |
| `trigger_radius_meters` | integer | Có | Bán kính kích hoạt geofence |
| `cooldown_minutes` | integer | Có | Thời gian chờ trước khi cho phép kích hoạt lại |
| `priority` | integer | Có | Độ ưu tiên khi nhiều POI cùng hợp lệ |
| `category_key` | varchar(100) | Có | Mã nhóm |
| `category_label` | varchar(200) | Có | Nhãn nhóm |
| `image_url` | text | Có | Ảnh đại diện |
| `map_url` | text | Có | Liên kết bản đồ ngoài |
| `is_active` | boolean | Có | Trạng thái hoạt động |

#### Ràng buộc

- `latitude` trong khoảng `-90..90`
- `longitude` trong khoảng `-180..180`
- `trigger_radius_meters >= 1`
- `cooldown_minutes >= 0`
- `priority >= 0`

#### Chỉ mục

- chỉ mục tọa độ trên cặp `latitude`, `longitude`

#### Ghi chú nghiệp vụ

- `created_at` và `updated_at` cùng tồn tại và có mục đích khác nhau
- `created_at` dùng để xác định thời điểm khởi tạo bản ghi
- `updated_at` dùng để xác định phiên bản dữ liệu mới nhất

### 6.3. `poi_audios`

#### Vai trò

Lưu nội dung phát cho POI theo ngôn ngữ.  
Tên bảng hiện tại là `poi_audios`, nhưng phạm vi nghiệp vụ thực tế bao gồm cả file audio và nội dung TTS.

#### Cột dữ liệu

| Cột | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `id` | UUID | Có | Khóa chính |
| `poi_id` | UUID | Có | POI sở hữu nội dung |
| `language_code` | varchar(10) | Có | Mã ngôn ngữ |
| `content_type` | integer | Có | Kiểu nội dung phát |
| `audio_url` | text | Không | URL file audio |
| `tts_content` | text | Không | Văn bản TTS |
| `created_at` | timestamp with time zone | Có | Thời điểm tạo |
| `updated_at` | timestamp with time zone | Có | Thời điểm cập nhật gần nhất |
| `is_deleted` | boolean | Có | Cờ xóa mềm |

#### Miền giá trị `content_type`

| Giá trị | Tên | Ý nghĩa |
| --- | --- | --- |
| `1` | `AudioFile` | Nội dung phát bằng file audio |
| `2` | `TtsScript` | Nội dung phát bằng văn bản TTS |

#### Ràng buộc nghiệp vụ

- nếu `content_type = AudioFile` thì phải có `audio_url` hoặc file upload hợp lệ
- nếu `content_type = TtsScript` thì phải có `tts_content`
- một POI có thể có nhiều bản ghi `poi_audios`
- mỗi bản ghi đại diện cho một biến thể nội dung theo ngôn ngữ và kiểu phát

#### Ghi chú thiết kế

- bảng này đang đóng vai trò bảng nội dung phát
- tên kỹ thuật hiện tại chưa phản ánh đầy đủ phạm vi nghiệp vụ
- tài liệu chấp nhận tên kỹ thuật `poi_audios`, nhưng ý nghĩa chuẩn là `POI narration content`

### 6.4. `tours`

#### Vai trò

Lưu tuyến tham quan hoặc tuyến nội dung.

#### Cột dữ liệu

| Cột | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `id` | UUID | Có | Khóa chính |
| `name` | varchar(255) | Có | Tên tour |
| `description` | text | Có | Mô tả tour |
| `thumbnail_url` | text | Có | Ảnh đại diện tour |
| `is_active` | boolean | Có | Trạng thái hoạt động |
| `is_deleted` | boolean | Có | Cờ xóa mềm |
| `created_at` | timestamp with time zone | Có | Thời điểm tạo |
| `updated_at` | timestamp with time zone | Có | Thời điểm cập nhật gần nhất |

### 6.5. `tour_poi_mappings`

#### Vai trò

Lưu quan hệ nhiều-nhiều giữa `tours` và `pois`.

#### Cột dữ liệu

| Cột | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `tour_id` | UUID | Có | Khóa ngoại đến `tours` |
| `poi_id` | UUID | Có | Khóa ngoại đến `pois` |
| `order_index` | integer | Có | Thứ tự POI trong tour |

#### Khóa

- khóa chính tổng hợp: `tour_id + poi_id`

### 6.6. `playback_logs`

#### Vai trò

Lưu log phát nội dung để phục vụ analytics.

#### Cột dữ liệu

| Cột | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `id` | UUID | Có | Khóa chính |
| `poi_id` | UUID | Có | POI được phát |
| `played_at` | timestamp with time zone | Có | Thời điểm phát |
| `trigger_type` | varchar(20) | Có | Nguồn kích hoạt |
| `duration_seconds` | integer | Có | Thời lượng phát |
| `device_id` | varchar(200) | Có | Mã định danh thiết bị |

#### Miền giá trị `trigger_type`

- `gps`
- `qr`
- `manual`

#### Vai trò nghiệp vụ

- `playback_logs` là bảng log nghiệp vụ đã được triển khai rõ ràng ở giai đoạn hiện tại
- `user_logs` tổng quát chưa tồn tại như một bảng độc lập

## 7. Debounce và Cooldown

### 7.1. Debounce

`Debounce` là cơ chế ở tầng logic kích hoạt bên mobile nhằm trì hoãn trigger trong một khoảng rất ngắn để tránh kích hoạt tức thời khi người dùng vừa chạm mép vùng geofence.

`Debounce` không phải là cột trong database.

### 7.2. Cooldown

`Cooldown` là cơ chế chặn kích hoạt lặp lại sau khi POI vừa được phát xong.

`Cooldown` được cấu hình ở cột:

- `pois.cooldown_minutes`

## 8. Mapping chuẩn giữa các tầng

| Nghiệp vụ | CMS entity | Mobile model | Bảng DB |
| --- | --- | --- | --- |
| Point Of Interest | `Poi` | `PointOfInterest` | `pois` |
| Nội dung phát POI | `PoiAudio` | được flatten qua API | `poi_audios` |
| Playback log | `PlaybackLog` | `PlaybackLogEntry` | `playback_logs` |
| Tour | `Tour` | DTO/API | `tours` |

## 9. Nguồn kiểm chứng triển khai

Các file code phải bám theo tài liệu này:

- [ApplicationDbContext.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Data/ApplicationDbContext.cs)
- [Poi.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Models/Poi.cs)
- [PoiAudio.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Models/PoiAudio.cs)
- [PlaybackLog.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Models/PlaybackLog.cs)
- [Tour.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Models/Tour.cs)
- [TourPoiMapping.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Models/TourPoiMapping.cs)
- [ApplicationDbContextModelSnapshot.cs](C:/dev/personal/sgu-coursework-csharp/src/GeoGuide.Cms/Migrations/ApplicationDbContextModelSnapshot.cs)

## 10. Sai khác hiện tại cần chấp nhận có kiểm soát

### 10.1. Tên `poi_audios`

Tên bảng hiện tại là di sản kỹ thuật.  
Ý nghĩa nghiệp vụ chuẩn của bảng là nội dung phát của POI, không chỉ riêng audio.

### 10.2. Thiếu `BaseEntity`

Thiết kế có thể hợp thức hóa `BaseEntity` ở mức kiến trúc, nhưng code hiện tại chưa trích xuất class cha dùng chung.

### 10.3. Chưa có bảng `user_logs`

Tài liệu chuẩn chỉ công nhận `playback_logs` là bảng log đã được chốt trong schema hiện tại.  
Nếu cần log tổng quát hơn thì đó là một thay đổi schema tương lai, không được giả định là đã tồn tại.
