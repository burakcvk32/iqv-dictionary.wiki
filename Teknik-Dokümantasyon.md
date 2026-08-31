# IQV Dictionary — Teknik Dokümantasyon

Bu doküman IQV Dictionary projesinin mevcut kaynak kodu üzerinden çıkarılmış teknik referansıdır. Hedef kitle frontend/backend geliştiricileri, DevOps ekipleri, sistem yöneticileri, teknik destek ekipleri ve projeyi devralacak/bakım yapacak mühendislerdir.

> Bu dokümandaki teknik bilgiler gerçek kaynak kod üzerinden doğrulanmıştır. Kaynak koddan kesin olarak doğrulanamayan noktalar ayrıca belirtilmiştir. Secret değerler dokümana dahil edilmemiştir.

## İçindekiler

1. [Amaç ve Kapsam](#1-amaç-ve-kapsam)
2. [Genel Mimari](#2-genel-mimari)
3. [Repository Yapısı](#3-repository-yapısı)
4. [Frontend Mimarisi](#4-frontend-mimarisi)
5. [Backend Mimarisi](#5-backend-mimarisi)
6. [Kimlik Doğrulama ve Yetkilendirme](#6-kimlik-doğrulama-ve-yetkilendirme)
7. [Veri Modelleri](#7-veri-modelleri)
8. [Dictionary Domain Yapısı](#8-dictionary-domain-yapısı)
9. [API Endpointleri](#9-api-endpointleri)
10. [Kullanıcı / Personel Yönetimi](#10-kullanıcı--personel-yönetimi)
11. [Environment Variables](#11-environment-variables)
12. [Docker ve Deployment](#12-docker-ve-deployment)
13. [Test Altyapısı](#13-test-altyapısı)
14. [CI / Quality Pipeline](#14-ci--quality-pipeline)
15. [MkDocs / GitHub Pages](#15-mkdocs--github-pages)
16. [Güvenlik](#16-güvenlik)
17. [Bakım Kuralları ve Bilinen Kısıtlar](#17-bakım-kuralları-ve-bilinen-kısıtlar)

---

## 1. Amaç ve Kapsam

IQV Dictionary, Türkçe/İngilizce endüstriyel terminoloji sözlüğü ve buna bağlı personel/erişim yönetimi sağlayan bir web uygulamasıdır. Proje iki bağımsız çalışma zamanından oluşur: React tabanlı bir dashboard (`dashboard/`) ve Express tabanlı bir REST API (`backend/`), aralarındaki tek gerçek bağlantı HTTP/JWT'dir.

Kaynak koddan doğrulanan gerçek işlevsel kapsam:

- **Merkezi terim/sözlük yönetimi**: İngilizce terim, Türkçe karşılık, açıklama, grup ve (Endüstriyel grubu için) alt grup alanlarından oluşan sözlük kayıtlarının listelenmesi, aranması, oluşturulması, güncellenmesi ve silinmesi (`backend/src/modules/dictionary`).
- **İki sabit üst grup**: `IQV OS AI` ve `Endüstriyel` — yalnızca Endüstriyel grubunun alt grupları vardır (`backend/src/modules/dictionary/group-normalize.ts`, `dashboard/src/interfaces/models/dictionary.ts`).
- **Kullanıcı/personel yönetimi ("Kişi" ekranı)**: `iqvizyon-users` koleksiyonu üzerinde listeleme, oluşturma, güncelleme, silme; satır-bazlı görünürlük kısıtlaması ve kendi-hesabında yetki yükseltme engeli dahil (`backend/src/modules/people`).
- **Birleşik izin (permission) sistemi**: Kişi/Ayarlar/Dictionary için 10 ayrı izin anahtarı, hem backend hem frontend tarafında aynı sözleşmeyle uygulanır (`backend/src/middleware/auth.ts`, `dashboard/src/utils/permissions.ts`).
- **JWT tabanlı kimlik doğrulama**: `POST /api/v1/auth/login` ile token alma, `GET /api/v1/auth/me` ile oturum doğrulama ("protected page flash" düzeltmesi).
- **Swagger/OpenAPI dokümantasyonu**: Backend-native, gerçek route/controller/validation kodundan üretilmiş `/api-docs` ve `/openapi.json`.
- **MkDocs (Material) dokümantasyon sitesi**: TR/EN, açık/koyu tema, GitHub Pages üzerinde otomatik yayın.
- **Tek komutla kurulum/güncelleme/kaldırma**: Windows (`scripts/windows`) ve Linux (`scripts/linux`) için Docker ve native (PM2) modları destekleyen idempotent script'ler.
- **CI/CD**: GitHub Actions üzerinde iki ayrı workflow (`IQV Dictionary CI`, `IQV Dictionary Docs`) ve puanlı ama strict-gate'li bir kalite raporu.

Bu doküman, IQV Dictionary'ye ait olmayan (kardeş/ilişkili projelere özgü) kavramları içermez; yalnızca bu repodaki gerçek koddan doğrulanabilen davranışlar anlatılır.

**Kaynaklar:**

- `README.md`
- `backend/src/modules/dictionary/group-normalize.ts`
- `backend/src/middleware/auth.ts`
- `dashboard/src/utils/permissions.ts`

---

## 2. Genel Mimari

| Bileşen | Teknoloji | Konum |
|---|---|---|
| Frontend | React 18 + TypeScript + Vite 4 + Ant Design 5 (`antd`, `@ant-design/pro-components`) + Redux Toolkit + redux-persist | `dashboard/` |
| Backend | Node.js + Express 4 + TypeScript (derlenmiş `dist/`) | `backend/` |
| Veritabanı | MongoDB (bu proje tarafından containerize edilmez, dışarıda çalışır) | `backend/.env` → `MONGODB_URI` |
| API Dokümantasyonu | Swagger UI (`swagger-ui-express`) + OpenAPI 3.0.3, backend-native | `backend/docs/openapi.yaml`, `/api-docs`, `/openapi.json` |
| Dokümantasyon Sitesi | MkDocs + Material for MkDocs (TR/EN, `mkdocs-static-i18n`), GitHub Pages | `docs/`, `mkdocs.yml` |
| Reverse Proxy / Statik Sunum (prod) | nginx (Docker modu) veya bağımlılıksız Node statik sunucu (native mod) | `dashboard/nginx.conf`, `scripts/common/static-server.mjs` |
| Process Yöneticisi (native mod) | PM2 (`pm2-windows-startup` / `systemd`) | `scripts/common/ecosystem.config.js` |
| CI/CD | GitHub Actions — `IQV Dictionary CI`, `IQV Dictionary Docs` | `.github/workflows/` |

Frontend ve backend birbirinden tamamen ayrı paket yöneticileri kullanır: backend `npm`, dashboard `pnpm` (`packageManager: pnpm@9.15.9`, `pnpm-lock.yaml` tek kaynak-doğrusu). Geliştirmede Vite dev sunucusu (`5173`), `/api`, `/api-docs`, `/openapi.json`, `/health`, `/list-dictionary`, `/create-dictionary` isteklerini backend'e (`3001`) proxy'ler; production'da tarayıcı, build-time `VITE_API_BASE_URL` üzerinden doğrudan backend'e gider (proxy yoktur).

Kimlik doğrulama stateless JWT'dir — backend'de sunucu tarafında oturum/session store yoktur; "logout" işlemi yalnızca istemci tarafında token'ı temizlemektir (bkz. Bölüm 6).

**Kaynaklar:**

- `README.md`
- `backend/package.json`, `dashboard/package.json`
- `dashboard/vite.config.ts`
- `dashboard/nginx.conf`
- `scripts/common/ecosystem.config.js`

---

## 3. Repository Yapısı

```text
Dictionary/
├── backend/                    # Express + MongoDB API
│   ├── src/
│   │   ├── app.ts               # Express app kurulumu (middleware, router mount sırası)
│   │   ├── server.ts             # Giriş noktası (Mongo bağlantısı + app.listen)
│   │   ├── config/                # env.ts, db.ts
│   │   ├── middleware/            # auth.ts (JWT + izin sistemi), errorHandler.ts
│   │   ├── modules/
│   │   │   ├── auth/               # login, /me
│   │   │   ├── dictionary/         # terim CRUD, grup normalizasyonu
│   │   │   └── people/             # Kişi (kullanıcı) CRUD
│   │   ├── legacy/                 # Node-RED uyumluluk route'ları
│   │   ├── docs/                   # Swagger/OpenAPI mount noktası (swagger.ts)
│   │   ├── utils/                  # ApiError, asyncHandler, regex, objectId
│   │   └── tests/                  # Vitest birim/entegrasyon testleri
│   ├── docs/openapi.yaml           # Tek doğruluk kaynağı OpenAPI spesifikasyonu
│   ├── tests/performance/k6/       # k6 smoke/load test script'leri
│   ├── Dockerfile                  # Geliştirme (hot-reload, docker-compose.yml)
│   └── Dockerfile.prod             # Production (docker-compose.prod.yml)
├── dashboard/                  # React + Ant Design frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/                # Login, AuthLayout
│   │   │   ├── dictionary/          # Dictionary ana ekranı
│   │   │   ├── settings/            # "Ayarlar" — Dictionary terim create/update/delete ekranı
│   │   │   ├── users/               # "Kişi" ekranı (personel yönetimi)
│   │   │   ├── layout/              # ProLayout sarmalayıcı, sidebar, PageContainer
│   │   │   ├── theme/               # Açık/koyu tema sağlayıcısı
│   │   │   └── hooks/               # breakpoint, pwaInstall
│   │   ├── routes/                  # webRoutes, apiRoutes, browserRouter, RequireAuth, RequirePermission
│   │   ├── services/                # authApi, dictionaryApi, peopleApi (axios istemcileri)
│   │   ├── store/                   # Redux store + adminSlice (redux-persist)
│   │   ├── utils/                   # http.tsx (axios instance + interceptor), permissions.ts
│   │   └── interfaces/models/       # TypeScript tip tanımları
│   ├── config.ts                    # Uygulama adı, tema rengi, PWA ayarı
│   ├── Dockerfile                   # Geliştirme (hot-reload)
│   ├── Dockerfile.prod              # Production (nginx ile statik sunum)
│   └── nginx.conf                   # Yalnızca Dockerfile.prod kullanır
├── scripts/
│   ├── windows/                     # install.ps1 / update.ps1 / uninstall.ps1 / lib.psm1
│   ├── linux/                       # install.sh / update.sh / uninstall.sh / lib.sh
│   ├── common/                      # ecosystem.config.js (PM2), static-server.mjs, dev.js
│   └── ci/generate-quality-report.mjs  # CI kalite raporu üretimi
├── docs/                            # MkDocs kaynağı (TR/EN, suffix modu: `.md` / `.en.md`)
├── .github/workflows/                # ci.yml, docs.yml
├── .github/dependabot.yml            # backend + dashboard için aylık npm güncelleme kontrolü
├── docker-compose.yml                # Geliştirme (bind-mount, hot reload)
├── docker-compose.prod.yml           # Production
├── VERSION                           # Tek sürüm kaynak-doğrusu (düz metin, örn. 1.1.0)
├── .env.example                      # Yalnızca docker-compose.prod.yml için (port/build-arg)
├── mkdocs.yml
├── requirements-docs.txt
└── package.json                      # Kök: yalnızca docker/dev kısayolları
```

**Kaynaklar:**

- `README.md` ("Directory Structure")
- Gerçek dizin ağacı (`find` ile doğrulandı, 2026-08-31 itibarıyla)

---

## 4. Frontend Mimarisi

### 4.1 Teknoloji Yığını

React 18 + TypeScript, Vite 4 ile derlenir. UI kütüphanesi Ant Design 5 (`antd`) ve `@ant-design/pro-components` (`ProLayout`, `ProTable`, `PageContainer`); ikonlar `@ant-design/icons` ve (Endüstriyel kartındaki factory ikonu için) `react-icons`. Kurumun kendi bileşen kütüphanesi `@iqvizyonui/react-components` (SearchBox, Input, Select, Textarea, Label, tema token'ları) formlarda ve arama kutusunda kullanılır. Durum yönetimi Redux Toolkit + `redux-persist` (yalnızca `admin` dilimi, `localStorage` anahtarı: `IQV`, sabit — uygulama görünen adından bağımsız). HTTP istemcisi `axios` (`utils/http.tsx`). Bildirimler `sonner` (toast). Yönlendirme `react-router-dom` v6 (`createBrowserRouter`).

### 4.2 Route Tablosu

| Route | Component | Yetki | Açıklama |
|---|---|---|---|
| `/` | `Redirect` | — | Giriş durumuna göre yönlendirme |
| `/login` | `Login` | Genel (auth gerektirmez) | Kullanıcı adı/parola ile giriş |
| `/dashboard` | — | `RequireAuth` | `/dictionary`'ye `Navigate` (eski şablon sayfası kaldırıldı) |
| `/dictionary` | `Dictionary` | `RequireAuth` + `RequirePermission('dictionary.read')` | Sözlük ana ekranı |
| `/settings` | `Settings` | `RequireAuth` + `RequirePermission('settings.read')` | Terim oluşturma/güncelleme/silme ekranı ("Ayarlar") |
| `/users` | `Users` | `RequireAuth` + `RequirePermission('users.read')` | "Kişi" (personel) ekranı |
| `/dictonary` (yanlış yazım) | — | `RequireAuth` | `/dictionary`'ye `Navigate` (geriye dönük uyumluluk) |
| `*` | `NotFoundPage` | — | 404 |

Sayfa bileşenleri (`Users`, `Dictionary`, `Settings`) `@loadable/component` ile lazy-load edilir; yüklenirken `ProgressBar` gösterilir.

**Route guard katmanları (iki ayrı, birbirini tamamlayan mekanizma):**

1. `RequireAuth` (`routes/requireAuth.tsx`): Redux'taki `admin.token` yalnızca *varlığına* bakmaz — token varsa gerçek backend doğrulaması (`GET /api/v1/auth/me`) tamamlanmadan korumalı içerik render edilmez (`status: 'checking' | 'authenticated' | 'unauthenticated'`). 401 dönerse oturum tamamen temizlenir; ağ hatası/5xx durumunda mevcut oturuma güvenilmeye devam edilir (kullanıcı sonsuz login döngüsüne düşmesin diye). Bu, önceki "protected page flash" hatasının (localStorage'daki geçersiz bir token'ın anlık olarak sayfayı göstermesi) düzeltmesidir.
2. `RequirePermission` (`routes/requirePermission.tsx`): `RequireAuth`'un İÇİNDE, yani kimliği doğrulanmış bir kullanıcı için ikinci bir sayfa-seviyesi yetki kontrolü yapar. `dashboard/src/utils/permissions.ts`'teki `resolvePermissions` ile backend'deki (`middleware/auth.ts`) aynı `PermissionKey` sözleşmesini paylaşır. İzin yoksa `AccessDeniedPage` (antd `Result status="403"`) gösterilir. **Asıl güvenlik katmanı her zaman backend'dedir** — bu yalnızca yetkisiz bir kullanıcıya tıklanabilir bir sayfa göstermeme kolaylığıdır.

### 4.3 Auth State ve API İstemcisi

- `store/slices/adminSlice.tsx`: `login`/`logout` reducer'ları, `AdminState = Admin | null`.
- `utils/http.tsx`: paylaşılan `axios` instance'ı (`http`). Request interceptor Redux'tan token okuyup `Authorization: Bearer <token>` ekler; response interceptor `401` aldığında otomatik `logout()` dispatch eder. Login ekranı, henüz token olmadığı için ayrı bir `defaultHttp` (interceptor'sız) instance kullanır.
- `services/authApi.ts`, `services/dictionaryApi.ts`, `services/peopleApi.ts`: tüm HTTP çağrıları bu servisler üzerinden yapılır; sayfa bileşenlerinde doğrudan `fetch`/`axios` çağrısı yoktur.
- `routes/api.tsx`: gerçek backend endpoint URL'lerinin tek kaynağı (`apiRoutes`).

### 4.4 Dictionary ve Settings Ekranları

`components/dictionary/index.tsx` (ana Dictionary ekranı — istatistik kartları, arama, grup/alt grup filtreleme, salt-okunur tablo) ve `components/settings/index.tsx` ("Ayarlar" ekranı — gerçek terim oluşturma/güncelleme/silme formu) ayrıntılı olarak Bölüm 8'de anlatılmaktadır.

### 4.5 Kullanıcı/Personel Ekranı

`components/users/index.tsx` (liste, arama, "Yeni Personel" aksiyonu, satır bazlı düzenle/sil) ve `components/users/PersonEditModal.tsx` (create/edit formu + "Yetkileri Düzenle" alt-modalı) Bölüm 10'da anlatılmaktadır.

### 4.6 Layout, Sidebar, Tema

`components/layout/index.tsx`, `@ant-design/pro-components`'in `ProLayout`'unu sarmalar. Sidebar her zaman daraltılmış (`collapsed: true`) tutulur; genişleme, kütüphanenin kendi push mekanizması yerine ayrı bir `position: fixed` overlay panel + backdrop ile yapılır (`expanded` state'i). Sidebar öğeleri (`components/layout/sidebar.tsx`): **Dictionary** (`BookOutlined`), **Ayarlar** (`SettingOutlined`), **Kişi** (`UserOutlined`) — her biri ilgili gerçek izne göre (`dictionary.read`/`settings.read`/`users.read`) görünür/gizlenir (`visibleSidebar` filtresi, yalnızca görünüm kolaylığı — asıl kontrol route guard'ları ve backend'dedir).

Açık/koyu tema `components/theme/AppTheme.tsx` (`AppThemeProvider`) ile tek noktadan yönetilir: tercih `localStorage['iqv-theme-mode']` (`'dark' | 'light'`) içinde tutulur, `<html data-theme-mode>` özniteliği ayarlanır, antd `ConfigProvider`'ın `algorithm`'i (`defaultAlgorithm`/`darkAlgorithm`) buna göre değişir — böylece tüm antd bileşenleri otomatik yeniden renklenir. Header'daki güneş/ay ikon butonu (`RiSunLine`/`RiMoonLine`, `react-icons/ri`) bu tercihi değiştirir. Sistem/OS tercihine bakan bir mantık yoktur; ilk ziyarette açık tema varsayılır.

Header'daki diğer aksiyonlar: tam ekran aç/kapat (gerçek tarayıcı Fullscreen API'si) ve kullanıcı menüsü (ad/rol + "Çıkış Yap"). "Çıkış Yap" JWT stateless olduğu için yalnızca istemci tarafında `logout()` dispatch eder — sunucuya çağrı yapılmaz.

### 4.7 Responsive Davranış

Proje iki paylaşılan breakpoint değeri kullanır (kaynak koddan doğrulandı): varsayılan mobil eşiği `768px` (`components/hooks/breakpoint.tsx`, `useBreakpoint()`), masaüstü/tablet ayrımı için `1100px` (sidebar overlay tetikleyicisinde ve Kişi ekranındaki `PEOPLE_DESKTOP_MIN_WIDTH`). `useBreakpoint` hook'u `resize`, `orientationchange` ve `pageshow` olaylarını dinler. Dictionary istatistik kartları antd `Row`/`Col` (`xl={8} lg={8} md={8} sm={24} xs={24}`) ile; Endüstriyel alt grup kartları Tailwind CSS grid sınıflarıyla (`grid-cols-2 md:grid-cols-4 lg:grid-cols-8`) duyarlı hale getirilmiştir.

**Kaynaklar:**

- `dashboard/src/routes/web.tsx`, `dashboard/src/routes/browserRouter.tsx`
- `dashboard/src/routes/requireAuth.tsx`, `dashboard/src/routes/requirePermission.tsx`
- `dashboard/src/utils/http.tsx`, `dashboard/src/utils/permissions.ts`
- `dashboard/src/components/layout/index.tsx`, `dashboard/src/components/layout/sidebar.tsx`
- `dashboard/src/components/theme/AppTheme.tsx`
- `dashboard/src/components/hooks/breakpoint.tsx`

---

## 5. Backend Mimarisi

Backend, Express üzerinde modüler bir yapı izler: `auth`, `dictionary`, `people` modüllerinin her biri kendi `*.controller.ts` / `*.service.ts` / `*.repository.mongo.ts` / `*.routes.ts` / `*.types.ts` / `*.validation.ts` dosyalarına sahiptir (dictionary modülünde ayrıca `group-normalize.ts`). Katmanlar arası sorumluluk ayrımı:

- **routes**: HTTP method + path + middleware zinciri (`authenticate` → `requirePermission`/`requireAnyPermission` → controller). Backend'deki tek gerçek yetkilendirme noktası burasıdır.
- **controller**: HTTP request/response'u işler; body/query'yi validation fonksiyonlarına verir, actor kimliğini (`req.user._id`, JWT'den — asla request body'den) service'e geçirir.
- **service**: İş kuralları (örn. Dictionary için grup normalizasyonu + duplicate kontrolü, People için kendi-hesabında yetki yükseltme engeli).
- **repository (`*.repository.mongo.ts`)**: MongoDB driver ile doğrudan etkileşim; Mongo'nun `ObjectId` tipini yalnızca bu katmanda tutar, dışarıya her zaman hex string `_id` döner.
- **validation**: Request body/query'nin allowlist tabanlı, alan-bazlı doğrulanması; bilinmeyen/istenmeyen alanlar (`created_by`, `password` gibi client'ın göndermeye çalışabileceği alanlar) burada zaten okunmaz.

### 5.1 Uygulama Kurulumu (`src/app.ts`)

`createApp(deps)` fonksiyonu Express app'i şu sırayla kurar:

1. `helmet()` — varsayılan Content-Security-Policy'den yalnızca `upgrade-insecure-requests` direktifi çıkarılmıştır (LAN IP üzerinden düz HTTP erişiminde Swagger UI'nin kendi statik varlıklarının bloklanmasını önlemek için; CSP'nin geri kalanı değişmeden korunur).
2. `cors()` — `CORS_ORIGIN` virgülle ayrılmış çoklu origin destekler; tek eleman `'*'` ise dizi yerine düz `'*'` string'i verilir (aksi halde `cors` kütüphanesi bunu bir whitelist gibi yorumlayıp tüm istekleri bloklardı).
3. `express.json({ limit: '1mb' })`.
4. `/api` altına genel rate-limit (`express-rate-limit`, 60 saniyede 300 istek).
5. Router mount sırası: `/api/v1/auth`, `/api/v1/users`, `/list-dictionary` + `/create-dictionary` için ayrı bir rate-limit, `GET /health`, `/api/v1/dictionary`, legacy Node-RED router'ı, Swagger/OpenAPI router'ı (`createDocsRouter()`, JWT middleware'inin **dışında** — herkese açık).
6. `notFoundHandler` + `errorHandler` (her zaman en sonda mount edilir).

### 5.2 MongoDB Bağlantısı (`src/config/db.ts`)

Process başına tek paylaşımlı `MongoClient`/connection pool (`maxPoolSize: 20`). `connectMongo()` idempotenttir (zaten bağlıysa mevcut `Db` nesnesini döner). `SIGINT`/`SIGTERM` üzerinde temiz kapatma (`closeMongo()` + `process.exit(0)`).

### 5.3 Merkezi Hata Yönetimi

`ApiError` sınıfı (`utils/apiError.ts`) `badRequest` (400), `unauthorized` (401), `forbidden` (403), `notFound` (404), `conflict` (409), `unprocessable` (422) için statik yardımcı metodlar sunar. `middleware/errorHandler.ts`, `ApiError` örneklerini `{ success: false, message, errors? }` biçiminde döner; tanımlanmamış diğer hatalar sunucu tarafında loglanır ve istemciye ham MongoDB/driver hata detayı **asla sızdırılmadan** genel bir 500 mesajıyla döner. `asyncHandler` (`utils/asyncHandler.ts`) her async route handler'ı sarmalar, reddedilen promise'lerin process'i çökertmek yerine `next(error)` ile merkezi handler'a ulaşmasını sağlar.

### 5.4 Legacy Uyumluluk Katmanı

`src/legacy/legacy.routes.ts`, eski Node-RED entegrasyonu için tutulan `POST /list-dictionary` ve `POST /create-dictionary` uçlarını tanımlar. İkisi de `/api/v1/dictionary`'nin kullandığı **aynı** `DictionaryService`'e delege eder — ikinci bir iş mantığı implementasyonu yoktur, yalnızca JWT ile korunan bir uyumluluk yüzeyidir. Yeni entegrasyonlar `/api/v1/dictionary` kullanmalıdır.

**Kaynaklar:**

- `backend/src/app.ts`
- `backend/src/server.ts`
- `backend/src/config/db.ts`, `backend/src/config/env.ts`
- `backend/src/middleware/errorHandler.ts`, `backend/src/utils/apiError.ts`, `backend/src/utils/asyncHandler.ts`
- `backend/src/legacy/legacy.routes.ts`

---

## 6. Kimlik Doğrulama ve Yetkilendirme

**Authentication (kimlik doğrulama) ≠ Authorization (yetkilendirme)** — bu proje ikisini açıkça ayrı iki katman olarak uygular.

### 6.1 Authentication — JWT

- `POST /api/v1/auth/login` (`backend/src/modules/auth`): kullanıcı adı/parola `iqvizyon-users` koleksiyonunda (`AuthService.login`) doğrulanır; parola karşılaştırması `bcryptjs` (`bcrypt.compare`) ile yapılır. Hesap `status !== 'active'` ise reddedilir. Başarılı girişte `jsonwebtoken` ile imzalanmış bir JWT döner (`_id`, `username`, `role`, `permissions`, `company_id`, `organization_id` payload'ı; `JWT_EXPIRES_IN`, varsayılan `12h`).
- `GET /api/v1/auth/me`: "protected page flash" düzeltmesi için eklenmiştir — mevcut token'ın imza/süre doğrulamasının ötesinde, kullanıcının veritabanında hâlâ var olup olmadığını ve `status === 'active'` olup olmadığını **her sayfa yüklemesinde yeniden** kontrol eder. Böylece token teknik olarak hâlâ geçerli olsa bile, sonradan silinen/pasife alınan bir kullanıcının oturumu bir sonraki doğrulamada gerçekten reddedilir.
- `createAuthMiddleware(secret)` (`middleware/auth.ts`): `Authorization: Bearer <token>` başlığını okur, `jwt.verify` ile imza ve süre doğrular, geçerliyse `req.user`'a decode edilmiş payload'ı atar; geçersiz/eksik/süresi dolmuş token için 401 döner.
- **Tek paylaşımlı `JWT_SECRET`**: Login imzalama ile Dictionary/People/legacy dahil her modülün doğrulaması aynı secret'ı kullanır — modül bazlı ayrı secret yoktur.
- Backend'de sunucu tarafı oturum (session store) yoktur — JWT stateless'tır; "logout" yalnızca istemci tarafında token'ın atılmasıdır.

### 6.2 Authorization — Birleşik İzin (Permission) Sistemi

Backend (`middleware/auth.ts`) ve frontend (`utils/permissions.ts`), **birebir aynı** 10 izin anahtarını (`PermissionKey`) paylaşır:

```text
users.read, users.create, users.update, users.delete,
settings.read, settings.update,
dictionary.read, dictionary.create, dictionary.update, dictionary.delete
```

**Çözümleme sırası** (her iki tarafta da aynı): önce JWT/kullanıcı kaydındaki **açık** `permissions` dizisi kontrol edilir; bu dizi doluysa doğrudan kullanılır. Boşsa/tanımsızsa role dayalı varsayılana düşülür:

| Rol | İzin |
|---|---|
| `superadmin`, `companyadmin`, `organizationadmin`, `admin` | Tüm izinler (`ALL_PERMISSIONS`) |
| `user` | Varsayılan olarak **hiçbir** izin yok — yetki yalnızca açık `permissions` girişiyle verilebilir |
| Tanınmayan/eksik rol | Güvenli varsayılan: hiçbir izin yok |

Route seviyesinde uygulama: `requirePermission(key)` tek bir izni zorunlu kılar; `requireAnyPermission([key1, key2])` verilenlerden en az birini yeterli sayar (yalnızca Ayarlar ekranının, Dictionary'nin paylaşılan `GET /` ve `POST /` uçlarına `settings.read`/`settings.update` üzerinden ikinci bir gerçek giriş yolu tanımlaması için kullanılır — Ayarlar'a özel uydurma bir backend yüzeyi açılmamıştır, aynı fiziksel endpoint'e ikinci bir gerçek erişim koşuludur).

**Frontend tarafı yalnızca bir görünüm kolaylığıdır**: `RequirePermission` route guard'ı ve sidebar filtrelemesi (`visibleSidebar`), yetkisiz bir kullanıcıya tıklanabilir bir menü/sayfa göstermemek içindir. Gerçek, sahtelenemez yetkilendirme kontrolü her zaman backend route middleware'indedir.

### 6.3 Ek Güvenlik Kuralları (Permission'ın Ötesinde)

Bunlar `PermissionKey` sisteminin **yerine geçmez**, ona **ek** olarak uygulanan, satır-bazlı (row-level) kısıtlamalardır:

- **`isFullPeopleListRole` (satır-bazlı görünürlük)**: `users.read` iznine sahip olsa bile, rolü `user` (veya tanınmayan herhangi bir rol) olan bir hesap, Kişi listesinde **yalnızca kendi kaydını** görür. Yönetici-katmanı roller (`superadmin`/`companyadmin`/`organizationadmin`/`admin`) tam listeyi görmeye devam eder. Kısıtlama, `req.user._id` (JWT'den, sahtelenemez) ile sorgunun `scopeToUserId`'ye scope'lanmasıyla uygulanır (`people.controller.ts` → `people.repository.mongo.ts`).
- **`isSelfPrivilegeEscalationRestricted` (kendi-hesabında yetki yükseltme engeli)**: Rolü `user` (veya tanınmayan) olan bir hesap, **kendi kaydını** düzenlerken kendi rolünü, durumunu (Aktif/Pasif) veya erişim yetkilerini (permissions) değiştiremez. Yalnızca eski değerden gerçekten farklı bir değer istenirse devreye girer (no-op istekler engellenmez); admin-tier roller bu kısıtlamaya tabi değildir (`people.service.ts` → `update`).

### 6.4 Public / Protected Endpoint Ayrımı

- **Kimlik doğrulama gerektirmeyen (public)**: `POST /api/v1/auth/login`, `GET /health`, `/api-docs` ve `/openapi.json` (Swagger UI'nin kendisi de dahil, kasıtlı olarak JWT middleware'inin dışındadır).
- **JWT zorunlu**: Diğer tüm endpoint'ler (`GET /api/v1/auth/me` dahil).
- JWT doğrulandıktan sonra, yukarıda anlatılan uygulama-içi izin sistemi ikinci bir yetki katmanı olarak devreye girer.

**Kaynaklar:**

- `backend/src/middleware/auth.ts`
- `backend/src/modules/auth/auth.service.ts`, `backend/src/modules/auth/auth.routes.ts`, `backend/src/modules/auth/auth.controller.ts`
- `backend/src/modules/people/people.service.ts`, `backend/src/modules/people/people.controller.ts`
- `dashboard/src/utils/permissions.ts`
- `dashboard/src/routes/requireAuth.tsx`, `dashboard/src/routes/requirePermission.tsx`
- `backend/docs/openapi.yaml`

---

## 7. Veri Modelleri

Backend tek bir MongoDB veritabanına (`MONGODB_DB`, varsayılan `iqvizyon`) bağlanır ve iki koleksiyon kullanır (isimler `backend/.env.example`'dan doğrulanmıştır):

### 7.1 `iqvizyon-users` (varsayılan koleksiyon adı; `MONGODB_USERS_COLLECTION`)

Hem `auth` modülü (giriş) hem `people` modülü (Kişi ekranı listeleme/yönetim) **aynı** koleksiyonu okur — kasıtlı olarak ayrı tutulan iki modül: `auth` yalnızca kullanıcı adına göre tek kayıt arar (giriş için), `people` tam CRUD + listeleme sağlar.

Gerçek alanlar (`auth.types.ts` `UserRecord`, `people.types.ts` `PersonRecord`, `people.repository.mongo.ts` `PersonDocument`): `_id`, `username`, `password` (bcrypt hash — **API yanıtına asla dahil edilmez**, DB-projeksiyon seviyesinde de hariç tutulur: `password`/`password_hash`/`hash`/`salt`), `full_name`, `email`, `phone`, `telegram_id`, `role`, `status`, `permissions` (string dizisi), `company_id`, `organization_id`, `company_name`, `created_at`/`created_by`, `updated_at`/`updated_by`. Rol/durum/izin değişikliklerinde aynı değerler ayrıca `user_dictionary.{role,status,permissions}` alt belgesine de ($set ile, tekil dotted-path üzerinden) yansıtılır — mevcut şemaya uyumlu bir konvansiyon; bu proje `user_dictionary` alanını hiçbir yerde okumaz, yalnızca yazar.

### 7.2 `iqvizyon-dictionary` (varsayılan koleksiyon adı; `MONGODB_DICTIONARY_COLLECTION`)

Gerçek alanlar (`dictionary.types.ts` `DictionaryRecord`, `dictionary.repository.mongo.ts` `DictionaryDocument`): `_id`, `english_term`, `turkish_term`, `description`, `group`, `subgroup` (opsiyonel — yalnızca Endüstriyel grubunda anlamlıdır), `created_by_id`/`updated_by_id` (BSON `ObjectId`, JWT'deki actor `_id`'den türetilir — geçersiz/eksikse hiç yazılmaz, sahte değer üretilmez), `created_at`/`updated_at`.

Index'ler (`ensureDictionaryIndexes`, uygulama açılışında çalışır, yıkıcı olmayan): `{ group: 1 }`, `{ group: 1, subgroup: 1 }`, `{ english_term: 1 }` — yalnızca performans amaçlı, **unique index yoktur**; duplicate kuralı gruba göre farklılaştığı için (bkz. Bölüm 8) servis katmanında uygulanır.

### 7.3 Doğrulanamayan / Kaldırılmış Sistemler

Backend `coverage/` klasörü altında `src/modules/audit` için eski bir kapsam raporu kalıntısı bulunmaktadır; ancak `src/modules/` içinde **gerçek bir `audit` modülü yoktur** — bu, artık mevcut olmayan bir eski özelliğin kapsam raporu artığıdır, aktif bir sistem değildir. Benzer şekilde `iqvizyon-dictionary-logs` adında ayrı bir log koleksiyonu bu projede **hiçbir yerde** aktif olarak okunmaz/yazılmaz; böyle bir sistem mevcut özellikmiş gibi burada anlatılmamaktadır.

**Kaynaklar:**

- `backend/.env.example`
- `backend/src/modules/auth/auth.types.ts`
- `backend/src/modules/people/people.types.ts`, `backend/src/modules/people/people.repository.mongo.ts`
- `backend/src/modules/dictionary/dictionary.types.ts`, `backend/src/modules/dictionary/dictionary.repository.mongo.ts`

---

## 8. Dictionary Domain Yapısı

### 8.1 Terim (Term)

Bir Dictionary kaydı ("terim") beş içerik alanından oluşur: `english_term`, `turkish_term`, `description`, `group`, `subgroup` (opsiyonel). Validation (`dictionary.validation.ts`): `english_term`/`turkish_term` en fazla 200 karakter, `description` en fazla 2000 karakter, `group` en fazla 100 karakter, `subgroup` en fazla 100 karakter; `english_term`/`turkish_term`/`description`/`group` create'te zorunludur.

### 8.2 Group ve Subgroup

Yalnızca iki kanonik üst grup vardır (`group-normalize.ts`): **`IQV OS AI`** ve **`Endüstriyel`**. `IQV OS AI` grubunun alt grup kavramı **yoktur** (`subgroup` bu grup için her zaman temizlenir/`undefined` bırakılır — hem create hem update'te, hem backend servis katmanında hem frontend formunda). `Endüstriyel` grubunun sabit 8 alt grubu vardır (hem `dashboard/src/components/dictionary/index.tsx` hem `dashboard/src/components/settings/index.tsx`'te birebir aynı, kullanıcı tarafından onaylanmış liste):

1. Temel Makine, Proses ve Sensör Terimi
2. Üretim
3. Bakım
4. Kalite
5. Veri, Yapay Zekâ ve Analitik
6. Yazılım, Sistem ve Siber Güvenlik
7. Endüstriyel Haberleşme ve Otomasyon
8. Enerji ve Sürdürülebilirlik

Bu liste Ayarlar ekranında **sabit/statik** olarak tanımlıdır — `GET /api/v1/dictionary/subgroups` (canlı DB'deki distinct değerler) kullanılmaz, çünkü izin/veri durumuna bağlı olarak dropdown'un boş görünmesine yol açabiliyordu (kaynak kod yorumunda kök neden olarak belgelenmiştir).

### 8.3 Grup Normalizasyonu (`group-normalize.ts`)

Eski/legacy kayıtlarda `group` alanı kanonik yazımdan farklı varyantlarla saklanmış olabilir (örn. `"Industrial"`, `"Endustriyel"`, `"iqv-os-ai"`, `"IQVOSAI"`). `normalizeGroupKey(raw)` bu değeri Türkçe diakritikleri sadeleştirip küçük harfe çevirerek (`stripDiacritics` + `simplify`) `'IQV_OS_AI' | 'INDUSTRIAL' | 'OTHER'` anahtarlarından birine eşler. Bu normalizasyon **yalnızca okuma-tarafı** (filtreleme, duplicate eşleştirme) içindir — saklanan veriyi hiçbir zaman değiştirmez. Yeni/güncellenen kayıtlar için `canonicalizeGroupForStorage(raw)` tanınan varyantları kanonik yazıma çevirir (tanınmayan bir grup adı **uydurulmaz**, olduğu gibi trim'lenerek bırakılır — yeni grup türlerine açık bir tasarım). `groupVariantPatternSource` ise legacy verideki tüm yazım varyantlarını yakalayan bir regex kaynağı üretir; bu, `list`/`findDuplicate`/`stats` sorgularında case-insensitive bir `$regex` filtresi olarak kullanılır.

### 8.4 Arama (Search)

`GET /api/v1/dictionary` üzerindeki `search` parametresi, Türkçe karaktere duyarlı, büyük/küçük harf duyarsız bir regex ile (`utils/regex.ts` → `buildSearchRegex`/`buildTurkishInsensitivePattern`) `english_term`, `turkish_term`, `description`, `group`, `subgroup` alanlarının **tümünde** OR mantığıyla arar. Regex metakarakterleri önce escape edilir (ReDoS/regex-injection önleme); Türkçe harfler (İ/I/ı/ç/ğ/ö/ş/ü ve büyük halleri) açık karakter sınıflarına genişletilir, çünkü düz JS/Mongo case-insensitive regex bunları doğru katlamaz.

### 8.5 Grup / Alt Grup Filtreleme (UI)

Dictionary ana ekranındaki üç istatistik kartı (Toplam / Endüstriyel / IQV OS AI) tıklanabilir filtre görevi görür (`handleCardSelect`): bir karta tıklamak `activeGroup`'u o gruba ayarlar ve tabloyu (`ProTable`) yeniden yükler; **aynı karta tekrar tıklamak** filtreyi kaldırmaz — `handleCardSelect(undefined)` yalnızca "Toplam" kartına tıklandığında çağrılır (Toplam kartı = filtre yok). Endüstriyel kartı seçiliyken 8 alt grup kartı görünür hale gelir; bir alt grup kartına tıklamak (`handleSubgroupSelect`) o alt gruba filtreler, **aynı alt grup kartına tekrar tıklamak filtreyi kaldırır** (`activeSubgroup === subgroup ? undefined : subgroup` üçlü koşulu — kaynak koddan doğrulanmıştır, kart bazında farklı davranan iki ayrı tıklama mantığıdır).

### 8.6 Duplicate (Yinelenen Kayıt) Kontrolü

`DictionaryService.create`/`update`, kaydetmeden önce `findDuplicate` çağırır. Kural gruba göre farklılaşır:

- **`IQV OS AI`**: Aynı grup + aynı `english_term` (case/Türkçe-duyarsız) varsa duplicate sayılır — `subgroup` bu grup için hiç değerlendirilmez.
- **`Endüstriyel`**: Aynı grup + aynı `english_term` + aynı `subgroup` (Türkçe-duyarlı karşılaştırma, `turkishLower`) varsa duplicate sayılır — farklı alt gruplarda aynı İngilizce terim tekrar kaydedilebilir.

Duplicate tespit edilirse `409 Conflict` ile Türkçe, gruba/alt gruba göre biçimlendirilmiş bir hata mesajı döner.

### 8.7 Create/Update Validasyonu ve Audit Alanları

`validateCreatePayload`/`validateUpdatePayload` (`dictionary.validation.ts`) allowlist tabanlıdır — client'ın göndermeye çalışabileceği `created_by_id`/`updated_by_id`/`created_at`/`updated_at` gibi alanlar **hiç okunmaz**. Bu dört alan yalnızca backend tarafından, gerçek JWT'deki `req.user._id` (`actorId`) üzerinden set edilir: `create()` hem `created_by_id` hem `updated_by_id`'yi aynı actor'a yazar; `update()` yalnızca `updated_by_id`'yi (ve `updated_at`'i) yeniler, `created_by_id`/`created_at` bir daha asla değişmez. `actorId` geçerli bir `ObjectId`'ye çevrilemiyorsa (örn. eski/test token senaryosu) bu alanlar hiç yazılmaz — sahte bir değer uydurulmaz.

**Kaynaklar:**

- `backend/src/modules/dictionary/dictionary.types.ts`
- `backend/src/modules/dictionary/dictionary.service.ts`
- `backend/src/modules/dictionary/dictionary.validation.ts`
- `backend/src/modules/dictionary/dictionary.repository.mongo.ts`
- `backend/src/modules/dictionary/group-normalize.ts`
- `backend/src/utils/regex.ts`
- `dashboard/src/components/dictionary/index.tsx`
- `dashboard/src/components/settings/index.tsx`
- `dashboard/src/interfaces/models/dictionary.ts`

---

## 9. API Endpointleri

Kaynak: `backend/docs/openapi.yaml` (tek doğruluk kaynağı OpenAPI 3.0.3 spesifikasyonu, gerçek route/controller/validation kodundan çıkarılmıştır) ve ilgili `*.routes.ts` dosyaları. Global güvenlik şeması `bearerAuth` (JWT); yalnızca `POST /api/v1/auth/login` ve `GET /health` açıkça `security: []` ile public'tir.

Sınıflandırma (`x-iqv-classification`): **INTERNAL** (uygulamanın kendi iş operasyonları — Dictionary + Kişi CRUD'u), **EXTERNAL** (dış sistemler için — yalnızca legacy Node-RED uçları), **SYSTEM** (kimlik doğrulama + sağlık kontrolü).

### Authentication

| Method | Endpoint | Auth | Permission | Açıklama |
|---|---|---|---|---|
| POST | `/api/v1/auth/login` | Yok (public) | — | Kullanıcı adı/parola ile giriş, JWT döner |
| GET | `/api/v1/auth/me` | JWT | — (yalnızca geçerli oturum) | Token'ı ve kullanıcının hâlâ aktif olduğunu doğrular |

### Dictionary

| Method | Endpoint | Auth | Permission | Açıklama |
|---|---|---|---|---|
| GET | `/api/v1/dictionary` | JWT | `dictionary.read` VEYA `settings.read` | Listeler (sayfalama, arama, grup/alt grup filtresi) — Ayarlar ekranı da kullanır |
| POST | `/api/v1/dictionary` | JWT | `dictionary.create` VEYA `settings.update` | Yeni terim oluşturur — Ayarlar ekranı da kullanır |
| GET | `/api/v1/dictionary/stats` | JWT | `dictionary.read` | Toplam/IQV OS AI/Endüstriyel sayaçları + alt grup dağılımı |
| GET | `/api/v1/dictionary/subgroups` | JWT | `dictionary.read` VEYA `settings.read` | Bir gruba ait distinct alt grupları döner |
| GET | `/api/v1/dictionary/{id}` | JWT | `dictionary.read` | Tek kayıt getirir |
| PUT | `/api/v1/dictionary/{id}` | JWT | `dictionary.update` | Kaydı günceller (tam) |
| PATCH | `/api/v1/dictionary/{id}` | JWT | `dictionary.update` | Kaydı günceller (kısmi) |
| DELETE | `/api/v1/dictionary/{id}` | JWT | `dictionary.delete` | Kaydı siler |

### People (Kişi) — gerçek route öneki `/api/v1/users`

| Method | Endpoint | Auth | Permission | Açıklama |
|---|---|---|---|---|
| GET | `/api/v1/users` | JWT | `users.read` | Listeler (`user` rolü yalnızca kendi kaydını görür — Bölüm 6.3) |
| POST | `/api/v1/users` | JWT | `users.create` | Yeni personel oluşturur |
| PUT | `/api/v1/users/{id}` | JWT | `users.update` | Günceller (tam) |
| PATCH | `/api/v1/users/{id}` | JWT | `users.update` | Günceller (kısmi) |
| DELETE | `/api/v1/users/{id}` | JWT | `users.delete` | Siler (fiziksel silme — soft-delete yoktur) |

### System / Health

| Method | Endpoint | Auth | Permission | Açıklama |
|---|---|---|---|---|
| GET | `/health` | Yok (public) | — | `{"success":true,"data":{"status":"ok"}}` |

### Legacy (Node-RED uyumluluk — EXTERNAL)

| Method | Endpoint | Auth | Permission | Açıklama |
|---|---|---|---|---|
| POST | `/list-dictionary` | JWT | — (yalnızca kimlik doğrulama; `DictionaryService.list` aynen kullanılır) | Terim listeleme, eski Node-RED sözleşmesiyle |
| POST | `/create-dictionary` | JWT | — (yalnızca kimlik doğrulama) | Terim oluşturma, eski Node-RED sözleşmesiyle |

### Swagger / OpenAPI

Backend-native, `swagger-ui-express` ile servis edilir; JWT middleware'inin **dışındadır** (herkese açık, Swagger UI'nin kendisinin açık olması gerektiği gibi):

- `GET /api-docs` (trailing-slash'siz istek `/api-docs/`'e redirect edilir — swagger-ui-express'in ürettiği göreceli asset yollarının doğru çözülmesi için) — TOTAL/INTERNAL/EXTERNAL/SYSTEM + domain (Health/Auth/Dictionary/People) iki seviyeli gruplamasıyla.
- `GET /openapi.json` — ham OpenAPI JSON, her zaman gerçek JSON döner (asla HTML değil).

**Kaynaklar:**

- `backend/docs/openapi.yaml`
- `backend/src/modules/auth/auth.routes.ts`
- `backend/src/modules/dictionary/dictionary.routes.ts`
- `backend/src/modules/people/people.routes.ts`
- `backend/src/legacy/legacy.routes.ts`
- `backend/src/docs/swagger.ts`
- `backend/src/app.ts`

---

## 10. Kullanıcı / Personel Yönetimi

### 10.1 Backend Davranışı

`PeopleService`/`MongoPeopleRepository` (`backend/src/modules/people`):

- **Listeleme**: Arama (`username`/`full_name`/`email`/`company_name` üzerinde regex OR), sayfalama; satır-bazlı kısıtlama (Bölüm 6.3) `scopeToUserId` ile uygulanır — geçersiz/eksik bir scope değeri **hiçbir zaman** tam listeye "düşmez", güvenli varsayılan boş sonuçtur.
- **Oluşturma**: Zorunlu alanlar `username`, `password`, `full_name`, `email` (Platform'un gerçek create-form kuralıyla birebir aynı — minimum parola karakter sayısı kuralı yoktur, tek karakterlik bir şifre bile geçerlidir). `role` gönderilmezse `'user'`, `status` gönderilmezse `'active'`, `permissions` gönderilmezse boş dizi varsayılır. Kullanıcı adı benzersizliği (case-insensitive) kontrol edilir.
- **Güncelleme**: Yalnızca gönderilen alanlar değişir (`undefined` = dokunulmaz). `password` gönderilirse boş olamaz (boş = "değiştirme" niyeti, bu niyet alanı formdan tamamen çıkarmakla ifade edilir). Kullanıcı adı değişikliğinde yine benzersizlik kontrolü yapılır. Kendi-hesabında yetki yükseltme engeli (Bölüm 6.3) burada uygulanır.
- **Silme**: Fiziksel `deleteOne` — projede soft-delete/`is_deleted`/`deleted_at` konvansiyonu hiçbir yerde yoktur, bu yüzden Kişi silme de mevcut tek emsali (Dictionary'nin fiziksel silmesi) izler.
- **Parola**: `bcryptjs`, salt-round 10 (login'deki `bcrypt.compare` ile uyumlu). Parola hiçbir zaman API yanıtına dahil edilmez; DB projeksiyonu seviyesinde de hariç tutulur.

### 10.2 Frontend — "Kişi" Ekranı (`components/users/index.tsx`)

Tablo kolonları: No (sıra), Ad Soyad, E-posta, Rol, Durum, İşlem (Düzenle/Sil ikon butonları — sırasıyla `users.update`/`users.delete` iznine göre gizlenir/gösterilir). `email` ve `status` kolonları yalnızca masaüstünde (`PEOPLE_DESKTOP_MIN_WIDTH = 1100px` üzerinde) gösterilir. Arama kutusu üstte; sağ altta `users.create` iznine sahip kullanıcılar için 48×48 yüzen bir "Yeni Personel" aksiyon butonu (`FormOutlined` ikonu) bulunur — hem oluşturma hem düzenleme **aynı** `PersonEditModal` bileşenini kullanır (`mode="create" | "edit"` ile ayrışır).

### 10.3 `PersonEditModal.tsx` — Form Alanları

Ana form: Kullanıcı Adı, Şifre (yalnızca create modunda zorunlu; edit modunda boş bırakılırsa mevcut parola korunur), Ad Soyad, E-posta, Telefon, Telegram ID, Firma, **Rol** (`ROLE_OPTIONS`: yalnızca `admin` / `Kullanıcı` — iki seçenek; backend daha geniş bir rol kümesini `superadmin`/`companyadmin`/`organizationadmin` olarak da destekler ama bu formda seçilebilir değildir), **Durum** (Aktif/Pasif switch — backend'deki `active`/`passive` değerlerine map edilir).

Ayrı bir alt-modal olan **"Yetkileri Düzenle"**, üç bölüm halinde (`PERMISSION_SECTIONS`, sıra: Dictionary → Ayarlar → Kişi) 10 izin anahtarının tamamını checkbox olarak sunar — izin adları backend'deki `PermissionKey` ile birebir aynıdır, uydurma bir izin adı yoktur.

Kendi hesabını düzenleyen ve admin-tier olmayan (`user` rolü/tanınmayan rol) bir kullanıcı için Rol, Durum ve Erişim/Yetkiler alanları frontend'de `disabled` render edilir (`isAdminTierRole` — Bölüm 6.3'teki backend kuralının UI karşılığı; **asıl, sahtelenemez kontrol her zaman backend'dedir**).

**Kaynaklar:**

- `backend/src/modules/people/people.service.ts`, `backend/src/modules/people/people.repository.mongo.ts`, `backend/src/modules/people/people.validation.ts`
- `dashboard/src/components/users/index.tsx`
- `dashboard/src/components/users/PersonEditModal.tsx`
- `dashboard/src/utils/permissions.ts`

---

## 11. Environment Variables

### 11.1 `backend/.env` (`backend/.env.example`'dan doğrulandı)

| Variable | Default | Required | Amaç |
|---|---|---|---|
| `PORT` | `3001` | Hayır | Backend HTTP portu |
| `MONGODB_URI` | `mongodb://127.0.0.1:27017` | Evet (fallback var) | MongoDB bağlantı adresi |
| `MONGODB_DB` | `iqvizyon` | Evet (fallback var) | Veritabanı adı |
| `MONGODB_USERS_COLLECTION` | `iqvizyon-users` | Evet (fallback var) | Kullanıcı/personel koleksiyonu |
| `MONGODB_DICTIONARY_COLLECTION` | `iqvizyon-dictionary` | Evet (fallback var) | Sözlük koleksiyonu |
| `JWT_SECRET` | — (fallback yok) | **Evet, zorunlu** | JWT imzalama/doğrulama secret'ı — değeri **asla** dokümana yazılmaz |
| `JWT_EXPIRES_IN` | `12h` | Hayır | Token geçerlilik süresi |
| `CORS_ORIGIN` | `*` | Hayır | Virgülle ayrılmış izinli origin listesi (veya `*`) |

`JWT_SECRET` sağlanmazsa `config/env.ts`'teki `required()` fonksiyonu uygulamayı başlatma anında bir hata fırlatarak durdurur (fallback yoktur — bu bilinçli bir tasarım, sessiz/varsayılan bir secret'la asla çalışmaz).

### 11.2 `dashboard/.env` (`dashboard/.env.example`'dan doğrulandı)

| Variable | Default | Required | Amaç |
|---|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:3001` | Yalnızca production build'te kullanılır | Build-time'da statik JS bundle'ına gömülür; dev modda **kasıtlı olarak yok sayılır** (bkz. Bölüm 4) |

### 11.3 Repo Kökü `.env` (`.env.example`'dan doğrulandı, yalnızca `docker-compose.prod.yml` tüketir)

| Variable | Default | Required | Amaç |
|---|---|---|---|
| `IQV_FRONTEND_PORT` | `8080` | Hayır | Frontend'in host'ta yayınlandığı port |
| `IQV_BACKEND_PORT` | `3001` | Hayır | Backend'in host'ta yayınlandığı port |
| `VITE_API_BASE_URL` | `http://localhost:3001` | Hayır | Frontend prod image'ı build edilirken build-arg olarak geçirilir |

Gerçek secret değerleri hiçbir `.env.example` dosyasına yazılmaz; yalnızca değişken adları belgelenir. Bu doküman da hiçbir gerçek `.env`/secret/token/parola değeri içermez.

**Kaynaklar:**

- `backend/.env.example`, `backend/src/config/env.ts`
- `dashboard/.env.example`, `dashboard/src/utils/index.tsx`
- `.env.example` (repo kökü)

---

## 12. Docker ve Deployment

### 12.1 Geliştirme (`docker-compose.yml`)

Compose proje adı `iqv-dictionary`. Backend (`dictionary-backend` servisi, `iqv-dictionary-backend` container) ve frontend (`dictionary-frontend`, `iqv-dictionary-frontend`) her ikisi de kaynak kodu **bind-mount** eder (`./backend:/app`, `./dashboard:/app`) ve `Dockerfile` (dev — hot-reload, `npm run dev`/`pnpm run dev`) ile build edilir; `node_modules` host'un Windows kurulumu container'ın Linux kurulumunu ezmesin diye ayrı anonim volume'lerdir. Backend portu `3001:3001`, frontend `5173:5173`. `MONGODB_URI`, container içi `localhost`'un aslında MongoDB'nin çalıştığı host makineyi göstermediği için `host.docker.internal`'a (Docker'ın `extra_hosts: host-gateway` alias'ı) yönlendirilir. Frontend'in Vite proxy hedefi (`VITE_DEV_API_PROXY_TARGET`) backend'in Docker DNS adına (`http://dictionary-backend:3001`) ayarlanır.

### 12.2 Production (`docker-compose.prod.yml`)

Compose proje adı `iqv-dictionary-prod`. Bind-mount yoktur, dev sunucusu çalıştırılmaz — `Dockerfile.prod` (her ikisi de multi-stage) kullanılır:

- **Backend prod image**: `builder` aşamasında `npm ci` + `npm run build` (TypeScript derlemesi); `runtime` aşamasında yalnızca `dist/` + prod bağımlılıklar (`npm ci --omit=dev`) + `docs/` (Swagger YAML'i `tsc` tarafından `dist/`e kopyalanmadığı için ayrıca `COPY --from=builder /app/docs ./docs` ile eklenir). Çalışma komutu `node dist/server.js` (asla `npm run dev`). `HEALTHCHECK`: `GET /health`.
- **Frontend prod image**: `builder` aşamasında `pnpm install --frozen-lockfile` + `pnpm run build` (`VITE_API_BASE_URL` build-arg olarak enjekte edilir — Vite build-time env değişkeni, statik bundle'a gömülür); `runtime` aşaması `nginx:1.27-alpine`, yalnızca `dist/` statik dosyaları + `nginx.conf` (SPA fallback: bilinmeyen path'ler `index.html`'e düşer; hash'li build asset'leri 1 yıl cache'lenir). `HEALTHCHECK`: kök `/`.

Portlar ve build-time API adresi repo kökündeki `.env`'den okunur (yoksa `.env.example`'dan otomatik oluşturulur). Backend prod healthcheck'i geçmeden frontend container'ı başlamaz (`depends_on: condition: service_healthy`).

**MongoDB bu proje tarafından hiçbir zaman containerize edilmez** — hem dev hem prod compose dosyasında dışarıda (host/LAN'da) çalıştığı varsayılır; kurulum/güncelleme/kaldırma script'leri veritabanına asla dokunmaz.

### 12.3 Native (Docker'sız) Mod

Backend `npm ci && npm run build` ile derlenir, dashboard `pnpm install --frozen-lockfile && pnpm run build` ile derlenir; ikisi de **PM2** (`scripts/common/ecosystem.config.js`) altında çalıştırılır — backend derlenmiş `dist/server.js`'i, frontend ise bağımlılıksız bir statik dosya sunucusunu (`scripts/common/static-server.mjs`, SPA fallback'li — Docker imajındaki nginx'in native karşılığı) servis eder. PM2 süreçleri `autorestart: true`, `max_restarts: 10`, `restart_delay: 3000ms`. Terminal kapansa/bilgisayar yeniden başlasa bile otomatik ayağa kalkar: Windows'ta `pm2-windows-startup`, Linux'ta `pm2 startup systemd`.

### 12.4 Kurulum/Güncelleme/Kaldırma Script'leri

`scripts/windows/{install,update,uninstall}.ps1` ve `scripts/linux/{install,update,uninstall}.sh` (+ ortak yardımcı `lib.psm1`/`lib.sh`), **idempotent**tir — ikinci çalıştırma mevcut `.env` dosyalarını/container'ları/PM2 process'lerini bozmaz. `install`, `-Mode`/`--mode` (`auto`/`docker`/`native`) parametresiyle çalışma modunu seçer; `auto` modu `docker info` + `docker compose version` ile gerçek Docker kullanılabilirliğini kontrol eder. `.env` dosyaları yoksa `.env.example`'dan (backend için rastgele üretilmiş bir `JWT_SECRET` ile) otomatik oluşturulur. `update`, çalışma dizininde commit edilmemiş değişiklik varsa (`git status` temiz değilse) **iptal edilir** — `git reset --hard`/`git clean -fd`/`git checkout .` script'lerin hiçbirinde kullanılmaz, hiçbir yerel değişiklik sessizce silinmez; ardından `git fetch` + fast-forward-only `git pull` yapılır. Kurulum/güncelleme, yalnızca process ayakta diye başarı saymaz — gerçek bir `/health` HTTP healthcheck'i çalıştırır. `uninstall`, varsayılan olarak yalnızca servisleri/container'ları durdurur (kaynak kodu korur); `-Purge`/`--purge` `node_modules`/`dist`/imajlar/`.env` dosyalarını da temizler; `-RemoveSource`/`--remove-source` (ekstra onay ister) tüm repository'yi kaldırır. MongoDB bu script'ler tarafından **hiçbir zaman** yönetilmez/silinmez.

Tek sürüm kaynak-doğrusu repo kökündeki **`VERSION`** dosyasıdır (düz metin) — `backend/package.json`/`dashboard/package.json`'daki `version` alanları her alt projenin kendi bağımsız modül sürümüdür, install/update script'leri "Current version"/"Target version" için yalnızca `VERSION`'ı okur.

**Kaynaklar:**

- `docker-compose.yml`, `docker-compose.prod.yml`
- `backend/Dockerfile`, `backend/Dockerfile.prod`
- `dashboard/Dockerfile`, `dashboard/Dockerfile.prod`, `dashboard/nginx.conf`
- `scripts/common/ecosystem.config.js`, `scripts/common/static-server.mjs`
- `scripts/windows/install.ps1`, `scripts/windows/update.ps1`, `scripts/windows/uninstall.ps1`
- `scripts/linux/install.sh`, `scripts/linux/update.sh`, `scripts/linux/uninstall.sh`
- `README.md`, `VERSION`

---

## 13. Test Altyapısı

### 13.1 Backend (Vitest, `vitest.config.ts`: `environment: 'node'`, `include: ['src/tests/**/*.test.ts']`)

Gerçek MongoDB'ye bağlanmaz — `src/tests/support/` altındaki in-memory repository sahteleri (`memoryRepository.ts`, `memoryPeopleRepository.ts`, `memoryUsersRepository.ts`) ve `testApp.ts` (gerçek `createApp()`'i bu sahte repository'lerle kuran bir test uygulaması) kullanılır; HTTP katmanı `supertest` ile test edilir. Test dosyaları ve (grep ile sayılan, `it(...)` bloğu sayısına dayalı) yaklaşık test-durumu sayıları: `auth.test.ts` (14), `dictionary.test.ts` (32), `people.test.ts` (51), `resilienceAndErrors.test.ts` (2) — toplam yaklaşık 99 test durumu. `test:coverage` script'i `@vitest/coverage-v8` ile kapsam raporu üretir.

### 13.2 Dashboard (Vitest, `vitest.config.ts`: `environment: 'jsdom'`, `@testing-library/react`)

Test dosyaları: `routes/requireAuth.test.tsx` (~6 test), `utils/permissions.test.ts` (~10 test), `components/dictionary/subgroupFilter.test.tsx` (~5 test — bkz. aşağıdaki bilinen kısıt). Sayılar grep ile `it(...)` bloklarından hesaplanmıştır, kesin/resmî bir sayaç değildir.

**Bilinen kısıt (kaynak koddan doğrulandı, uydurulmamıştır)**: `subgroupFilter.test.tsx`, `vitest.config.ts`'in `exclude` listesinde **bilinçli olarak** dışlanmıştır — bu bir kod kusuru değil, çalıştırma ortamının (Windows'a FUSE köprüsü üzerinden bağlanan, yavaş dosya G/Ç'li) `antd` + `react-redux`/`@reduxjs/toolkit` bağımlılık grafiğinin ilk taranmasının pratik zaman sınırını aşmasıyla ilgili bir kısıttır. Dosya silinmemiştir, yalnızca varsayılan `npm test` koşusunu bloke etmemesi için dışlanmıştır.

### 13.3 k6 Performans Testleri (`backend/tests/performance/`)

`k6/` altında 5 script: `auth-smoke.js`, `dictionary-crud.js`, `dictionary-read.js`, `mixed-workload.js`, `personnel-read.js`. `server/k6TestServer.ts`, gerçek Mongo yerine in-memory repository'lerle kurulmuş bir test sunucusudur. `results/` altında smoke ve load koşularının çıktı JSON'ları saklanır (`smoke-*.json`, `load-*.json`, `stress-dictionary-read.json`). CI'da smoke testleri her push'ta otomatik çalışır; load/stress testleri yalnızca manuel `workflow_dispatch` ile tetiklenir (Bölüm 14).

**Kaynaklar:**

- `backend/vitest.config.ts`, `backend/src/tests/*.test.ts`, `backend/src/tests/support/*.ts`
- `dashboard/vitest.config.ts`, `dashboard/src/**/*.test.tsx`, `dashboard/src/**/*.test.ts`
- `backend/tests/performance/k6/*.js`, `backend/tests/performance/server/k6TestServer.ts`

---

## 14. CI / Quality Pipeline

`.github/workflows/ci.yml` (workflow adı: **`IQV Dictionary CI`**), `push`/`pull_request` (`main`) ve `workflow_dispatch` (opsiyonel `run_k6_load_test` girdisiyle) ile tetiklenir. Job'lar:

| Job | Ne yapar |
|---|---|
| `frontend` (Frontend / dashboard) | pnpm kurulum → typecheck → lint → prettier check → test → coverage → production build; coverage ve `dist/` artifact olarak yüklenir |
| `backend` (Backend) | npm kurulum → typecheck → lint → prettier check → test → coverage → build → derlenmiş sunucuyu başlatıp `/health` duman testi |
| `k6smoke` (k6 performance smoke) | Backend'den sonra, in-memory test sunucusuna karşı kısa k6 smoke script'leri |
| `k6 load/stress (manual)` | Yalnızca `workflow_dispatch` ile `run_k6_load_test: true` verildiğinde çalışır |
| Docker Build | Dev + production imajlarının build'i, `docker compose config` doğrulaması (registry'ye push yoktur) |
| `scripts-lint` (Install/Update/Uninstall script lint) | `scripts/linux/*.sh` için `bash -n`, `scripts/windows/*.ps1`/`*.psm1` için gerçek PowerShell parser sözdizim denetimi |
| `quality-pipeline` (Quality Pipeline) | Yukarıdaki aşamaların sonuçlarını toplayıp kalite raporu üretir |

### 14.1 Kalite Skoru (`scripts/ci/generate-quality-report.mjs`)

100 puanlık ağırlıklandırma (kaynak kodda doğrulandı): **Backend 30, Dashboard (frontend) 30, Docker 15, k6 Smoke 15, Scripts (lint) 10**. Her aşama ya tam puanını alır ya da 0 (kısmi puan yoktur). Çıktı `iqv-dictionary-quality-report` artifact'i altında: `REPORT.md`, `REPORT.json`, `QUALITY.svg` (rozet).

**Strict Gate**: Skor yüksek olsa bile, zorunlu bir CI aşaması gerçekten FAIL/iptal/beklenmedik biçimde atlanmışsa nihai sonuç her zaman **FAILED**'dir — skor bunu asla yumuşatmaz/gizlemez ("Soft Gate" kasıtlı olarak kapalıdır). Bu davranış hem `generate-quality-report.mjs` içindeki `strictGate: true` bayrağıyla hem de workflow'daki ayrı "Enforce strict quality gate" adımıyla (raporun ürettiği `GATE_RESULT.txt` dosyasını okuyup buna göre job'u fail eden) iki kez uygulanır.

**Kaynaklar:**

- `.github/workflows/ci.yml`
- `scripts/ci/generate-quality-report.mjs`
- `.github/dependabot.yml` (backend + dashboard için aylık npm bağımlılık güncelleme taraması, ayrı bir mekanizma)

---

## 15. MkDocs / GitHub Pages

`.github/workflows/docs.yml` (workflow adı: **`IQV Dictionary Docs`**), `IQV Dictionary CI`'dan **tamamen ayrı** bir workflow'dur — yalnızca `docs/**`, `mkdocs.yml`, `requirements-docs.txt`, `README.md` veya kendi dosyası değiştiğinde (`paths` filtresi) `push`/`pull_request` ile tetiklenir; yol/olay fark etmeksizin `workflow_dispatch` ile her zaman elle de tetiklenebilir.

- **`build` job**: her push/PR'da çalışır — `mkdocs build --strict` (gerçek strict doğrulama, PR dahil her zaman); indirilebilir bir `iqv-dictionary-docs-site` artifact'i her zaman yüklenir (14 gün saklama). Pages'e özgü adımlar (`actions/configure-pages`, `actions/upload-pages-artifact`) yalnızca `pull_request` **dışında** çalışır.
- **`deploy` job**: yalnızca `main`'e gerçek bir push VEYA `workflow_dispatch` ile çalışır — **PR'dan asla deploy edilmez**. Modern GitHub Pages Actions yöntemi kullanılır (`actions/deploy-pages@v4`); `mkdocs gh-deploy` veya manuel `gh-pages` branch commit'i **kullanılmaz**. Minimal izinler: `contents: read`, `pages: write`, `id-token: write`. `concurrency: { group: 'pages', cancel-in-progress: false }` — yarım kalmış bir önceki deploy'u iptal etmez.

Yayın adresi: `https://burakcvk32.github.io/iqv-dictionary/` (`mkdocs.yml` `site_url`, repo `github.com/burakcvk32/iqv-dictionary`). GitHub repo ayarlarında Settings → Pages → Source: "GitHub Actions" seçili olmalıdır.

**Tema/i18n**: Material for MkDocs, `mkdocs-static-i18n` (suffix modu — her sayfanın TR hali `sayfa.md`, EN hali `sayfa.en.md`, ayrı `tr/`/`en/` klasör ağacı yoktur). Palette, kullanıcının OS tercihini otomatik yakalar (`prefers-color-scheme`), sağ üstteki güneş/ay ikonuyla elle de değiştirilebilir. Aktif özellikler: `navigation.tabs`, `navigation.sections`, `navigation.top`, `navigation.footer`, `navigation.tracking`, `navigation.indexes`, `toc.follow`, `search.suggest`, `search.highlight`, `search.share`, `content.code.copy`, `content.tabs.link`. `strict: true` — build sırasında kırık iç link/referans varsa build başarısız olur.

Sayfa haritası (`nav`): Ana Sayfa, Mimari, Kurulum/Dağıtım (Kurulum/Güncelleme/Kaldırma), Backend API, Frontend/Dashboard, Geliştirme (Git ve CI, Test, Performans Testi, Sürüm Kontrol Listesi), Test Raporları (Test Raporu, Performans Raporu, UAT Raporu), Sorun Giderme.

**Kaynaklar:**

- `.github/workflows/docs.yml`
- `mkdocs.yml`
- `requirements-docs.txt`

---

## 16. Güvenlik

- **JWT**: HS256 Bearer token, tek paylaşımlı `JWT_SECRET` (fallback'siz — eksikse uygulama başlamaz), varsayılan 12 saat geçerlilik. `GET /api/v1/auth/me` her sayfa yüklemesinde kullanıcının hâlâ var/aktif olduğunu yeniden doğrular. **Kaynaklar**: `backend/src/middleware/auth.ts`, `backend/src/config/env.ts`, `backend/src/modules/auth/auth.service.ts`.
- **Permissions**: 10 anahtarlı, hem backend hem frontend'de aynı sözleşmeyle uygulanan izin sistemi + iki ek satır-bazlı kural (satır-bazlı Kişi görünürlüğü, kendi-hesabında yetki yükseltme engeli). **Kaynaklar**: `backend/src/middleware/auth.ts`, `backend/src/modules/people/people.service.ts`.
- **Parola işleme**: `bcryptjs`, salt-round 10; parola hiçbir API yanıtına dahil edilmez, DB projeksiyon seviyesinde de (`password`/`password_hash`/`hash`/`salt`) hariç tutulur. **Kaynaklar**: `backend/src/modules/people/people.repository.mongo.ts`, `backend/src/modules/auth/auth.service.ts`.
- **CORS**: `cors` middleware'i, virgülle ayrılmış çoklu origin destekler; `'*'` özel durumu doğru ele alınır (dizi olarak değil, düz string olarak verilir — aksi halde kütüphane hiçbir isteği kabul etmez). **Kaynaklar**: `backend/src/app.ts`, `backend/src/config/env.ts`.
- **Helmet**: Varsayılan CSP korunur; yalnızca `upgrade-insecure-requests` direktifi çıkarılmıştır (LAN IP üzerinden düz HTTP erişiminde Swagger UI varlıklarının bloklanmasını önlemek için, belgelenmiş ve kasıtlı bir istisna). **Kaynaklar**: `backend/src/app.ts`.
- **Rate limiting**: `express-rate-limit` ile `/api` altına genel limit (60 saniyede 300 istek) + `/api/v1/auth/login`'e daha sıkı bir limit (5 dakikada 20 istek — en brute-force'a açık endpoint). **Kaynaklar**: `backend/src/app.ts`, `backend/src/modules/auth/auth.routes.ts`.
- **Input validation**: Her modülde allowlist tabanlı, alan-bazlı validation (`*.validation.ts`) — client'ın göndermeye çalışabileceği audit/sistem alanları (`created_by_id`, `password` create dışında vb.) hiç okunmaz. Arama/regex girdileri escape edilir (ReDoS önleme, `utils/regex.ts`). **Kaynaklar**: `backend/src/modules/*/​*.validation.ts`, `backend/src/utils/regex.ts`.
- **MongoDB erişimi**: Process başına tek paylaşımlı bağlantı havuzu (`maxPoolSize: 20`); ObjectId doğrulaması her repository metodunda yapılır (geçersiz id'ler sorgudan önce reddedilir). MongoDB bu proje tarafından hiçbir yerde containerize/yönetilmez — kurulum/güncelleme/kaldırma script'leri veritabanına dokunmaz. **Kaynaklar**: `backend/src/config/db.ts`, `backend/src/modules/*/​*.repository.mongo.ts`.
- **Secret management**: Gerçek secret değerleri hiçbir `.env.example`'a veya bu dokümana yazılmaz; yalnızca değişken adları belgelenir. Docker prod build'inde `VITE_API_BASE_URL` build-arg'ı bir secret değildir (herkese açık bir base URL). **Kaynaklar**: `backend/.env.example`, `dashboard/.env.example`, `.env.example`.
- **Swagger exposure**: `/api-docs` ve `/openapi.json` bilinçli olarak JWT middleware'inin dışındadır (herkese açık) — bu, uygulamanın API şemasını (secret değil, yalnızca yapı/sözleşme) belgelemek içindir; "Try it out" istekleri yine de gerçek JWT gerektiren endpoint'lerde 401 alır. **Kaynaklar**: `backend/src/docs/swagger.ts`, `backend/src/app.ts`.
- **Docker prod hardening**: Multi-stage build'ler yalnızca derlenmiş çıktıyı + prod bağımlılıkları taşır (`npm ci --omit=dev`); dev bağımlılıkları/kaynak-dışı dosyalar final image'da yer almaz. Backend prod image `NODE_ENV=production`. **Kaynaklar**: `backend/Dockerfile.prod`, `dashboard/Dockerfile.prod`.

**Kaynak koddan kesin doğrulanamayan noktalar**: Bu bölümdeki bulguların dışında, MongoDB sunucusunun kendi erişim kontrolü/network izolasyonu (kimlik doğrulama, TLS, firewall kuralları) bu reponun kapsamı dışındadır ve kaynak koddan doğrulanamaz — bu, harici olarak yönetilen bir altyapı bileşenidir.

---

## 17. Bakım Kuralları ve Bilinen Kısıtlar

- **Tek sürüm kaynak-doğrusu**: Repo kökündeki `VERSION` dosyası (düz metin). `backend/package.json`/`dashboard/package.json`'daki `version` alanları bağımsızdır, install/update script'leri tarafından okunmaz.
- **Tek grup/alt-grup kaynak-doğrusu**: `backend/src/modules/dictionary/group-normalize.ts` (kanonik grup adları ve normalizasyon kuralı) ve iki frontend dosyasındaki (`dashboard/src/components/dictionary/index.tsx`, `dashboard/src/components/settings/index.tsx`) birbirinden bağımsız ama **birebir aynı tutulması gereken** 8 elemanlı sabit `INDUSTRIAL_ALT_GRUPLAR`/`INDUSTRIAL_SUBGROUP_OPTIONS` listeleri — bu liste değiştirilecekse üç dosyanın da güncellenmesi gerekir (tek bir paylaşılan sabit/modül olarak **birleştirilmemiştir**, kaynak koddan doğrulanan mevcut durum budur).
- **Tek izin kaynak-doğrusu**: `backend/src/middleware/auth.ts` (`PermissionKey`/`ALL_PERMISSIONS`) ve `dashboard/src/utils/permissions.ts` — birebir aynı 10 anahtar, iki ayrı dosyada senkron tutulur (paylaşılan bir tip paketi yoktur).
- **Tek OpenAPI kaynak-doğrusu**: `backend/docs/openapi.yaml`, elle yazılmış YAML — koddan otomatik türetilmez, gerçek route/controller/validation ile senkron tutulması geliştiricinin sorumluluğundadır.
- **Update güvenlik davranışı**: `scripts/*/update.*`, çalışma dizininde commit edilmemiş değişiklik varsa işlemi iptal eder; `git reset --hard`/`git clean -fd`/`git checkout .` hiçbir script'te kullanılmaz.
- **Env yönetimi**: Üç ayrı `.env` dosyası (`backend/.env`, `dashboard/.env`, repo kökü `.env`) farklı amaçlara hizmet eder (Bölüm 11); `backend/.env`'deki `JWT_SECRET` fallback'siz zorunludur.
- **Deployment kısıtları**: MongoDB bu proje tarafından hiçbir zaman containerize/yönetilmez; kurulum, güncelleme ve kaldırma script'leri veritabanına dokunmaz. Production'da Vite dev sunucusu/proxy'si yoktur — frontend build-time `VITE_API_BASE_URL` ile doğrudan backend'e gider.
- **Test ortamı kısıtı**: `dashboard/src/components/dictionary/subgroupFilter.test.tsx`, mevcut CI/geliştirme ortamının dosya G/Ç performansı nedeniyle varsayılan test koşusundan bilinçli olarak dışlanmıştır (`vitest.config.ts` → `exclude`) — silinmemiştir, bir kod kusuru değildir.
- **Sunucu tarafı debug çıktısı**: `backend/src/server.ts` içinde, açılış sırasında kullanıcı sayısını loglayan ve kod yorumunda "TEMP DEBUG... remove once fixed" olarak işaretlenmiş bir satır bulunmaktadır — kaynak koddan doğrulanmıştır, üretim davranışını etkilemez (yalnızca stdout log'u) ama kalıcı bir özellik olarak tasarlanmamıştır.
- **`coverage/src/modules/audit` kalıntısı**: Backend `coverage/` klasöründe artık var olmayan bir `audit` modülüne ait eski bir kapsam raporu bulunur; `src/modules/` içinde gerçek bir `audit` modülü **yoktur**. Bu, geçmişte kaldırılmış bir özelliğin build/kapsam artığıdır — aktif bir sistem değildir, bu doküman onu mevcut bir özellikmiş gibi anlatmaz.
- **Bilinmeyen/doğrulanamayan noktalar**: MongoDB'nin fiziksel/ağ altyapısı (barındığı sunucu, erişim kontrolü, yedekleme stratejisi) bu repo kapsamının dışındadır — kaynak koddan doğrulanamaz.