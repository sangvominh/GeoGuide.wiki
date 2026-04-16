## Chuc nang nen tang du lieu va CMS Implementation Baseline

Muc tieu cua tai lieu nay la khoa lai cach trien khai Giai doan 1 theo nguyen tac:

1. Thiet ke truoc
2. Doi chieu voi code hien tai
3. Tan dung toi da nhung gi dang co
4. Chi mo rong hoac thay doi khi can thiet
5. Khi code gap rang buoc ky thuat thuc te, cap nhat nguoc lai wiki

Tai lieu nay la baseline de code Chuc nang nen tang du lieu va CMS, tranh lap lai cach lam "nghi toi dau code toi do".

---

## 1. Trang thai CMS hien tai

CMS hien tai da co san cac thanh phan sau:

### 1.1 Co the giu nguyen

* `Program.cs`
  * pipeline ASP.NET Core
  * Identity
  * DbContext
  * route MVC + API
* `ApplicationDbContext`
  * mapping EF Core
  * migrations
  * seed data
* `PoisAdminController` + `Views/PoisAdmin/*`
  * CRUD POI
  * role/scope theo tenant
* `PoisController`
  * API lay danh sach POI
* `LogsController`
  * API nhan playback log
* `PoiTenant`, `ApplicationUser`, `CmsAccessService`
  * co the tiep tuc dung nhu lop quan tri CMS noi bo

### 1.2 Co the giu nhung phai mo rong

* `Poi`
  * hien tai co qua nhieu field gom ca metadata, media va ngon ngu
  * co the dung lam diem xuat phat cho `PointOfInterest`
* `PlaybackLog`
  * co the dung lam ban dau cho `UserLog`
  * can xem co nen doi ten hay mo rong field
* seed data va migration hien tai
  * nen duoc giu va tien hoa, tranh reset schema neu khong bat buoc

### 1.3 Chua co

* `Tour`
* `TourPoiMapping`
* `PoiAudio` hoac bang noi dung da ngon ngu/media tach rieng
* API sync/delta cho mobile
* media upload workflow dung nghia
* soft delete + global query filter theo dung huong wiki

---

## 2. Quyet dinh ky thuat cho Chuc nang nen tang du lieu va CMS

## 2.1 Nguyen tac chung

Khong viet lai CMS tu dau.

Huong lam dung la:

* giu hạ tang ASP.NET Core + EF Core + Identity + tenant scope
* tien hoa schema hien tai thanh schema Chuc nang nen tang du lieu va CMS
* giu POI CRUD hien tai lam nen
* bo sung Tour, Media, API contract theo tung buoc

---

## 2.2 Bang quyet dinh Keep / Change / Add / Defer

| Hang muc | Quyet dinh | Ghi chu |
|---|---|---|
| ASP.NET Core MVC + Identity + auth | Keep | Dung tiep, khong thay doi kien truc |
| `ApplicationDbContext` | Keep with extension | Them entity moi, them soft delete neu can |
| `PoiTenant` va CMS access scope | Keep | Day la extension quan tri hop ly cho CMS |
| `Poi` | Change gradually | Tien hoa thanh `PointOfInterest` model Chuc nang nen tang du lieu va CMS |
| `PlaybackLog` | Keep with extension | Tam thoi giu, sau do mo rong thanh `UserLog` neu can |
| `PoisAdminController` va Views | Keep with extension | Tiep tuc dung cho POI CRUD, them form/section moi |
| `PoisController` | Replace gradually | Chuyen dan sang API contract versioned cho mobile |
| `LogsController` | Keep with extension | Van dung cho playback log, sau mo rong analytics log |
| `Tour` | Add | Chua co, phai them moi |
| `TourPoiMapping` | Add | Chua co, phai them moi |
| `PoiAudio` | Add | Tach media va da ngon ngu khoi POI |
| Media upload flow | Add | Chua co storage workflow dung nghia |
| Delta sync API | Add later in Chuc nang nen tang du lieu va CMS | Lam sau khi schema va CRUD on dinh |

