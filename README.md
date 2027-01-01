<div align="center">
  <img src="public/brand/logo-192.png" alt="ÇOMÜ Yazılım Geliştirme Kulübü Logosu" width="110" />

  <h1>ÇOMÜ Yazılım Geliştirme Kulübü — Web Portalı &amp; Yönetim Paneli</h1>

  <p>
    Çanakkale Onsekiz Mart Üniversitesi Yazılım Geliştirme Kulübü'nün resmi web portalı ve rol tabanlı yönetim paneli.
  </p>

[![CI](https://github.com/yazilimgelistirmecomu/yazilim-kulubu-website/actions/workflows/ci.yml/badge.svg)](https://github.com/yazilimgelistirmecomu/yazilim-kulubu-website/actions/workflows/ci.yml)
![React 18](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=000)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat&logo=typescript&logoColor=fff)
![Vite 6](https://img.shields.io/badge/Vite-6-646CFF?style=flat&logo=vite&logoColor=fff)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat&logo=tailwindcss&logoColor=fff)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%7C%20DB%20%7C%20Storage-3ECF8E?style=flat&logo=supabase&logoColor=fff)
![Vercel](https://img.shields.io/badge/Vercel-Deployment-000000?style=flat&logo=vercel&logoColor=fff)

  <p>
    <strong>Canlı Site:</strong> <a href="https://yazilimkulubuwebsite.vercel.app">https://yazilimkulubuwebsite.vercel.app</a>
  </p>
</div>

---

## Sistem Mimarisi

```mermaid
flowchart LR
    subgraph Client["İstemci Uygulaması (React 18 + Vite 6 + Tailwind CSS v4)"]
        Public["Herkese Açık Portal\n/, /hakkimizda, /ekibimiz\n/etkinlikler/:slug, /projeler/:slug, /iletisim"]
        Admin["Yönetim Paneli (/admin)\nAuthContext + ProtectedRoute\nCRUD, Markdown, ImageCropperModal & HEIC"]
    end

    subgraph Supabase["Supabase Backend"]
        Auth["Supabase Auth\nE-posta / Şifre Oturumu"]
        DB["PostgreSQL Veritabanı\npublic.is_admin() + Row-Level Security\n14 Artımlı SQL Migration"]
        Storage["Supabase Storage\nevent-covers & project-images\nYükleme Doğrulaması"]
    end

    subgraph Deploy["Dağıtım"]
        Vercel["Vercel\nSPA Routing (vercel.json)\nProduction & Preview"]
    end

    Public --> DB
    Public --> Storage
    Admin --> Auth
    Admin --> DB
    Admin --> Storage
    Client --> Vercel
```

---

## Özellikler

### Herkese Açık Portal
- **Ana Sayfa (`/`):** Öne çıkan kulüp projesi, güncel etkinlikler, kulüp kolları ve hızlı başvuru yönlendirmeleri.
- **Hakkımızda (`/hakkimizda`):** Kulüp misyonu, vizyonu ve faaliyet alanları.
- **Ekibimiz (`/ekibimiz`):** Hiyerarşik organizasyon şeması (`TeamOrgChart` — başkan, başkan yardımcısı, kol liderleri ve üyeler) ile tıklanabilir profil kartları (`TeamMemberCard`, `PersonModal`).
- **Etkinlikler (`/etkinlikler`, `/etkinlikler/:slug`):** Yaklaşan, öne çıkan ve geçmiş etkinlik listeleri; slug tabanlı detay sayfaları, iki sütunlu düzen, görsel carousel (`ImageCarousel`), ortak tam ekran görüntüleyici (`Lightbox`) ve geri sayım (`EventCountdown`).
- **Projeler (`/projeler`, `/projeler/:slug`):** Kulüp ve üye projeleri vitrini, slug tabanlı Markdown destekli proje detay sayfaları ve tıklanabilir geliştirici kartları (`DeveloperModal`).
- **İletişim & Başvuru (`/iletisim`):** İletişim, kulübe katılım ve proje önerisi gönderim akışları.

### Yönetim Paneli (`/admin`)
- **Kimlik Doğrulama & Yetkilendirme:** `AuthContext` ve `ProtectedRoute` ile yalnızca `role === 'admin'` yetkisine sahip profillerin erişimi (`/admin/login`).
- **Yönetim Modülleri:**
  - **Dashboard (`/admin`):** Ziyaret istatistikleri ve özet yönetim görünümü.
  - **Etkinlikler (`/admin/etkinlikler`):** Oluşturma, düzenleme, öne çıkarma, galeri ve slug yönetimi.
  - **Projeler (`/admin/projeler`):** Proje onayı, öne çıkan kulüp projesi seçimi ve geliştirici ilişkilendirme.
  - **Ekip (`/admin/ekip`):** Yönetim kurulu, kollar, hiyerarşi seviyesi ve sıralama yönetimi.
  - **Geliştiriciler (`/admin/gelistiriciler`):** Projelere atanabilen geliştirici profilleri yönetimi.
  - **Başvurular (`/admin/basvurular`):** Gelen iletişim, üyelik ve proje başvurularının inceleme/durum takibi.
  - **Site Ayarları (`/admin/ayarlar`):** Dinamik anahtar-değer (`site_settings`) yapılandırması.
- **Zengin İçerik & Medya Araçları:** Güvenli Markdown işleme (`react-markdown`, `remark-gfm`, `remark-breaks`, `rehype-sanitize`), etkileşimli görsel kırpma (`ImageCropperModal`, `react-easy-crop`) ve iOS/macOS görselleri için tarayıcı içi HEIC dönüşümü (`heic2any`).

### Veritabanı & Güvenlik
- **`supabase/migrations/`** altında **14 artımlı SQL migration** ile yönetilen tekrar üretilebilir şema.
- **`SECURITY DEFINER` `public.is_admin()`** fonksiyonu üzerinden özyinelemesiz merkezi admin yetki kontrolü.
- **7+ tabloda Row-Level Security (RLS)** ve en az yetki (least-privilege) grant politikaları (`profiles`, `events`, `projects`, `project_members`, `developers`, `project_developers`, `team_branches`, `applications`, `page_views`, `site_settings`).
- **Profil & Başvuru Sıkılaştırmaları:** Kamuya açık ekip verileri için gizlilik filtreli RPC (`get_public_team_members()`), başvuru alan kısıtları ve hız sınırlama (rate-limit) tetikleyicileri.
- **Storage Güvenliği:** Yalnızca `event-covers` ve `project-images` kovalarına (bucket) kontrollü okuma ve admin-only dosya doğrulamalı yükleme kuralları.

---

## Proje Yapısı

```text
.
├── .github/workflows/       # GitHub Actions CI iş akışı
├── public/
│   └── brand/               # Çok boyutlu şeffaf kulüp logoları ve favicon'lar
├── src/
│   ├── api/                 # Supabase istemcisi ve veri servisleri (events, projects, team, developers, storage)
│   ├── components/
│   │   ├── layout/          # Navbar, Footer, Layout ve arka plan bileşenleri
│   │   ├── shared/          # ProtectedRoute, TeamOrgChart, ImageCropperModal, Lightbox, MarkdownContent vb.
│   │   └── ui/              # Radix UI tabanlı yeniden kullanılabilir arayüz bileşenleri
│   ├── contexts/            # AuthContext (Supabase oturum & profil yönetimi)
│   ├── hooks/               # useSiteSettings, useCountdown, useHeicUrl
│   ├── layouts/             # AdminLayout
│   ├── pages/
│   │   ├── public/          # Home, About, Team, Events, EventDetail, Projects, ProjectDetail, Contact
│   │   ├── admin/           # Dashboard, Events, Projects, Team, Developers, Submissions, Settings
│   │   └── auth/            # Login
│   ├── router/              # React Router 7 rota tanımları (routes.tsx)
│   ├── styles/              # Tailwind CSS v4, tema değişkenleri ve font tanımları
│   ├── types/               # Veritabanı ve domain TypeScript tipleri
│   └── utils/               # Slug, görsel kırpma, ekip hiyerarşisi ve yardımcı fonksiyonlar
├── supabase/
│   └── migrations/          # 14 artımlı PostgreSQL & RLS migration dosyası
├── .env.example             # Örnek ortam değişkenleri şablonu
├── package.json             # Proje betikleri ve bağımlılıklar
├── vercel.json              # Vercel SPA yönlendirme yapılandırması
└── vite.config.ts           # Vite 6 + React + Tailwind CSS v4 yapılandırması
```

---

## Yerel Kurulum ve Çalıştırma

### Gereksinimler
- **Node.js 22+** ve **npm**
- Bir **Supabase** projesi (yerel veya bulut)

### 1. Depoyu Klonlayın
```bash
git clone https://github.com/yazilimgelistirmecomu/yazilim-kulubu-website.git
cd yazilim-kulubu-website
```

### 2. Ortam Değişkenlerini Ayarlayın
`.env.example` dosyasını `.env.local` olarak kopyalayın ve kendi Supabase proje bilgilerinizi girin:

```bash
cp .env.example .env.local
```

```env
VITE_SUPABASE_URL="https://your-project-ref.supabase.co"
VITE_SUPABASE_ANON_KEY="your-public-anon-key"
```

> `.env.local` dosyası `.gitignore` kapsamındadır; gerçek anahtarları kesinlikle repoya commit etmeyin.

### 3. Bağımlılıkları Yükleyin ve Çalıştırın
```bash
# Kilitli bağımlılıkları yükleyin
npm ci

# Geliştirme sunucusunu başlatın
npm run dev

# Tip kontrolü yapın
npm run typecheck

# Production derlemesi alın
npm run build
```

### 4. Veritabanı Migration'ları (Yeni Supabase Projesi İçin)
Yeni bir Supabase ortamı kuruyorsanız `supabase/migrations/` dizinindeki 14 SQL dosyasını tarih sırasıyla (Supabase CLI `supabase db push` veya SQL Editor üzerinden) uygulayın.

---

## Geliştirici Ekip

| İsim | GitHub |
| :--- | :--- |
| **Muhammet Furkan Erdem** | [@MuhammetFurkanErdem](https://github.com/MuhammetFurkanErdem) |
| **Berat Varlık** | [@beratvarlik](https://github.com/beratvarlik) |
| **ÇOMÜ Yazılım Geliştirme Kulübü** | [@yazilimgelistirmecomu](https://github.com/yazilimgelistirmecomu) |

---

## Katkıda Bulunma

1. `main` dalından güncel bir özellik/düzeltme dalı oluşturun:
   ```bash
   git checkout -b feat/ozellik-adi
   ```
2. Değişikliklerinizi yapın ve yerelde doğrulayın:
   ```bash
   npm run typecheck
   npm run build
   ```
3. Anlamlı commit mesajlarıyla dalınızı gönderin ve `main` dalına **Pull Request** açın.
4. CI kontrolleri yeşil geçtikten sonra inceleme (review) sürecini bekleyin.
