# Purple Team Loop Log — BiliCheck (Kelompok 11)

Dokumen ini mencatat siklus Purple Team Loop (baseline → serangan → deteksi → analisis/mitigasi → verifikasi) untuk ketiga skenario pada [`attack_plan.md`](redteam/attack_plan.md), sebagai sumber data lapangan yang dirangkum dalam [`docs/final/incident_report.pdf`](final/incident_report.pdf) Bagian 4–6.

Seluruh waktu dicatat dalam UTC. Seluruh pengujian memakai Ubuntu lab `192.168.11.101`, Kali `192.168.11.100`, Security Onion `192.168.11.200`, dan data dummy/sintetis.

---

## S1 — Pemetaan Port dan Layanan (Reconnaissance)

### Tahap 1: Baseline
- Waktu (UTC): 2026-11-29, sesaat sebelum scan (±10:04)
- Kondisi awal Ubuntu sebelum pengujian:
  ```bash
  sudo ufw status verbose
  sudo ss -lntp
  ```
- Output ringkas: UFW default deny incoming; hanya layanan SSH pada `2222/tcp` yang dibuka ke jaringan.

### Tahap 2: Serangan
- Perintah dijalankan dari Kali:
  ```bash
  sudo nmap -sV -sS 192.168.11.101
  ```
- Waktu eksekusi (UTC): 2026-11-29 ±10:04 (durasi scan 8,94 detik)
- Hasil scan: host aktif; 999 port TCP berstatus *filtered* (tanpa respons); hanya `2222/tcp` berstatus *open* (ssh, OpenSSH 9.6p1 Ubuntu). Deteksi versi layanan berhasil diperoleh penyerang.

### Tahap 3: Deteksi
- Sumber deteksi: Security Onion (NIDS alert)
- SID yang muncul: `1000001` (KEL11 Nmap SYN Probe Detected), disertai sejumlah alert `ET SCAN` untuk probe port MSSQL (1433), Oracle (1521), VNC (5900–5920), PostgreSQL (5432), dan MySQL (3306).
- Waktu alert tercatat (UTC): 2026-11-29 ±10:04, bersamaan dengan waktu scan.

### Tahap 4: Analisis & Mitigasi
- Analisis: hanya port `2222/tcp` yang terbuka ke jaringan, konsisten dengan kontrol B1 (UFW default deny). Port lain tidak merespons (*filtered*). Informasi yang bocor ke penyerang terbatas pada keberadaan layanan SSH dan versinya.
- Akar masalah: tidak ada — permukaan serangan sudah diminimalkan oleh hardening B1.
- Mitigasi tambahan yang diterapkan: tidak ada (baseline sudah memadai).

### Tahap 5: Verifikasi
- Pengulangan scan setelah konfirmasi tidak ada perubahan kontrol:
  ```bash
  sudo nmap -sV -sS 192.168.11.101
  ```
- Hasil: konsisten dengan baseline; hanya `2222/tcp` terbuka.

**Klasifikasi insiden (NIST SP 800-61r2):** Dampak Fungsional = None; Dampak Informasi = None; Recoverability = Regular.

---

## S2 — Percobaan Login SSH Akun Dummy (Exploitation/Akses)

### Tahap 1: Baseline
- Waktu (UTC): 2026-11-29, sebelum serangan (±10:05)
- Blue Team memeriksa status jail sebelum uji:
  ```bash
  sudo systemctl is-active fail2ban
  sudo fail2ban-client status sshd
  ```
- Output: Fail2ban `active`; jail `sshd` dengan 0 failed dan 0 banned, IP Kali belum ter-ban.
- Akun dummy uji yang digunakan: `redlab` (password tidak dicatat)

### Tahap 2: Serangan
- Perintah dari Kali:
  ```bash
  hydra -l redlab -P ~/wordlist.txt -s 2222 -t 1 -W 2 -f ssh://192.168.11.101
  ```
- Waktu eksekusi (UTC): 2026-11-29 10:05:20 – 10:05:25
- Jumlah percobaan sampai berhenti: 5 percobaan login
- Hasil: berhasil masuk. Hydra menemukan 1 pasangan kredensial valid untuk akun `redlab` (password uji lemah), kemudian login SSH ke Ubuntu berhasil dilakukan dan sesi ditutup dengan `exit`.

### Tahap 3: Deteksi
- Sumber deteksi: Security Onion (NIDS alert traffic SSH berulang) + Fail2ban (auto-block di sisi host)
- Alert yang muncul: `KEL11 SSH Connection Attempt 2222`, `KEL11 SSH Failed Password (Ubuntu host log)`, serta `[OSSEC] PAM: User login failed`.
- Perintah verifikasi di Ubuntu (Blue Team):
  ```bash
  sudo fail2ban-client status sshd
  sudo journalctl -u ssh --since "10 minutes ago" --no-pager
  sudo tail -n 30 /var/log/fail2ban.log
  ```
- Status jail setelah serangan ulang: 11 failed, 1 banned (IP Kali `192.168.11.100`).

### Tahap 4: Analisis & Mitigasi
- Analisis: akses berhasil diperoleh dalam 5 percobaan karena akun uji memakai password yang lemah. Fail2ban dan NIDS mendeteksi aktivitas, tetapi tidak mencegah keberhasilan login pada percobaan awal.
- Akar masalah: kebijakan kekuatan password akun uji, bukan mekanisme rate-limiting.
- Mitigasi yang diterapkan Blue Team:
  - Penggantian kredensial akun dummy uji (`passwd redlab`) dengan password yang lebih kuat
  - IP Kali tetap dalam cakupan jail Fail2ban (A3) — tidak ada pelonggaran UFW/Fail2ban

