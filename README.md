# Jarkom-Modul-5-2026-K-64

| Nama | NRP |
|---|---|
| Dian Hanna Simanjuntak | 5027251116 |
| Mahrinza Redouane Zakariyah | 5027251074 |


## Reporting

# Soal 1 - Pembagian Alamat IP Menggunakan VLSM 

## 1.1. Jaringan Utama

Jaringan utama yang digunakan oleh kelompok K-64 adalah:

| Keterangan | Nilai |
|---|---|
| Network Address | `192.243.0.0/21` |
| Subnet Mask | `255.255.248.0` |
| Total alamat IP | 2.048 |
| Rentang alamat | `192.243.0.0 – 192.243.7.255` |
| Jumlah LAN | 17 |
| Jumlah link antar-router | 16 |
| Total subnet | 33 |

Pembagian alamat IP dilakukan menggunakan metode VLSM. Subnet dengan kebutuhan host terbesar dialokasikan terlebih dahulu, kemudian dilanjutkan dengan subnet yang memiliki kebutuhan lebih kecil. Setiap subnet menggunakan prefix terkecil yang masih dapat menampung kebutuhan alamatnya.

## 1.2. Tabel Pembagian Subnet LAN

Gateway menggunakan alamat usable pertama pada setiap subnet. Alamat host berikutnya digunakan oleh perangkat yang terhubung ke switch sesuai urutan pada topologi.

| Subnet | Network ID | Prefix | Gateway | Broadcast | IP Terpakai | IP Sisa |
|---|---|---:|---|---|---:|---:|
| Quarters (A1) | `192.243.0.0` | /23 | `192.243.0.1` | `192.243.1.255` | 501 | 9 |
| Comm (A2) | `192.243.2.0` | /24 | `192.243.2.1` | `192.243.2.255` | 201 | 53 |
| Hangar (A3) | `192.243.3.0` | /25 | `192.243.3.1` | `192.243.3.127` | 101 | 25 |
| Bunker (A4) | `192.243.3.128` | /26 | `192.243.3.129` | `192.243.3.191` | 56 | 6 |
| Medic (A5) | `192.243.3.192` | /27 | `192.243.3.193` | `192.243.3.223` | 27 | 3 |
| Relay (A6) | `192.243.3.224` | /27 | `192.243.3.225` | `192.243.3.255` | 26 | 4 |
| Garden (A7) | `192.243.4.0` | /27 | `192.243.4.1` | `192.243.4.31` | 15 | 15 |
| Dock (A8) | `192.243.4.32` | /28 | `192.243.4.33` | `192.243.4.47` | 13 | 1 |
| Lab (A9) | `192.243.4.48` | /29 | `192.243.4.49` | `192.243.4.55` | 6 | 0 |
| Terminal (A10) | `192.243.4.56` | /29 | `192.243.4.57` | `192.243.4.63` | 4 | 2 |
| Cage (A11) | `192.243.4.64` | /29 | `192.243.4.65` | `192.243.4.71` | 4 | 2 |
| Dogma (A12) | `192.243.4.72` | /29 | `192.243.4.73` | `192.243.4.79` | 3 | 3 |
| Monolith (A13) | `192.243.4.80` | /29 | `192.243.4.81` | `192.243.4.87` | 3 | 3 |
| Radar (A14) | `192.243.4.88` | /29 | `192.243.4.89` | `192.243.4.95` | 5 | 1 |
| Archive (A15) | `192.243.4.96` | /30 | `192.243.4.97` | `192.243.4.99` | 2 | 0 |
| Intel (A16) | `192.243.4.100` | /30 | `192.243.4.101` | `192.243.4.103` | 2 | 0 |
| Cmd (A17) | `192.243.4.104` | /30 | `192.243.4.105` | `192.243.4.107` | 2 | 0 |

## 1.3. Tabel Pembagian Link Antar-router

Setiap koneksi point-to-point antar-router menggunakan prefix `/30`. Dengan demikian, setiap link memiliki empat alamat IP, yaitu network address, dua alamat host yang dapat digunakan, dan broadcast address.

