# Red Team Attack Plan — BiliCheck (Kelompok 11)

## 1. Tujuan dan ruang lingkup

Red Team menguji keamanan **VPS BiliCheck**, yaitu server Ubuntu yang menjalankan proses Node.js untuk membaca Firestore dan membuat cadangan CSV. VPS tidak berada di jalur pengukuran bilirubin; dampak yang diuji adalah akses tidak sah ke server, kebocoran data pemeriksaan, dan perubahan isi hasil ekspor.

Target pengujian adalah **Ubuntu lab `192.168.11.101`** dengan Firestore Emulator dan data dummy. Kali `192.168.11.100` menjadi Attacker Node. Firebase dan EC2 produksi tidak diuji. Tidak ada dashboard web atau API HTTP masuk pada VPS yang direplikasi.

## 2. Aset dan alur data

| Aset | Mengapa diuji |
|---|---|
| Akses SSH Ubuntu | Pintu administrasi ke skrip dan file backup |
| Data dummy pada Firestore Emulator | Sumber data yang diproses skrip ekspor |
| Skrip ekspor Node.js | Menentukan isi CSV yang dibuat VPS |
| Backup CSV | Berisi salinan data pemeriksaan dan pasien |

```text
Firestore Emulator (data dummy) → Node.js di Ubuntu → backup CSV
Kali → Ubuntu                         Security Onion memantau traffic lab
```

## 3. Aturan pengujian

1. Semua percobaan hanya pada Ubuntu lab dan data dummy.
2. Hardening Ubuntu yang sudah ada tetap menjadi kondisi awal; tidak dimatikan agar serangan berhasil.
3. Port SSH, layanan, dan lokasi CSV diperiksa di VM sebelum uji. Hasil serangan tidak diklaim sebelum ada bukti.

## 4. Skenario serangan

| ID | Kategori PBL | Target | Tools |
|---|---|---|---|
| S1 | Reconnaissance | Port dan layanan Ubuntu | Nmap |
| S2 | Exploitation/Akses | Login SSH akun dummy | SSH, Hydra |
| S3 | Web/API/Protokol IoT | Data Firestore dummy yang diekspor ke CSV | SSH, `curl` |

### S1 Pemetaan port dan layanan

**Hipotesis:** Ubuntu mungkin masih menampilkan layanan yang tidak dibutuhkan oleh VPS tanpa web API.

**Langkah rencana:**
1. Pindai port dan identifikasi layanan pada `192.168.11.101` dari Kali.
2. Cocokkan hasil dengan layanan yang memang berjalan di Ubuntu.

**Temuan bila berhasil:** port atau layanan yang tidak diperlukan dapat diakses dari Kali. Hasil scan juga menjadi dasar memilih target uji berikutnya.

**Deteksi:** traffic scanning (SYN/connect scan) terlihat oleh Security Onion sebagai NIDS alert jalur deteksi normal via jaringan.

### S2 Percobaan login SSH

**Hipotesis:** bila login password masih aktif pada akun dummy, percobaan berulang mungkin memperoleh akses atau tidak dibatasi.

**Langkah rencana:**
1. Periksa port SSH yang benar dan siapkan akun dummy khusus lab.
2. Coba daftar password kecil dengan Hydra dari Kali; hentikan setelah batas percobaan yang disepakati.
3. Catat apakah login berhasil, ditolak, atau sumber percobaan diblokir.

**Temuan bila berhasil:** akun dummy dapat dimasuki tanpa izin, atau percobaan berulang tetap diterima tanpa pembatasan.

**Deteksi:** percobaan login berulang dari satu IP terlihat oleh Security Onion sebagai NIDS alert (traffic SSH berulang) jalur deteksi normal via jaringan.

### S3 Perubahan data dummy via API Firestore Emulator

**Hipotesis:** bila akun uji non-admin memiliki akses tulis ke Firestore Emulator, data pemeriksaan dummy dapat diubah tanpa otorisasi tambahan, dan perubahan itu akan ikut terbawa ke backup CSV pada ekspor berikutnya tanpa terdeteksi di jalur NIDS.

**Langkah rencana:**
1. Melalui akun uji terpisah (red-lab, bukan rangkaian dari S2), baca dahulu nilai dokumen dummy yang ada di Firestore Emulator sebagai baseline.
2. Ubah satu field pada dokumen dummy tersebut (mis. `hasil_bilirubin`) lewat API Firestore Emulator (`curl` PATCH ke `127.0.0.1:8080`, hanya dari dalam sesi SSH yang sah, port emulator tidak dibuka ke Kali).
3. Jalankan proses ekspor CSV, lalu bandingkan nilai pada Firestore Emulator dan isi CSV sebelum vs sesudah perubahan.

**Temuan bila berhasil:** nilai dummy yang diubah tanpa otorisasi ikut terbawa ke backup CSV, ini temuan integritas data, karena tidak ada lapisan validasi/otorisasi tambahan antara penulisan ke Firestore Emulator dan proses ekspor.

**Catatan deteksi:** skenario ini dijalankan lewat sesi SSH yang sah dan akses API lewat loopback (`127.0.0.1`), sehingga **tidak akan muncul sebagai NIDS alert di Security Onion**. Deteksi untuk skenario ini harus memakai **log aplikasi/host** (log proses ekspor Node.js, atau audit log Ubuntu pada akses file CSV/Firestore Emulator) bukan traffic jaringan. Blue Team perlu menyiapkan jalur deteksi berbasis log, bukan hanya alert NIDS, untuk skenario S3.

## 5. Hal yang perlu dicek sebelum eksekusi

- Port dan metode autentikasi SSH yang sedang dipakai Ubuntu.
- Lokasi skrip ekspor serta file CSV setelah komponen lab dipasang.
- Cara akun uji menulis/mengubah satu record dummy ke Firestore Emulator.

Ketiga skenario masih berupa **rencana**. Hasilnya baru diisi setelah pengujian pada VM.