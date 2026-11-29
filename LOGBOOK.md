# LOGBOOK — Kelompok 11 (TEK1314 Keamanan Siber)

**Skenario Proyek:** SOC Engagement — mengamankan VPS backend BiliCheck/BILINOVA (Node.js export script + Firestore Emulator) sebagai Target Node, diuji oleh Attacker Node (Kali Linux), dipantau Monitoring Node (Security Onion).

---

## Minggu 3 — Design Phase
- Merancang topologi logis (Attacker Node, Target Node, Monitoring Node).
- Menyusun skema IP Address: subnet `192.168.11.0/24`.
- Menentukan OS Target: Ubuntu Server, direncanakan sebagai replika VPS backend BiliCheck (Node.js export script + Firestore Emulator).

## Minggu 5
- Instalasi dan konfigurasi Security Onion sebagai Monitoring Node (`192.168.11.200`).
- Verifikasi logging: pengujian ICMP dari Attacker ke Target, dikonfirmasi tercatat di dashboard Sguil/Squert.

## Minggu 6
- Hardening Target Node (Ubuntu Server):
  - Konfigurasi firewall UFW.
  - Menonaktifkan service yang tidak diperlukan.
  - Pembuatan user non-root (`analyst`) untuk administrasi.
  - Update security patch sistem.
- Penetapan hostname standar: `SRV-WEB-KEL11`.

## Minggu 7
- Finalisasi Baseline Report (`docs/phase-1-baseline/baseline-report.md`).
- Persiapan demo progres: topologi review, hardening walkthrough, logging verification live.

## Minggu 8 — UTS Praktikum
- Tidak ada aktivitas proyek PBL (jadwal UTS).

## Minggu 9 — Case Study & Checkpoint
- Finalisasi Deklarasi Tech Stack (`docs/presentation-minggu9/tech_stack_declaration.md`): memetakan backend self-hosted BiliCheck (VPS Node.js + Firestore Emulator + CSV backup) ke Target Node replika; VPS asli bersifat headless (tanpa dashboard), sehingga tidak ada komponen dashboard yang direplikasi.
- Menyusun checklist hardening (`docs/blueteam/hardening_checklist.md`), 12 kontrol lintas kategori A/B/C, termasuk pembatasan Firestore Emulator hanya bind ke `127.0.0.1`.
- Menyusun Attack Plan Fase 2 (`docs/redteam/attack_plan.md`): 3 skenario (Reconnaissance, Exploitation/Akses, formula injection pada ekspor CSV) beserta catatan jalur deteksi masing-masing — S1/S2 terdeteksi sebagai NIDS alert di Security Onion, S3 memerlukan deteksi berbasis log aplikasi/host karena dieksekusi lewat sesi SSH yang sah.
- Review arah proyek: skenario web app rentan (DVWA, SQLi/XSS) yang dipakai Minggu 3–7 digantikan dengan replika VPS BiliCheck yang lebih sesuai tech stack asli (Node.js + Firestore, tanpa dashboard web).
- Memperbaiki `baseline-report.md` dan `README.md` agar konsisten dengan skenario baru.
- Persiapan slide presentasi checkpoint Minggu ke-9.

## Minggu 10 — Eksekusi S1 & Awal Purple Team Loop
- Eksekusi S1 (Nmap) dari Kali ke Ubuntu `192.168.11.101`, validasi hanya port `2222/tcp` yang terbuka ke jaringan (konsisten kontrol B1).
- Konfirmasi alert Security Onion untuk S1 (SID scan terdeteksi), cross-check waktu UTC Kali ↔ Security Onion.
- Mulai pengisian `docs/purple-team-log.md` bagian S1 (Tahap 1–3).
- Catatan: isi baris ini dengan tanggal/waktu aktual dan ringkasan hasil scan begitu S1 selesai dijalankan di VM.

## Minggu 11 — Eksekusi S2 & S3, Purple Team Loop Tahap 4–5
- Koordinasi dengan Blue Team: penyiapan akun dummy khusus uji S2, dan akun terpisah `red-lab` untuk S3 (tanpa hak admin).
- Eksekusi S2 (Hydra, 5 kandidat password dummy) dari Kali ke port 2222; pencatatan status Fail2ban sebelum/sesudah percobaan.
- Eksekusi S3 (perubahan field dummy via API Firestore Emulator dari shell Ubuntu akun `red-lab`), verifikasi perubahan terbawa ke CSV ekspor berikutnya.
- Blue Team menerapkan mitigasi: penggantian kredensial akun dummy S2, pembatasan hak akun `red-lab` pada S3.
- Verifikasi ulang (Tahap 5 Purple Team Loop) untuk S1, S2, S3 setelah mitigasi — hasil dicatat di `docs/purple-team-log.md`.
- Revisi `attack_plan.md`: skenario S3 diubah dari pengujian formula injection (`=1+1`) menjadi pengujian perubahan/pemasukan data dummy tanpa otorisasi yang terbawa ke backup CSV — menyesuaikan temuan aktual di lab, bukan lagi menguji interpretasi formula spreadsheet.

## Minggu 12 — Forensik Digital & Incident Response (NIST SP 800-61r2)
- Klasifikasi insiden per skenario (Dampak Fungsional, Dampak Informasi, Recoverability) mengikuti NIST SP 800-61r2, dituangkan ke draf Incident Report Bagian 4 (Detection & Analysis).
- Analisis akar masalah per skenario: S1 tidak ada celah (permukaan serangan sudah minim), S2 celah pada kebijakan kekuatan password (bukan rate-limiting), S3 celah pada belum adanya audit/validasi di sumber data Firestore Emulator.
- Penyusunan draf Containment, Eradication & Recovery (Bagian 5 Incident Report) berdasarkan mitigasi yang sudah diterapkan Minggu 11.

## Minggu 13 — Remediasi IoT & Finalisasi Dokumen
- Penyusunan rekomendasi lanjutan untuk proyek IoT BiliCheck asli (di luar penilaian PBL): Firestore Security Rules produksi, audit kredensial VPS relay FCM, logging aplikasi terpusat.
- Finalisasi `docs/purple-team-log.md` dengan seluruh data lapangan (waktu, output, evidence) dari Minggu 10–12.
- Review konsistensi seluruh dokumen Minggu 1–13 (topologi, IP plan, hardening checklist, attack plan, purple team log) sebelum disusun jadi Incident Report final.
- Perbaikan path `docs/Design/` → `docs/design/` dan pembaruan tautan di `README.md` agar konsisten (case-sensitive di GitHub).

## Minggu 14–15 — Final Presentation & Penyerahan Artefak (Fase 3)
- Penyusunan Incident Report final (`docs/final/incident_report.pdf`) mengikuti struktur NIST SP 800-61r2 (Bagian V Panduan PBL Minggu 14-15).
-  Perekaman video demo Purple Team Loop (`docs/final/video_demo.mp4` atau tautan di README), menunjukkan minimal satu siklus penuh: serangan → deteksi/tidak terdeteksi → mitigasi → verifikasi ulang berhasil.
- Penyusunan slide presentasi final (`docs/presentation-final/slides.pdf`), 10-12 slide sesuai struktur Bagian VII: ringkasan proyek, ringkasan eksekutif, status akhir hardening, demo, hasil deteksi & mitigasi seluruh skenario, kendala & pembelajaran, rekomendasi lanjutan.
- Pembaruan `README.md` dengan ringkasan akhir proyek dan tautan ke seluruh dokumen Fase 1-3.
- Mengunggah seluruh artefak ke GitHub sebelum praktikum Minggu ke-14 dimulai