| Link | Koneksi | Network ID | Router A | Router B | Broadcast |
|---|---|---|---|---|---|
| A18 | Gendo – Yui | `192.243.4.108/30` | `192.243.4.109` | `192.243.4.110` | `192.243.4.111` |
| A19 | Gendo – Hikari | `192.243.4.112/30` | `192.243.4.113` | `192.243.4.114` | `192.243.4.115` |
| A20 | Gendo – Asuka | `192.243.4.116/30` | `192.243.4.117` | `192.243.4.118` | `192.243.4.119` |
| A21 | Gendo – Kaji | `192.243.4.120/30` | `192.243.4.121` | `192.243.4.122` | `192.243.4.123` |
| A22 | Gendo – Misato | `192.243.4.124/30` | `192.243.4.125` | `192.243.4.126` | `192.243.4.127` |
| A23 | Gendo – Shigeru | `192.243.4.128/30` | `192.243.4.129` | `192.243.4.130` | `192.243.4.131` |
| A24 | Gendo – Fuyutsuki | `192.243.4.132/30` | `192.243.4.133` | `192.243.4.134` | `192.243.4.135` |
| A25 | Yui – Mari | `192.243.4.136/30` | `192.243.4.137` | `192.243.4.138` | `192.243.4.139` |
| A26 | Yui – Rei | `192.243.4.140/30` | `192.243.4.141` | `192.243.4.142` | `192.243.4.143` |
| A27 | Yui – Shinji | `192.243.4.144/30` | `192.243.4.145` | `192.243.4.146` | `192.243.4.147` |
| A28 | Hikari – Kaworu | `192.243.4.148/30` | `192.243.4.149` | `192.243.4.150` | `192.243.4.151` |
| A29 | Asuka – Kensuke | `192.243.4.152/30` | `192.243.4.153` | `192.243.4.154` | `192.243.4.155` |
| A30 | Asuka – Ritsuko | `192.243.4.156/30` | `192.243.4.157` | `192.243.4.158` | `192.243.4.159` |
| A31 | Fuyutsuki – Maya | `192.243.4.160/30` | `192.243.4.161` | `192.243.4.162` | `192.243.4.163` |
| A32 | Fuyutsuki – Toji | `192.243.4.164/30` | `192.243.4.165` | `192.243.4.166` | `192.243.4.167` |
| A33 | Shigeru – Makoto | `192.243.4.168/30` | `192.243.4.169` | `192.243.4.170` | `192.243.4.171` |

## 1.4. Contoh Perhitungan Subnet

Sebagai contoh, subnet Quarters membutuhkan 500 host. Untuk menentukan prefix yang sesuai, digunakan rumus:

`2^h - 2 >= jumlah host`

Dengan kebutuhan 500 host:

- Jika \(h=8\), jumlah alamat usable adalah \(2^8-2=254\), sehingga tidak mencukupi.
- Jika \(h=9\), jumlah alamat usable adalah \(2^9-2=510\), sehingga mencukupi.
- Jumlah bit prefix adalah \(32-9=23\).

Dengan demikian, subnet Quarters menggunakan prefix `/23`.

Hasil pembagian subnet Quarters:

| Keterangan | Nilai |
|---|---|
| Network ID | `192.243.0.0` |
| Prefix | `/23` |
| Subnet Mask | `255.255.254.0` |
| Host pertama | `192.243.0.1` |
| Host terakhir | `192.243.1.254` |
| Broadcast | `192.243.1.255` |
| Total alamat | 512 |
| Kapasitas host usable | 510 |
| Kebutuhan host | 500 |
| IP terpakai termasuk gateway | 501 |
| IP usable tersisa | 9 |

## 1.5. Ringkasan Penggunaan Alamat IP

Berdasarkan tabel pembagian subnet:

| Keterangan | Jumlah |
|---|---:|
| Total alamat pada jaringan utama `/21` | 2.048 |
| Total alamat yang dialokasikan untuk 17 LAN | 1.132 |
| Total alamat yang dialokasikan untuk 16 link | 64 |
| Total alamat yang dialokasikan | 1.196 |
| Total IP terpakai pada LAN | 971 |
| Total IP terpakai pada link | 32 |
| Total IP terpakai | 1.003 |
| IP usable tersisa di dalam subnet | 127 |
| Alamat yang belum dialokasikan ke subnet | 852 |

Catatan: IP terpakai pada LAN sudah termasuk alamat gateway. Setiap subnet juga memiliki network address dan broadcast address yang tidak dapat digunakan sebagai alamat host. Pada 33 subnet yang dialokasikan terdapat 66 alamat network dan broadcast yang dicadangkan.

## 1.6. Pohon Pembagian IP

Pohon pembagian IP digunakan untuk memperlihatkan hierarki alokasi alamat dari jaringan utama menuju subnet-subnet yang telah dibentuk.

Gambar pohon pembagian IP kelompok K-64:

<img width="4096" height="778" alt="pohon-vlsm" src="https://github.com/user-attachments/assets/987931f8-d571-4977-b2ba-0071bd1fd4a3" />  


Subnet yang dilingkari merupakan jalur LAN Lab, tempat Dummy-Plug berada, menuju LAN Monolith, tempat Armisael berada. Kedua perangkat berada pada subnet yang berbeda dan terhubung melalui jalur routing jaringan.

# Soal 2 - Implementasi Topologi dan Konfigurasi Jaringan 

## 2.1. Pembuatan Topologi GNS3

Topologi jaringan dibangun menggunakan GNS3 sesuai rancangan yang telah ditentukan. Jaringan terdiri dari 17 router, 17 LAN, dan 16 link antar-router.

Gendo berperan sebagai router pusat dan menjadi satu-satunya router yang terhubung langsung ke NAT1. Router lainnya dihubungkan secara bertingkat sesuai jalur pada topologi.

**Dokumentasi topologi GNS3:**

![Topologi GNS3](assets/topologi.png)

## 2.2. Konfigurasi IP Address Router

Alamat IP setiap interface router dikonfigurasi berdasarkan hasil pembagian VLSM pada Soal 1.

Konfigurasi dilakukan menggunakan perintah `ip addr` pada terminal Linux. Contoh konfigurasi alamat IP pada sebuah interface:

```bash
ip addr replace 192.243.4.130/30 dev eth0
```

Setelah konfigurasi dilakukan, alamat IP dan status interface diperiksa menggunakan:

```bash
ip -br addr
```

Pemeriksaan dilakukan pada seluruh router untuk memastikan alamat IP telah sesuai dengan subnet dan interface yang terhubung.

## 2.3. Mengaktifkan IP Forwarding

IP forwarding diaktifkan agar router dapat meneruskan paket dari satu interface menuju interface lainnya.

Perintah yang digunakan:

```bash
sysctl -w net.ipv4.ip_forward=1
```

Pemeriksaan dilakukan menggunakan:

```bash
sysctl net.ipv4.ip_forward
```

Nilai `1` menunjukkan bahwa IP forwarding telah aktif.

## 2.4. Konfigurasi DHCP pada Gendo

Gendo merupakan satu-satunya router yang terhubung ke NAT1. Interface yang mengarah ke NAT1 memperoleh alamat IP secara dinamis menggunakan DHCP.

Pemeriksaan alamat interface dilakukan menggunakan:

```bash
ip -br addr
```

Alamat dari DHCP digunakan bersama default gateway yang diperoleh dari jaringan NAT1.

## 2.5. Pengujian Koneksi Antar-router

Pengujian dilakukan dengan melakukan ping pada alamat IP router di ujung lain dari setiap link. Pengujian ini bertujuan memastikan bahwa koneksi point-to-point antar-router telah berjalan.

Contoh pengujian:

```bash
ping -c 4 192.243.4.133
```

Pengujian dilakukan pada kedua ujung dari setiap link antar-router.

