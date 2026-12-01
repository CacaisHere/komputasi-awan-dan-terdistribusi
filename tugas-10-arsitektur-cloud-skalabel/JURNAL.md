# Jurnal Proses — Tugas 10

## Setup Nginx & multi-instance
- Kendala saat konfigurasi upstream: -

## Hasil Load Test Horizontal (3 instance)
- Distribusi request per instance: beban dibagi secara merata ke 3 distance(app1:100, app2:100, app3:100) dengan waktu 1,39 detik yang mengindikasikan load balancing berjalan dengan baik 
![hasil](bukti/load_test.png)
## Hasil Setelah Scale-up (4 instance)
- Distribusi request per instance: beban dibagi secara merata ke empat instance dengan waktu 1,75 detik (app1:75 request, app2:75 request, app3:75 request, app4:75 request)

![hasil](bukti/Hasil%20Setelah%20Scale-up%20(4%20instance).png)

## Hasil Vertical Scaling (1 instance besar)
- Latensi/kegagalan dibanding horizontal: waktu pengujian 1,48 detik (lebih cepat 0,27 detik dibandingkan horizontal scalling 4 instance)

![hasil](bukti/Hasil%20Vertical%20Scaling%20(1%20instance%20besar).png)

## Log Penggunaan AI (Level 2)

> Wajib diisi sesuai kebijakan Level 2 di [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Tulis "Tidak memakai AI" pada baris pertama jika memang tidak dipakai. Hanya untuk brainstorming ide/outline — bukan untuk kode/analisis/teks akhir.

| Tanggal | Tool AI | Prompt yang diberikan | Ringkasan saran/ide AI | Bagaimana diolah jadi tulisan/kode sendiri |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |
