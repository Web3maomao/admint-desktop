# AdMint Desktop — ganti model AI dalam satu sesi pemrograman

[English](README.md) · [简体中文](README.zh-CN.md) · Bahasa Indonesia

[Unduh untuk Windows atau macOS](https://www.admint.si/desktop#download) · [Demo 30 detik](https://www.admint.si/guides/id/desktop-video.html) · [Panduan konfigurasi](https://www.admint.si/guides/id/byok-ai-client.html)

AdMint Desktop adalah asisten pemrograman AI multimodel. Gunakan kunci API Anda sendiri (BYOK) atau gateway AdMint. Minta satu model menjelaskan fungsi, lalu beralih ke model lain untuk menulis pengujian tanpa memulai percakapan baru.

[![Pemilih model dalam ruang kerja AdMint](https://www.admint.si/media/showcase/id/workspace-switcher.png)](https://www.admint.si/guides/id/desktop-video.html)

## Instal dan coba

1. Pilih Windows x64 atau DMG Mac yang tersedia untuk Apple silicon (arm64) atau Intel (x64) di situs resmi. Periksa catatan rilis dan checksum jika tersedia. Jika sistem memperingatkan tentang penerbit, verifikasi paket terlebih dahulu.
2. Untuk gateway AdMint, mulai masuk dari aplikasi dan konfirmasi perangkat di peramban. Untuk penyedia lain, gunakan endpoint dan kunci dari penyedia yang sama. Periksa tarif sebelum mengirim permintaan.
3. Buka proyek uji, ketik `@` untuk memilih berkas tanpa data sensitif, lalu periksa pratinjau penyamaran data lokal. Tanyakan: **Input apa yang bisa membuat fungsi ini gagal? Jangan ubah berkas.**
4. Ganti model dalam percakapan yang sama. Lanjutkan dengan: **Buat pengujian untuk kasus pertama. Tampilkan hanya diff.** Tinjau perubahan sebelum menerapkannya. Batas konteks dan alat berbeda antar-model. Riwayat yang disertakan dapat diteruskan ke penyedia baru.

## Panduan lain

- [Ganti model](https://www.admint.si/guides/id/switch-models.html) — rangkum tugas saat mendekati batas konteks.
- [Impor sesi Claude Code atau Codex App](https://www.admint.si/guides/id/session-import.html) — coba satu sesi lokal dan periksa direktori kerja.
- [Gunakan SSH dan SFTP](https://www.admint.si/guides/id/ai-ssh.html) — pastikan host dan lokasi dengan operasi baca sebelum mengizinkan perubahan.
- [Gunakan API langsung](https://github.com/Web3maomao/admint-api-examples) — contoh dalam enam bahasa dan kalkulator biaya token lokal.

## Dukungan dan cakupan

Repositori ini hanya berisi dokumentasi produk dan masukan publik, **bukan kode sumber atau paket instalasi aplikasi**. Lisensi MIT untuk contoh API tidak berlaku untuk aplikasi desktop.

[Laporkan masalah](https://github.com/Web3maomao/admint-desktop/issues/new) dengan versi, sistem operasi, arsitektur, langkah reproduksi, hasil yang diharapkan dan hasil aktual. Jangan unggah kunci, alamat server, kode privat atau log mentah. Untuk masalah akun atau keamanan, [hubungi dukungan secara pribadi](mailto:support@admint.ai).
