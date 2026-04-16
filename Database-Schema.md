# Chức năng 1.1: Thiết kế Database Schema

## Mục tiêu

Thiết kế schema dữ liệu nền cho toàn hệ thống CMS + Mobile theo hướng chuẩn hóa:

- POI và metadata vị trí.
- Nội dung đa ngôn ngữ / media tách riêng.
- Tour và thứ tự POI trong tour.
- Playback log cho analytics.

## Kết quả triển khai hiện tại

Schema thực tế đã khớp code tại `src/GeoGuide.Cms` gồm các bảng:

- `poi_tenants`
- `pois`
- `poi_audios`
- `tours`
- `tour_poi_mappings`
- `playback_logs`

Các ràng buộc dữ liệu quan trọng đã được áp dụng ở tầng DB:

- Range tọa độ (`latitude`, `longitude`).
- `trigger_radius_meters > 0`, `cooldown_minutes >= 0`, `priority >= 0`.
- `poi_audios` ràng buộc payload theo `content_type` (audio file hoặc TTS text).
- `playback_logs.trigger_type` chỉ nhận `gps`, `qr`, `manual`.
- `playback_logs.duration_seconds >= 0`.

Chỉ mục (index) chính:

- `pois(latitude, longitude)` cho truy vấn vị trí.
- `poi_audios(poi_id, language_code, content_type, is_deleted)` cho lookup nội dung.
- `tour_poi_mappings(poi_id)` cho join tour.
- `playback_logs(poi_id)` và `playback_logs(played_at)` cho analytics.

## Thiết kế dữ liệu (ERD)

```mermaid
erDiagram
    POI_TENANT ||--o{ POI : "owns"
    POI ||--o{ POI_AUDIO : "has"
    TOUR ||--o{ TOUR_POI_MAPPING : "contains"
    POI ||--o{ TOUR_POI_MAPPING : "mapped in"
    POI ||--o{ PLAYBACK_LOG : "produces"
```

## Nơi kiểm tra trong code

- `src/GeoGuide.Cms/Data/ApplicationDbContext.cs`
- `src/GeoGuide.Cms/Migrations/20260416215054_AddSchemaGuardRailsFunction11.cs`
- `docs/database/postgres-poi-setup.sql`
- `src/GeoGuide.Cms/Database/init.sql`

## Checklist tự rà nhanh (1.1)

- [ ] Tạo DB trống PostgreSQL.
- [ ] Chạy CMS để auto migrate hoặc chạy script init.
- [ ] Mở DB và xác nhận đủ 6 bảng trên.
- [ ] Kiểm tra tồn tại check constraint ở `pois`, `poi_audios`, `playback_logs`.
- [ ] Insert thử dữ liệu lỗi (ví dụ latitude = 999) và xác nhận DB từ chối.

## Cách test nhanh

1. Chạy CMS:

```powershell
dotnet run --project src/GeoGuide.Cms
```

2. Nếu muốn kiểm tra migration đã lên đến bản mới nhất:

```powershell
dotnet ef migrations list --project src/GeoGuide.Cms --startup-project src/GeoGuide.Cms
```

3. Kiểm tra constraint trực tiếp trong PostgreSQL:

```sql
SELECT conname, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE conrelid = 'pois'::regclass;
```

## Ghi chú quyết định kỹ thuật

- Đã bỏ hướng “POI chứa thẳng `audio_url/tts_script`” của MVP cũ.
- Tách `poi_audios` để hỗ trợ đa ngôn ngữ và mở rộng media rõ ràng.
- `playback_logs` giữ vai trò UserLog tối thiểu cho Phase 1, đủ để nối sang analytics Phase 6.
