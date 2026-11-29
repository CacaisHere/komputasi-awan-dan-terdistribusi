# Jurnal Proses — Tugas 9

## Diskusi deployment model
- Opsi yang dipertimbangkan dan kenapa akhirnya memilih salah satu: Opsi yang kami pertimbangkan yaitu Private Cloud. karena Sistem Data Kependudukan mengelola data pribadi yang sangat sensitif sehingga butuh kendali penuh pemerintah terhadap infrastruktur dan penyimpanan data. Lalu, untuk karakteristik NIST, private cloud tetap dapat menyediakan on-demand-self-service, broad network access, resource pooling, rapid elasticity, dan measured service. sehingga pemerintah dapat memberikan akses kepada ribuan instansi sekaligus menjaga kerahasiaan data dan meningkatkan kapasitas sistem jika terjadi lonjakan request.

## Diskusi service model per komponen
- IaaS untuk database utama yang menyimpan data penduduk (nama, NIK, alamat, data biometrik) karena membutuhkan kontrol penuh untuk urusan server dan keamanan.
- PaaS untuk melakukan verifikasi KYC yang dibutuhkan instansi. Jadi, lebih mudah dikembangkan lalu apabila ada lonjakan akses kapasitasnya bisa disesuaikan tanpa harus mengelola servernya sendiri. Data tetap di infrastruktur yang dikendalikan negara, sementara layanannya bisa menyesuaikan jumlah pengguna agar tetap lancar dan tidak mudah downtime saat lonjakan akses terjadi.

## Diskusi Resiko dan Mitigasi
1. Kegagalan infrastruktur
    - seperti terjadinya gangguan server atau jaringan dapat menyebkan sistem tidak bisa diakses karna infrastruktornya di kelola sendiri oleh pemerintah
    - Mitigasi : Menyediakan server cadangan dan backup secara rutin
2. Lonjakan akses
    - Banyak instansi yang mengakses sistem secara bersamaan sehingga kapasitras server overload
    - Mitigasi : Menggunakan load balancing, auto scaling, caching dan menyediakan server tambahan
3. Kebocoran data
    - Data-data penting seperti NIK,alamat , dan biometrik dapat berisiko dicuri atau disalahgunakan
    - Mitigasi : dengan menerapkan enkripsi, MFA, RBAC dan pengecekan secara berkala


## Diskusi bandingkan singkat dengan satu alternatif yang kalian tolak
Public cloud memiliki keunggulan di skalabilitas karena kapasistas layanannya bisa ditingkatkan dengan lebih cepat dan fleksibel sesuai kebutuhan.Namun, dari segi infrastruktur public cloud dikelola oleh penyedia layanan, sehingga pemerintah tidak memiliki kendali langsung. Untuk segi biaya, public cloud cenderung melakukan pembayaran berdasarkan penggunaan layanan, sedangkan Private cloud membutuhkan investasi awal untuk membangun server dan pusat data sendiri.

Private cloud memberikan kontrol keamanan dnan pengelolaan data yang lebih besar kepada oemerintah karna data yang disimpan ppada pusat data yang di kendalikan sendiri. Oleh karena itu, public cloud tidak kami gunakan karna kurang sesuai dengan keinginan pemerintah yang mengharuskan kendali penuh terhadap infrastruktur dan pengelolaan data sensitif. 


## Log Penggunaan AI (Level 2)

> Wajib diisi sesuai kebijakan Level 2 di [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Tulis "Tidak memakai AI" pada baris pertama jika memang tidak dipakai. Hanya untuk brainstorming ide/outline — bukan untuk kode/analisis/teks akhir.

| Tanggal | Tool AI | Prompt yang diberikan | Ringkasan saran/ide AI | Bagaimana diolah jadi tulisan/kode sendiri |
|27/11/2026|GPT|jelaskan dan sebutkan secara singkat untuk recall apa saja dalam deployement model dan karakteristik NIST|Public = umum, private = satu organisasi, community = beberapa organisasi dengan kepentingan sama, hybrid = gabungan,  karakteristik NIST => on-demand self-service = mandiri, Broad Network Access = akses jaringan, Resource Pooling = Berbagi sumber daya, Rapid Elasticity = fleksibel, Measured Service = Terukur / Pay as you go |dipahami lalu analisis opsi mana yang cocok dengan soal|

| 27/11/2026 | GPT | Apa kemungkinan masalah yang akan muncul jika Pemerintah menggunakan sistem cloud sendiri | Ai memberikan beberapa kemungkinan masalah yang akan terjadi seperti gangguan server | kami memilih beberapa resiko yang relevan lalu menambahkan mitigasinya |