---

## 3. Mo hinh du lieu thuc thi cho Chuc nang nen tang du lieu va CMS

De tiet kiem thoi gian, schema Chuc nang nen tang du lieu va CMS khong nen "nhay coc" qua xa code hien tai.

### 3.1 PointOfInterest

Quyet dinh:

* tiep tuc dung bang `pois`
* tiep tuc dung entity `Poi` trong code o buoc dau
* KHONG doi ten class/entity toan bo ngay lap tuc

Ly do:

* tranh va cham migration, controller, view, seed data
* giam khong gian refactor
* van cho phep map duoc sang mo hinh wiki

Field huong toi:

* giu:
  * `Id`
  * `Name`
  * `Description`
  * `Latitude`
  * `Longitude`
  * `TriggerRadiusMeters`
  * `Priority`
  * `CategoryKey`
  * `CategoryLabel`
  * `ImageUrl`
  * `MapUrl`
  * `IsActive`
  * `UpdatedAt`
  * `TenantId`
* can bo sung:
  * `CooldownMinutes`
  * `IsDeleted`
  * `CreatedAt`
* can dua khoi POI ve sau:
  * `AudioUrl`
  * `TtsScript`
  * `LanguageCode`

Ket luan:

`Poi` hien tai se la `PointOfInterest` phien ban chuyen tiep.

### 3.2 PoiAudio

Quyet dinh:

* phai them bang moi `poi_audios` hoac ten tuong duong
* moi record thuoc 1 POI
* luu theo `LanguageCode`
* ho tro 2 loai:
  * `AudioFile`
  * `TtsScript`

Ly do:

* tach noi dung da ngon ngu khoi POI
* phu hop wiki
* cho phep 1 POI co nhieu ngon ngu, nhieu content type

Chien luoc migration:

* truoc mat map du lieu cu tu `Poi.AudioUrl`, `Poi.TtsScript`, `Poi.LanguageCode`
* sau khi du lieu moi on dinh moi xem xoa field cu tren `Poi`

Khong xoa field cu ngay o dot dau.

### 3.3 Tour va TourPoiMapping

Quyet dinh:

* them moi 2 entity:
  * `Tour`
  * `TourPoiMapping`

Ly do:

* hien tai chua co trong code
* day la yeu cau cot loi cua Chuc nang nen tang du lieu va CMS

Phuong an don gian:

* `Tour`:
  * `Id`, `Name`, `Description`, `ThumbnailUrl`, `IsActive`, `UpdatedAt`, `IsDeleted`
* `TourPoiMapping`:
  * `TourId`, `PoiId`, `OrderIndex`

### 3.4 UserLog

Quyet dinh:

* khong doi ten `PlaybackLog` ngay lap tuc
* Chuc nang nen tang du lieu va CMS buoc dau giu `PlaybackLog` nhu mot subset cua `UserLog`
* khi can mo rong analytics, them field vao bang log hien tai hoac tao bang `user_logs`

Ly do:

* playback log da chay duoc
* doi ten ngay lap tuc khong mang lai gia tri bang chi phi thay doi

Huong de xuat:

* Chuc nang nen tang du lieu va CMSA:
  * giu `playback_logs`
* Chuc nang nen tang du lieu va CMSB:
  * danh gia:
    * mo rong `playback_logs`
    * hoac tao `user_logs` rieng cho analytics tong quat

Neu khong co nhu cau analytics tong quat ngay, uu tien giu `PlaybackLog`.

---

## 4. Quyet dinh cho Web Admin

### 4.1 POI CRUD

Quyet dinh:

* giu toan bo `PoisAdminController` va views hien tai
* mo rong form thay vi viet lai

Can them dan:

* `CooldownMinutes`
* media/contents theo ngon ngu
* lien ket tour

### 4.2 Tour CRUD

Quyet dinh:

* them module moi rieng:
  * `ToursAdminController`
  * `Views/ToursAdmin/*`

