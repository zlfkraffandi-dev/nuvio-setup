# Panduan Instalasi & Setup Nuvio Desktop

Panduan lengkap instalasi **Nuvio Desktop** beserta seluruh daftar addon (Torrentio, subtitle Indonesia, dll.), repositori plugin, dan pengaturan player/tampilan agar langsung siap nonton.

---

## 1. Download & Instalasi Nuvio Desktop

Unduh rilis resmi terbaru dari GitHub **NuvioMedia/NuvioDesktop**:

- **Halaman Rilis:** https://github.com/NuvioMedia/NuvioDesktop/releases
- **Versi referensi:** `0.1.41-alpha` (bundle `1.1.41`)

Pilih installer sesuai perangkat:

| Sistem Operasi | File Installer |
| --- | --- |
| **macOS (Apple Silicon M1–M4)** | `Nuvio-macOS-arm64-0.1.41-alpha.dmg` |
| **macOS (Intel)** | `Nuvio-macOS-x86_64-0.1.41-alpha.dmg` |
| **Windows (64-bit)** | `Nuvio-Windows-x64-0.1.41-alpha.msi` |
| **Linux (64-bit)** | `.AppImage`, `.deb`, `.rpm`, atau `.flatpak` |

> **Catatan pengguna macOS:** Karena rilis alpha ini menggunakan tanda tangan *ad-hoc*, jika macOS menampilkan peringatan saat pertama kali dibuka, buka melalui **klik kanan → Open**, atau izinkan di **System Settings → Privacy & Security**.

---

## 2. Daftar Stremio Addons

Buka menu **Settings → Addons** di Nuvio lalu tambahkan URL manifest berikut:

| Nama Addon | Manifest URL | Status |
| --- | --- | --- |
| **Nuvio Catalog** | `https://catalog.nuvio.tv/manifest.json` | **Aktif** |
| **OpenSubtitles v3** | `https://opensubtitles-v3.strem.io/manifest.json` | **Aktif** |
| **Torrentio** *(P2P default)* | `https://torrentio.strem.fun/manifest.json` | **Aktif** |
| **SubDL Subtitles** | `https://subdl-stremio.vercel.app/manifest.json` | **Aktif** |
| **Comet** | `https://comet.elfhosted.com/manifest.json` | **Nonaktif** *(opsional)* |

---

## 3. Plugins / Scrapers

Buka menu **Settings → Plugins**:

1. Aktifkan **Enable Plugins** (`ON`)
2. Matikan **Group Streams by Repository** (`OFF`)
3. Tambahkan **Repository URL** berikut:

```text
https://raw.githubusercontent.com/NuvioPlugin/All-in-One-Nuvio/refs/heads/main/manifest.json
```

- **Nama Repositori:** `All-in-One-Nuvio` (v1.0.0)
- **Isi:** Otomatis mengunduh & mengaktifkan **66 scraper** (mencakup Torrentio plugin, Movie/TV providers, Anime seperti HiAnime/AllAnime/AnimePahe/AnimeKai, hingga K-Drama seperti Kisskh/OnlyKDrama, dll.). Biarkan semuanya **ON**.

---

## 4. Pengaturan P2P / Torrent

Buka menu **Settings → P2P / Torrent** (wajib aktif agar stream dari Torrentio dapat diputar langsung tanpa layanan Debrid):

- **Enable P2P Streaming:** `ON` (`p2p_enabled = true`)

---

## 5. Pengaturan Subtitle & Player

Buka menu **Settings → Player / Subtitles**:

### Bahasa & Filter Subtitle
- **Preferred Subtitle Language:** `Indonesian` (`id`)
- **Show Only Preferred Languages:** `ON`
- **Use Forced Subtitles:** `ON`
- **Strip SDH:** `OFF`

### Tampilan Subtitle
- **Font Size:** `16`
- **Bottom Offset:** `20`
- **Bold:** `OFF`
- **Text Color:** `#FFFFFFFF` (Putih)
- **Background Color:** `#00000000` (Transparan)
- **Outline:** `ON`
- **Outline Color:** `#FF000000` (Hitam)
- **Outline Width:** `2`

