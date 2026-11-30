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

# Soal 5 - Konfigurasi Firewall pada Gendou

## 5.1. Tujuan

Gendou merupakan router yang berhubungan langsung dengan NAT1 sehingga perlu dilindungi dari koneksi masuk yang tidak diizinkan. Default policy pada chain INPUT dan FORWARD diubah menjadi DROP, sedangkan OUTPUT tetap ACCEPT. Akses internet dari jaringan internal, komunikasi antar-LAN, dan paket balasan harus tetap berjalan.

## 5.2. Konfigurasi

Firewall dikonfigurasi menggunakan iptables pada Gendou. Interface WAN adalah `eth0`, sedangkan prefix jaringan internal adalah `192.243.0.0/21`. Berikut aturan akhir yang diterapkan melalui konfigurasi `gendou.sh`:

```bash
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT
iptables -A INPUT -s 192.243.0.0/21 ! -i eth0 -j ACCEPT
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -s 192.243.0.0/21 ! -i eth0 -o eth0 -j ACCEPT
iptables -A FORWARD -s 192.243.0.0/21 -d 192.243.0.0/21 ! -i eth0 ! -o eth0 -j ACCEPT
```

| Aturan | Fungsi |
|---|---|
| INPUT DROP | Membuang paket masuk ke router yang tidak memenuhi pengecualian |
| FORWARD DROP | Membuang paket transit yang tidak diizinkan |
| OUTPUT ACCEPT | Mengizinkan paket yang berasal dari router |
| Loopback | Mengizinkan komunikasi lokal |
| ESTABLISHED,RELATED | Mengizinkan paket balasan dan koneksi terkait |
| UDP 67 ke 68 pada eth0 | Mengizinkan balasan DHCP dari NAT1 |
| Internal ke Gendou | Mengizinkan akses router dari jaringan internal |
| Internal ke WAN | Mengizinkan akses internet |
| Internal ke internal | Mengizinkan komunikasi antar-LAN yang melewati Gendou |

Aturan MASQUERADE pada Soal 4 tetap dipertahankan. Daftar di atas menggambarkan rule akhir, bukan script yang perlu ditambahkan kembali ke firewall yang sudah aktif.

## 5.3. Pengujian

Pemeriksaan dilakukan pada Gendou menggunakan `iptables -S` dan `iptables -t nat -S`. Pengujian konektivitas dilakukan dari Armisael sebelum isolasi Soal 19:

```bash
ping -c 4 8.8.8.8
ping -c 4 deb.debian.org
```

Kedua pengujian berhasil dengan 0% packet loss. Setelah pemulihan topologi, pengujian dari Unit-01 ke internet dan domain juga berhasil. Pengujian 25 host sebelum firewall lanjutan dipasang menunjukkan bahwa komunikasi antar-LAN tetap berjalan. Pemblokiran koneksi baru dari WAN ditunjukkan melalui default policy dan aturan firewall; pengujian aktif dari sisi WAN tidak didokumentasikan secara terpisah.

**Dokumentasi yang disertakan:**

![Firewall Gendou dan pengujian konektivitas](assets/soal_5.png)

# Soal 6 - Konfigurasi IP Statis pada Seluruh Host

## 6.1. Tujuan

Seluruh host non-router diberikan alamat IP statis sesuai pembagian VLSM pada Soal 1. Konfigurasi IP, subnet mask, gateway, dan DNS disimpan agar dapat digunakan kembali setelah node direstart.

## 6.2. Konfigurasi

Konfigurasi dilakukan melalui script `/root/soal6.sh` yang memilih parameter berdasarkan hostname. Alamat IP diterapkan pada interface `eth0`, default route diarahkan menuju gateway subnet masing-masing, dan DNS menggunakan `8.8.8.8`.

| Node | IP Address | Gateway |
|---|---|---|
| Quarters | `192.243.0.2/23` | `192.243.0.1` |
| Comm-Net | `192.243.2.2/24` | `192.243.2.1` |
| Hangar-Crew | `192.243.3.2/25` | `192.243.3.1` |
| Sachiel | `192.243.3.130/26` | `192.243.3.129` |
| Medic-Bay | `192.243.3.194/27` | `192.243.3.193` |
| Pen-Pen | `192.243.3.195/27` | `192.243.3.193` |
| Relay-Node | `192.243.3.226/27` | `192.243.3.225` |
| Garden-Staff | `192.243.4.2/27` | `192.243.4.1` |
| Dock-Crew | `192.243.4.34/28` | `192.243.4.33` |
| Entry-Plug | `192.243.4.50/29` | `192.243.4.49` |
| Dummy-Plug | `192.243.4.51/29` | `192.243.4.49` |
| Magi-Casper | `192.243.4.58/29` | `192.243.4.57` |
| Magi-Balthasar | `192.243.4.59/29` | `192.243.4.57` |
| Magi-Melchior | `192.243.4.60/29` | `192.243.4.57` |
| Unit-01 | `192.243.4.66/29` | `192.243.4.65` |
| Unit-02 | `192.243.4.67/29` | `192.243.4.65` |
| Unit-00 | `192.243.4.68/29` | `192.243.4.65` |
| Lilith | `192.243.4.74/29` | `192.243.4.73` |
| Adam | `192.243.4.75/29` | `192.243.4.73` |
| Zeruel | `192.243.4.82/29` | `192.243.4.81` |
| Armisael | `192.243.4.83/29` | `192.243.4.81` |
| Radar-Array | `192.243.4.90/29` | `192.243.4.89` |
| Archive-Vault | `192.243.4.98/30` | `192.243.4.97` |
| Spy | `192.243.4.102/30` | `192.243.4.101` |
| Tokyo3-Core | `192.243.4.106/30` | `192.243.4.105` |

Sebagai contoh, konfigurasi `/etc/network/interfaces` pada Unit-01 adalah:

```text
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.243.4.66
    netmask 255.255.255.248
    gateway 192.243.4.65
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```

## 6.3. Pengujian dan Kendala

Pemeriksaan pada Unit-01 dilakukan sebelum dan sesudah restart menggunakan:

```bash
ip -br a
ip route
cat /etc/network/interfaces
ping -c 4 192.243.4.65
```

Alamat IP dan gateway Unit-01 tetap sesuai serta ping menuju gateway berhasil. Pengujian seluruh host dilakukan dari Gendou dengan script `/root/cek-soal6.sh`.

Pada pemulihan awal, empat host (Sachiel, Lilith, Zeruel, dan Armisael) sempat kehilangan konfigurasi IP. Script konfigurasi dipasang kembali pada host tersebut. Setelah perbaikan, seluruh 25 host berhasil dijangkau. Pemeriksaan ulang pada 30 November 2026 sebelum firewall lanjutan dan isolasi dipulihkan juga menghasilkan 25/25 OK.

**Dokumentasi yang disertakan:**

![Konfigurasi Unit-01 sebelum restart](assets/soal_6_before.png)

![Konfigurasi dan konektivitas Unit-01 setelah restart](assets/soal_6_after.png)

# Soal 7 - Konfigurasi TCP Listener pada MAGI

### Tujuan

Ketiga node MAGI harus dapat menerima pesan TCP. Magi-Casper dan Magi-Melchior menggunakan port 5000, sedangkan Magi-Balthasar menggunakan port 5000 dan 5001.

### Konfigurasi

Template yang digunakan adalah Alpine Linux sehingga instalasi paket dilakukan menggunakan `apk`, bukan `apt`. Netcat yang digunakan adalah `netcat-openbsd`.

```bash
apk update
apk add netcat-openbsd
```

Script `/root/soal7.sh` menjalankan listener berdasarkan hostname. Contoh perintah listener untuk port 5000:

```bash
PORT=5000
nohup /usr/bin/nc -4 -l -k -d "$PORT" >> "/root/port-$PORT.log" 2>> "/root/error-$PORT.log" < /dev/null &
```

Opsi `-l` menjalankan mode listen, `-k` mempertahankan listener untuk koneksi berikutnya, dan `-d` mencegah pembacaan dari stdin. Pesan yang diterima disimpan pada file log. Listener dijalankan di background agar terminal tetap dapat digunakan.

| Node | IP Address | Port TCP |
|---|---|---|
| Magi-Casper | `192.243.4.58` | 5000 |
| Magi-Balthasar | `192.243.4.59` | 5000, 5001 |
| Magi-Melchior | `192.243.4.60` | 5000 |

### Pengujian

Pada tahap awal, pengiriman pesan dilakukan dari Lilith. Berikut contoh perintah pengujian:

```bash
echo "Test Casper" | nc -N -w 3 192.243.4.58 5000
echo "Test Balthasar 5000" | nc -N -w 3 192.243.4.59 5000
echo "Test Balthasar 5001" | nc -N -w 3 192.243.4.59 5001
echo "Test Melchior" | nc -N -w 3 192.243.4.60 5000
```

Pada masing-masing MAGI, listener dan pesan diperiksa menggunakan `netstat -lnt` dan `tail -n 5 /root/port-500*.log`. Keempat port berhasil digunakan. Setelah Soal 13 diterapkan, pengujian Balthasar dilakukan dari Casper sebagai sumber yang diizinkan, bukan Lilith.

