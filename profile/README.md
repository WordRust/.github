<p align="center">
  <img src="https://raw.githubusercontent.com/WordRust/.github/main/profile/logo.png" alt="WordRust" width="200">
</p>

# WordRust

CMS yang dibangun dengan Rust: [axum](https://github.com/tokio-rs/axum) untuk HTTP/API, [Leptos](https://leptos.dev) untuk SSR + hidrasi, dan PostgreSQL sebagai database.

WordRust menyediakan model konten yang sudah dikenal — post, page, taksonomi, komentar, pengguna dengan peran, dan REST API — dengan implementasi baru di Rust. Tujuannya bukan meniru CMS lama baris per baris, melainkan membangun CMS yang cepat, aman, dan type-safe dari fondasi.

## Status

Fase 1 (fondasi) selesai: skema inti, pool `sqlx`, auth sesi cookie, dan halaman SSR beranda/detail/login/admin. Repositori kode utama segera tersedia di organisasi ini.

## Fitur yang Ditargetkan

- Konten: post & page dengan draft, publish, trash, restore, revisi, dan penjadwalan.
- Taksonomi: kategori, tag, arsip, penghitungan term.
- Media: unggah berkas, attachment, thumbnail.
- Komentar: bertingkat, moderasi, notifikasi email.
- Pengguna & peran: subscriber, contributor, author, editor, administrator.
- Tema & menu: registry tema, hierarki template, menu navigasi, widget.
- REST API `/api/v1/*`.
- Sistem plugin sebagai registry hook `action`/`filter` untuk modul Rust.
- Multisite dan importer konten dari CMS lain.

## Stack

| Bagian | Pilihan |
| --- | --- |
| HTTP/API | axum 0.8 |
| Frontend | Leptos 0.8 (SSR + hydrate) |
| Build | cargo-leptos |
| Database | PostgreSQL 16, sqlx |
| Auth | cookie sesi (`tower-sessions`) + `argon2` |
| Log | tracing |

## Batasan yang Diakui

- Cakupan CMS penuh besar; dikerjakan bertahap per fase, bukan sekaligus.
- Plugin adalah modul Rust yang terdaftar saat start, tema adalah kumpulan template Leptos. Tidak ada pemuatan kode dinamis.
- Skema `wr_*` dibuat sederhana agar impor dari CMS lain mudah.
