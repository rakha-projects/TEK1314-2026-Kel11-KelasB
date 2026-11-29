# IP Plan — Kelompok 11 (TEK1314 Keamanan Siber)

**Subnet Kelompok :** `192.168.11.0/24`

| Hostname | IP Address | OS | Peran |
| --- | --- | --- | --- |
| Attacker Node | 192.168.11.100 | Kali Linux | Menjalankan tiga skenario Red Team (S1–S3) |
| Target Node | 192.168.11.101 | Ubuntu Server 24.04 | Replika VPS backend BiliCheck — Node.js export script + Firestore Emulator |
| Monitoring Node | - | Security Onion | Memantau traffic jaringan lab secara pasif |

**Subnet Mask:** `255.255.255.0`

**Hostname Target Node:** `SRV-WEB-KEL11`

## Monitoring Node Dual-Interface

Berbeda dari Attacker Node dan Target Node, Security Onion **tidak memiliki satu alamat IP tunggal pada subnet `192.168.11.0/24`** — ini desain sengaja untuk sensor NIDS mode TAP/mirror pasif, bukan kekurangan konfigurasi:

| Interface | IP Address | Fungsi |
| --- | --- | --- |
| eth0 | 10.0.2.15 | Manajemen Security Onion sendiri (akses Sguil, Squert, SSH ke akun `analyst`) |
| eth1 | **(promiscuous/monitor-only)** | Menerima mirror/copy traffic dari segmen `192.168.11.0/24` secara pasif; Snort berjalan dengan `-i eth1` |

Karena eth1 tidak punya IP, Security Onion **tidak bisa dijadikan tujuan serangan langsung** dan tidak ikut serta sebagai node aktif di subnet `192.168.11.0/24` — ia murni mengamati salinan traffic antara Kali ↔ Ubuntu tanpa berada di jalur data. Verifikasi interface ini dengan `ip -br a` di VM Security Onion sebelum setiap sesi pengujian (lihat panduan handover lab).

## Port dan Layanan Target Node

Target Node **tidak menjalankan web server** — VPS asli yang direplikasi bersifat headless (lihat [`tech_stack_declaration.md`](../presentation-minggu9/tech_stack_declaration.md)), sehingga tidak ada port 80/443 yang relevan diuji. Port dan layanan yang relevan untuk Target Node setelah hardening (kontrol A1–B4 pada [`hardening_checklist.md`](../blueteam/hardening_checklist.md)):

| Port | Layanan | Keterangan | Dapat diakses dari |
| --- | --- | --- | --- |
| 2222/tcp | SSH | Port default (22) diubah ke 2222 (kontrol A2); satu-satunya port yang diizinkan UFW (kontrol B1) | Jaringan lab (Kali) |
| 8080/tcp | Firestore Emulator (REST API) | Dibatasi bind ke `127.0.0.1` saja (kontrol B2) — tidak terekspos ke jaringan | Hanya loopback Target Node sendiri |
| 4000/tcp | Firestore Emulator UI | Sama seperti di atas, hanya `127.0.0.1` (kontrol B2) | Hanya loopback Target Node sendiri |

Port selain 2222 **tidak boleh terlihat terbuka** dari Kali — ini yang divalidasi langsung oleh skenario S1 (Nmap) pada [`attack_plan.md`](../redteam/attack_plan.md).

## Riset Red Team

| ID | Kategori | Port/Aset yang Diuji | Potensi Celah |
| --- | --- | --- | --- |
| S1 | Reconnaissance | 2222 (dan validasi port lain tetap tertutup) | Port/layanan tambahan yang tidak semestinya terbuka akibat kesalahan konfigurasi UFW |
| S2 | Exploitation/Akses | 2222 (SSH) | Autentikasi password yang masih aktif pada akun non-admin; efektivitas Fail2ban (A3) |
| S3 | Web/API/Protokol IoT | 8080 (Firestore Emulator, diakses hanya lewat loopback dari sesi SSH sah) | Perubahan data dummy tanpa otorisasi tambahan yang ikut terbawa ke backup CSV |

Rincian hipotesis, langkah, dan hasil tiap skenario ada di [`attack_plan.md`](../redteam/attack_plan.md)