**Dokumentasi yang disertakan:**

![Konfigurasi TCP listener pada MAGI](assets/soal_7.png)

![Pemeriksaan listener dan pengujian MAGI](assets/soal_7_cek.png)

# Soal 8 - Pengujian Layanan TCP Pen-Pen dan Tokyo3-Core

### Tujuan

Pen-Pen dan Tokyo3-Core menyediakan layanan TCP port 80 yang mengembalikan pesan `Welcome to {hostname}`. Tokyo3-Core juga menyediakan port 8080 dengan pesan khusus. Pengujian port tertutup dilakukan sebagai pembanding kondisi layanan normal.

### Konfigurasi

Listener menggunakan netcat-openbsd melalui `/root/soal8.sh`. Layanan mengirimkan pesan sesuai hostname dan port ketika client terhubung.

| Node | IP Address | Port | Respons |
|---|---|---:|---|
| Pen-Pen | `192.243.3.195` | 80 | `Welcome to Pen-Pen` |
| Tokyo3-Core | `192.243.4.106` | 80 | `Welcome to Tokyo3-Core` |
| Tokyo3-Core | `192.243.4.106` | 8080 | `syifa imutz` |

### Pengujian

Pengujian layanan dapat dilakukan menggunakan perintah berikut:

```bash
nc -N -w 3 192.243.3.195 80 < /dev/null
nc -N -w 3 192.243.4.106 80 < /dev/null
nc -N -w 3 192.243.4.106 8080 < /dev/null
time nc -zv -w 5 192.243.3.195 22
time nc -zv -w 5 192.243.4.106 22
```

| Pengujian | Hasil |
|---|---|
| Pen-Pen TCP 80 | Pesan `Welcome to Pen-Pen` diterima |
| Tokyo3-Core TCP 80 | Pesan `Welcome to Tokyo3-Core` diterima |
| Tokyo3-Core TCP 8080 | Pesan `syifa imutz` diterima |
| TCP 22 | Connection refused |

Port 22 tidak memiliki listener sehingga sistem mengirim TCP reset. Penolakan tersebut berbeda dengan DROP yang menyebabkan client menunggu hingga timeout. Pengujian setelah pemulihan topologi dari Casper kembali menghasilkan ketiga pesan layanan yang sesuai.

**Dokumentasi yang disertakan:**

![Konfigurasi listener Pen-Pen dan Tokyo3-Core](assets/soal_8_konfig.png)

![Pengujian layanan TCP dari Lilith](assets/soal_8_tes_lilith.png)

# Soal 9 - Troubleshooting Routing pada Shigeru

### Tujuan

Setelah script sabotase `break_routing.sh` dijalankan pada Shigeru, Lilith tidak dapat menghubungi Armisael. Namun, Armisael masih dapat menghubungi gateway pada subnet Monolith. Troubleshooting dilakukan untuk menemukan dan memperbaiki seluruh perubahan routing.

### Diagnosis

Kondisi normal disimpan sebelum sabotase. Setelah sabotase, dilakukan pemeriksaan interface, routing seluruh tabel, policy routing, IP forwarding, dan firewall.

```bash
ip -br a
ip route show table all
ip rule
sysctl net.ipv4.ip_forward
iptables -S
diff /root/routing-normal.txt /root/routing-rusak.txt
diff /root/ip-rule-normal.txt /root/ip-rule-rusak.txt
diff /root/firewall-normal.rules /root/firewall-rusak.rules
```

Hasil diagnosis menunjukkan lima perubahan berikut:

| Komponen | Kondisi setelah sabotase | Dampak |
|---|---|---|
| IP forwarding | `0` | Paket antar-interface tidak diteruskan |
| Default route | Via `192.243.4.170` dev eth2 | Paket keluar salah arah menuju Makoto |
| Blackhole route | `192.243.4.72/29` | Paket menuju Dogma dibuang |
| Table 100 | `unreachable default` | Tujuan pada tabel tersebut tidak dapat dicapai |
| Policy routing | `pref 90 iif eth1 lookup 100` | Paket dari Monolith diarahkan ke tabel 100 |

Armisael masih dapat melakukan ping ke gateway `192.243.4.81` karena berada dalam subnet yang sama, sehingga komunikasi tersebut tidak memerlukan forwarding antar-interface.

### Perbaikan

Perbaikan dilakukan melalui `/root/soal9.sh` pada Shigeru:

