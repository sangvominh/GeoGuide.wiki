### 2.1 Khởi tạo SQLite Local Database (Offline-First)

Trang này bám theo code hiện tại của Mobile, không dùng thiết kế EF Core cũ.

## 1. Trạng thái triển khai hiện tại

Đã hoàn thành bản 2.1 nền tảng:

- App tạo SQLite local bằng `sqlite-net-pcl`.
- File DB local: `geoguide-local.db3`.
- Vị trí DB: `FileSystem.Current.AppDataDirectory`.
- Đã tích hợp vào luồng tải POI:
  - Có mạng: lấy API -> ghi SQLite.
  - Mất mạng/API lỗi: đọc lại từ SQLite.

## 2. Cấu trúc dữ liệu local đang dùng

Hiện tại local DB có bảng chính:

- `pois` (model: `LocalPoiRecord`)

Các cột lưu cache POI gồm:

- `Id`, `Name`, `Description`
- `Latitude`, `Longitude`
- `TriggerRadiusMeters`, `Priority`
- `CategoryKey`, `CategoryLabel`
- `ImageUrl`, `MapUrl`
- `AudioUrl`, `TtsScript`, `LanguageCode`
- `IsActive`, `UpdatedAtIso`

## 3. Luồng kỹ thuật trong code

Các file chính:

- `src/GeoGuide.Mobile/Services/LocalDatabaseService.cs`
- `src/GeoGuide.Mobile/Services/PoiCacheService.cs`
- `src/GeoGuide.Mobile/Services/PoiRepository.cs`
- `src/GeoGuide.Mobile/MauiProgram.cs`

Luồng:

1. `MauiProgram` đăng ký `LocalDatabaseService` vào DI.
2. `PoiRepository.GetPoisAsync()` gọi `PoiCacheService.InitializeAsync()`.
3. `LocalDatabaseService.InitializeAsync()`:
   - tạo path DB: `Path.Combine(FileSystem.Current.AppDataDirectory, "geoguide-local.db3")`
   - tạo kết nối SQLite
   - tạo bảng `LocalPoiRecord` nếu chưa có
4. Khi gọi API thành công: `ReplacePoisAsync()` ghi đè cache local.
5. Khi API lỗi: `GetPoisAsync()` đọc dữ liệu local để fallback.

## 4. Checklist test thủ công (đủ cho 2.1)

### Ca 1: App khởi động bình thường

- Chạy app Mobile và vào tới màn hình chính.
- Kỳ vọng: không crash khi tải POI.

### Ca 2: File SQLite được tạo

Chạy lệnh PowerShell:

```powershell
Get-ChildItem "$env:LOCALAPPDATA" -Recurse -Filter geoguide-local.db3 -ErrorAction SilentlyContinue |
Sort-Object LastWriteTime -Descending |
Select-Object -First 5 FullName, LastWriteTime
```

Kỳ vọng: có ít nhất 1 file `geoguide-local.db3`.

Ví dụ đường dẫn thực tế:

`C:\Users\<user>\AppData\Local\User Name\com.companyname.mauiapp1\Data\geoguide-local.db3`

### Ca 3: Offline fallback

1. Mở app khi CMS/API đang bật để app có dữ liệu lần đầu.
2. Tắt CMS/API.
3. Mở lại app.

Kỳ vọng: vẫn có danh sách POI từ cache local.

### Ca 4: Cache refresh khi dữ liệu server thay đổi

1. Bật lại CMS/API.
2. Thêm hoặc sửa 1 POI.
3. Mở lại app.

Kỳ vọng: POI mới/sửa xuất hiện trên app.

## 5. Khi không tìm thấy file DB

Thứ tự kiểm tra nhanh:

1. Đảm bảo đã vào hẳn màn hình chính (không chỉ dừng ở splash).
2. Đợi 5-10 giây để warmup chạy.
3. Chạy lại lệnh tìm file.
4. Nếu vẫn không có: kiểm tra log startup và log `PoiRepository.GetPoisAsync()`.

## 6. Giới hạn của bản 2.1 hiện tại

- Chưa có migration/versioning nhiều bảng local.
- Chưa có bảng sync metadata riêng.
- Chưa có hàng đợi upload analytics offline.

Các phần trên sẽ đi ở các chức năng tiếp theo (2.2, 6.1, 6.2).
