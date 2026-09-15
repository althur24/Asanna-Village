# 🏡 Asanna Village — Website Recreation Guide

> Dokumen ini mendeskripsikan **seluruh detail teknis dan konten** website landing page Asanna Village, cukup untuk merekonstruksi ulang dari nol.

---

## 📋 Ringkasan Proyek

| Properti | Detail |
|---|---|
| **Nama Proyek** | Asanna Village Landing Page |
| **URL Live** | https://asannavillage.com/ |
| **Bahasa** | Indonesia (id) |
| **Jenis** | Static Landing Page (Single Page) |
| **Tech Stack** | HTML + Vanilla CSS (inline) + TailwindCSS CDN + Vanilla JS |
| **Font** | Manrope (Google Fonts) — weight 400, 500, 700, 800 |
| **Icon Library** | Google Material Symbols Outlined |
| **Animasi Library** | AOS (Animate on Scroll) v2.3.1 |
| **Dark Mode** | Didukung (class-based: `dark`) |

---

## 🎨 Design System

### Color Palette

| Nama Token | Hex | Fungsi |
|---|---|---|
| `primary` | `#A0724F` | Warna aksen utama (coklat kayu) |
| `cta` | `#5A260B` | CTA button, judul tegas |
| `background-light` | `#F4EFE7` | Background light mode (krem) |
| `background-dark` | `#32160A` | Background dark mode |
| `surface-dark` | `#3E2B22` | Surface card dark mode |
| `forest` | `#5A260B` | Alias cta |
| `sand` | `#F4EFE7` | Alias background-light |

### Typography

- **Font Family:** `Manrope` (sans-serif), class alias: `font-display`
- **Body text color (light):** `#32160A`
- **Body text color (dark):** `#E8E6DF`

### Border Radius

```
DEFAULT: 0.25rem | lg: 0.5rem | xl: 0.75rem | 2xl: 1rem | full: 9999px
```

### Custom Animations

| Nama | Detail |
|---|---|
| `shimmer` | Efek kilap horizontal pada CTA button (3s infinite) |
| `text-reveal` | Hero title reveal per kata, translateY(100% → 0), 1s cubic-bezier |
| `pulse-logo` | Logo loader pulse scale + drop-shadow, 2s infinite |
| `progress-fill` | Loading bar fill 0% → 100%, 2s ease-in-out forwards |

---

## 📁 Struktur File & Aset

```
/ASANNA VILLAGE LP/
├── index.html                   # File utama (single page)
├── js/
│   └── app.js                   # Semua logic JS
├── images/
│   └── ASSETS/
│       ├── hero-optimized.webp      # Hero background foto
│       ├── LOGO ASANNA PNG.png      # Logo utama
│       ├── 2LANTAI CERAH.jpeg       # Header gambar section 2 lantai
│       ├── 3LANTAI CERAH.jpeg       # Header gambar section 3 lantai
│       ├── Gate/
│       │   └── ASANNA_Gate_1_Edit 1.png   # Foto gerbang utama
│       ├── Fasilitas/
│       │   ├── ASANNA_Club House_1.jpg    # Exterior club house
│       │   └── ASANNA_Club House_2_Edit 1.png  # Infinity pool
│       └── Denah/
│           ├── 1.png   # Denah Tipe Aleena (3 lantai)
│           ├── 2.png   # Denah Tipe Alunna (3 lantai)
│           ├── 3.png   # Denah Tipe Ayana (2 lantai)
│           └── 4.png   # Denah Tipe Aleya (2 lantai)
├── favicon.png
├── output.css                   # Compiled Tailwind CSS
└── tailwind.config.js           # Konfigurasi Tailwind
```

---

## 🔗 CDN & Dependencies

```html
<!-- Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;700;800&display=swap" rel="stylesheet" />
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap" rel="stylesheet" />

<!-- AOS Animation -->
<link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>

<!-- TailwindCSS CDN -->
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
```

---