**Dokumentasi yang disertakan:**
![ip-br](assets/02-dhcp.png)
![ip-br](assets/02-asuka.png)
![ip-br](assets/02-fuyutsuki.png)
![ip-br](assets/02-gendou.png)
![ip-br](assets/02-hikari.png)
![ip-br](assets/02-kaji.png)
![ip-br](assets/02-kaworu.png)
![ip-br](assets/02-kensuke.png)
![ip-br](assets/02-makoto.png)
![ip-br](assets/02-mari.png)
![ip-br](assets/02-maya.png)
![ip-br](assets/02-misato.png)
![ip-br](assets/02-rei.png)
![ip-br](assets/02-shigeru.png)
![ip-br](assets/02-shinji.png)
![ip-br](assets/02-toji.png)
![ip-br](assets/02-yui.png)
![ip-br](assets/02-ip-makoto.png)
![ip-br](assets/02-ip-misato.png)
![ip-br](assets/02-ip-shinji.png)
![ip-br](assets/02-ping-gendou.png)
![ip-br](assets/02-ping-yui.png)

# Soal 3 - Konfigurasi Static Routing 

## 3.1. Perancangan Routing

Setelah seluruh interface memperoleh alamat IP, dilakukan konfigurasi static routing agar seluruh subnet dapat saling berkomunikasi.

Routing disusun secara bertingkat dengan Gendo sebagai router pusat. Router selain Gendo menggunakan default route menuju router di atasnya, sedangkan subnet yang berada di bawah suatu router diarahkan melalui rute yang sesuai.

Gendo menggunakan default route menuju gateway NAT1.

Untuk mengurangi jumlah entri routing, subnet-subnet pada satu cabang yang dapat diringkas menjadi satu CIDR digabungkan menggunakan route summarization.

## 3.2. Konfigurasi Routing

Perintah yang digunakan untuk menambahkan rute adalah:

```bash
ip route replace <network>/<prefix> via <next-hop> dev <interface>
```

Default route pada router selain Gendo diarahkan menuju router induk. Sementara itu, Gendo menggunakan default route yang mengarah ke NAT1.

Pemeriksaan tabel routing dilakukan menggunakan:

```bash
ip route
```

## 3.3. Pengujian Konektivitas Antar-subnet

Pengujian dilakukan dari Armisael menuju tiga perangkat yang berada pada subnet berbeda, yaitu Lilith, Sachiel, dan Comm-Net.

| Sumber | Tujuan | IP Tujuan | Hasil |
|---|---|---|---|
| Armisael | Lilith | `192.243.4.74` | Berhasil |
| Armisael | Sachiel | `192.243.3.130` | Berhasil |
| Armisael | Comm-Net | `192.243.2.2` | Berhasil |

Keberhasilan ping menunjukkan bahwa jalur routing antar-subnet telah terbentuk sehingga perangkat dari cabang yang berbeda dapat saling berkomunikasi.

**Dokumentasi yang disertakan:**

![Pengujian routing Armisael](assets/03-ping-armisael.png)

# Soal 4 - Konfigurasi Akses Internet dan NAT 

## 4.1. Konfigurasi NAT pada Gendo

Gendo berfungsi sebagai gateway utama yang menghubungkan jaringan internal dengan jaringan luar melalui NAT1.

Agar seluruh jaringan internal dapat mengakses internet, IP forwarding diaktifkan dan konfigurasi NAT diterapkan pada Gendo.

Konfigurasi NAT menggunakan mekanisme MASQUERADE agar alamat sumber menyesuaikan alamat IP interface keluar Gendo. Dengan demikian, konfigurasi tetap dapat digunakan meskipun alamat IP yang diperoleh dari NAT1 berubah.

Aturan NAT dibatasi untuk traffic yang berasal dari prefix jaringan internal dan keluar melalui interface WAN. Traffic antar-LAN tidak diterjemahkan sehingga alamat sumber aslinya tetap dipertahankan.

## 4.2. Konfigurasi DNS

Selain konektivitas berdasarkan alamat IP, node internal juga perlu dapat melakukan resolusi nama domain.

Konfigurasi DNS dilakukan agar node dapat mengakses alamat berbasis nama domain, seperti `deb.debian.org`.

