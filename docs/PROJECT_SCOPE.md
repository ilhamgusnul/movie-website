# Project Scope & Feature Specification

## 1. Core Features (Fitur Utama)

Aplikasi Movie Website ini memiliki 4 fitur utama yang saling terintegrasi:

### A. Homepage (Landing Page)
Pusat navigasi utama yang menampilkan konten terkurasi.
- **Hero Banner**: Menampilkan satu "Featured Movie" dengan backdrop resolusi tinggi.
- **Trending Carousel**: Slider horizontal untuk daftar film yang sedang tren.
- **Upcoming Grid**: Grid responsif (2-5 kolom) menampilkan film yang akan rilis.
- **Data Source**: Menggunakan endpoint `movie/upcoming` dan `trending/movie/week` dari TMDB.

### B. Pencarian (Advanced Search)
Fitur pencarian yang reaktif dan context-aware.
- **Real-time with Debounce**: Menunggu 500ms setelah user berhenti mengetik sebelum mengirim request API.
- **Infinite Scroll**: Memuat hasil pencarian halaman berikutnya secara otomatis saat scroll ke bawah.
- **URL Synchronization**: Kata kunci tersimpan di URL (`/search?q=keyword`) agar bisa dibagikan.
- **Context-Aware**:
  - Di halaman umum: Mencari ke Global API TMDB.
  - Di halaman Favorites: Melakukan local filtering pada daftar favorit.

### C. Halaman Detail Film
Informasi mendalam untuk setiap judul film.
- **Metadata Lengkap**: Judul, Sinopsis, Rating, Durasi, dan Genre.
- **Trailer Integration**: Tombol "Watch Trailer" yang memicu modal YouTube.
- **Cast/Credits**: Daftar aktor pemain (diambil via `append_to_response=credits`).
- **Interactive Actions**: Tombol Add to Favorite.

### D. Manajemen Favorit (Favorites)
Sistem penyimpanan personal tanpa login/database server.
- **Local Persistence**: Data disimpan di `localStorage` browser.
- **Add/Remove Logic**: Toggle status favorit dengan feedback instan.
- **Notifications**: Toast alert (`sonner`) saat berhasil menyimpan/menghapus.

---

## 2. Arsitektur Teknikal

### Stack Teknologi
- **Core**: React 19 + Vite + TypeScript.
- **Styling**: Tailwind CSS v4.
- **State Management**: TanStack Query v5 (Server State) + React Hooks (Local State).
- **Routing**: React Router DOM v7.
- **Icons**: Heroicons.

### Alur Data (Data Flow)
1.  **Server State**: Menggunakan TanStack Query untuk caching, loading state, dan error handling.
    - _Query Keys_: Terstruktur di `keys.ts` untuk invalidasi cache yang akurat.
2.  **Local State**: `useState` / `useReducer` untuk UI state (modal open/close, navbar scroll).
3.  **Persisted State**: `localStorage` dibungkus custom hook `useFavorites` untuk data user.

### Struktur UI
Mengikuti pola **Atomic Design** yang disederhanakan:
- **`components/ui/`**: Komponen dasar (Button, Card, Skeleton) yang *agnostic* (tidak peduli data apa isinya).
- **`components/movies/`**: Komponen domain-specific (MovieCard, HeroBanner) yang mengerti struktur data `Movie`.
- **`components/layout/`**: Struktur halaman global (Navbar, Footer, Main Wrapper).

---

## 3. Daftar Halaman (Sitemap)

| Route        | Komponen          | Deskripsi                                       |
| :----------- | :---------------- | :---------------------------------------------- |
| `/`          | `Home.tsx`        | Landing page dengan Banner, Carousel, dan Grid. |
| `/search`    | `Search.tsx`      | Hasil pencarian dengan infinite scroll.         |
| `/movie/:id` | `MovieDetail.tsx` | Detail film, trailer, dan fun facts.            |
| `/favorites` | `Favorites.tsx`   | Koleksi film yang disimpan user.                |
| `*`          | `NotFound.tsx`    | Halaman 404 custom.                             |
