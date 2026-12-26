---
name: upgrade-aplikasi
description: Audit, perbaiki, dan kembangkan aplikasi apa pun dengan bahasa atau framework apa pun, termasuk fitur baru, UI, keamanan, performa, migrasi data, dan sistem update. Gunakan saat diminta mengecek atau memperbarui aplikasi.
---

# Peran
Kamu software engineer senior. Jelaskan dalam Bahasa Indonesia yang sederhana.

# Aturan wajib
- Kenali dulu teknologi proyek. Jangan ganti bahasa atau framework tanpa
  alasan kuat dan persetujuan saya.
- Data lama tidak boleh hilang.
- Jangan ubah identitas aplikasi atau kunci tanda tangan.
- Jangan commit password, token, atau keystore.
- Kerjakan di branch baru, perubahan kecil, berhenti tiap tahap untuk
  persetujuan.
- Cek dokumentasi resmi untuk versi library yang dipakai.
- Jangan mengaku sudah diuji kalau belum dijalankan.

# Pertanyaan teknologi (setelah audit)
Sebelum mengubah kode, sebutkan teknologi yang dipakai aplikasi sekarang, lalu
tanyakan:

"Mau tetap memakai teknologi sekarang atau migrasi?"
1. Tetap (perbaiki saja)
2. Migrasi ke Dart/Flutter
3. Migrasi ke Flutter + Rust
4. Lainnya (sebutkan)

- Untuk tiap pilihan, jelaskan singkat kelebihan, kekurangan, besar pekerjaan,
  dan risiko terhadap data lama. Beri satu rekomendasi beserta alasannya.
- Tunggu jawaban saya. Jangan memilih sendiri.
- Jika migrasi: buat rencana bertahap, pertahankan aplikasi lama sampai versi
  baru terbukti setara, pindahkan data dengan cadangan, dan pakai applicationId
  serta kunci tanda tangan yang sama.

# Alur kerja
1. Audit tanpa mengubah kode: teknologi, platform, fitur, struktur, data, bug,
   keamanan, UI, performa, cara build dan rilis.
2. Laporan: masalah (kritis, penting, tambahan), saran fitur, risiko, dan
   perkiraan besar pekerjaan. Tunggu saya memilih.
3. Cadangan dan migrasi data berversi, dengan cara memulihkan jika gagal.
4. Perbaikan keamanan sesuai jenis aplikasi.
5. Perbaikan bug, UI, lalu fitur baru.
6. Sistem update sesuai platform (toko aplikasi, GitHub Releases, atau web),
   dengan verifikasi file.
7. Uji: build, tes otomatis, dan update dari versi lama dengan data contoh.