### Video & Audio
- **Resize Mode:** `Stretch`
- **Volume:** `101%` (`1.01`)

---

## 6. Tema, Katalog & Update

- **Theme:** `CRIMSON`
- **Update Channel:** `all` *(untuk menerima pembaruan alpha terbaru)*
- **Home Catalogs:**
  - Hero Banner: `ON` (sumber Hero: *Trending Movies* & *Trending Series*)
  - Show Catalog Type: `ON`
  - Hide Unreleased Content: `OFF`
  - Semua 27 katalog bawaan TMDB aktif sesuai urutan default.
- **Meta Screen (Halaman Detail Film/Series):**
  - Background Mode: `dominant_color`
  - Cinematic Background: `ON`
  - Hero Trailer Playback: `OFF`
  - Episode Card Style: `horizontal`
  - Blur Unwatched Episodes: `OFF`
  - Show Overall Ratings: `ON`
  - Episode Ratings Visibility: `SHOW_ALL`

---

## 7. Opsi Cepat: Import File Konfigurasi Langsung

Jika ingin langsung menempelkan konfigurasi tanpa klik satu per satu di aplikasi, tutup Nuvio terlebih dahulu lalu buat file `.properties` berikut di folder data Nuvio:

- **macOS:** `~/Library/Application Support/Nuvio/`
- **Windows:** `%APPDATA%\Nuvio\`
- **Linux:** `~/.config/nuvio/`

### `nuvio_addons.properties`
```properties
#Nuvio desktop preferences
installed_addon_urls_1=["https\://catalog.nuvio.tv/manifest.json","https\://opensubtitles-v3.strem.io/manifest.json","https\://comet.elfhosted.com/manifest.json","https\://torrentio.strem.fun/manifest.json","https\://subdl-stremio.vercel.app/manifest.json"]
addon_enabled_states_1={"https\://catalog.nuvio.tv/manifest.json"\:true,"https\://opensubtitles-v3.strem.io/manifest.json"\:true,"https\://comet.elfhosted.com/manifest.json"\:false,"https\://torrentio.strem.fun/manifest.json"\:true,"https\://subdl-stremio.vercel.app/manifest.json"\:true}
```

### `nuvio_plugins.properties`
```properties
#Nuvio desktop preferences
plugins_state_1={"pluginsEnabled"\:true,"groupStreamsByRepository"\:false,"repositories"\:[{"manifestUrl"\:"https\://raw.githubusercontent.com/NuvioPlugin/All-in-One-Nuvio/refs/heads/main/manifest.json","name"\:"All-in-One-Nuvio","description"\:null,"version"\:"1.0.0","scraperCount"\:0,"lastUpdated"\:0}],"scrapers"\:[]}
```

### `torrent_settings.properties`
```properties
#Nuvio desktop preferences
p2p_enabled_1=true
```

### `nuvio_player_settings.properties`
```properties
#Nuvio desktop preferences
preferred_subtitle_language_1=id
resize_mode_1=Stretch
subtitle_appearance_1={}
subtitle_background_color_1=\#00000000
subtitle_bold_1=false
subtitle_bottom_offset_1=20
subtitle_font_size_sp_1=16
subtitle_outline_color_1=\#FF000000
subtitle_outline_enabled_1=true
subtitle_outline_width_1=2
subtitle_show_only_preferred_languages_1=true
subtitle_strip_sdh_1=false
subtitle_text_color_1=\#FFFFFFFF
subtitle_use_forced_subtitles_1=true
```

### `nuvio_theme_settings.properties`
```properties
#Nuvio desktop preferences
selected_theme_1=CRIMSON
```

### `nuvio_updater.properties`
```properties
#Nuvio desktop preferences
update_channel=all
```

---

## 8. Tips Sinkronisasi Antar Perangkat

Buat atau login ke **akun Nuvio** di dalam aplikasi agar seluruh pengaturan, daftar addon/plugin, dan riwayat tontonan (*Continue Watching* & *Watched*) otomatis tersinkronisasi antara PC, laptop, dan perangkat lainnya.