```bash
ip rule del pref 90 iif eth1 lookup 100 2>/dev/null || true
ip route del unreachable default table 100 2>/dev/null || true
ip route del blackhole 192.243.4.72/29 2>/dev/null || true
ip route replace default via 192.243.4.129 dev eth0
sysctl -w net.ipv4.ip_forward=1
```

Konfigurasi IP interface dan firewall tidak perlu diubah. Default route dikembalikan menuju Gendou, rute dan policy tambahan dihapus, serta IP forwarding diaktifkan kembali.

### Pengujian

Dari Lilith dilakukan ping menuju Armisael (`192.243.4.83`). Dari Armisael dilakukan ping menuju gateway (`192.243.4.81`).

| Pengujian | Sebelum sabotase | Saat sabotase | Setelah perbaikan |
|---|---|---|---|
| Lilith ke Armisael | Berhasil | 100% packet loss | Berhasil |
| Armisael ke gateway | Berhasil | Berhasil | Berhasil |

Pemeriksaan akhir menunjukkan default route menuju `192.243.4.129`, IP forwarding bernilai 1, serta tidak ada lagi blackhole, unreachable route dan policy tambahan. Pengujian ini dilakukan sebelum pembatasan Soal 18 dan isolasi Soal 19. Pada kondisi akhir praktikum, ping dari Casper menuju Zeruel digunakan sebagai pengujian routing yang diizinkan.

**Dokumentasi yang disertakan:**

![Pelaksanaan sabotase routing Shigeru](assets/soal_9_break.png)

![Ping Lilith ke Armisael saat sabotase](assets/soal_9_lilith.png)

![Ping Armisael ke IP miliknya sendiri saat sabotase](assets/soal_9_armisael.png)

![Konfigurasi dan pengujian setelah perbaikan routing](assets/soal_9_afterfix.png)

Catatan dokumentasi: screenshot `soal_9_armisael.png` menunjukkan ping ke IP Armisael sendiri (`192.243.4.83`), bukan ke gateway (`192.243.4.81`). Screenshot tersebut tidak membuktikan konektivitas gateway saat sabotase.

# Soal 10 - Troubleshooting NAT pada Misato dan Gendou

### Tujuan

Setelah script `break_nat.sh` dijalankan pada Misato dan Gendou, subnet Cage tidak dapat mengakses internet. Komunikasi internal masih dapat dilakukan, sedangkan Spy tetap dapat mengakses internet.

### Diagnosis

Konfigurasi sebelum dan sesudah sabotase dibandingkan pada kedua router menggunakan:

```bash
iptables -t nat -S
iptables -t nat -L -n -v --line-numbers
ip route
ip rule
sysctl net.ipv4.ip_forward
diff /root/soal10-normal.rules /root/soal10-rusak.rules
```

Ditemukan dua aturan yang mengganggu NAT:

| Router | Aturan sabotase | Dampak |
|---|---|---|
| Misato | SNAT dari Cage menuju `172.31.99.1` untuk traffic di luar `192.243.0.0/16` melalui eth0 | Alamat sumber diubah menjadi alamat yang tidak sesuai |
| Gendou | RETURN pada POSTROUTING untuk sumber `192.243.4.64/29` melalui eth0 | Traffic Cage yang masih menggunakan IP asli melewati proses MASQUERADE |

Spy tidak terdampak karena kedua aturan tersebut menargetkan subnet Cage (`192.243.4.64/29`), bukan subnet Intel.

### Perbaikan

Pada Misato, rule SNAT palsu dihapus. Pada Gendou, rule RETURN dihapus dan MASQUERADE Soal 4 dipertahankan. Kedua node menggunakan file `/root/soal10.sh` dengan isi yang berbeda sesuai fungsi router.

Perintah inti pada Misato:

```bash
iptables -t nat -D POSTROUTING -s 192.243.4.64/29 ! -d 192.243.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1
```

Perintah inti pada Gendou:

```bash
iptables -t nat -D POSTROUTING -s 192.243.4.64/29 -o eth0 -j RETURN
iptables -t nat -C POSTROUTING -s 192.243.0.0/21 -o eth0 -j MASQUERADE 2>/dev/null || \
iptables -t nat -A POSTROUTING -s 192.243.0.0/21 -o eth0 -j MASQUERADE
```

Pada script aktual, penghapusan menggunakan pemeriksaan `iptables -C` dalam perulangan agar seluruh rule sabotase yang cocok dihapus tanpa menambahkan duplikasi rule NAT. Firewall Gendou dengan policy INPUT dan FORWARD DROP tetap dipertahankan.

### Pengujian

Pengujian dilakukan dari Unit-01 dan Spy. Unit-01 juga digunakan untuk memeriksa komunikasi menuju Lilith dan DNS.