## 🏗️ Struktur Halaman (Sections)

### 1. `<head>` — SEO & Meta

```html
<title>Rumah 3 Lantai Termurah di Tangsel - Asanna Village</title>
<meta name="description" content="Asanna Village: Rumah 3 lantai termurah di Tangsel dengan konsep Tropical Modern. Lokasi strategis dekat BSD & Tol Serpong. Cicilan ringan, fasilitas lengkap." />
<meta name="keywords" content="Rumah 3 lantai termurah di Tangsel, Asanna Village, Rumah murah Tangerang Selatan, Rumah dekat BSD, Rumah 3 lantai Pamulang, Tropical Modern House" />

<!-- Open Graph -->
<meta property="og:type" content="website" />
<meta property="og:url" content="https://asannavillage.com/" />
<meta property="og:title" content="Rumah 3 Lantai Termurah di Tangsel - Asanna Village" />
<meta property="og:description" content="Hunian eksklusif 3 lantai dengan harga terbaik di Tangerang Selatan. Konsep Tropical Modern, akses mudah ke BSD dan Jakarta." />
<meta property="og:image" content="images/ASSETS/hero-optimized.webp" />
```

> **Pixel IDs:** `224407712879685` dan `519000663675687` (Facebook Meta Pixel)

---

### 2. Loader (Premium)

- **Background:** `#F4EFE7` (krem), fixed fullscreen, z-index 9999
- **Konten:** Logo + loading bar tipis (2px, lebar 180px)
- **Logo:** animate `pulse-logo` (scale 1→1.05→1, glow effect)
- **Bar:** animate `progress-fill` (0%→100% dalam 2 detik), warna `#A0724F`
- **Dismiss:** setelah 2.2 detik dari `window.load`, fade out (`opacity: 0; visibility: hidden`)

---

### 3. Header / Navbar (Sticky)

- **Sticky top**, `z-50`, backdrop-blur, border-bottom tipis
- **Background:** `bg-white/95` (light) / `bg-background-dark/95` (dark)
- **Maks width konten:** `max-w-[1280px]`, padding `px-6 lg:px-10 py-2`
- **Logo:** Gambar PNG, height `h-20 md:h-28`, scale `125%`, origin left
- **Nav Links (Desktop):** Home, The Essence, Living Options, Features, Location
  - Style: `text-sm font-semibold`, hover `text-primary`
  - Active state: class `active-nav` → warna `#A0724F` + animated underline (scaleX via `::after`)
- **CTA Button:** "Hubungi Kami" → `href="#contact"`, style `bg-cta text-white rounded-lg h-10 px-6`
- **Mobile:** Hamburger icon (`menu` Material Symbol), toggle fullscreen overlay

#### Mobile Menu Overlay

- Fixed inset-0, `bg-white/95 backdrop-blur-xl`, slide dari kanan (`translate-x-full → translate-x-0`)
- Nav links ukuran `text-2xl font-bold`
- CTA button `px-8 py-3 bg-cta text-white text-lg font-bold rounded-xl`
- Menutup otomatis saat link diklik

---

### 4. Section Hero — `id="home"`

- **Height:** `h-[90vh] min-h-[600px]`
- **Background:** `hero-optimized.webp`, full cover, parallax (scale+translateY via JS scroll)
- **Overlay:** `bg-gradient-to-b from-black/70 via-black/50 to-black/80`
- **Parallax JS:**
  ```js
  heroBg.style.transform = `translate3d(0, ${scrollY * 0.5}px, 0) scale(${1.1 + scrollY * 0.0005})`;
  ```

#### Konten Hero

| Elemen | Detail |
|---|---|
| Badge | "Welcome to Asanna", pill hitam transparan, fade-down AOS |
| H1 | "The Essence of\nModern Living", 5xl→7xl, font-extrabold, text-reveal animation |
| Subtitle | Teks deskripsi hunian Tropical Modern, fade-up AOS delay 600ms |
| CTA Primary | "Lihat Hunian" → `#living`, `bg-cta`, shimmer animation |
| CTA Secondary | "Pelajari Lebih Lanjut" → `#essence`, glassmorphism `bg-white/10 backdrop-blur border-white/30` |
| Scroll Indicator | Arrow down bounce di bottom-center |

