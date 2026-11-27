# Laporan Praktikum Jaringan Komputer — Modul Terakhir
## Babak 1: Membangun Geofront (Soal 1–5)

| | |
|---|---|
| Nama / NRP | Zidny Ilman Nafi'an |
| Kelompok | K-65
| Prefix IP kelompok | `10.96.0.0/16` |
| Platform | GNS3 (router Linux berbasis container, switch Ethernet, NAT1) |
| Mata kuliah / Modul | Jarkom / Modul 5 |

## Daftar Isi
1. [Ringkasan](#1-ringkasan)
2. [Topologi dan Asumsi](#2-topologi-dan-asumsi)
3. [Soal 1 — Markas Tanpa Peta (VLSM)](#3-soal-1--markas-tanpa-peta-vlsm)
4. [Soal 2 — Geofront Gelap Gulita (IP Interface dan Forwarding)](#4-soal-2--geofront-gelap-gulita-ip-interface-dan-forwarding)
5. [Soal 3 — Pulau-pulau yang Terpisah (Routing Statis)](#5-soal-3--pulau-pulau-yang-terpisah-routing-statis)
6. [Soal 4 — Haus Kabar dari Dunia Luar (NAT dan DNS)](#6-soal-4--haus-kabar-dari-dunia-luar-nat-dan-dns)
7. [Soal 5 — Pintu Depan Dikunci Rapat (Firewall)](#7-soal-5--pintu-depan-dikunci-rapat-firewall)
8. [Kesimpulan](#9-kesimpulan)

## File dalam Repositori

| File | Isi |
|---|---|
| `README.md` | Laporan ini |
| `gendo.sh` | Skrip konfigurasi Gendo (soal 2–5) |
| `network-config-geofront.md` | Isi *network configuration* seluruh router dan node |
| `img/` | Screenshot bukti |

---

## 1. Ringkasan

Jaringan Geofront terdiri dari **17 router**, **17 LAN**, dan **16 link router–router**. Seluruh alamat dialokasikan dari `10.96.0.0/16` dengan VLSM, dihubungkan dengan routing statis yang diringkas, diberi akses internet lewat satu pintu keluar (Gendo + NAT1) dengan NAT, lalu dikunci dengan firewall `iptables` pada Gendo.

| Soal | Hasil |
|---|---|
| 1 | Tabel VLSM 17 LAN + 16 link, pohon IP, hitungan satu subnet |
| 2 | IP tiap interface router terpasang, IP forwarding aktif, semua link berhasil di-ping dari kedua ujung |
| 3 | Routing statis dengan rute diringkas; Armisael berhasil ping ke Lilith, Sachiel, dan Comm-Net |
| 4 | NAT `MASQUERADE` untuk prefix internal; Armisael dan Lilith berhasil ping `8.8.8.8` dan `deb.debian.org` |
| 5 | Policy INPUT dan FORWARD = DROP dengan 4 aturan izin; internet dari Armisael tetap berjalan |

---

## 2. Topologi dan Asumsi

<img width="898" height="735" alt="image" src="https://github.com/user-attachments/assets/995e60b8-ef25-4a1f-ab6d-36a9426c1758" />

*Gambar 0.1. Topologi Geofront di GNS3 (dengan label interface)*

Topologi memiliki Gendo sebagai router pusat dan satu-satunya yang terhubung ke NAT1. Tujuh router terhubung langsung ke Gendo (Hikari, Yui, Fuyutsuki, Shigeru, Asuka, Misato, Kaji); sisanya membentuk cabang di bawahnya:

- Hikari → Kaworu
- Yui → Rei, Mari, Shinji
- Fuyutsuki → Maya, Toji
- Shigeru → Makoto
- Asuka → Kensuke, Ritsuko

**Asumsi dan keputusan desain**

1. **Gateway memakai satu alamat usable.** Kebutuhan alamat sebuah LAN = jumlah host + 1 (gateway). Akibatnya Garden (14 + 1 = 15) membutuhkan `/27`, bukan `/28`.
2. **Alamat node** mengikuti glosarium: gateway = IP usable pertama, node berikutnya urut sesuai tabel host/gambar. Pada Switch-Medic dipakai urutan tabel soal (Pen-Pen `10.96.3.194`, Medic-Bay `10.96.3.195`).
3. **Urutan alokasi link** tidak ditentukan soal. Link dikelompokkan per cabang dan diselaraskan ke batas `/29` supaya bisa diringkas pada routing (soal 3). Sisi atas link (dekat Gendo) mendapat IP `.1`, sisi bawah `.2`.
4. **Nomor interface** pada router mengikuti kabel di GNS3 (lihat tabel pemetaan di soal 2).
5. Node `Unit-00` sempat bernama `Unit-03` di GNS3, lalu dikoreksi sesuai soal.

---

## 3. Soal 1 — Markas Tanpa Peta (VLSM)

### 3.1 Langkah

1. Hitung kebutuhan alamat tiap LAN: **host + 1 gateway**.
2. Tentukan prefix terkecil yang muat: usable = 2ⁿ − 2 ≥ kebutuhan, prefix = 32 − n.
3. Urutkan dari kebutuhan terbesar. Tie-break sesuai soal: ukuran sama → **LAN dulu daripada link** → urutan tabel.
4. Alokasikan berurutan dari `10.96.0.0` tanpa tumpang tindih. 16 link memakai `/30` (2 usable).
5. Hitung gateway (usable pertama), broadcast, IP terpakai, dan sisa.

### 3.2 Contoh hitungan satu subnet (Quarters)

- Kebutuhan = 500 host + 1 gateway = **501** alamat usable
- n = 8 → 2⁸ − 2 = 254 (kurang); n = 9 → 2⁹ − 2 = **510 ≥ 501** (cukup)
- Host bit = 9, prefix = 32 − 9 = **/23** (mask `255.255.254.0`, blok 512 alamat)
- Network `10.96.0.0`, broadcast `10.96.1.255`, usable `10.96.0.1` – `10.96.1.254`
- Gateway = `10.96.0.1` (Rei), sisa = 510 − 501 = **9**

Kasus batas yang diperhatikan: **Lab** (3 + 2 + 1 = 6) pas dengan 6 usable milik `/29`; **Garden** (14 + 1 = 15) melebihi 14 usable milik `/28` sehingga naik ke `/27`.

### 3.3 Tabel VLSM — 17 LAN

| No | Switch | Router gateway | Kebutuhan | Prefix | Network | Gateway | Broadcast | IP terpakai | Sisa |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Switch-Quarters | Rei | 500 + 1 gw = 501 | /23 | 10.96.0.0/23 | 10.96.0.1 | 10.96.1.255 | 501 | 9 |
| 2 | Switch-Comm | Hikari | 200 + 1 gw = 201 | /24 | 10.96.2.0/24 | 10.96.2.1 | 10.96.2.255 | 201 | 53 |
| 3 | Switch-Hangar | Yui | 100 + 1 gw = 101 | /25 | 10.96.3.0/25 | 10.96.3.1 | 10.96.3.127 | 101 | 25 |
| 4 | Switch-Bunker | Kensuke | 55 + 1 gw = 56 | /26 | 10.96.3.128/26 | 10.96.3.129 | 10.96.3.191 | 56 | 6 |
| 5 | Switch-Medic | Maya | 1 + 25 + 1 gw = 27 | /27 | 10.96.3.192/27 | 10.96.3.193 | 10.96.3.223 | 27 | 3 |
| 6 | Switch-Relay | Kaworu | 25 + 1 gw = 26 | /27 | 10.96.3.224/27 | 10.96.3.225 | 10.96.3.255 | 26 | 4 |
| 7 | Switch-Garden | Shinji | 14 + 1 gw = 15 | /27 | 10.96.4.0/27 | 10.96.4.1 | 10.96.4.31 | 15 | 15 |
| 8 | Switch-Dock | Mari | 12 + 1 gw = 13 | /28 | 10.96.4.32/28 | 10.96.4.33 | 10.96.4.47 | 13 | 1 |
| 9 | Switch-Lab | Ritsuko | 3 + 2 + 1 gw = 6 | /29 | 10.96.4.48/29 | 10.96.4.49 | 10.96.4.55 | 6 | 0 |
| 10 | Switch-Terminal | Fuyutsuki | 3 + 1 gw = 4 | /29 | 10.96.4.56/29 | 10.96.4.57 | 10.96.4.63 | 4 | 2 |
| 11 | Switch-Cage | Misato | 3 + 1 gw = 4 | /29 | 10.96.4.64/29 | 10.96.4.65 | 10.96.4.71 | 4 | 2 |
| 12 | Switch-Dogma | Toji | 2 + 1 gw = 3 | /29 | 10.96.4.72/29 | 10.96.4.73 | 10.96.4.79 | 3 | 3 |
| 13 | Switch-Monolith | Shigeru | 2 + 1 gw = 3 | /29 | 10.96.4.80/29 | 10.96.4.81 | 10.96.4.87 | 3 | 3 |
| 14 | Switch-Radar | Makoto | 4 + 1 gw = 5 | /29 | 10.96.4.88/29 | 10.96.4.89 | 10.96.4.95 | 5 | 1 |
| 15 | Switch-Archive | Asuka | 1 + 1 gw = 2 | /30 | 10.96.4.96/30 | 10.96.4.97 | 10.96.4.99 | 2 | 0 |
| 16 | Switch-Intel | Kaji | 1 + 1 gw = 2 | /30 | 10.96.4.100/30 | 10.96.4.101 | 10.96.4.103 | 2 | 0 |
| 17 | Switch-Cmd | Gendo | 1 + 1 gw = 2 | /30 | 10.96.4.104/30 | 10.96.4.105 | 10.96.4.107 | 2 | 0 |

### 3.4 Tabel VLSM — 16 link router–router (semua /30)

| No | Link | Network | IP sisi atas | IP sisi bawah | Broadcast | Terpakai | Sisa |
|---|---|---|---|---|---|---|---|
| L1 | Gendo – Hikari | 10.96.4.108/30 | Gendo: 10.96.4.109 | Hikari: 10.96.4.110 | 10.96.4.111 | 2 | 0 |
| L2 | Hikari – Kaworu | 10.96.4.112/30 | Hikari: 10.96.4.113 | Kaworu: 10.96.4.114 | 10.96.4.115 | 2 | 0 |
| L3 | Gendo – Yui | 10.96.4.116/30 | Gendo: 10.96.4.117 | Yui: 10.96.4.118 | 10.96.4.119 | 2 | 0 |
| L4 | Yui – Rei | 10.96.4.120/30 | Yui: 10.96.4.121 | Rei: 10.96.4.122 | 10.96.4.123 | 2 | 0 |
| L5 | Yui – Mari | 10.96.4.124/30 | Yui: 10.96.4.125 | Mari: 10.96.4.126 | 10.96.4.127 | 2 | 0 |
| L6 | Yui – Shinji | 10.96.4.128/30 | Yui: 10.96.4.129 | Shinji: 10.96.4.130 | 10.96.4.131 | 2 | 0 |
| L7 | Gendo – Fuyutsuki | 10.96.4.132/30 | Gendo: 10.96.4.133 | Fuyutsuki: 10.96.4.134 | 10.96.4.135 | 2 | 0 |
| L8 | Fuyutsuki – Maya | 10.96.4.136/30 | Fuyutsuki: 10.96.4.137 | Maya: 10.96.4.138 | 10.96.4.139 | 2 | 0 |
| L9 | Fuyutsuki – Toji | 10.96.4.140/30 | Fuyutsuki: 10.96.4.141 | Toji: 10.96.4.142 | 10.96.4.143 | 2 | 0 |
| L10 | Gendo – Shigeru | 10.96.4.144/30 | Gendo: 10.96.4.145 | Shigeru: 10.96.4.146 | 10.96.4.147 | 2 | 0 |
| L11 | Shigeru – Makoto | 10.96.4.148/30 | Shigeru: 10.96.4.149 | Makoto: 10.96.4.150 | 10.96.4.151 | 2 | 0 |
| L12 | Asuka – Kensuke | 10.96.4.152/30 | Asuka: 10.96.4.153 | Kensuke: 10.96.4.154 | 10.96.4.155 | 2 | 0 |
| L13 | Asuka – Ritsuko | 10.96.4.156/30 | Asuka: 10.96.4.157 | Ritsuko: 10.96.4.158 | 10.96.4.159 | 2 | 0 |
| L14 | Gendo – Asuka | 10.96.4.160/30 | Gendo: 10.96.4.161 | Asuka: 10.96.4.162 | 10.96.4.163 | 2 | 0 |
| L15 | Gendo – Misato | 10.96.4.164/30 | Gendo: 10.96.4.165 | Misato: 10.96.4.166 | 10.96.4.167 | 2 | 0 |
| L16 | Gendo – Kaji | 10.96.4.168/30 | Gendo: 10.96.4.169 | Kaji: 10.96.4.170 | 10.96.4.171 | 2 | 0 |

Seluruh alokasi berakhir di `10.96.4.171`; sisa `10.96.4.172` – `10.96.255.255` masih kosong.

### 3.5 Pohon IP

Pembagian biner dimulai dari `10.96.0.0/21` (cukup menampung seluruh alokasi). Tanda ⭕ adalah subnet pada jalur **Dummy-Plug → Switch-Lab → Ritsuko → Asuka → Gendo → Shigeru → Switch-Monolith → Armisael**.

```text
10.96.0.0/16   (prefix kelompok)
└─ 10.96.0.0/21
   ├─ 10.96.0.0/22
   │  ├─ 10.96.0.0/23  [Quarters]
   │  └─ 10.96.2.0/23
   │     ├─ 10.96.2.0/24  [Comm]
   │     └─ 10.96.3.0/24
   │        ├─ 10.96.3.0/25  [Hangar]
   │        └─ 10.96.3.128/25
   │           ├─ 10.96.3.128/26  [Bunker]
   │           └─ 10.96.3.192/26
   │              ├─ 10.96.3.192/27  [Medic]
   │              └─ 10.96.3.224/27  [Relay]
   └─ 10.96.4.0/22
      └─ 10.96.4.0/23
         └─ 10.96.4.0/24
            ├─ 10.96.4.0/25
            │  ├─ 10.96.4.0/26
            │  │  ├─ 10.96.4.0/27  [Garden]
            │  │  └─ 10.96.4.32/27
            │  │     ├─ 10.96.4.32/28  [Dock]
            │  │     └─ 10.96.4.48/28
            │  │        ├─ 10.96.4.48/29  [Lab]  ⭕
            │  │        └─ 10.96.4.56/29  [Terminal]
            │  └─ 10.96.4.64/26
            │     ├─ 10.96.4.64/27
            │     │  ├─ 10.96.4.64/28
            │     │  │  ├─ 10.96.4.64/29  [Cage]
            │     │  │  └─ 10.96.4.72/29  [Dogma]
            │     │  └─ 10.96.4.80/28
            │     │     ├─ 10.96.4.80/29  [Monolith]  ⭕
            │     │     └─ 10.96.4.88/29  [Radar]
            │     └─ 10.96.4.96/27
            │        ├─ 10.96.4.96/28
            │        │  ├─ 10.96.4.96/29
            │        │  │  ├─ 10.96.4.96/30  [Archive]
            │        │  │  └─ 10.96.4.100/30  [Intel]
            │        │  └─ 10.96.4.104/29
            │        │     ├─ 10.96.4.104/30  [Cmd]
            │        │     └─ 10.96.4.108/30  [Link Gendo-Hikari]
            │        └─ 10.96.4.112/28
            │           ├─ 10.96.4.112/29
            │           │  ├─ 10.96.4.112/30  [Link Hikari-Kaworu]
            │           │  └─ 10.96.4.116/30  [Link Gendo-Yui]
            │           └─ 10.96.4.120/29
            │              ├─ 10.96.4.120/30  [Link Yui-Rei]
            │              └─ 10.96.4.124/30  [Link Yui-Mari]
            └─ 10.96.4.128/25
               └─ 10.96.4.128/26
                  ├─ 10.96.4.128/27
                  │  ├─ 10.96.4.128/28
                  │  │  ├─ 10.96.4.128/29
                  │  │  │  ├─ 10.96.4.128/30  [Link Yui-Shinji]
                  │  │  │  └─ 10.96.4.132/30  [Link Gendo-Fuyutsuki]
                  │  │  └─ 10.96.4.136/29
                  │  │     ├─ 10.96.4.136/30  [Link Fuyutsuki-Maya]
                  │  │     └─ 10.96.4.140/30  [Link Fuyutsuki-Toji]
                  │  └─ 10.96.4.144/28
                  │     ├─ 10.96.4.144/29
                  │     │  ├─ 10.96.4.144/30  [Link Gendo-Shigeru]  ⭕
                  │     │  └─ 10.96.4.148/30  [Link Shigeru-Makoto]
                  │     └─ 10.96.4.152/29
                  │        ├─ 10.96.4.152/30  [Link Asuka-Kensuke]
                  │        └─ 10.96.4.156/30  [Link Asuka-Ritsuko]  ⭕
                  └─ 10.96.4.160/27
                     └─ 10.96.4.160/28
                        ├─ 10.96.4.160/29
                        │  ├─ 10.96.4.160/30  [Link Gendo-Asuka]  ⭕
                        │  └─ 10.96.4.164/30  [Link Gendo-Misato]
                        └─ 10.96.4.168/29
                           └─ 10.96.4.168/30  [Link Gendo-Kaji]
```

Subnet pada jalur Dummy-Plug → Armisael:

| Segmen jalur | Subnet |
|---|---|
| Dummy-Plug – Ritsuko (Switch-Lab) | `10.96.4.48/29` |
| Ritsuko – Asuka | `10.96.4.156/30` |
| Asuka – Gendo | `10.96.4.160/30` |
| Gendo – Shigeru | `10.96.4.144/30` |
| Shigeru – Armisael (Switch-Monolith) | `10.96.4.80/29` |

![Gambar 1.1. Pohon IP VLSM; subnet jalur Dummy-Plug ke Armisael dilingkari](img/soal1-pohon-ip.png)

*Gambar 1.1. Pohon IP VLSM; subnet jalur Dummy-Plug ke Armisael dilingkari*

---

## 4. Soal 2 — Geofront Gelap Gulita (IP Interface dan Forwarding)

### 4.1 Langkah

1. Pasang semua node di GNS3 sesuai topologi dan hubungkan kabelnya.
2. Catat nomor interface sebenarnya dari label GNS3 (lihat Gambar 0.1), lalu sesuaikan dengan tabel pemetaan di bawah.
3. Isi **Edit network configuration** tiap node (router dan host) dengan alamat dari soal 1. Pada Gendo, `eth0` memakai `iface eth0 inet dhcp` sehingga alamat NAT1 diperoleh lewat DHCP.
4. Aktifkan IP forwarding di semua router dengan `up sysctl -w net.ipv4.ip_forward=1` (pada interface uplink).
5. Stop lalu Start node, nyalakan NAT1 dan Gendo lebih dulu.
6. Verifikasi dengan `ip -br a` di tiap router dan `ping` dua ujung tiap link.

### 4.2 Pemetaan interface

| Router | Interface | Tersambung ke | IP address |
|---|---|---|---|
| **Gendo** | eth0 | NAT1 | DHCP |
| | eth1 | Yui | 10.96.4.117/30 |
| | eth2 | Hikari | 10.96.4.109/30 |
| | eth3 | Asuka | 10.96.4.161/30 |
| | eth4 | Kaji | 10.96.4.169/30 |
| | eth5 | Misato | 10.96.4.165/30 |
| | eth6 | Shigeru | 10.96.4.145/30 |
| | eth7 | Fuyutsuki | 10.96.4.133/30 |
| | eth8 | Switch-Cmd | 10.96.4.105/30 |
| **Hikari** | eth0 / eth1 / eth2 | Gendo / Switch-Comm / Kaworu | 10.96.4.110/30 / 10.96.2.1/24 / 10.96.4.113/30 |
| **Kaworu** | eth1 / eth2 | Hikari / Switch-Relay | 10.96.4.114/30 / 10.96.3.225/27 |
| **Yui** | eth0 / eth1 / eth2 / eth3 / eth4 | Gendo / Switch-Hangar / Mari / Rei / Shinji | 10.96.4.118/30 / 10.96.3.1/25 / 10.96.4.125/30 / 10.96.4.121/30 / 10.96.4.129/30 |
| **Rei** | eth0 / eth1 | Yui / Switch-Quarters | 10.96.4.122/30 / 10.96.0.1/23 |
| **Mari** | eth0 / eth1 | Yui / Switch-Dock | 10.96.4.126/30 / 10.96.4.33/28 |
| **Shinji** | eth0 / eth1 | Yui / Switch-Garden | 10.96.4.130/30 / 10.96.4.1/27 |
| **Fuyutsuki** | eth0 / eth1 / eth2 / eth3 | Gendo / Toji / Maya / Switch-Terminal | 10.96.4.134/30 / 10.96.4.141/30 / 10.96.4.137/30 / 10.96.4.57/29 |
| **Maya** | eth0 / eth1 | Fuyutsuki / Switch-Medic | 10.96.4.138/30 / 10.96.3.193/27 |
| **Toji** | eth0 / eth1 | Fuyutsuki / Switch-Dogma | 10.96.4.142/30 / 10.96.4.73/29 |
| **Shigeru** | eth0 / eth1 / eth2 | Gendo / Makoto / Switch-Monolith | 10.96.4.146/30 / 10.96.4.149/30 / 10.96.4.81/29 |
| **Makoto** | eth0 / eth1 | Shigeru / Switch-Radar | 10.96.4.150/30 / 10.96.4.89/29 |
| **Asuka** | eth0 / eth1 / eth2 / eth3 | Gendo / Kensuke / Ritsuko / Switch-Archive | 10.96.4.162/30 / 10.96.4.153/30 / 10.96.4.157/30 / 10.96.4.97/30 |
| **Kensuke** | eth0 / eth1 | Asuka / Switch-Bunker | 10.96.4.154/30 / 10.96.3.129/26 |
| **Ritsuko** | eth0 / eth1 | Asuka / Switch-Lab | 10.96.4.158/30 / 10.96.4.49/29 |
| **Misato** | eth0 / eth1 | Gendo / Switch-Cage | 10.96.4.166/30 / 10.96.4.65/29 |
| **Kaji** | eth0 / eth1 | Gendo / Switch-Intel | 10.96.4.170/30 / 10.96.4.101/30 |

### 4.3 Skrip (network configuration)

Contoh **Gendo** (DHCP ke NAT1, forwarding, IP tiap link, dan rute soal 3):

```text
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
    up sysctl -w net.ipv4.ip_forward=1

auto eth1
iface eth1 inet static
    address 10.96.4.117
    netmask 255.255.255.252
    up ip route add 10.96.0.0/23 via 10.96.4.118
    up ip route add 10.96.3.0/25 via 10.96.4.118
    up ip route add 10.96.4.0/27 via 10.96.4.118
    up ip route add 10.96.4.32/28 via 10.96.4.118
    up ip route add 10.96.4.120/29 via 10.96.4.118
    up ip route add 10.96.4.128/30 via 10.96.4.118

auto eth2
iface eth2 inet static
    address 10.96.4.109
    netmask 255.255.255.252
    up ip route add 10.96.2.0/24 via 10.96.4.110
    up ip route add 10.96.3.224/27 via 10.96.4.110
    up ip route add 10.96.4.112/30 via 10.96.4.110

auto eth3
iface eth3 inet static
    address 10.96.4.161
    netmask 255.255.255.252
    up ip route add 10.96.3.128/26 via 10.96.4.162
    up ip route add 10.96.4.48/29 via 10.96.4.162
    up ip route add 10.96.4.96/30 via 10.96.4.162
    up ip route add 10.96.4.152/29 via 10.96.4.162

auto eth4
iface eth4 inet static
    address 10.96.4.169
    netmask 255.255.255.252
    up ip route add 10.96.4.100/30 via 10.96.4.170

auto eth5
iface eth5 inet static
    address 10.96.4.165
    netmask 255.255.255.252
    up ip route add 10.96.4.64/29 via 10.96.4.166

auto eth6
iface eth6 inet static
    address 10.96.4.145
    netmask 255.255.255.252
    up ip route add 10.96.4.80/28 via 10.96.4.146
    up ip route add 10.96.4.148/30 via 10.96.4.146

auto eth7
iface eth7 inet static
    address 10.96.4.133
    netmask 255.255.255.252
    up ip route add 10.96.3.192/27 via 10.96.4.134
    up ip route add 10.96.4.56/29 via 10.96.4.134
    up ip route add 10.96.4.72/29 via 10.96.4.134
    up ip route add 10.96.4.136/29 via 10.96.4.134

auto eth8
iface eth8 inet static
    address 10.96.4.105
    netmask 255.255.255.252
```

Contoh **Yui** (router dengan tiga turunan):

```text
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.96.4.118
    netmask 255.255.255.252
    gateway 10.96.4.117
    up sysctl -w net.ipv4.ip_forward=1

auto eth1
iface eth1 inet static
    address 10.96.3.1
    netmask 255.255.255.128

auto eth2
iface eth2 inet static
    address 10.96.4.125
    netmask 255.255.255.252
    up ip route add 10.96.4.32/28 via 10.96.4.126

auto eth3
iface eth3 inet static
    address 10.96.4.121
    netmask 255.255.255.252
    up ip route add 10.96.0.0/23 via 10.96.4.122

auto eth4
iface eth4 inet static
    address 10.96.4.129
    netmask 255.255.255.252
    up ip route add 10.96.4.0/27 via 10.96.4.130
```

Contoh **Kaworu** (uplink berada di `eth1`, bukan `eth0`):

```text
auto lo
iface lo inet loopback

auto eth1
iface eth1 inet static
    address 10.96.4.114
    netmask 255.255.255.252
    gateway 10.96.4.113
    up sysctl -w net.ipv4.ip_forward=1

auto eth2
iface eth2 inet static
    address 10.96.3.225
    netmask 255.255.255.224
```

Contoh **host Armisael**:

```text
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.96.4.83
    netmask 255.255.255.248
    gateway 10.96.4.81
```

Konfigurasi lengkap seluruh router dan node: [`network-config-geofront.md`](network-config-geofront.md).

> Perintah NAT dan DNS tidak ditaruh di network configuration karena GNS3 gagal menyimpannya (lihat [Kendala dan Solusi](#8-kendala-dan-solusi)); keduanya dijalankan dari console pada soal 4.

### 4.4 Verifikasi forwarding

```sh
sysctl net.ipv4.ip_forward     # harus bernilai 1
ip -br a
```

### 4.5 Bukti — `ip -br a` di tiap router

**Gendo**

<img width="825" height="517" alt="image" src="https://github.com/user-attachments/assets/939117a9-6ffa-43e0-8809-a708410f6a1f" />

*Gambar 2.1. `ip -br a` pada Gendo*

**Hikari**

<img width="826" height="522" alt="image" src="https://github.com/user-attachments/assets/9cb8be52-81d9-4cd4-9f9c-c683f02206c4" />

*Gambar 2.3. `ip -br a` pada Hikari*

**Kaworu**

<img width="822" height="518" alt="image" src="https://github.com/user-attachments/assets/47fca937-5976-4b1a-8690-4c2e71bb1f20" />

*Gambar 2.5. `ip -br a` pada Kaworu*

**Yui**

<img width="825" height="518" alt="image" src="https://github.com/user-attachments/assets/c9a3fd87-1b4d-45b3-a606-013cf8356617" />

*Gambar 2.7. `ip -br a` pada Yui*

**Rei**

<img width="820" height="518" alt="image" src="https://github.com/user-attachments/assets/160461db-805b-4779-bd13-89896f8a2f89" />

*Gambar 2.9. `ip -br a` pada Rei*

**Mari**

<img width="823" height="520" alt="image" src="https://github.com/user-attachments/assets/84f18c0a-1526-41f0-9330-83cb93e60867" />

*Gambar 2.11. `ip -br a` pada Mari*

**Shinji**

<img width="793" height="540" alt="image" src="https://github.com/user-attachments/assets/edb2bba1-0609-4a46-8ae2-1f0128c720f0" />

*Gambar 2.13. `ip -br a` pada Shinji*

**Fuyutsuki**

<img width="828" height="522" alt="image" src="https://github.com/user-attachments/assets/bc3b48b6-1855-4b54-a6fc-a5fc97841a43" />

*Gambar 2.15. `ip -br a` pada Fuyutsuki*

**Maya**

<img width="827" height="521" alt="image" src="https://github.com/user-attachments/assets/a96a2ef9-41a9-4276-ae4c-66f06fa7cb0e" />

*Gambar 2.17. `ip -br a` pada Maya*

**Toji**

<img width="827" height="522" alt="image" src="https://github.com/user-attachments/assets/e78dd432-8a60-4167-929e-0b3ed860fc1a" />

*Gambar 2.19. `ip -br a` pada Toji*

**Shigeru**

<img width="826" height="520" alt="image" src="https://github.com/user-attachments/assets/ebc370f4-2366-42e8-bb8f-2c4066e66b91" />

*Gambar 2.21. `ip -br a` pada Shigeru*

**Makoto**

![Gambar 2.23. `ip -br a` pada Makoto](img/soal2-ipbr-makoto.png)

*Gambar 2.23. `ip -br a` pada Makoto*

**Asuka**

![Gambar 2.25. `ip -br a` pada Asuka](img/soal2-ipbr-asuka.png)

*Gambar 2.25. `ip -br a` pada Asuka*

**Kensuke**

![Gambar 2.27. `ip -br a` pada Kensuke](img/soal2-ipbr-kensuke.png)

*Gambar 2.27. `ip -br a` pada Kensuke*

**Ritsuko**

![Gambar 2.29. `ip -br a` pada Ritsuko](img/soal2-ipbr-ritsuko.png)

*Gambar 2.29. `ip -br a` pada Ritsuko*

**Misato**

![Gambar 2.31. `ip -br a` pada Misato](img/soal2-ipbr-misato.png)

*Gambar 2.31. `ip -br a` pada Misato*

**Kaji**

![Gambar 2.33. `ip -br a` pada Kaji](img/soal2-ipbr-kaji.png)

*Gambar 2.33. `ip -br a` pada Kaji*

### 4.6 Bukti — ping dua ujung tiap link

Setiap router mem-ping tetangganya (atas dan bawah), sehingga setiap link teruji dari kedua ujung.

**Gendo** — `ping -c2 10.96.4.110 ; ping -c2 10.96.4.118 ; ping -c2 10.96.4.134 ; ping -c2 10.96.4.146 ; ping -c2 10.96.4.162 ; ping -c2 10.96.4.166 ; ping -c2 10.96.4.170`

<img width="638" height="162" alt="image" src="https://github.com/user-attachments/assets/3df44141-8967-4def-a421-f6c8d101cd5e" />

*Gambar 2.2. Ping dari Gendo ke tetangga router (Hikari, Yui, Fuyutsuki, Shigeru, Asuka, Misato, Kaji)*

**Hikari** — `ping -c2 10.96.4.109 ; ping -c2 10.96.4.114`

<img width="631" height="158" alt="image" src="https://github.com/user-attachments/assets/f787603a-a0b1-415e-9047-ec731fa0763b" />

*Gambar 2.4. Ping dari Hikari ke tetangga router (Gendo, Kaworu)*

**Kaworu** — `ping -c2 10.96.4.113`

<img width="640" height="156" alt="image" src="https://github.com/user-attachments/assets/0c2abe43-4a32-4794-8bfc-5be49b5bc3ba" />

*Gambar 2.6. Ping dari Kaworu ke tetangga router (Hikari)*

**Yui** — `ping -c2 10.96.4.117 ; ping -c2 10.96.4.122 ; ping -c2 10.96.4.126 ; ping -c2 10.96.4.130`

<img width="627" height="157" alt="image" src="https://github.com/user-attachments/assets/0d4d9f5b-fdae-4f64-949f-46a056f75531" />

*Gambar 2.8. Ping dari Yui ke tetangga router (Gendo, Rei, Mari, Shinji)*

**Rei** — `ping -c2 10.96.4.121`

<img width="628" height="162" alt="image" src="https://github.com/user-attachments/assets/5e527516-037e-49ef-ab3e-7ffd3f4d09e0" />

*Gambar 2.10. Ping dari Rei ke tetangga router (Yui)*

**Mari** — `ping -c2 10.96.4.125`

![Gambar 2.12. Ping dari Mari ke tetangga router (Yui)](img/soal2-ping-mari.png)

*Gambar 2.12. Ping dari Mari ke tetangga router (Yui)*

**Shinji** — `ping -c2 10.96.4.129`

![Gambar 2.14. Ping dari Shinji ke tetangga router (Yui)](img/soal2-ping-shinji.png)

*Gambar 2.14. Ping dari Shinji ke tetangga router (Yui)*

**Fuyutsuki** — `ping -c2 10.96.4.133 ; ping -c2 10.96.4.138 ; ping -c2 10.96.4.142`

![Gambar 2.16. Ping dari Fuyutsuki ke tetangga router (Gendo, Maya, Toji)](img/soal2-ping-fuyutsuki.png)

*Gambar 2.16. Ping dari Fuyutsuki ke tetangga router (Gendo, Maya, Toji)*

**Maya** — `ping -c2 10.96.4.137`

![Gambar 2.18. Ping dari Maya ke tetangga router (Fuyutsuki)](img/soal2-ping-maya.png)

*Gambar 2.18. Ping dari Maya ke tetangga router (Fuyutsuki)*

**Toji** — `ping -c2 10.96.4.141`

![Gambar 2.20. Ping dari Toji ke tetangga router (Fuyutsuki)](img/soal2-ping-toji.png)

*Gambar 2.20. Ping dari Toji ke tetangga router (Fuyutsuki)*

**Shigeru** — `ping -c2 10.96.4.145 ; ping -c2 10.96.4.150`

![Gambar 2.22. Ping dari Shigeru ke tetangga router (Gendo, Makoto)](img/soal2-ping-shigeru.png)

*Gambar 2.22. Ping dari Shigeru ke tetangga router (Gendo, Makoto)*

**Makoto** — `ping -c2 10.96.4.149`

![Gambar 2.24. Ping dari Makoto ke tetangga router (Shigeru)](img/soal2-ping-makoto.png)

*Gambar 2.24. Ping dari Makoto ke tetangga router (Shigeru)*

**Asuka** — `ping -c2 10.96.4.154 ; ping -c2 10.96.4.158 ; ping -c2 10.96.4.161`

![Gambar 2.26. Ping dari Asuka ke tetangga router (Kensuke, Ritsuko, Gendo)](img/soal2-ping-asuka.png)

*Gambar 2.26. Ping dari Asuka ke tetangga router (Kensuke, Ritsuko, Gendo)*

**Kensuke** — `ping -c2 10.96.4.153`

![Gambar 2.28. Ping dari Kensuke ke tetangga router (Asuka)](img/soal2-ping-kensuke.png)

*Gambar 2.28. Ping dari Kensuke ke tetangga router (Asuka)*

**Ritsuko** — `ping -c2 10.96.4.157`

![Gambar 2.30. Ping dari Ritsuko ke tetangga router (Asuka)](img/soal2-ping-ritsuko.png)

*Gambar 2.30. Ping dari Ritsuko ke tetangga router (Asuka)*

**Misato** — `ping -c2 10.96.4.165`

![Gambar 2.32. Ping dari Misato ke tetangga router (Gendo)](img/soal2-ping-misato.png)

*Gambar 2.32. Ping dari Misato ke tetangga router (Gendo)*

**Kaji** — `ping -c2 10.96.4.169`

![Gambar 2.34. Ping dari Kaji ke tetangga router (Gendo)](img/soal2-ping-kaji.png)

*Gambar 2.34. Ping dari Kaji ke tetangga router (Gendo)*

**Hasil:** seluruh ping berhasil tanpa *packet loss*.

---

## 5. Soal 3 — Pulau-pulau yang Terpisah (Routing Statis)

### 5.1 Strategi

- **Gendo:** default route ke NAT1 (didapat dari DHCP) + rute statis ke setiap subnet di bawah tiap cabang.
- **Router lain:** satu default route ke atas + rute untuk subnet di bawahnya saja.
- **Peringkasan:** subnet satu cabang yang dapat digabung tepat menjadi satu CIDR diringkas:

| Ringkasan | Gabungan dari | Alasan tepat |
|---|---|---|
| `10.96.4.80/28` | Monolith `10.96.4.80/29` + Radar `10.96.4.88/29` | Dua blok /29 berurutan dan selaras pada batas /28 |
| `10.96.4.120/29` | Link Yui–Rei `10.96.4.120/30` + Yui–Mari `10.96.4.124/30` | Dua blok /30 berurutan dan selaras pada batas /29 |
| `10.96.4.136/29` | Link Fuyutsuki–Maya `.136/30` + Fuyutsuki–Toji `.140/30` | Dua blok /30 berurutan dan selaras pada batas /29 |
| `10.96.4.152/29` | Link Asuka–Kensuke `.152/30` + Asuka–Ritsuko `.156/30` | Dua blok /30 berurutan dan selaras pada batas /29 |

Subnet LAN lain tidak dapat digabung tepat karena tidak berdampingan dalam satu blok CIDR.

### 5.2 Tabel rute statis Gendo (21 rute + default ke NAT1)

| Tujuan | Next hop | Keterangan |
|---|---|---|
| 10.96.0.0/23 | 10.96.4.118 (Yui) |  |
| 10.96.3.0/25 | 10.96.4.118 (Yui) |  |
| 10.96.4.0/27 | 10.96.4.118 (Yui) |  |
| 10.96.4.32/28 | 10.96.4.118 (Yui) |  |
| 10.96.4.120/29 | 10.96.4.118 (Yui) | ringkasan link Yui–Rei + Yui–Mari |
| 10.96.4.128/30 | 10.96.4.118 (Yui) |  |
| 10.96.2.0/24 | 10.96.4.110 (Hikari) |  |
| 10.96.3.224/27 | 10.96.4.110 (Hikari) |  |
| 10.96.4.112/30 | 10.96.4.110 (Hikari) |  |
| 10.96.3.128/26 | 10.96.4.162 (Asuka) |  |
| 10.96.4.48/29 | 10.96.4.162 (Asuka) |  |
| 10.96.4.96/30 | 10.96.4.162 (Asuka) |  |
| 10.96.4.152/29 | 10.96.4.162 (Asuka) | ringkasan link Asuka–Kensuke + Asuka–Ritsuko |
| 10.96.4.100/30 | 10.96.4.170 (Kaji) |  |
| 10.96.4.64/29 | 10.96.4.166 (Misato) |  |
| 10.96.4.80/28 | 10.96.4.146 (Shigeru) | ringkasan Monolith 10.96.4.80/29 + Radar 10.96.4.88/29 |
| 10.96.4.148/30 | 10.96.4.146 (Shigeru) |  |
| 10.96.3.192/27 | 10.96.4.134 (Fuyutsuki) |  |
| 10.96.4.56/29 | 10.96.4.134 (Fuyutsuki) |  |
| 10.96.4.72/29 | 10.96.4.134 (Fuyutsuki) |  |
| 10.96.4.136/29 | 10.96.4.134 (Fuyutsuki) | ringkasan link Fuyutsuki–Maya + Fuyutsuki–Toji |

### 5.3 Tabel rute router lain

| Router | Default route via | Rute ke bawah |
|---|---|---|
| Hikari | 10.96.4.109 | `10.96.3.224/27` via 10.96.4.114 |
| Kaworu | 10.96.4.113 | – |
| Yui | 10.96.4.117 | `10.96.4.32/28` via 10.96.4.126<br>`10.96.0.0/23` via 10.96.4.122<br>`10.96.4.0/27` via 10.96.4.130 |
| Rei | 10.96.4.121 | – |
| Mari | 10.96.4.125 | – |
| Shinji | 10.96.4.129 | – |
| Fuyutsuki | 10.96.4.133 | `10.96.4.72/29` via 10.96.4.142<br>`10.96.3.192/27` via 10.96.4.138 |
| Maya | 10.96.4.137 | – |
| Toji | 10.96.4.141 | – |
| Shigeru | 10.96.4.145 | `10.96.4.88/29` via 10.96.4.150 |
| Makoto | 10.96.4.149 | – |
| Asuka | 10.96.4.161 | `10.96.3.128/26` via 10.96.4.154<br>`10.96.4.48/29` via 10.96.4.158 |
| Kensuke | 10.96.4.153 | – |
| Ritsuko | 10.96.4.157 | – |
| Misato | 10.96.4.165 | – |
| Kaji | 10.96.4.169 | – |

### 5.4 Skrip

Rute dipasang lewat baris `up ip route add ...` pada network configuration (lihat soal 2), dan juga tercantum di [`gendo.sh`](gendo.sh). Contoh:

```sh
# Gendo
ip route add 10.96.4.80/28 via 10.96.4.146      # ringkasan Monolith + Radar
# Yui
ip route add 10.96.0.0/23 via 10.96.4.122       # Quarters via Rei
```

### 5.5 IP sementara node uji

IP node uji sama dengan IP permanen pada soal 6 (gateway = IP usable pertama subnet):

| Node | IP/prefix | Gateway |
|---|---|---|
| Quarters | 10.96.0.2/23 | 10.96.0.1 |
| Comm-Net | 10.96.2.2/24 | 10.96.2.1 |
| Hangar-Crew | 10.96.3.2/25 | 10.96.3.1 |
| Sachiel | 10.96.3.130/26 | 10.96.3.129 |
| Pen-Pen | 10.96.3.194/27 | 10.96.3.193 |
| Medic-Bay | 10.96.3.195/27 | 10.96.3.193 |
| Relay-Node | 10.96.3.226/27 | 10.96.3.225 |
| Garden-Staff | 10.96.4.2/27 | 10.96.4.1 |
| Dock-Crew | 10.96.4.34/28 | 10.96.4.33 |
| Entry-Plug | 10.96.4.50/29 | 10.96.4.49 |
| Dummy-Plug | 10.96.4.51/29 | 10.96.4.49 |
| Magi-Casper | 10.96.4.58/29 | 10.96.4.57 |
| Magi-Balthasar | 10.96.4.59/29 | 10.96.4.57 |
| Magi-Melchior | 10.96.4.60/29 | 10.96.4.57 |
| Unit-01 | 10.96.4.66/29 | 10.96.4.65 |
| Unit-02 | 10.96.4.67/29 | 10.96.4.65 |
| Unit-00 | 10.96.4.68/29 | 10.96.4.65 |
| Lilith | 10.96.4.74/29 | 10.96.4.73 |
| Adam | 10.96.4.75/29 | 10.96.4.73 |
| Zeruel | 10.96.4.82/29 | 10.96.4.81 |
| Armisael | 10.96.4.83/29 | 10.96.4.81 |
| Radar-Array | 10.96.4.90/29 | 10.96.4.89 |
| Archive-Vault | 10.96.4.98/30 | 10.96.4.97 |
| Spy | 10.96.4.102/30 | 10.96.4.101 |
| Tokyo3-Core | 10.96.4.106/30 | 10.96.4.105 |

### 5.6 Bukti — tabel rute

**Gendo**

<img width="702" height="643" alt="image" src="https://github.com/user-attachments/assets/8a330d5a-1308-4685-b3e9-00443ddac586" />

*Gambar 3.1. `ip route` pada Gendo*

**Hikari**

<img width="648" height="118" alt="image" src="https://github.com/user-attachments/assets/8aa3e535-0673-43cc-9244-85d3b07bbc5a" />

*Gambar 3.2. `ip route` pada Hikari*

**Yui**

<img width="640" height="201" alt="image" src="https://github.com/user-attachments/assets/2c592654-494d-4518-bf03-e60459a9b6c7" />

*Gambar 3.3. `ip route` pada Yui*

**Fuyutsuki**

<img width="638" height="158" alt="image" src="https://github.com/user-attachments/assets/24e16c29-4910-40ad-96ac-cd208c7b42c5" />

*Gambar 3.4. `ip route` pada Fuyutsuki*

**Shigeru**

<img width="645" height="121" alt="image" src="https://github.com/user-attachments/assets/629f63b3-0983-4839-bbc7-67474140e3b3" />

*Gambar 3.5. `ip route` pada Shigeru*

**Asuka**

<img width="638" height="157" alt="image" src="https://github.com/user-attachments/assets/ece1901b-bfc2-407b-beb0-ef976da69b95" />

*Gambar 3.6. `ip route` pada Asuka*

### 5.7 Bukti — Armisael ke Lilith, Sachiel, dan Comm-Net

<img width="630" height="182" alt="image" src="https://github.com/user-attachments/assets/d5e62a22-3ec6-48ef-8680-614b99f4436a" />

*Gambar 3.7. Ping Armisael → Lilith (10.96.4.74)*

<img width="635" height="178" alt="image" src="https://github.com/user-attachments/assets/ea944cce-6a4d-4812-92f0-cf36335b1ced" />

*Gambar 3.8. Ping Armisael → Sachiel (10.96.3.130)*

<img width="621" height="183" alt="image" src="https://github.com/user-attachments/assets/dd281dd7-3f0a-41eb-916a-0364c08c7577" />

*Gambar 3.9. Ping Armisael → Comm-Net (10.96.2.2)*

**Hasil:** Armisael berhasil mencapai ketiga tujuan yang berada di cabang berbeda, sehingga seluruh jalur dan rute kembali sudah benar.

---

## 6. Soal 4 — Haus Kabar dari Dunia Luar (NAT dan DNS)

### 6.1 Analisis kebutuhan

| Syarat soal | Cara memenuhi |
|---|---|
| Konfigurasi tidak berubah saat IP NAT1 berganti | Memakai target `MASQUERADE` (mengikuti IP `eth0` saat itu), bukan `SNAT --to-source <IP>` |
| Hanya prefix internal yang keluar lewat NAT1 yang diterjemahkan | `-s 10.96.0.0/16 -o eth0` |
| Traffic antar-LAN tetap membawa alamat asli | Aturan hanya cocok untuk paket yang **keluar lewat `eth0`**; paket antar-LAN tidak melewati `eth0` |
| Node dapat me-resolve nama domain | `nameserver 8.8.8.8` pada `/etc/resolv.conf` |
| Selesai sebelum node memasang paket | Dikerjakan lebih dulu, sebelum `apt` dipakai |

### 6.2 Skrip

Di **Gendo**:

```sh
iptables -t nat -A POSTROUTING -s 10.96.0.0/16 -o eth0 -j MASQUERADE
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

Di **node yang akan memasang paket** (minimal Armisael dan Lilith):

```sh
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

![Gambar 4.1. Aturan NAT dan DNS di Gendo](img/soal4-nat-rule.png)

*Gambar 4.1. Aturan NAT dan DNS di Gendo*

### 6.3 Bukti — ping internet dari Armisael dan Lilith

```sh
ping -c3 8.8.8.8
ping -c3 deb.debian.org
```

<img width="702" height="380" alt="image" src="https://github.com/user-attachments/assets/baa124a2-33dd-47f1-abd5-549f420bfbe6" />

*Gambar 4.2. Ping 8.8.8.8 dari Armisael*

<img width="702" height="380" alt="image" src="https://github.com/user-attachments/assets/33be9d1a-ad1d-425d-bc67-313d1af098ce" />

*Gambar 4.3. Ping deb.debian.org dari Armisael*

<img width="685" height="360" alt="image" src="https://github.com/user-attachments/assets/0abb64a6-1a35-441c-af8d-8309d58c6402" />

*Gambar 4.4. Ping 8.8.8.8 dari Lilith*

<img width="685" height="360" alt="image" src="https://github.com/user-attachments/assets/c7f74a87-bfcc-402d-bdd0-9ef7bc2f30a1" />

*Gambar 4.5. Ping deb.debian.org dari Lilith*

### 6.4 Bukti — counter aturan NAT

```sh
iptables -t nat -L POSTROUTING -n -v
```

<img width="808" height="116" alt="image" src="https://github.com/user-attachments/assets/973c9c1f-7f90-49ea-bb98-d2e54cbd1972" />

*Gambar 4.6. Counter aturan NAT di Gendo*

**Hasil:** kolom `pkts` pada aturan `MASQUERADE` bertambah setelah ping ke internet, yang membuktikan paket dari prefix internal benar-benar diterjemahkan di Gendo.

---

## 7. Soal 5 — Pintu Depan Dikunci Rapat (Firewall)

### 7.1 Rancangan aturan

Policy `INPUT` dan `FORWARD` diubah menjadi `DROP`, lalu empat hal diizinkan:

| Syarat | Aturan |
|---|---|
| (a) Balasan koneksi yang sudah ada | `-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT` pada `INPUT` dan `FORWARD` |
| (b) Internal → internet | `FORWARD ! -i eth0 -s 10.96.0.0/16 -o eth0 -j ACCEPT` |
| (c) Antar-LAN | `FORWARD ! -i eth0 ! -o eth0 -s 10.96.0.0/16 -d 10.96.0.0/16 -j ACCEPT` |
| (d) Internal → Gendo | `INPUT ! -i eth0 -s 10.96.0.0/16 -j ACCEPT` |
| Loopback | `INPUT -i lo -j ACCEPT` |
| DHCP dari NAT1 | `INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT` |

Catatan desain:
- `! -i eth0` mencegah paket yang berpura-pura berasal dari jaringan internal tetapi masuk dari sisi NAT1 (*spoofing*).
- Koneksi **baru** dari sisi NAT1 tidak cocok dengan aturan mana pun sehingga jatuh ke policy `DROP`.
- Policy `DROP` dipasang **terakhir** agar sesi console tidak terputus saat skrip berjalan.

### 7.2 Skrip `gendo.sh`

Seluruh konfigurasi soal 2 sampai 5 ditulis dalam [`gendo.sh`](gendo.sh):

```sh
#!/bin/sh
# gendo.sh - Konfigurasi router Gendo (Soal 2 s.d. 5)
# Prefix kelompok: 10.96.0.0/16
# Jalankan di console Gendo:  sh /root/gendo.sh
# Catatan: eth0 = NAT1 (DHCP dari network configuration), eth1..eth8 sesuai kabel GNS3.

WAN=eth0
LAN=10.96.0.0/16

# ---------- Soal 2: IP forwarding & IP interface ----------
sysctl -w net.ipv4.ip_forward=1
ip addr replace 10.96.4.117/30 dev eth1   # Gendo - Yui
ip addr replace 10.96.4.109/30 dev eth2   # Gendo - Hikari
ip addr replace 10.96.4.161/30 dev eth3   # Gendo - Asuka
ip addr replace 10.96.4.169/30 dev eth4   # Gendo - Kaji
ip addr replace 10.96.4.165/30 dev eth5   # Gendo - Misato
ip addr replace 10.96.4.145/30 dev eth6   # Gendo - Shigeru
ip addr replace 10.96.4.133/30 dev eth7   # Gendo - Fuyutsuki
ip addr replace 10.96.4.105/30 dev eth8   # Gendo - Switch-Cmd

# ---------- Soal 3: routing statis (default route ke NAT1 dari DHCP) ----------
# Cabang Yui
for n in 10.96.0.0/23 10.96.3.0/25 10.96.4.0/27 10.96.4.32/28 10.96.4.120/29 10.96.4.128/30; do
  ip route replace $n via 10.96.4.118
done
# Cabang Hikari
for n in 10.96.2.0/24 10.96.3.224/27 10.96.4.112/30; do
  ip route replace $n via 10.96.4.110
done
# Cabang Fuyutsuki
for n in 10.96.3.192/27 10.96.4.56/29 10.96.4.72/29 10.96.4.136/29; do
  ip route replace $n via 10.96.4.134
done
# Cabang Shigeru (Monolith + Radar diringkas menjadi 10.96.4.80/28)
for n in 10.96.4.80/28 10.96.4.148/30; do
  ip route replace $n via 10.96.4.146
done
# Cabang Asuka
for n in 10.96.3.128/26 10.96.4.48/29 10.96.4.96/30 10.96.4.152/29; do
  ip route replace $n via 10.96.4.162
done
# Misato dan Kaji
ip route replace 10.96.4.64/29  via 10.96.4.166
ip route replace 10.96.4.100/30 via 10.96.4.170

# ---------- Soal 4: NAT (MASQUERADE) & DNS ----------
iptables -t nat -F
iptables -t nat -A POSTROUTING -s $LAN -o $WAN -j MASQUERADE
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# ---------- Soal 5: firewall ----------
iptables -F INPUT
iptables -F FORWARD

iptables -A INPUT -i lo -j ACCEPT                                          # loopback
iptables -A INPUT -i $WAN -p udp --sport 67 --dport 68 -j ACCEPT           # DHCP dari NAT1
iptables -A INPUT   -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   # (a) balasan koneksi
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   # (a) balasan koneksi
iptables -A FORWARD ! -i $WAN -s $LAN -o $WAN -j ACCEPT                    # (b) internal -> internet
iptables -A FORWARD ! -i $WAN ! -o $WAN -s $LAN -d $LAN -j ACCEPT          # (c) antar-LAN
iptables -A INPUT   ! -i $WAN -s $LAN -j ACCEPT                            # (d) internal -> Gendo

# Policy DROP dipasang terakhir agar sesi tidak terputus saat skrip berjalan
iptables -P INPUT DROP
iptables -P FORWARD DROP
```

Menjalankan:

```sh
sh /root/gendo.sh
```

<img width="332" height="37" alt="image" src="https://github.com/user-attachments/assets/9a58bd15-a3a8-4242-aed2-0919c5935e98" />

*Gambar 5.1. Isi gendo.sh dan eksekusinya*

### 7.3 Bukti — `iptables -S`

```sh
iptables -S
```

Output pada praktikum:

```text
-P INPUT DROP
-P FORWARD DROP
-P OUTPUT ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -i eth0 -p udp -m udp --sport 67 --dport 68 -j ACCEPT
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -s 10.96.0.0/16 ! -i eth0 -j ACCEPT
-A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -s 10.96.0.0/16 ! -i eth0 -o eth0 -j ACCEPT
-A FORWARD -s 10.96.0.0/16 -d 10.96.0.0/16 ! -i eth0 ! -o eth0 -j ACCEPT
```

<img width="728" height="220" alt="image" src="https://github.com/user-attachments/assets/22a32cec-60bd-4354-a4f5-03e1e4c20e9a" />

*Gambar 5.2. Output iptables -S di Gendo*

### 7.4 Bukti — internet dari Armisael masih berhasil

```sh
ping -c3 8.8.8.8
```

Output pada praktikum:

```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=110 time=22.7 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=110 time=22.3 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=110 time=22.4 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 22.318/22.469/22.725/0.181 ms
```

<img width="642" height="180" alt="image" src="https://github.com/user-attachments/assets/92d692f4-7288-4f22-a249-49276bfb934f" />

*Gambar 5.3. Ping 8.8.8.8 dari Armisael setelah firewall aktif*

---

## 8. Kesimpulan

1. VLSM menghemat ruang alamat: seluruh 17 LAN dan 16 link muat dalam `10.96.0.0` – `10.96.4.171` dari prefix `/16`.
2. Routing statis dengan peringkasan mengurangi jumlah rute tanpa mengubah jangkauan; Gendo memiliki 21 rute statis + 1 default, sementara router lain cukup satu default dan rute ke bawahnya.
3. `MASQUERADE` dengan pembatas `-s 10.96.0.0/16 -o eth0` memberi akses internet yang tidak bergantung pada IP NAT1 dan tidak mengubah alamat traffic antar-LAN.
4. Firewall dengan policy `DROP` dan empat aturan izin mengizinkan koneksi keluar serta traffic internal, sambil menolak koneksi baru dari sisi NAT1.

---
