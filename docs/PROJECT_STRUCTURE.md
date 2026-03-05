# Project Structure Documentation

## Directory Tree

```
src/
├── assets/                 # Menyimpan file statis (Gambar, Icon, Font)
├── components/             # Semua elemen UI (Tampilan)
│ ├── ui/                   # Komponen kecil/atomik yang reusable
│ │ ├── Button.tsx          # Komponen Tombol standar
│ │ ├── Card.tsx            # Komponen Kartu dasar
│ │ ├── Skeleton.tsx        # Efek loading placeholder
│ │ ├── EmptyState.tsx      # Tampilan saat data kosong
│ │ └── Toast.tsx           # Notifikasi pop-up
│ ├── layout/               # Susunan halaman utama
│ │ ├── Navbar.tsx          # Menu navigasi atas
│ │ ├── Footer.tsx          # Bagian paling bawah website
│ │ └── Layout.tsx          # Kerangka pembungkus (Wrapper)
│ ├── movies/               # Komponen khusus untuk fitur Film
│ │ ├── HeroBanner.tsx      # Gambar besar di halaman depan
│ │ ├── MovieCard.tsx       # Kartu film (Poster + Judul)
│ │ ├── MovieList.tsx       # Baris daftar film (List view)
│ │ ├── MovieCarousel.tsx   # Slider film (Horizontal scroll)
│ │ └── UpcomingMovies.tsx  # Grid film akan datang
│ └── shared/               # Komponen umum lintas domain
│ ├── SearchBar.tsx         # Kotak pencarian
│ ├── BackdropImage.tsx     # Wrapper gambar latar belakang
│ ├── MoviePoster.tsx       # Komponen gambar poster standar
│ ├── StatsCard.tsx         # Kartu info statistik (Rating/Genre)
│ ├── FavoriteButton.tsx    # Tombol Love/Favorit
│ ├── TrailerButton.tsx     # Tombol Play Trailer
│ ├── CarouselArrow.tsx     # Tombol panah navigasi slider
│ └── LoadMoreButton.tsx    # Tombol muat lebih banyak
├── hooks/                  # Logic / Otak aplikasi (Custom Functions)
│ ├── query/                # Logic pengambilan data (Tanstack Query)
│ │ ├── keys.ts             # Daftar kunci cache
│ │ ├── useTrendingMovies.ts
│ │ ├── useUpcomingMovies.ts
│ │ ├── useNowPlayingMovies.ts
│ │ ├── useSearchMovies.ts
│ │ ├── useMovieDetail.ts
│ │ └── useGenres.ts
│ ├── useFavorites.tsx      # Logic simpan film favorit (LocalStorage)
│ └── useDebounce.ts        # Logic penunda input pencarian
├── lib/                    # Pustaka bantuan & Konfigurasi
│ ├── api.ts                # Setup koneksi ke Server (Axios)
│ ├── constants.ts          # Variable tetap (URL API, Ukuran Gambar)
│ └── utils.ts              # Fungsi bantuan kecil
├── pages/                  # Halaman-halaman Website
│ ├── Home.tsx              # Halaman Beranda
│ ├── Search.tsx            # Halaman Pencarian
│ ├── Favorites.tsx         # Halaman Favorit
│ ├── MovieDetail.tsx       # Halaman Detail Film
│ └── NotFound.tsx          # Halaman 404 (Tidak ditemukan)
├── types/                  # Definisi bentuk data
│ └── movie.ts              # TypeScript interfaces
├── App.tsx                 # Pengatur Rute
├── main.tsx                # Titik awal aplikasi
└── index.css               # Style global
```

## Panduan Developer

1. **Semantic Grouping untuk Komponen UI**

    - `src/components/ui/`: Hanya untuk komponen generik (Button, Input, Card) yang tidak tahu menahu soal bisnis logic atau data API. Komponen ini harus sangat reusable.
    - `src/components/movies/`: Folder khusus untuk komponen yang terikat dengan domain "Movie". Jika ada komponen yang membutuhkan data spesifik movie (seperti `MovieCard`), letakkan di sini. Jangan mencampur logic domain lain.
    - `src/components/shared/`: Untuk komponen UI yang digunakan lintas domain tapi bukan komponen dasar atomik (contoh: `SearchBar`).

2. **Explicit Data Hooks (Tanstack Query)**

    - Hindari membuat hook generik seperti `useMovies`. Nama hook harus mencerminkan **intent** atau endpoint spesifik (contoh: `useTrendingMovies`, `useMovieDetail`).
    - Selalu gunakan **Query Key Factory** (`keys.ts`) untuk mendefinisikan key. Dilarang keras menulis string query key secara manual di dalam hook (hardcoded string) untuk mencegah inkonsistensi cache.

3. **Halaman vs Komponen**

    - `src/pages/`: Bertugas sebagai "lem" yang menyatukan komponen-komponen UI dan menghubungkannya dengan data. Halaman tidak boleh mengandung terlalu banyak logic UI/styling; delegasikan ke komponen.
    - Route definition dan proteksi akses juga diatur di level ini atau di `App.tsx`.

4. **Utilities dan Constants**
    - Semua nilai konstan (URL API, Config Key, Magic Numbers) wajib diletakkan di `src/lib/constants.ts` atau `.env` jika sensitif.
    - Logic format data dipisah ke `src/lib/utils.ts`.