Khong nhet Tour vao POI controller hien tai.

### 4.3 Media & da ngon ngu

Quyet dinh:

* khong chen upload audio truc tiep vao POI model cu theo kieu 1 field `AudioUrl`
* them workflow quan ly content/media rieng theo POI

Phuong an toi thieu de kip tien do:

* giai doan dau:
  * cho phep admin nhap `AudioUrl` hoac `TtsContent` theo tung ngon ngu
  * chua can storage upload that ngay lap tuc
* giai doan sau:
  * bo sung `MediaController`
  * `IStorageService`

Ly do:

* giam do phuc tap
* van dung nghia voi Chuc nang nen tang du lieu va CMS
* khong bi ket vi storage implementation

---

## 5. Quyet dinh cho REST API

### 5.1 API hien tai

Dang co:

* `GET /api/pois`
* `GET /api/pois/{id}`
* `POST /api/logs/playback`

Quyet dinh:

* giu de khong vo mobile MVP hien tai
* xem day la legacy-compatible API

### 5.2 API Chuc nang nen tang du lieu va CMS

Can bo sung:

* versioned API, uu tien `api/v1/...`
* sync-oriented contract
* API cho Tour
* API cho POI contents/media

Thu tu:

1. giu API cu de mobile dang chay khong vo
2. them API moi song song
3. khi mobile chuyen qua API moi thi moi danh gia loai bo API cu

---

## 6. Thu tu trien khai Chuc nang nen tang du lieu va CMS

Chi duoc lam theo thu tu nay:

### Chuc nang nen tang du lieu va CMS.1 Schema foundation

Lam tren nhanh:

* `feature/cms/schema-foundation`

Muc tieu:

* bo sung field audit va soft delete cho `Poi`
* them `CooldownMinutes`
* them `Tour`
* them `TourPoiMapping`
* them `PoiAudio`
* giu `PlaybackLog`
* tao migration moi

### Chuc nang nen tang du lieu va CMS.2 Web Admin

Lam tren nhanh:

* `feature/cms/poi-tour-admin`

Muc tieu:

* mo rong POI form
* them Tour CRUD
* them mapping POI vao Tour

### Chuc nang nen tang du lieu va CMS.3 Media & multilingual

Lam tren nhanh:

* `feature/cms/media-multilingual`

Muc tieu:

* giao dien quan ly content theo ngon ngu
* cho phep `AudioUrl` / `TtsContent`
* neu kip thi them upload API

### Chuc nang nen tang du lieu va CMS.4 REST API

Lam tren nhanh:

* `feature/cms/rest-api-v1`

Muc tieu:

* them `api/v1/...`
* them POI + Tour + contents endpoints
* giu API cu de tuong thich tam thoi

---

## 7. Nhanh chan de tranh lam lai

Khong duoc:

* refactor doi ten tat ca `Poi` thanh `PointOfInterest` ngay lap tuc
* xoa `PlaybackLog` ngay lap tuc
* reset migration chi de schema dep hon
* viet lai toan bo admin UI
* chen luon storage/upload phuc tap neu chua can

Phai uu tien:

* tan dung code dang chay
* migration tien hoa
* mo rong co kiem soat
* giu mobile MVP dang hoat dong

---

## 8. Ket luan

Quyet dinh cuoi cho Chuc nang nen tang du lieu va CMS:

* Giu CMS hien tai lam nen
* Tien hoa `Poi` thay vi viet lai toan bo
* Them `PoiAudio`, `Tour`, `TourPoiMapping`
* Giu `PlaybackLog` o buoc dau
* Giu API cu, them API moi song song
* Moi thay doi code Chuc nang nen tang du lieu va CMS deu phai doi chieu tai lieu nay truoc

Tai lieu nay la baseline ky thuat de trien khai tiep.

---

## 9. Ghi chu trien khai thuc te