#### Hero Text Reveal (CSS Animation)

```css
.reveal-text { clip-path: polygon(0 0, 100% 0, 100% 100%, 0% 100%); }
.reveal-text .char {
  transform: translateY(100%); opacity: 0;
  animation: text-reveal 1s cubic-bezier(0.77, 0, 0.175, 1) forwards;
}
/* delay per kata diset via JS: span.style.animationDelay = `${index * 0.1}s` */
```

---

### 5. Section The Essence — `id="essence"`

- **Background:** `bg-white` (light) / `bg-background-dark` (dark)
- **Layout:** 2-column grid (`grid-cols-1 lg:grid-cols-2`), gap 16, items-center
- **Padding:** `py-20 lg:py-32`

#### Kolom Kiri (Gambar)

- Gambar keluarga di taman (eksternal Google CDN)
- Efek: `div` rotated background `bg-primary/20 rotate-2`, hover `rotate-1`
- Gambar: `rounded-2xl shadow-2xl h-[500px] object-cover`
- **Floating card** (bottom-right): "Nature's Embrace" dengan border-left primary, AOS zoom-in delay 300ms
  - Teks: `"Hunian eksklusif yang menyatu dengan alam. Kemewahan bertemu keasrian tropis."`

#### Kolom Kanan (Teks)

- **Label:** "Our Philosophy" — primary, uppercase, tracking-wider, text-sm
- **H2:** "Designed for Life, Rooted in Nature." — 3xl→5xl, font-bold
- **Deskripsi:** Teks filosofi Tropical Modern
- **Feature List** (2 item):
  1. Icon `eco` + "Desain Tropis Adaptif" — plafon tinggi, sirkulasi udara alami
  2. Icon `diversity_3` + "Komunitas Utama" — ruang bersama harmonis

---

### 6. Section Living Options — `id="living"`

- **Background:** `bg-background-light` (light) / `bg-[#0c1a0c]` (dark)
- **Padding:** `py-20 lg:py-32`
- **Border-top:** `border-[#e5e7eb]`

#### Header Section

- Label: "Living Options" — primary uppercase
- H2: "Discover Your Perfect Sanctuary"
- Deskripsi: Desain arsitektur dengan batu alam, kayu, kaca lebar

#### Sub-section: Pilihan 2 Lantai

- **Header image:** `images/ASSETS/2LANTAI CERAH.jpeg` — full width, `rounded-3xl`, object-contain
- **Gradient overlay** bottom: `from-black/60 to-transparent`
- **Badge:** "PILIHAN 2 LANTAI" — silver gradient pill, top-left
- **Unit Cards:** Di-render oleh JS ke `#container-2-lantai` (2-column grid, `-mt-8 md:-mt-12 lg:-mt-16`)

#### Sub-section: Pilihan 3 Lantai

- **Header image:** `images/ASSETS/3LANTAI CERAH.jpeg` — identik dengan 2 lantai
- **Badge:** "PILIHAN 3 LANTAI"
- **Unit Cards:** Di-render ke `#container-3-lantai`

#### Unit Card Template (HTML via JS)

Setiap card memiliki:
- Background `#faf8f5`, rounded-xl/3xl, border `#eaddcf`
- **Judul tipe** — font-serif, uppercase, tracking-widest, warna `#a0724f`
- **Specs grid** (2×2): KT, KM, LB, LT — dengan Material Icon
- **Harga mulai** — text-2xl, font-extrabold, warna `#a0724f`
- **Tombol "Lihat Denah"** — outline style, membuka modal
- **Tombol "Detail & Pricelist"** — gradient `from-[#a0724f] to-[#8c6242]`, shimmer effect, link ke `#contact`

