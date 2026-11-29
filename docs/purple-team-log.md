# Purple Team Loop Log — BiliCheck (Kelompok 11)

Dokumen ini mencatat siklus Purple Team Loop (baseline → serangan → deteksi → analisis/mitigasi → verifikasi) untuk ketiga skenario pada [`attack_plan.md`](redteam/attack_plan.md), sebagai sumber data lapangan yang dirangkum dalam [`docs/final/incident_report.pdf`](final/incident_report.pdf) Bagian 4–6.

Seluruh waktu dicatat dalam UTC. Seluruh pengujian memakai Ubuntu lab `192.168.11.101`, Kali `192.168.11.100`, Security Onion `192.168.11.200`, dan data dummy/sintetis.

---

## S1 — Pemetaan Port dan Layanan (Reconnaissance)

### Tahap 1: Baseline
- Waktu (UTC): `[ISI DATA LAPANGAN]`
- Kondisi awal Ubuntu sebelum pengujian:
  ```bash
  sudo ufw status verbose
  sudo ss -lntp
  ```
- Output ringkas: `[ISI DATA LAPANGAN — port yang terbuka sebelum S1]`

### Tahap 2: Serangan
- Perintah dijalankan dari Kali:
  ```bash
  date -u
  nmap -Pn -n -p 22,80,443,1883,2222 192.168.11.101
  ```
- Waktu eksekusi (UTC): `[ISI DATA LAPANGAN]`
- Hasil scan: `[ISI DATA LAPANGAN — daftar port open/filtered/closed]`
- Evidence: `[ISI DATA LAPANGAN — nama file screenshot, lokasi]`

### Tahap 3: Deteksi
- Sumber deteksi: Security Onion (NIDS alert)
- SID yang muncul: `1000001` (KEL11 Nmap SYN Probe Detected) — konfirmasi SID aktual: `[ISI DATA LAPANGAN]`
- Waktu alert tercatat (UTC): `[ISI DATA LAPANGAN]`
- Evidence: `[ISI DATA LAPANGAN — screenshot Sguil/Squert]`

### Tahap 4: Analisis & Mitigasi
- Analisis: hanya port `2222/tcp` yang terbuka ke jaringan, konsisten dengan kontrol B1 (UFW default deny). Tidak ditemukan port tambahan yang tidak semestinya terbuka.
- Akar masalah: tidak ada — permukaan serangan sudah diminimalkan oleh hardening B1.
- Mitigasi tambahan yang diterapkan: tidak ada (baseline sudah memadai).

### Tahap 5: Verifikasi
- Pengulangan scan setelah konfirmasi tidak ada perubahan kontrol:
  ```bash
  nmap -Pn -n -p 22,80,443,1883,2222 192.168.11.101
  ```
- Waktu (UTC): `[ISI DATA LAPANGAN]`
- Hasil: `[ISI DATA LAPANGAN — konsisten dengan baseline/tidak]`
- Evidence: `[ISI DATA LAPANGAN]`

**Klasifikasi insiden (NIST SP 800-61r2):** Dampak Fungsional = None; Dampak Informasi = None; Recoverability = Regular.

---

## S2 — Percobaan Login SSH Akun Dummy (Exploitation/Akses)

### Tahap 1: Baseline
- Waktu (UTC): `[ISI DATA LAPANGAN]`
- Blue Team memeriksa status jail sebelum uji:
  ```bash
  sudo fail2ban-client status sshd
  ```
- Output: `[ISI DATA LAPANGAN — pastikan IP Kali belum ter-ban dari sesi sebelumnya]`
- Akun dummy uji yang digunakan: `[ISI DATA LAPANGAN — nama akun, tanpa mencatat password]`

### Tahap 2: Serangan
- Perintah dari Kali:
  ```bash
  printf '%s\n' salah-01 salah-02 salah-03 salah-04 salah-05 > kandidat-lab.txt
  hydra -l NAMA_AKUN_UJI -P kandidat-lab.txt -t 1 -W 2 -s 2222 ssh://192.168.11.101
  ```
