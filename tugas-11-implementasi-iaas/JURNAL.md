# Jurnal Proses — Tugas 11

## Pemilihan skenario otomasi
- Skenario dipilih & alasan: Backup otomatis terjadwal, alasannya karena itu kebutuhan operasional yang paling krusial bagi perusahaan supaya data penting tetap aman kalau terhapus, kegagalan sistem, atau rusak yanpa harus backup manual, dan hasilnya juga mudah dibuktikan lewat folder backup baru yang muncul berkala

## Kendala saat build/run
- error /opt/provision/provision.sh: no such file or directory saat menjalankan perintah docker run --rm -it foodgo-custom-vm

## Bukti otomasi berjalan
- Ringkasan hasil (detail lengkap di folder bukti/): Saat dinyalakan, container berhasil menjalankan proses provisioning secara otomatis lalu script kemudian menyiapkan folder untuk menyimpan data dan juga hasil backup. Cron akan menjalankan backup setiap satu menit, terlihat dari beberapa folder backup yang muncul dengan waktu berbeda dan catatan proses backup di provision.log

![hasil](bukti/berhasilBackup.png)

![hasil](bukti/buktiBackupAktif.png)

## Log Penggunaan AI (Level 2)

> Wajib diisi sesuai kebijakan Level 2 di [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Tulis "Tidak memakai AI" pada baris pertama jika memang tidak dipakai. Hanya untuk brainstorming ide/outline — bukan untuk kode/analisis/teks akhir.

| Tanggal | Tool AI | Prompt yang diberikan | Ringkasan saran/ide AI | Bagaimana diolah jadi tulisan/kode sendiri |
|---|---|---|---|---|
| 8-12-2026 | ... | Apa saja poin konsep utama yang perlu dibandingkan kalau menggunakan Docker container dan VM? | Memberikan kerangka poin perbandingan antara konsep shared kernel di container dan hypervisor di VM | menganalisis dan dikembangkan untuk jawabannya |