---

### 7. Data Tipe Rumah (via `js/app.js`)

```js
const houseData = [
  // 2 Lantai Series
  {
    id: "ayana",   series: "2-lantai",  title: "Tipe Ayana",
    specs: { kt: "3+1", km: 3, lb: 88, lt: 84 },
    price: "Rp 1.5 M-an",
    denahImage: "images/ASSETS/Denah/3.png",
    denahTitle: "Denah Tipe Ayana",
    whatsappText: "Halo, saya tertarik dengan Asanna Tipe Ayana"
  },
  {
    id: "aleya",   series: "2-lantai",  title: "Tipe Aleya",
    specs: { kt: 3, km: 2, lb: 65, lt: 60 },
    price: "Rp 1.1 M-an",
    denahImage: "images/ASSETS/Denah/4.png",
    denahTitle: "Denah Tipe Aleya",
    whatsappText: "Halo, saya tertarik dengan Asanna Tipe Aleya"
  },
  // 3 Lantai Series
  {
    id: "aleena",  series: "3-lantai",  title: "Tipe Aleena",
    specs: { kt: 3, km: 3, lb: 88, lt: 84 },
    price: "Rp 1.5 M-an",
    denahImage: "images/ASSETS/Denah/1.png",
    denahTitle: "Denah Tipe Aleena",
    whatsappText: "Halo, saya tertarik dengan Asanna Tipe Aleena"
  },
  {
    id: "alunna",  series: "3-lantai",  title: "Tipe Alunna",
    specs: { kt: 2, km: 2, lb: 65, lt: 60 },
    price: "Rp 1.1 M-an",
    denahImage: "images/ASSETS/Denah/2.png",
    denahTitle: "Denah Tipe Alunna",
    whatsappText: "Halo, saya tertarik dengan Asanna Tipe Alunna"
  }
];
```

---

### 8. Section Features / Amenities — `id="features"`

- **Background:** `bg-white` (light) / `bg-background-dark` (dark)
- **Padding:** `py-20 lg:py-32`
- **Label:** "World Class Amenities"
- **H2:** `"Curated for "` + `<span italic font-serif>Lifestyle</span>`

#### Feature 1: One Gate System (Image Left, Text Right)

- **Gambar:** `images/ASSETS/Gate/ASANNA_Gate_1_Edit 1.png`
- **Style:** `h-[300px] lg:h-[450px] object-cover rounded-3xl shadow-2xl`
- **Rotated bg:** `bg-[#a0724f]/10 rotate-3` hover `rotate-6`
- **Icon:** `security`, `size-16 rounded-2xl bg-[#f4efe7] text-[#a0724f]`
- **Judul:** "One Gate System & Iconic Entrance"
- **Deskripsi:** Gerbang megah, pengamanan 24 jam, sistem kartu akses
- **Checklist:**
  - ✅ 24/7 Security Patrol
  - ✅ RFID Access Card

#### Feature 2: Clubhouse (Text Left, Images Right)

- **Layout:** `flex-col-reverse lg:flex-row` (teks di kiri desktop)
- **Icon:** `fitness_center`, `size-16 rounded-2xl`
- **Judul:** "Exclusive Clubhouse & Sport Center"
- **Deskripsi:** Club House konsep tropical modern, ada Swimming Pool, tempat interaksi penghuni
- **Checklist:**
  - ✅ Infinity Pool
  - ✅ Modern Gym Equipment
- **Gambar stacked (2 buah):**
  1. `ASANNA_Club House_1.jpg` — label "Exterior View"
  2. `ASANNA_Club House_2_Edit 1.png` — label "Infinity Pool"
  - Style per gambar: `h-[250px] rounded-2xl overflow-hidden`, hover scale-105

---

### 9. Section Location — `id="location"`

- **Background:** `bg-background-light` (light) / `bg-[#0c1a0c]` (dark)
- **Layout:** 12-column grid — map (7 col) + info (5 col)