| Pengujian | Saat sabotase | Setelah perbaikan |
|---|---|---|
| Unit-01 ke `8.8.8.8` | Gagal | Berhasil |
| Unit-01 ke Lilith (`192.243.4.74`) | Berhasil | Berhasil |
| Spy ke `8.8.8.8` | Berhasil | Berhasil |
| Unit-01 ke `deb.debian.org` | — | Berhasil |

Pemeriksaan tabel NAT menunjukkan rule SNAT palsu dan RETURN telah hilang. MASQUERADE hanya diterapkan pada traffic internal yang keluar melalui WAN Gendou.

**Dokumentasi yang disertakan:**

![Pemeriksaan konfigurasi awal](assets/soal_10_config.png)

![Pelaksanaan sabotase NAT](assets/soal_10_break.png)

![Pengujian konektivitas saat sabotase](assets/soal_10_break_node.png)

![Diagnosis penyebab kerusakan NAT](assets/soal_10_penyebab.png)

![Konfigurasi setelah perbaikan NAT](assets/soal_10_afterfix.png)

![Pengujian konektivitas setelah perbaikan](assets/soal_10_afterfix_2.png)

![Pemeriksaan counter NAT setelah perbaikan](assets/soal_10_afterfix_3.png)

# Soal 11 - Pemblokiran ICMP Echo-request pada Casper

### Tujuan

Magi-Casper tidak boleh dapat diping oleh node lain. Namun, Casper harus tetap dapat melakukan ping keluar dan menerima koneksi TCP pada port 5000.

### Konfigurasi

Aturan diterapkan pada chain INPUT Casper melalui `/root/soal11.sh`. Hanya ICMP echo-request yang diblokir, bukan seluruh paket ICMP.

```bash
iptables -C INPUT -p icmp --icmp-type echo-request -j DROP 2>/dev/null || \
iptables -I INPUT 1 -p icmp --icmp-type echo-request -j DROP
```

Dengan demikian, paket echo-reply dari ping yang dilakukan Casper tidak ikut diblokir oleh aturan tersebut. Traffic TCP port 5000 juga tidak terpengaruh oleh aturan ICMP.

### Pengujian

| Sumber | Tujuan | Pengujian | Hasil |
|---|---|---|---|
| Lilith | Casper | Ping | 100% packet loss |
| Balthasar | Casper | Ping | 100% packet loss |
| Casper | Lilith | Ping | Berhasil |
| Casper | Balthasar | Ping | Berhasil |
| Casper | `8.8.8.8` | Ping | Berhasil |
| Lilith | Casper | TCP 5000 | Berhasil |

Pesan dikirim dari Lilith menggunakan netcat:

```bash
echo "Test TCP soal 11 dari Lilith" | nc -N -w 3 192.243.4.58 5000
```

Pada Casper dilakukan pemeriksaan log `/root/port-5000.log` serta counter chain INPUT. Pesan berhasil diterima meskipun ping masuk diblokir.

**Dokumentasi yang disertakan:**

![Pengujian ping Casper dan node lain](assets/soal_11_ping.png)

![Pemblokiran ping masuk dan pengujian TCP Casper](assets/soal_11_block.png)

# Soal 12 - Troubleshooting dan Hardening Firewall Casper

### Tujuan

Setelah script `break_fw.sh` dijalankan, Casper mengalami gangguan konektivitas. Perbaikan harus mempertahankan default policy INPUT DROP, memulihkan ping keluar, resolusi DNS dan package update, serta mengizinkan layanan TCP 5000. Pembatasan ping masuk pada Soal 11 tetap berlaku.

### Diagnosis

Pemeriksaan dilakukan pada konfigurasi IP, routing, DNS, listener dan firewall. Konfigurasi sebelum dan sesudah sabotase dibandingkan menggunakan:

```bash
iptables -S
iptables -L INPUT -n -v --line-numbers
iptables -L OUTPUT -n -v --line-numbers
cat /etc/resolv.conf
netstat -lnt
diff /root/soal12-normal.rules /root/soal12-rusak.rules
```

Rule DROP untuk seluruh ICMP mengganggu penerimaan echo-reply. Rule OUTPUT yang memblokir UDP port 53 mengganggu resolusi DNS. Dengan policy INPUT DROP, paket balasan dan koneksi baru ke layanan yang diperlukan juga harus diizinkan secara eksplisit.

### Perbaikan

Perbaikan dilakukan dengan `/root/soal12.sh`. Rule DROP seluruh ICMP dan DROP UDP port 53 pada OUTPUT dihapus. Rule echo-request DROP dipertahankan, paket ESTABLISHED,RELATED diizinkan dan koneksi baru TCP port 5000 diterima.