## 4.3. Pengujian Akses Internet

Pengujian dilakukan dari Armisael dan Lilith menggunakan dua tujuan, yaitu alamat IP publik `8.8.8.8` dan domain `deb.debian.org`.

Perintah pengujian:

```bash
ping -c 4 8.8.8.8
ping -c 4 deb.debian.org
```

| Sumber | Tujuan | Hasil |
|---|---|---|
| Armisael | `8.8.8.8` | Berhasil |
| Armisael | `deb.debian.org` | Berhasil |
| Lilith | `8.8.8.8` | Berhasil |
| Lilith | `deb.debian.org` | Berhasil |

## 4.4. Pemeriksaan Counter NAT

Counter aturan NAT diperiksa menggunakan:

```bash
iptables -t nat -L -n -v
```

Counter menunjukkan jumlah paket dan byte yang telah melewati aturan NAT. Kenaikan counter setelah pengujian menunjukkan bahwa aturan NAT digunakan oleh traffic jaringan internal yang menuju jaringan luar.

**Dokumentasi yang disertakan:**

![Pengujian internet Armisael](assets/04-ping-armisael.png)

![Pengujian internet Lilith](assets/04-ping-lilith.png)

![Counter NAT Gendo](assets/04-gendou.png)

# Soal 13 - Konfigurasi Firewall dan Pengamanan Jaringan

## 13.1. Pembatasan Akses TCP pada Balthasar 

### Tujuan

Balthasar menyimpan data penting Geofront dan hanya boleh menerima koneksi TCP pada port 5000 dan 5001 dari Casper serta seluruh Pilot.

Node yang tidak termasuk dalam daftar tersebut harus ditolak secara langsung. Pembatasan hanya diterapkan pada kedua port tersebut agar traffic lainnya tetap berjalan normal.

### Konfigurasi

Firewall dikonfigurasi pada Balthasar menggunakan iptables. Daftar alamat yang diizinkan meliputi:

| Node | IP Address |
|---|---|
| Casper | `192.243.4.58` |
| Unit-01 | `192.243.4.66` |
| Unit-02 | `192.243.4.67` |
| Unit-00 | `192.243.4.68` |
| Sachiel | `192.243.3.130` |

Koneksi dari alamat yang diizinkan diterima pada TCP port 5000 dan 5001. Sementara itu, koneksi dari sumber lain ke kedua port tersebut ditolak menggunakan mekanisme REJECT dengan TCP reset agar klien memperoleh penolakan secara langsung.

### Pengujian

Pengujian dilakukan menggunakan netcat (`nc`) dari beberapa node.

| Sumber | Port | Hasil |
|---|---:|---|
| Unit-01 | 5000 | Berhasil |
| Unit-01 | 5001 | Berhasil |
| Lilith | 5000 dan 5001 | Ditolak |
| Melchior | 5000 dan 5001 | Ditolak |

Selain pengujian koneksi, dilakukan ping dari Balthasar menuju `8.8.8.8` untuk memastikan bahwa aturan firewall tidak mengganggu konektivitas internet.

**Dokumentasi yang disertakan:**

![Unit-01 berhasil mengakses Balthasar](assets/13-nc-unit01.png)

![Lilith ditolak oleh Balthasar](assets/13-nc-lilith.png)

![Melchior ditolak oleh Balthasar](assets/13-nc-melchior.png)

![Ping internet Balthasar](assets/13-ping-balthasar.png)

# Soal 14 - Pembatasan Waktu Akses Pen-Pen

### Tujuan

Pen-Pen hanya dapat diakses sesuai jadwal yang telah ditentukan. Pembatasan berlaku untuk ICMP (ping) dan TCP port 80 dari seluruh sumber.

Jadwal yang diterapkan adalah:

| Kelompok | Jadwal WIB | Keterangan |
|---|---|---|
| Pilot | 08.00–16.00 | Senin–Jumat |
| Staf Geofront | 17.00–23.00 | Setiap hari |
| Terduga Dummy System | Tidak pernah | Selalu ditolak |
| Lainnya | Bebas | Tidak dibatasi |