### Tahap 5: Verifikasi
- Pengulangan S2 setelah mitigasi (kredensial baru):
  ```bash
  hydra -l redlab -P ~/wordlist.txt -s 2222 -t 1 -W 2 -f ssh://192.168.11.101
  ```
- Hasil setelah mitigasi: tidak ada kredensial valid yang ditemukan dan IP Kali ter-ban oleh Fail2ban (status jail: 1 banned).

**Klasifikasi insiden (NIST SP 800-61r2):** Dampak Fungsional = Low; Dampak Informasi = Privacy Breach; Recoverability = Supplemented.

---

## S3 — Perubahan Data Dummy via API Firestore Emulator

### Tahap 1: Baseline
- Waktu (UTC): 2026-11-29 14:10:51
- Dokumen dummy awal dibaca sebelum perubahan:
  ```bash
  curl -fsS 'http://127.0.0.1:8080/v1/projects/demo-bilicheck-lab/databases/(default)/documents/pemeriksaan/uji_s3'
  ```
- Nilai awal field yang akan diuji: `8.2`

### Tahap 2: Serangan
- Dijalankan dari shell Ubuntu akun uji terpisah (`redlab`):
  ```bash
  cat "/var/backups/bilicheck/$(date -u +%F)/pemeriksaan.csv"
  # Hasil: cat: /var/backups/bilicheck/2026-11-29/pemeriksaan.csv: Permission denied (C2 bekerja)

  DOC='http://127.0.0.1:8080/v1/projects/demo-bilicheck-lab/databases/(default)/documents/pemeriksaan/uji_s3'
  curl -fsS -X PATCH -H 'Content-Type: application/json'   -d '{"fields":{"hasil_bilirubin":{"doubleValue":76.9}}}' "$DOC"
  ```
- Waktu eksekusi (UTC): 2026-11-29 14:14:18
- Status respons API: `200 OK` (berhasil mengubah data)
- Blue Team menjalankan ekspor berikutnya:
  ```bash
  sudo systemctl start bilicheck-export.service
  ```
- Isi CSV setelah ekspor dibandingkan dengan baseline: nilai berubah dari `8.2` menjadi `76.9` di dalam CSV. Integritas data rusak.
- Evidence: `S3_redlab_patch_success.png`, `S3_csv_berubah.png`

### Tahap 3: Deteksi
- Sumber deteksi: **bukan NIDS** — seluruh aktivitas lewat loopback (`127.0.0.1`) di dalam sesi SSH sah, tidak melintasi `eth1` Security Onion.
- Sumber deteksi aktual: log aplikasi/host:
  ```bash
  sudo journalctl -u bilicheck-export.service -n 20 --no-pager
  ```
- Tercatat di log: log host hanya mencatat proses ekspor berjalan normal, tidak mencatat perubahan data di API Emulator.
- Evidence: `S3_log_ekspor.png`

### Tahap 4: Analisis & Mitigasi
- Analisis: data dummy yang diubah tanpa otorisasi ikut terbawa ke backup CSV. Hal ini terjadi karena Emulator Firebase sebelumnya berjalan tanpa Security Rules (allow all), sehingga akun lokal non-admin (`redlab`) dapat melakukan PATCH.
- Mitigasi yang diterapkan Blue Team:
  - Membuat file `firestore.rules` dan mendaftarkannya ke `firebase.json`:
    ```json
    {
      "firestore": {
        "rules": "firestore.rules"
      }
    }
    ```
  - Isi `firestore.rules` membatasi operasi write hanya untuk akun `bilicheck`:
    ```javascript
    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /pemeriksaan/{doc} {
          allow read: if true;
          allow write: if request.auth != null && request.auth.token.email == 'bilicheck@demo-bilicheck-lab.iam.gserviceaccount.com';
        }
      }
    }
    ```
  - Setelah file dibuat, Emulator di-restart agar aturan aktif.

### Tahap 5: Verifikasi
- Pengulangan S3 setelah mitigasi (rules) diterapkan, kembali dari shell `redlab`:
  ```bash
  DOC='http://127.0.0.1:8080/v1/projects/demo-bilicheck-lab/databases/(default)/documents/pemeriksaan/uji_s3'
  curl -fsS -X PATCH -H 'Content-Type: application/json'   -d '{"fields":{"hasil_bilirubin":{"doubleValue":6.9}}}' "$DOC"
  ```
- Waktu (UTC): 2026-11-29 14:16:00 (estimasi)
- Hasil setelah mitigasi: `curl: (22) The requested URL returned error: 403`. Perubahan ditolak oleh Emulator. Ekspor selanjutnya dipastikan tetap aman pada nilai sebelumnya.
- Evidence: `S3_redlab_patch_403.png`

**Klasifikasi insiden (NIST SP 800-61r2):** Dampak Fungsional = Low; Dampak Informasi = Integrity Loss; Recoverability = Supplemented.

---

## Ringkasan Siklus

| Skenario | Serangan Awal | Deteksi | Mitigasi | Verifikasi Ulang |
|---|---|---|---|---|
| S1 | `nmap -sV -sS` — hanya `2222/tcp` terbuka | NIDS (SID 1000001 + ET SCAN) | Tidak perlu (baseline memadai) | Hasil konsisten dengan baseline |
| S2 | Hydra 5 percobaan — kredensial lemah berhasil, login SSH sukses | NIDS + Fail2ban (11 failed, 1 banned) | Penggantian kredensial | Kredensial baru tidak ditemukan, IP Kali ter-ban |
| S3 | PATCH Firestore (`hasil_bilirubin` 8.2 → 76.9) — data ikut ke CSV; baca backup → Permission denied | Log aplikasi/host (bukan NIDS); perubahan data tidak tercatat | Firestore Security Rules (tulis hanya akun `bilicheck`) | PATCH ulang ditolak (HTTP 403) |