- Waktu eksekusi (UTC): `[ISI DATA LAPANGAN]`
- Jumlah percobaan sampai berhenti/ter-ban: `[ISI DATA LAPANGAN]`
- Hasil: `[ISI DATA LAPANGAN — berhasil masuk / gagal semua / IP ter-ban di percobaan ke berapa]`
- Evidence: `[ISI DATA LAPANGAN — output Hydra]`

### Tahap 3: Deteksi
- Sumber deteksi: Security Onion (NIDS alert traffic SSH berulang) + Fail2ban (auto-block di sisi host)
- Perintah verifikasi di Ubuntu (Blue Team):
  ```bash
  sudo fail2ban-client status sshd
  sudo journalctl -u ssh --since "10 minutes ago" --no-pager
  sudo tail -n 30 /var/log/fail2ban.log
  ```
- Waktu ban tercatat (UTC): `[ISI DATA LAPANGAN]`
- Evidence: `[ISI DATA LAPANGAN]`

### Tahap 4: Analisis & Mitigasi
- Analisis: `[ISI DATA LAPANGAN — sesuaikan dengan hasil aktual: apakah akses diperoleh dalam batas percobaan yang diizinkan, atau seluruhnya gagal/ter-ban]`
- Akar masalah: `[ISI DATA LAPANGAN — mis. kebijakan kekuatan password akun uji, bukan mekanisme rate-limiting]`
- Mitigasi yang diterapkan Blue Team:
  - Penggantian kredensial akun dummy uji dengan kebijakan password lebih kuat
  - IP Kali tetap dalam cakupan jail Fail2ban (A3) — tidak ada pelonggaran UFW/Fail2ban

### Tahap 5: Verifikasi
- Pengulangan S2 setelah mitigasi (kredensial baru):
  ```bash
  hydra -l NAMA_AKUN_UJI -P kandidat-lab.txt -t 1 -W 2 -s 2222 ssh://192.168.11.101
  ```
- Waktu (UTC): `[ISI DATA LAPANGAN]`
- Hasil setelah mitigasi: `[ISI DATA LAPANGAN — dipastikan gagal/ter-ban lebih cepat]`
- Evidence: `[ISI DATA LAPANGAN]`

**Klasifikasi insiden (NIST SP 800-61r2):** Dampak Fungsional = Low; Dampak Informasi = Privacy Breach; Recoverability = Supplemented.

---

## S3 — Perubahan Data Dummy via API Firestore Emulator

### Tahap 1: Baseline
- Waktu (UTC): `[ISI DATA LAPANGAN]`
- Dokumen dummy awal dibaca sebelum perubahan:
  ```bash
  curl -fsS 'http://127.0.0.1:8080/v1/projects/demo-bilicheck-lab/databases/(default)/documents/pemeriksaan/uji_handover'
  ```
- Nilai awal field yang akan diuji: `[ISI DATA LAPANGAN]`

### Tahap 2: Serangan
- Dijalankan dari shell Ubuntu akun uji terpisah (`red-lab`), bukan rangkaian dari S2:
  ```bash
  curl -fsS -X PATCH -H 'Content-Type: application/json' \
    --data '{"fields":{"hasil_bilirubin":{"doubleValue":12.3}}}' \
    'http://127.0.0.1:8080/v1/projects/demo-bilicheck-lab/databases/(default)/documents/pemeriksaan/uji_handover?updateMask.fieldPaths=hasil_bilirubin'
  ```
- Waktu eksekusi (UTC): `[ISI DATA LAPANGAN]`
- Status respons API: `[ISI DATA LAPANGAN]`
- Blue Team menjalankan ekspor berikutnya:
  ```bash
  sudo systemctl start bilicheck-export.service
  sudo journalctl -u bilicheck-export.service -n 15 --no-pager
  ```