### Konfigurasi

Aturan firewall diterapkan pada Pen-Pen menggunakan modul `time` pada iptables. Variabel jadwal disimpan pada bagian awal script agar dapat diubah dengan mudah.

Variabel yang digunakan:

```bash
PILOT_START
PILOT_STOP
PILOT_DAYS
STAF_START
STAF_STOP
```

Karena iptables menggunakan waktu UTC, jadwal WIB dikonversi dengan mengurangi tujuh jam.

| Kelompok | Jadwal WIB | Jadwal UTC |
|---|---|---|
| Pilot | 08.00–16.00 | 01.00–09.00 |
| Staf Geofront | 17.00–23.00 | 10.00–16.00 |

Untuk pengujian, nilai variabel pada script diubah sementara agar kondisi jadwal sesuai dan tidak sesuai dengan waktu pengujian. Jam sistem tidak diubah.

### Pengujian

Pengujian dilakukan dari Unit-01, Lilith, dan Spy pada dua kondisi jadwal.

| Sumber | Kategori | Saat Diizinkan | Saat Tidak Diizinkan |
|---|---|---|---|
| Unit-01 | Pilot | Ping berhasil | Ping ditolak |
| Lilith | Staf Geofront | Ping berhasil | Ping ditolak |
| Spy | Dummy System | Selalu ditolak | Selalu ditolak |

Pengujian dilakukan terhadap ping dan TCP port 80. Pada kondisi pengujian ketika jadwal staf aktif, Lilith berhasil melakukan ping ke Pen-Pen, sedangkan Unit-01 dan Spy tidak memperoleh balasan.

**Dokumentasi yang disertakan:**

![Pengujian jadwal akses Pen-Pen](assets/14-uji-cocok.png)

![Pengujian jadwal tidak aktif](assets/14-uji-ga-cocok.png)

# Soal 15 - Pembatasan ICMP pada Tokyo3-Core 

### Tujuan

Tokyo3-Core perlu dilindungi dari pengiriman ping dalam jumlah berlebihan. Oleh karena itu, jumlah ICMP echo-request yang diterima dibatasi maksimal lima paket per detik.

Pembatasan hanya berlaku untuk paket ping yang ditujukan kepada Tokyo3-Core. Ping yang dikirim oleh Tokyo3-Core sendiri tidak ikut dibatasi.

### Konfigurasi

Firewall diterapkan pada chain INPUT Tokyo3-Core. Aturan menggunakan modul `limit` dengan batas lima paket per detik dan burst lima paket.

Paket yang masih berada dalam batas diterima, sedangkan paket yang melebihi batas akan dijatuhkan menggunakan DROP.

### Pengujian

Pengujian dilakukan dari Lilith menggunakan perintah:

```bash
ping -i 0.1 -c 50 192.243.4.106
```

Pengiriman ping dengan interval 0,1 detik menghasilkan respons sebanyak 30 paket, sedangkan 20 paket lainnya tidak memperoleh respons.

Pengujian berikutnya dilakukan menggunakan ping biasa dengan jeda minimal tiga detik antarpaket untuk memastikan bahwa koneksi normal tidak terganggu.

| Pengujian | Hasil |
|---|---|
| Ping cepat dari Lilith | 30 paket diterima, 20 paket hilang |
| Ping biasa dengan jeda minimal 3 detik | Berhasil |
| Counter rule DROP | Bertambah |

Hasil tersebut menunjukkan bahwa pembatasan berhasil diterapkan terhadap ping berlebihan tanpa mengganggu pengujian ping normal.

**Dokumentasi yang disertakan:**

![Ping cepat dari Lilith](assets/15-ping-lilith.png)

![Counter rule DROP Tokyo3-Core](assets/15-iptables-tokyo.png)

## Soal 16 - Pencatatan dan Penolakan Port Sensitif Tokyo3-Core 

### Tujuan

Tokyo3-Core perlu mencatat setiap percobaan koneksi TCP dari Dummy-Plug menuju port sensitif 22, 23, dan 3306.