#### Peta / Map

- **Background image:** External Google CDN (screenshot peta kota)
- **Map pin:** Animated ping (primary color), icon `location_on`
- **Clickable card overlay (bottom):**
  - Link ke Google Maps: `https://www.google.com/maps/search/?api=1&query=Jl.+Inpres,+Benda+Baru,+Kec.+Pamulang,+Kota+Tangerang+Selatan,+Banten+15415`
  - Nama: "Asanna Village"
  - Alamat: "Jl. Inpres, Benda Baru, Kec. Pamulang, Kota Tangerang Selatan, Banten 15415"

#### Highlight Lokasi (Grid 2×2)

| Lokasi | Waktu |
|---|---|
| Kawasan BSD | 10 Menit |
| Tol Serpong - Jakarta | 10 Menit |
| Stasiun Rawabuntu | 15 Menit |
| Universitas Pamulang | 7 Menit |

#### Landmark Lainnya (List 2-column)

| Landmark | Waktu |
|---|---|
| Puspemkot Tangsel | 5 menit |
| Superindo | 5 menit |
| SPBU | 5 menit |
| RS Permata Pamulang | 5 menit |
| Mall Paradise Walk | 7 menit |
| Lotte Grosir | 7 menit |
| Global Islamic School | 7 menit |
| Al Azhar School | 7 menit |
| RS Hermina | 10 menit |
| Institute Tech. Indo | 15 menit |

---

### 10. Section Contact — `id="contact"`

- **Background:** `bg-white` (light) / `bg-background-dark` (dark)
- **Header:** Label "Contact Us", H2: "Let's start a conversation."
- **Deskripsi:** "Siap menemukan rumah impian Anda di Asanna Village? Tim kami siap menjawab pertanyaan Anda dan menjadwalkan tur pribadi."

#### Form Pertanyaan

Form `id="inquireForm"` dengan 3 field:
1. **Nama Lengkap** — `type="text"`, placeholder "Nama Anda"
2. **Nomor WhatsApp** — `type="tel"`, placeholder "62812..."
3. **Tipe Rumah** — Custom dropdown (bukan `<select>` native)

#### Custom Dropdown

- Trigger button + hidden `<input type="hidden" id="houseType">`
- Dropdown list dengan 2 grup:
  - **2 Lantai Series:** Tipe Ayana (3+1 KT, 3 KM, LB 88/LT 84) | Tipe Aleya (3 KT, 2 KM, LB 65/LT 60)
  - **3 Lantai Series:** Tipe Aleena (3 KT, 3 KM, LB 88/LT 84) | Tipe Alunna (2 KT, 2 KM, LB 65/LT 60)
- Animasi: fade + scale-95→scale-100, icon rotate-180 saat open

#### Form Submission Logic

```
1. preventDefault()
2. Validasi: nama, whatsapp, houseType wajib diisi
3. Susun pesan: "Halo, saya {nama}. Saya ingin melihat detail rumah Tipe {tipe} dari Asanna Village."
4. WA Number: 6281181150666
5. URL: https://wa.me/6281181150666?text=...
6. Sembunyikan form → tampilkan success state (ceklis + pesan terima kasih)
7. Fire Facebook Pixel: fbq('trackCustom', 'Lead AV')
8. Redirect ke WhatsApp setelah 2 detik
9. Reset form setelah 4 detik (jika user kembali)
```

#### Success State

- Icon checkmark dalam lingkaran primary
- Teks: "Terima Kasih! Silahkan lanjutkan dengan admin Asanna Village via WhatsApp ya"
- Loading spinner + "Menghubungkan ke WhatsApp..."

#### Info Cards (2-column)

| Card | Detail |
|---|---|
| Kunjungi Kami | Jl. Inpres, Benda Baru, Kec. Pamulang, Kota Tangerang Selatan, Banten 15415 |
| WhatsApp Kami | +62 811-8115-0666, Setiap Hari 24 Jam |

