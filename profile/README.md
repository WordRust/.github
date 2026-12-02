# WordRust

WordPress-compatible CMS yang dibangun ulang dengan Rust: [axum](https://github.com/tokio-rs/axum) untuk HTTP/API, [Leptos](https://leptos.dev) untuk SSR + hidrasi, dan PostgreSQL sebagai database.

WordRust mengikuti struktur serta perilaku WordPress — tabel `wp_*`, konsep post/page/term/comment, capability pengguna, REST API `/wp-json/wp/v2/*` — tetapi seluruh kode ditulis ulang di Rust. Tujuannya bukan menerjemahkan PHP baris per baris, melainkan menghadirkan model konten WordPress dengan keamanan tipe, performa, dan ekosistem Rust.

## Status

Tahap perencanaan. Implementasi dikerjakan bertahap per fase; repositori kode utama dipublikasikan di organisasi ini setelah fondasi tersedia.

## Fitur yang Ditargetkan

- Konten: post & page dengan draft, publish, trash, restore, revisi, dan penjadwalan.
- Taksonomi: kategori, tag, arsip, penghitungan term.
- Media: unggah berkas, attachment, thumbnail.
- Komentar: bertingkat, moderasi, notifikasi email.
- Pengguna & peran: subscriber, contributor, author, editor, administrator.
- Tema & menu: registry tema, hierarki template, menu navigasi, widget.
- REST API paritas `/wp-json/wp/v2/*`.
- Sistem plugin sebagai registry hook `action`/`filter` untuk modul Rust.
- Multisite dan importer dari WordPress.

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

- Paritas penuh dengan WordPress inti dikerjakan bertahap, tidak sekaligus.
- Plugin dan tema WordPress berupa kode PHP yang di-`include`; Rust tidak dapat memuatnya. Padanannya adalah registry hook untuk modul Rust dan tema sebagai template Leptos.
- Skema memakai nama kolom WordPress agar impor dari WordPress tetap mudah.
