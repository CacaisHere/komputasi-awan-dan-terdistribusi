# Jurnal Proses — Tugas 12

## Platform PaaS dipilih
- Nama platform & alasan: PythonAnywhere

## Kendala saat deploy
- Error build/start yang ditemui dan cara mengatasinya:

-di render repository kami tidak muncul di daftar akun GitHub yang terhubung (karena repo milik salah satu rekan), diatasi dengan kembali dan pilih tab Public Git Repository dan memasukkan URL repositori publik tersebut secara langsung.

-terkendala syarat menambahkan metode pembayaran(meskipun free) menggunakan render, lalu beralih ke PythonAnywhere yang tidak memerlukan kartu kredit(menggunakan beginner)

-secara default, PythonAnywhere menampilkan aplikasi bawaan, lalu diatasi dengan mengubah file konfigurasi WSGI sesuai file kami agar path mengarah ke file yang tepat dan impor entry point untuk  meneruskan request ke aplikasi kami lalu melakukan reload

-sempat membuat file kosong karena kesalahan jalur pembuatan file(melalui kolom file), diatasi dengan menghapus file kosong tersebut dan membuat folder melalui kolom new directory dan mengunggah app.py ke dalamnya

## Langkah-langkah deploy:
1. Setelah berhasil login, klik 'browse file' ![langkah-1](../tugas-12-implementasi-paas/bukti/langkah-1.png)
2. Membuat directory baru ![langkah-2](../tugas-12-implementasi-paas/bukti/langkah-2.png)
3. Setelah membuat directory, lalu melakukan upload file ![langkah-3](../tugas-12-implementasi-paas/bukti/langkah-3.png)
4. Setelah selesai upload file, lalu membuka isi file ![langlah-4](../tugas-12-implementasi-paas/bukti/langkah-4.png)
5. Cek kode, lalu mengklik save ![langkah-5](../tugas-12-implementasi-paas/bukti/langkah-5.png)
6. Mengklik tab Web ![langkah-6](../tugas-12-implementasi-paas/bukti/langkah-6.png)
7. Scroll dan Mengubah konfigurasi file ![langkah-7](../tugas-12-implementasi-paas/bukti/langkah-7.png)
8. Mengganti konfigurasi file dan klik save ![langkah-8](../tugas-12-implementasi-paas/bukti/langkah-8.png)
9. Melakukann reload ![langkah-9](../tugas-12-implementasi-paas/bukti/langkah-9.png)
10. Menjalankan https://martinymimi.pythonanywhere.com/ dan https://martinymimi.pythonanywhere.com/health di browser. ![pengujian](../tugas-12-implementasi-paas/bukti/Pengujian%20Platform.png) ![pengujian-health](../tugas-12-implementasi-paas/bukti/Pengujian%20Health%20Platform.png)

## Link aplikasi aktif
- URL utama: https://martinymimi.pythonanywhere.com/
- Health check: https://martinymimi.pythonanywhere.com/health

## Log Penggunaan AI (Level 2)

> Wajib diisi sesuai kebijakan Level 2 di [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Tulis "Tidak memakai AI" pada baris pertama jika memang tidak dipakai. Hanya untuk brainstorming ide/outline — bukan untuk kode/analisis/teks akhir.

| Tanggal | Tool AI | Prompt yang diberikan | Ringkasan saran/ide AI | Bagaimana diolah jadi tulisan/kode sendiri |

| 29/12/2026 |ChatGPT|(hasil setelah py app.py) gmn cara jalaninnya?|1.buka browser Coba akses dua alamat berikut.
Halaman utama:
http://127.0.0.1:5000/
Health check:
http://127.0.0.1:5000/health|mengikuti langkah yang disarankan lalu hasil di screenshoot dan dimasukkan ke bukti|

| 29/12/2026 | (screenshot daftar repo yang ada)(screenshot daftar repo pada render) | di github harusnya repo segini, tapi di render?? | ini normal—repo milik orang lain (CacaisHere/komputasi-awan-dan-terdistribusi) memang tidak akan muncul di dropdown instalasi GitHub App Render untuk akun pribadimu. lalu membuat 2 langkah" untuk mengatasi| memilih salah satu langkah yang kami anggap cukup efektif untuk mengatasi permasalahan ini |

| 29/12/2026 | (screenshot struktur folder file kami)(screenshot field yang harsu diisi pada render di bagian start command)| diisi apa? | Isi Start Command dengan: gunicorn app.app:app | mengikuti solusi yang diberikan |