Setiap percobaan harus dicatat menggunakan prefix `SCAN-NERV:` dan koneksi harus ditolak secara langsung. Port 80 dan 8080 tetap dapat diakses oleh klien.

### Konfigurasi

Aturan firewall diterapkan pada chain INPUT Tokyo3-Core. Paket TCP dari Dummy-Plug yang menuju port 22, 23, dan 3306 dicatat menggunakan target LOG dengan prefix:

```text
SCAN-NERV:
```

Setelah dicatat, paket ditolak menggunakan REJECT dengan TCP reset.

Port 80 dan 8080 tidak dimasukkan ke dalam aturan penolakan sehingga layanan pada kedua port tersebut tetap dapat digunakan.

### Pengujian

Pengujian dilakukan dari Dummy-Plug menuju Tokyo3-Core menggunakan netcat.

| Port Tujuan | Hasil |
|---|---|
| TCP 22 | Ditolak langsung |
| TCP 23 | Ditolak langsung |
| TCP 3306 | Ditolak langsung |
| TCP 80 | Berhasil |
| TCP 8080 | Berhasil |

Counter pada aturan pencatatan diperiksa untuk memastikan paket percobaan koneksi telah melewati aturan LOG. Pada pengujian, counter LOG menunjukkan enam paket, sedangkan counter REJECT menunjukkan tiga paket pada pemeriksaan akhir.

Perbedaan counter tersebut berkaitan dengan percobaan koneksi yang dilakukan pada tahap pengujian sebelumnya.

**Dokumentasi yang disertakan:**

![Dummy-Plug ditolak pada port sensitif](assets/16-nc-dummy.png)

![Counter LOG dan REJECT](assets/16-iptables-tokyo.png)

## Soal 17 - Pengalihan Koneksi TCP Menggunakan DNAT 

### Tujuan

Pengalihan koneksi dilakukan pada Fuyutsuki, yaitu router yang menjadi gateway Switch-Terminal.

Setiap koneksi TCP dari Casper menuju Zeruel pada port 9000 dialihkan ke Pen-Pen. Casper tetap mengakses alamat Zeruel sehingga tidak mengetahui bahwa koneksi telah dialihkan. Ping tidak ikut dialihkan karena aturan hanya berlaku untuk protokol TCP.

### Konfigurasi

Pengalihan dilakukan menggunakan Destination NAT (DNAT) pada tabel nat, chain PREROUTING Fuyutsuki.

Parameter yang digunakan:

| Parameter | Nilai |
|---|---|
| Sumber | Casper (`192.243.4.58`) |
| Tujuan awal | Zeruel (`192.243.4.82`) |
| Port tujuan | TCP 9000 |
| Tujuan pengalihan | Pen-Pen (`192.243.3.194`) |
| Router pengalih | Fuyutsuki |

Listener TCP port 9000 dijalankan pada Pen-Pen dan Zeruel. Koneksi dari Casper tetap diarahkan ke IP Zeruel, kemudian diteruskan oleh aturan DNAT ke Pen-Pen.

### Pengujian

Dari Casper dikirimkan pesan menggunakan netcat menuju IP Zeruel port 9000.

```bash
echo "PESAN RAHASIA SOAL 17" | nc -w 3 192.243.4.82 9000
```

Hasil pengujian menunjukkan bahwa:

- Koneksi TCP dari Casper ke Zeruel port 9000 berhasil.
- Pesan diterima pada Pen-Pen.
- Log penerimaan pada Zeruel tidak berisi pesan tersebut.
- Ping dari Casper ke Zeruel tetap berhasil karena aturan DNAT hanya berlaku untuk TCP.

Counter DNAT pada Fuyutsuki juga diperiksa untuk memastikan aturan pengalihan telah digunakan.

### Kendala Pemeriksaan Conntrack

Tabel conntrack diminta untuk ditampilkan sebagai bukti koneksi yang sedang dilacak oleh kernel. Namun, pada container yang digunakan, file `/proc/net/nf_conntrack` dan `/proc/net/ip_conntrack` tidak tersedia, sedangkan utilitas `conntrack` juga tidak berhasil digunakan.