Konfigurasi akhir berdasarkan output `iptables -S`:

```bash
-P INPUT DROP
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -p icmp -m icmp --icmp-type 8 -j DROP
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -p tcp -m tcp --dport 5000 -m conntrack --ctstate NEW -j ACCEPT
```

Aturan loopback yang telah tersedia dipertahankan. Policy INPUT DROP memastikan paket yang tidak sesuai dengan pengecualian dibuang.

### Pengujian

Dari Casper:

```bash
ping -c 4 8.8.8.8
ping -c 4 deb.debian.org
apk update
echo "Exit code: $?"
```

Dari Unit-00:

```bash
nc -zv -w 3 192.243.4.58 5000
echo "Test soal 12 dari Unit-00" | nc -N -w 3 192.243.4.58 5000
```

| Pengujian setelah perbaikan | Hasil |
|---|---|
| Casper ke `8.8.8.8` | Berhasil |
| Casper ke `deb.debian.org` | Berhasil |
| `apk update` pada Casper | Exit code 0 |
| Unit-00 ke Casper TCP 5000 | Berhasil, pesan diterima |
| Lilith dan Balthasar melakukan ping ke Casper | Gagal |
| Policy INPUT | Tetap DROP |

Penggunaan `apk update` disesuaikan dengan Alpine Linux yang digunakan pada node praktikum. Hasil pengujian menunjukkan bahwa layanan yang dibutuhkan telah pulih tanpa menghilangkan kebijakan default deny.

**Dokumentasi yang disertakan:**

![Kondisi firewall Casper sebelum sabotase](assets/soal_12_before.png)

![Kondisi Casper saat sabotase](assets/soal_12_break.png)

![Diagnosis firewall Casper](assets/soal_12_diagnosis.png)

![Konfigurasi firewall setelah perbaikan](assets/soal_12_afterfix.png)

![Pengujian konektivitas setelah hardening](assets/soal_12_afterfix_2.png)

![Pemeriksaan firewall akhir dan log penerimaan](assets/soal_12_afterfix_3.png)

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

# Soal 16 - Pencatatan dan Penolakan Port Sensitif Tokyo3-Core 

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

# Soal 17 - Pengalihan Koneksi TCP Menggunakan DNAT 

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
| Tujuan pengalihan | Pen-Pen (`192.243.3.195`) |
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

# Soal 18 - Pembatasan Akses ke Zona Monolith dan Radar 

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

# Soal 19 - Isolasi Armisael dari Jaringan Geofront

### Tujuan

Armisael harus diisolasi dari jaringan secara dua arah tanpa mengganggu Zeruel yang berada pada switch dan subnet yang sama. Pengujian dilakukan terhadap ICMP dan koneksi TCP menuju Seele, Zeruel dan Lilith.

### Konfigurasi

| Node | IP Address | Port pengujian |
|---|---|---|
| Armisael | `192.243.4.83` | TCP 9000 |
| Zeruel | `192.243.4.82` | TCP 9000 |
| Lilith | `192.243.4.74` | TCP 9000 |
| Seele | `8.8.8.8` | TCP 53 |

Sebelum isolasi, listener TCP 9000 diaktifkan pada Armisael, Zeruel dan Lilith menggunakan `/root/soal19.sh`.

```bash
nohup /usr/bin/nc -4 -l -k -d 9000 >> /root/port-9000.log 2>&1 < /dev/null &
netstat -lnt
```

Isolasi diterapkan dari luar node melalui GNS3 dengan melakukan klik kanan pada link Armisael menuju Switch-Monolith dan memilih **Suspend**. Hanya link Armisael yang disuspend, sedangkan node Armisael, link Zeruel dan link Shigeru tetap aktif.

Metode ini dipilih karena komunikasi Armisael dan Zeruel yang berada pada subnet yang sama berlangsung langsung melalui switch. Firewall FORWARD pada Shigeru tidak dapat memblokir traffic Layer 2 tersebut.

### Pengujian

Sebelum isolasi, Armisael dapat mengakses Seele, Zeruel dan Lilith menggunakan ping dan netcat. Setelah link disuspend, pengujian berikut dilakukan pada Armisael:

```bash
ping -c 2 -W 2 192.243.4.81
ping -c 2 -W 2 8.8.8.8
nc -zv -w 3 8.8.8.8 53
ping -c 2 -W 2 192.243.4.82
nc -zv -w 3 192.243.4.82 9000
ping -c 2 -W 2 192.243.4.74
nc -zv -w 3 192.243.4.74 9000
```

Pengujian pembanding pada Zeruel:

```bash
ping -c 2 8.8.8.8
nc -zv -w 3 8.8.8.8 53
ping -c 2 192.243.4.74
nc -zv -w 3 192.243.4.74 9000
ping -c 2 -W 2 192.243.4.83
nc -zv -w 3 192.243.4.83 9000
```

| Sumber | Tujuan | Ping | TCP |
|---|---|---|---|
| Armisael | Gateway | Gagal | — |
| Armisael | Seele | Gagal | Gagal |
| Armisael | Zeruel | Gagal | Gagal |
| Armisael | Lilith | Gagal | Gagal |
| Zeruel | Seele | Berhasil | Berhasil |
| Zeruel | Lilith | Berhasil | Berhasil |
| Zeruel | Armisael | Gagal | Gagal |
| Shigeru | Armisael | Gagal | — |
| Shigeru | Zeruel | Berhasil | — |

Seluruh ping dari Armisael menghasilkan 100% packet loss dan koneksi TCP gagal. Ping dari Zeruel ke Seele dan Lilith menghasilkan 0% packet loss. Pengujian dari Zeruel ke Armisael juga gagal sehingga isolasi dua arah terbukti tanpa mengganggu koneksi Zeruel ke perangkat lain. Hasil yang sama diperoleh setelah link Armisael disuspend kembali sebelum demo.

**Dokumentasi yang disertakan:**

![Pengujian Armisael sebelum isolasi](assets/soal_19_sebelum_isolasi.png)

![Isolasi link Armisael dan pengujian konektivitas](assets/soal_19_setelah_isolasi.png)

![Pengujian Zeruel menuju Armisael setelah isolasi](assets/soal_19_setelah_isolasi_2.png)

# Soal 20 - Backup dan Restore Konfigurasi Geofront

### Tujuan

Konfigurasi firewall, NAT dan static routing harus dapat dipulihkan setelah aturan dan rute statis dihapus. Pemulihan dilakukan dua kali berturut-turut untuk membuktikan bahwa script bersifat idempotent dan tidak menghasilkan duplikasi aturan maupun rute.

### Konfigurasi Backup

Tiga node yang dipilih adalah Fuyutsuki sebagai router dengan aturan DNAT, Magi-Casper sebagai host dengan firewall hardening, dan Magi-Balthasar sebagai host dengan pembatasan akses TCP.

| Node | File backup firewall | File restore routing | Rute statis yang dipulihkan |
|---|---|---|---|
| Fuyutsuki | `/root/fuyutsuki.rules` | `/root/fuyutsuki.sh` | Default, Medic, Dogma |
| Magi-Casper | `/root/magi-casper.rules` | `/root/magi-casper.sh` | Default |
| Magi-Balthasar | `/root/magi-balthasar.rules` | `/root/magi-balthasar.sh` | Default |

Script `/root/soal20.sh` dibuat untuk menjalankan empat mode:

| Mode | Fungsi |
|---|---|
| `backup` | Menyimpan firewall dan NAT dengan `iptables-save`, mencatat routing, serta membuat script pemulihan rute |
| `destroy` | Menghapus rule pada tabel yang telah dibackup dan rute statis yang dipilih |
| `restore` | Memulihkan firewall dengan `iptables-restore` dan menjalankan script routing |
| `verify` | Membandingkan jumlah baris dan isi konfigurasi dengan kondisi awal menggunakan `wc -l` dan `diff -u` |

Backup juga menyimpan output `iptables -S`, `iptables -t nat -S`, serta `ip -4 route` yang diurutkan dalam direktori `/root/backup-soal20`. File firewall diperiksa dengan `iptables-restore --test` sebelum penghapusan. Penanda `backup.done` mencegah backup awal tertimpa oleh kondisi yang sudah rusak.

Rute statis dipulihkan menggunakan `ip route replace`, sehingga rute yang sudah tersedia diperbarui, bukan ditambahkan kembali. Default policy firewall dan directly connected route tidak dihapus pada tahap destroy.

### Pengujian Backup dan Restore

Siklus pengujian dilakukan pada masing-masing node secara bergantian:

```bash
sh /root/soal20.sh backup
sh /root/soal20.sh verify
sh /root/soal20.sh destroy
sh /root/soal20.sh restore
sh /root/soal20.sh verify
sh /root/soal20.sh restore
sh /root/soal20.sh verify
```

Backup hanya dilakukan satu kali sebelum destroy. Restore kedua dijalankan langsung setelah restore pertama tanpa destroy tambahan.

Hasil perbandingan jumlah baris:

| Node | Konfigurasi | Awal | Destroy | Restore 1 | Restore 2 |
|---|---|---:|---:|---:|---:|
| Fuyutsuki | Filter | 3 | 3 | 3 | 3 |
| Fuyutsuki | NAT | 7 | 4 | 7 | 7 |
| Fuyutsuki | Routing | 7 | 4 | 7 | 7 |
| Magi-Casper | Filter | 7 | 3 | 7 | 7 |
| Magi-Casper | NAT | 4 | 4 | 4 | 4 |
| Magi-Casper | Routing | 2 | 1 | 2 | 2 |
| Magi-Balthasar | Filter | 9 | 3 | 9 | 9 |
| Magi-Balthasar | NAT | 4 | 4 | 4 | 4 |
| Magi-Balthasar | Routing | 2 | 1 | 2 | 2 |

Jumlah tersebut merupakan jumlah baris output, termasuk default policy, definisi chain, dan connected route, bukan hanya jumlah aturan yang ditambahkan secara manual. Hasil `diff -u` tidak menunjukkan perbedaan isi pada ketiga node setelah kedua restore. Script menampilkan:

```text
[OK] Konfigurasi identik dengan kondisi awal
```

### Pengujian Fungsi setelah Restore

Dari Casper dilakukan pengujian:

```bash
ping -c 3 8.8.8.8
nc -zv -w 3 192.243.4.59 5000
nc -zv -w 3 192.243.4.59 5001
ping -c 3 -W 2 192.243.4.82
echo "Bukti DNAT setelah restore soal 20" | nc -N -w 3 192.243.4.82 9000
echo "Exit code: $?"
```

| Pengujian | Hasil |
|---|---|
| Casper ke internet | 0% packet loss |
| Casper ke Balthasar TCP 5000 dan 5001 | Berhasil |
| Listener Casper TCP 5000 | LISTEN |
| Casper melakukan ping ke Zeruel | 0% packet loss |
| Casper mengirim pesan ke Zeruel TCP 9000 melalui DNAT | Exit code 0 |

Untuk membuktikan tujuan DNAT setelah restore, packet capture dilakukan pada link Switch-Medic menuju Pen-Pen melalui Wireshark. Display filter yang digunakan:

```text
ip.dst == 192.243.3.195 && tcp.dstport == 9000
```

Paket TCP menunjukkan sumber `192.243.4.58` dan tujuan hasil translasi `192.243.3.195:9000`. Paket PSH, ACK membawa payload 35 byte. Melalui fitur Follow TCP Stream, pesan `Bukti DNAT setelah restore soal 20` terlihat pada stream. ACK dari Pen-Pen membuktikan paket diterima oleh TCP stack tujuan.

### Kendala dan Pengujian Ulang

Selama pengujian awal, beberapa console GNS3 tidak dapat menerima input. Casper sempat direstart dan listener dipulihkan kembali. Backup tetap tersedia dan konfigurasi akhir kembali identik. Sebagian pengujian negatif firewall setelah restore saat itu tidak dapat diulang karena kendala console.

Pada pengujian ulang tanggal 30 November 2026 sebelum demo, ketiga node kembali diverifikasi dan konfigurasi dinyatakan identik. Lilith tidak dapat melakukan ping ke Casper tetapi berhasil mengakses TCP 5000. Koneksi Lilith ke Balthasar pada port 5000 dan 5001 ditolak langsung. Casper tetap dapat mengakses internet, DNS, dan kedua port Balthasar. Pengiriman pesan DNAT `Testing sebelum demo` juga terbukti muncul pada log `/root/port-9000.log` Pen-Pen.

Dengan demikian, pemulihan berhasil mempertahankan konfigurasi dan fungsi yang diuji tanpa menghasilkan duplikasi setelah restore berulang.

**Dokumentasi yang disertakan:**

![Backup konfigurasi tiga node](assets/soal_20.png)

![Penghapusan konfigurasi Fuyutsuki setelah backup](assets/soal_20_Fuyutsuki.png)

![Verifikasi restore Fuyutsuki](assets/soal_20_Fuyutsuki_Restore.png)

![Penghapusan konfigurasi Casper setelah backup](assets/soal_20_Casper.png)

![Verifikasi restore Casper](assets/soal_20_Casper_Restore.png)

![Penghapusan konfigurasi Balthasar setelah backup](assets/soal_20_Balthasar.png)

![Verifikasi restore Balthasar](assets/soal_20_Balthasar_Restore.png)

![Pengujian fungsi setelah restore dari Casper](assets/soal_20_Casper_Testing.png)

![Bukti DNAT menuju Pen-Pen melalui Wireshark dan TCP stream](assets/soal_20_Wireshark.png)