---

### 11. Footer

- **Background:** `bg-white border-t` (light) / `bg-background-dark` (dark)
- **Layout:** Flex row, justify-between
- **Kiri:** Logo (filter `brightness-0` di light mode, `invert` di dark mode)
- **Tengah:** Link Privacy Policy & Terms of Service (href="#")
- **Kanan:** "© 2026 Asanna Village. Hak cipta dilindungi undang-undang."

---

### 12. Floor Plan Modal (`id="denahModal"`)

- **Trigger:** Tombol "Lihat Denah" tiap unit card → `openDenah(id)`
- **Background:** Fixed fullscreen `bg-black/80 backdrop-blur-sm`
- **Content box:** `max-w-md`, animasi `scale-95 → scale-100 + opacity-0 → 1`
- **Tutup:** Button X di pojok, atau klik area luar
- **Konten:** Gambar denah + Judul tipe (font-serif, warna primary)

---

## ⚙️ JavaScript Logic (`js/app.js`)

### 1. `renderHouseCards()`
Iterasi `houseData[]`, inject HTML ke `#container-2-lantai` dan `#container-3-lantai`

### 2. `createCardHTML(house)`
Generate HTML string untuk setiap unit card

### 3. `openDenah(id)` / `closeDenah()`
Modal floor plan: inject gambar + judul berdasarkan id, animasi masuk/keluar

### 4. Scroll Spy (Active Nav)
```js
window.addEventListener('scroll', () => {
  // Cek section yang sedang terlihat
  // Tambahkan class 'active-nav' ke nav link yang sesuai
});
```

### 5. Parallax Hero
```js
document.addEventListener("scroll", () => {
  const scaleValue = 1.1 + (scrollY * 0.0005);
  const translateY = scrollY * 0.5;
  heroBg.style.transform = `translate3d(0, ${translateY}px, 0) scale(${scaleValue})`;
});
```

### 6. Mobile Menu
Toggle `translate-x-full ↔ translate-x-0` pada `#mobile-menu`, ubah icon `menu ↔ close`

### 7. Hero Text Reveal
Iterasi semua `.char` span, set `animationDelay = ${index * 0.1}s`

### 8. Loader Dismiss
`window.addEventListener('load', () => { setTimeout(() => loader.classList.add('hidden-loader'), 2200); })`

### 9. AOS Init
```js
AOS.init({ duration: 1000, once: true, offset: 100, easing: 'ease-out-cubic' });
```

---

## 📐 Responsive Breakpoints

| Ukuran | Behavior |
|---|---|
| **Mobile (< md)** | Navbar hamburger, hero 5xl, cards 2-col compact, padding kecil |
| **Tablet (md)** | Logo lebih besar (-my-6), beberapa layout mulai berubah |
| **Desktop (lg+)** | Full 2-col grid layout, font lebih besar, padding penuh |

---

## 🔒 Catatan Tambahan

- **Dark Mode:** Toggle otomatis berdasarkan class `dark` di `<html>`, tidak ada toggle button (kemungkinan mengikuti system preference)
- **`html` tag:** `class="light" lang="id"` — default light mode
- **`<body>` classes:** `font-display bg-background-light dark:bg-background-dark text-[#32160A] dark:text-[#E8E6DF] overflow-x-clip antialiased` (pakai `clip`, bukan `hidden`, agar `position: sticky` header tidak rusak; `html` juga punya `overflow-x: clip` dengan fallback `hidden`)
- **Scroll behavior:** `html { scroll-behavior: smooth; }`
- **Image loading:** Semua gambar kecuali hero menggunakan `loading="lazy"`
- **Script loading:** AOS via CDN di akhir `</body>`, kemudian `<script src="js/app.js"></script>`

---

*Dokumen dibuat pada 2026-04-22. Pastikan file aset gambar tersedia di path yang sesuai sebelum deploy.*