- Isi CSV setelah ekspor dibandingkan dengan baseline: `[ISI DATA LAPANGAN — nilai di CSV sebelum vs sesudah]`
- Evidence: `[ISI DATA LAPANGAN]`

### Tahap 3: Deteksi
- Sumber deteksi: **bukan NIDS** — seluruh aktivitas lewat loopback (`127.0.0.1`) di dalam sesi SSH sah, tidak melintasi `eth1` Security Onion.
- Sumber deteksi aktual: log aplikasi/host:
  ```bash
  sudo journalctl -u bilicheck-export.service -n 20 --no-pager
  sudo tail -n 50 /path/to/export_csv.log
  sudo ausearch -f /var/backups/bilicheck
  ```
- Tercatat di log: `[ISI DATA LAPANGAN — apakah log mencatat akses/perubahan ini, dan sejelas apa]`
- Evidence: `[ISI DATA LAPANGAN]`

### Tahap 4: Analisis & Mitigasi
- Analisis: data dummy yang diubah tanpa otorisasi tambahan ikut terbawa ke backup CSV — menunjukkan belum ada lapisan validasi/otorisasi antara penulisan ke Firestore Emulator dan proses ekspor.
- Akar masalah: integritas sumber data di Firestore Emulator belum punya kontrol audit tersendiri (di luar cakupan C1–C3 yang melindungi proses ekspor, bukan sumber datanya).
- Mitigasi yang diterapkan/direkomendasikan Blue Team:
  - Akun `red-lab` dibatasi hanya hak baca/tulis dokumen dummy, tanpa hak admin atas layanan ekspor (C1 tetap berlaku)
  - Dokumen dummy yang sempat diubah dikembalikan ke nilai acuan sebelum pengujian berikutnya
  - Rekomendasi: tambahkan audit rule/logging aplikasi khusus pada panggilan API Firestore Emulator (GET/PATCH), tidak hanya pada akses file backup CSV

### Tahap 5: Verifikasi
- Pengulangan S3 setelah mitigasi logging diterapkan:
  ```bash
  curl -fsS -X PATCH -H 'Content-Type: application/json' \
    --data '{"fields":{"hasil_bilirubin":{"doubleValue":[NILAI_UJI_BARU]}}}' \
    'http://127.0.0.1:8080/v1/projects/demo-bilicheck-lab/databases/(default)/documents/pemeriksaan/uji_handover?updateMask.fieldPaths=hasil_bilirubin'
  ```
- Waktu (UTC): `[ISI DATA LAPANGAN]`
- Hasil setelah mitigasi: `[ISI DATA LAPANGAN — apakah perubahan kali ini tercatat di log audit/aplikasi yang baru ditambahkan]`
- Evidence: `[ISI DATA LAPANGAN]`

**Klasifikasi insiden (NIST SP 800-61r2):** Dampak Fungsional = Low; Dampak Informasi = Integrity Loss; Recoverability = Supplemented.

---

## Ringkasan Siklus

| Skenario | Serangan Awal | Deteksi | Mitigasi | Verifikasi Ulang |
|---|---|---|---|---|
| S1 | `[ISI DATA LAPANGAN]` | NIDS (SID 1000001) | Tidak perlu (baseline memadai) | `[ISI DATA LAPANGAN]` |
| S2 | `[ISI DATA LAPANGAN]` | NIDS + Fail2ban | Penggantian kredensial | `[ISI DATA LAPANGAN]` |
| S3 | `[ISI DATA LAPANGAN]` | Log aplikasi/host (bukan NIDS) | Pembatasan hak akun + rekomendasi audit API | `[ISI DATA LAPANGAN]` |

**Catatan:** seluruh baris `[ISI DATA LAPANGAN]` di atas wajib diisi dengan waktu, output, dan rujukan screenshot/log aktual dari pengujian di VM sebelum file ini dianggap final — jangan menyalin nilai contoh (mis. `12.3`, `demo-bilicheck-lab`) sebagai bukti kalau belum benar-benar dijalankan dengan nilai tersebut.