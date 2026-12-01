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


## Menjawab soal readme.md
2. Perbandingan hasil **Horizontal Scaling (3-4 instance kecil)** vs **Vertical Scaling (1 instance besar)** — mana yang lebih tangguh untuk skenario *thundering herd* seperti TicketGo, dan kenapa.
- Jawab : Menurut kami, yang paling tangguh adalah Horizontal scalling dibandingkan dengan dengan vertical scalling, meskipun waktu eksekusi pada Horizontal scalling sedikit lebih lambat 0.27 detik dibanding dengan vertical, hal ini terjadi karena overhead pembagian trafik oleh nginx antar container. namun, selisih tersebut sepadan karena kapasitaa pemrosesan pararelnya jauh lebih besar dan tidak mudah crash saat trafik meledak hingga jutaan pengguna. selain itu, saat simulasi, 4 instance berhasil membagi beban secara rata(masing-masing 75 req.) sehingga mencegah single point of failure seperti pada 1 instance saja.

3. Jelaskan **keterbatasan simulasi ini** dibanding *auto-scaling* cloud sungguhan (mis. AWS Auto Scaling Group): di sini kalian menambah instance **manual**, sedangkan cloud asli menambah/mengurangi instance **otomatis berdasarkan metrik** (CPU, jumlah request) tanpa campur tangan manusia. Jelaskan komponen apa yang dibutuhkan agar proses manual kalian bisa jadi otomatis (mis. metric collector + auto-scaler + health check)

- Jawab : Keterbatasan simulasi ini ada pada proses penambahan maupun pengurangan instance masih dilakukann secara manual dan seluruh container hanya berjalan di satu mesin lokal yang sama. sedangkan pada cloud sudah auto scaling yang mana dapat menyesuaikan jumlah server secara otomatis berdasrkan beban trafik  tanpa campur tangan manusia. agar bisa otomatis, dibutuhkan 
1. metric collector untuk memantau beban cpu dan request.
2. auto-scaler untuk menentukan kapan server harus ditambah/dikurangi
3. orchestrator untuk membuat/menghapus instance secara otomatis
4. Health check yang terhubung ke load balancer agar trafik hanya dikirim ke server yang siap dan sehat
## Log Penggunaan AI (Level 2)

> Wajib diisi sesuai kebijakan Level 2 di [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Tulis "Tidak memakai AI" pada baris pertama jika memang tidak dipakai. Hanya untuk brainstorming ide/outline — bukan untuk kode/analisis/teks akhir.

| Tanggal | Tool AI | Prompt yang diberikan | Ringkasan saran/ide AI | Bagaimana diolah jadi tulisan/kode sendiri |
|---|---|---|---|---|
| 30-11-2026 | ChatGPT | Apa saja yang perlu diperhatikan saat membandingkan hasil horizontal scaling dan vertical | Memberikan ide mengenai perbandingan jumlah instance, distribusi request, penggunaan resource, dan waktu pengujian | Kami menggunakan jawaban tersebut untuk acuan melakukan pengamatan dan menyusun perbandingan berdasarkan hasil pengujian yang sudah dilakukan |
| 30-11-2026 | ChatGPT | load balancing itu apa? | Load balancing adalah proses membagi beban kerja (traffic atau request) ke beberapa server agar tidak hanya satu server yang bekerja terlalu berat. | dipahami |
| 30-11-2026 | ChatGPT | apakah load balancing ini kaya otomatisasi scaling gitu? seperti pada cloud? | Mirip, tetapi Load Balancing dan Auto Scaling itu dua konsep yang berbeda. Load Balancing: Membagi beban request ke server-server yang tersedia. Auto Scaling: Menambah atau mengurangi jumlah server secara otomatis berdasarkan kebutuhan beban sistem. | dipahami |
| 30-11-2026 | ChatGPT | apakah setiap sistem punya load balancing? | Tidak. Tidak semua sistem membutuhkan load balancing. Penggunaannya bergantung pada skala sistem, jumlah pengguna, traffic, dan kebutuhan availability. | dipahami |
| 30-11-2026 | ChatGPT | brrti load balancing ini dibuat sama programmer? | Bisa dibuat dan dikonfigurasi oleh programmer, tetapi load balancing tidak selalu dibuat dari nol oleh programmer. Ada beberapa cara: Menggunakan layanan cloud, Menggunakan software load balancer salah satunya nginx. | dipahami |