Pemeriksaan alternatif menggunakan tabel NAT menunjukkan bahwa aturan DNAT telah menerima paket. Namun, counter DNAT bukan merupakan pengganti tabel conntrack. Oleh karena itu, bukti tabel conntrack belum dapat ditampilkan pada implementasi ini.

**Dokumentasi yang disertakan:**

![Listener TCP 9000 pada Pen-Pen dan Zeruel](assets/17-conntrack.png)

![Pesan diterima oleh Pen-Pen](assets/17-pesan-pen2.png)

![Log Zeruel](assets/17-log-zeruel.png)

![Ping Casper ke Zeruel](assets/17-casper.png)

![Counter DNAT Fuyutsuki](assets/17-fuyutsuki.png)

## Soal 18 - Pembatasan Akses ke Zona Monolith dan Radar 

### Tujuan

Monolith dan Radar merupakan zona sensitif yang dilindungi oleh Shigeru.

Aturan firewall diterapkan agar perangkat di dalam kedua zona tetap dapat memulai koneksi ke jaringan lain dan menerima balasannya. Sebaliknya, perangkat dari luar zona tidak boleh memulai koneksi menuju Monolith dan Radar.

Pengecualian diberikan untuk ping yang berasal dari subnet Terminal.

### Konfigurasi

Firewall diterapkan pada Shigeru menggunakan chain khusus `SOAL18_SHIGERU`.

Informasi interface Shigeru:

| Interface | Alamat IP | Koneksi |
|---|---|---|
| eth0 | `192.243.4.130/30` | Menghadap Gendo |
| eth1 | `192.243.4.81/29` | Monolith |
| eth2 | `192.243.4.169/30` | Menuju Makoto dan Radar |

Subnet yang dilindungi:

| Zona | Network |
|---|---|
| Monolith | `192.243.4.80/29` |
| Radar | `192.243.4.88/29` |

Subnet Terminal sebagai pengecualian ping:

`192.243.4.56/29`

Aturan firewall disusun dengan urutan sebagai berikut:

1. Menerima paket balasan koneksi yang telah terbentuk (`ESTABLISHED,RELATED`) menuju Monolith dan Radar.
2. Mengizinkan ICMP echo-request dari subnet Terminal menuju Monolith.
3. Mengizinkan ICMP echo-request dari subnet Terminal menuju Radar.
4. Menolak traffic yang masuk dari interface eth0 dan ditujukan ke Monolith.
5. Menolak traffic yang masuk dari interface eth0 dan ditujukan ke Radar.
6. Mengembalikan traffic lainnya ke aturan FORWARD berikutnya.

Pembatasan dilakukan berdasarkan interface yang menghadap Gendo, bukan dengan mendaftarkan satu per satu alamat subnet luar. Dengan demikian, subnet lain yang berada di luar zona tetap mengikuti aturan yang sama.

### Pengujian

Pengujian dilakukan dengan membandingkan konektivitas dari Casper dan Lilith menuju Zeruel.

| Sumber | Tujuan | Hasil |
|---|---|---|
| Casper | Zeruel | Berhasil |
| Lilith | Zeruel | Gagal |

Casper berada pada subnet Terminal sehingga ping menuju Zeruel diizinkan. Sebaliknya, Lilith berasal dari luar zona dan bukan bagian dari pengecualian sehingga ping menuju Zeruel ditolak.

Counter pada chain `SOAL18_SHIGERU` diperiksa menggunakan:

```bash
iptables -L SOAL18_SHIGERU -n -v --line-numbers
```

Hasil counter menunjukkan bahwa aturan ACCEPT dan DROP telah menerima paket sesuai dengan pengujian yang dilakukan.

**Dokumentasi yang disertakan:**

![Ping Casper ke Zeruel berhasil](assets/18-ping-casper.png)

![Ping Lilith ke Zeruel gagal](assets/18-ping-lilith.png)

![Counter firewall Shigeru](assets/18-shigeru.png)