> Cap nhat 2026-04-16:
>
> * CMS Chuc nang nen tang du lieu va CMS hien tai build pass
> * migration `20260416094347_AddPhaseOneFoundation` da duoc sinh
> * migration da duoc apply thanh cong len database local
> * media admin da co 2 cach quan ly `PoiAudio`:
>   * nhap `AudioUrl` thu cong
>   * upload file audio local vao `wwwroot/uploads/poi-audios`

Sau khi doi chieu wiki voi code CMS hien tai, da chot cac phat hien ky thuat sau:

### 9.1 Schema foundation thuc te duoc trien khai theo huong tien hoa

Buoc 1.1 khong viet lai CMS.

Huong da chon:

* giu bang `pois`
* giu entity `Poi`
* bo sung:
  * `CreatedAt`
  * `IsDeleted`
  * `CooldownMinutes`
* them moi:
  * `PoiAudio`
  * `Tour`
  * `TourPoiMapping`
* giu `PlaybackLog`

Trang thai implementation hien tai:

* `Poi` da duoc bo sung:
  * `CreatedAt`
  * `IsDeleted`
  * `CooldownMinutes`
* `PoiAudio`, `Tour`, `TourPoiMapping` da duoc them vao code va `ApplicationDbContext`
* POI delete da chuyen sang soft delete
* form POI da co `CooldownMinutes`

### 9.1.1 Web Admin da duoc mo rong

Da bo sung cac module sau trong code:

* `ToursAdminController`
  * CRUD Tour
* `TourPoiMappingsAdminController`
  * gan / go POI vao Tour
  * cap nhat thu tu `OrderIndex`
* `PoiContentsAdminController`
  * quan ly noi dung da ngon ngu theo POI
  * ho tro `AudioUrl` va `TtsContent`
  * ho tro upload file audio local vao `wwwroot/uploads/poi-audios`

### 9.1.2 API v1 da duoc bo sung

Da bo sung cac endpoint moi trong code:

* `GET /api/v1/pois`
* `GET /api/v1/pois/{id}`
* `GET /api/v1/pois/{poiId}/contents`
* `GET /api/v1/tours`
* `GET /api/v1/tours/{id}`
* `GET /api/v1/sync/bootstrap`
* `GET /api/v1/sync/delta`

API cu van duoc giu:

* `GET /api/pois`
* `GET /api/pois/{id}`
* `POST /api/logs/playback`

### 9.2 Blocker hạ tang git tren may hien tai

Nhanh du kien cho buoc nay la:

* `feature/cms/schema-foundation`

Tuy nhien tren may hien tai, thu muc `.git/refs/heads` dang bi ACL `Deny Write`, nen khong the tao them branch moi bang git theo cach thong thuong.

He qua:

* tam thoi phai lam viec tren branch hien co cho den khi sua xong quyen tren `.git`

Day la blocker hạ tang git, khong phai ly do de bo qua quy trinh branch trong thiet ke.

### 9.3 Build/migration da duoc xac nhan bang duong build tach rieng

Build mac dinh trong repo gap loi ghi file tam trong `obj`/thu muc trung gian:

* `Access to the path is denied`

Ket luan:

* da xac nhan duoc cach build on dinh bang cach dua `BaseIntermediateOutputPath` va `BaseOutputPath` sang thu muc temp ngoai repo
* CMS build pass voi schema Chuc nang nen tang du lieu va CMS
* migration `AddPhaseOneFoundation` da duoc scaffold
* `dotnet ef database update` da apply migration thanh cong len database local

### 9.4 Ghi chu tuong thich con lai

Van con 1 canh bao model khi chay EF tools:

* `Poi` co global query filter
* `PlaybackLog` van la quan he bat buoc tro ve `Poi`

Quyet dinh hien tai:

* GIU `PlaybackLog` nguyen trang o Chuc nang nen tang du lieu va CMS de tranh vo luong MVP cu
* ghi nhan day la no ky thuat nho, se duoc xu ly khi mo rong tu `PlaybackLog` sang `UserLog` o giai doan sau
