# TEK1314-2026-Kel11-KelasB
Kelompok 11 Siber Security TEK61-B

## Skenario Proyek

Proyek ini mensimulasikan SOC Engagement untuk mengamankan infrastruktur backend proyek IoT **BiliCheck**, dengan tiga entitas utama:
- **Attacker Node** — Kali Linux, berperan sebagai penyerang.
- **Target Node (Korban)** — Ubuntu Server, replika VPS backend BiliCheck (Node.js export script + Firestore Emulator, menghasilkan backup CSV dari data pemeriksaan dummy).
- **Monitoring Node** — Security Onion, memantau seluruh segmen jaringan kelompok untuk mendeteksi aktivitas mencurigakan.

Detail pemetaan tech stack asli → replika ada di [`docs/presentation-minggu9/tech_stack_declaration.md`](docs/presentation-minggu9/tech_stack_declaration.md). Detail topologi jaringan dan skema IP tersedia di folder [`docs/Design/`](docs/Design/) (`topology.png` dan `ip_plan.md`).

## Ringkasan Akhir Proyek (Fase 3)

Proyek ini menjalankan siklus penuh SOC Engagement: hardening baseline (Minggu 9, 11 kontrol kategori A–C) → tiga skenario simulasi serangan (Reconnaissance, Exploitation/Akses, dan perubahan data tanpa otorisasi via API) → deteksi dan mitigasi Purple Team Loop (Minggu 10–11) → analisis forensik mengikuti NIST SP 800-61r2 (Minggu 12) → remediasi dan sintesis akhir (Minggu 13).

Temuan utama: kontrol jaringan (UFW, perubahan port SSH, Fail2ban) efektif menahan reconnaissance dan membatasi brute force, tetapi skenario S3 menunjukkan blind spot nyata — aktivitas yang berjalan lewat sesi SSH sah dan loopback lokal (`127.0.0.1`) tidak terlihat oleh NIDS (Security Onion), dan deteksinya wajib mengandalkan log aplikasi/host. Rincian lengkap ada di Incident Report final.

## Dokumen & Artefak

| Dokumen | Deskripsi |
|---|---|
| [`docs/Design/ip_plan.md`](docs/Design/ip_plan.md) | Topologi jaringan dan skema IP |
| [`docs/presentation-minggu9/tech_stack_declaration.md`](docs/presentation-minggu9/tech_stack_declaration.md) | Pemetaan tech stack asli BiliCheck → Target Node replika |
| [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md) | 11 kontrol hardening (kategori A–C) beserta bukti sebelum/sesudah |
| [`docs/redteam/attack_plan.md`](docs/redteam/attack_plan.md) | Hipotesis resmi tiga skenario serangan (S1–S3) |
| [`docs/purple-team-log.md`](docs/purple-team-log.md) | Catatan baseline → serangan → deteksi → mitigasi → verifikasi per skenario |
| [`docs/final/Incident_report.pdf`](docs/final/Incident_report.pdf) | Incident Report final (struktur NIST SP 800-61r2) |
| [Video Demo (Google Drive)](https://drive.google.com/file/d/1wEJlyFnBjP_jpyIm7JA44LWOqz4vmRRJ/view?usp=sharing) | Video demo siklus Purple Team Loop |
| [`docs/presentation-final/slides.pdf`](docs/presentation-final/slides.pdf) | Slide presentasi final |

## Tim Kelompok 11

| Nama | NIM | Peran |
|---|---|---|
| Raditya Rakha Irianto | J0404241113 | Lead — Project Management |
| Nala Arham Rozana | J0404241077 | Red Team — Penetration Testing |
| Faiz Aidil Baihaqi | J0404241023 | Blue Team — Defense & Hardening |

Mata kuliah TEK1314 Keamanan Siber, D4 Teknologi Rekayasa Komputer, Sekolah Vokasi IPB University. Dosen: SNN.