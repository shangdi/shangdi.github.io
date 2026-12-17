---
title: "AI Automation with n8n and 9Router + Telegram"
published: 2026-12-03T17:34:35+07:00
updated: 2026-12-17
draft: false
pinned: false
image: "../images/n8n/featured.png"
description: "A note on how I setup n8n + 9Router as my Telegram AI automation."
tags: ["n8n", "AI", "artificial intelligence", "9router", "automation", "telegram"]
category: "n8n"
---

:::warning[AI Usage]

Some of these article contents are AI-generated contents.

:::

## About n8n

n8n adalah platform otomasi workflow *fair-code*/sumber-terbuka yang menggabungkan editor visual berbasis node dengan kemampuan menambahkan logika kode (JavaScript/Python) saat dibutuhkan, sehingga membantu menghubungkan aplikasi, API, dan alur data dalam satu workflow.[^1] n8n juga menekankan dukungan untuk alur kerja berbasis AI/agen dan dapat dijalankan secara self-host maupun melalui layanan cloud.[^3]

## About 9Router

9Router adalah gateway/router yang berjalan secara lokal (di mesin/komputer kita) dan berperan sebagai perantara antara alat bantu pengembangan/AI coding dengan berbagai penyedia model AI, dengan tujuan menyederhanakan koneksi ke banyak provider dan membantu pengaturan rute permintaan pada alur kerja Anda.[^4] Proyek ini bersifat open source di bawah lisensi MIT dan dikembangkan secara publik di repositori GitHub `decolua/9router`.[^5]

## Prerequisites

Beberapa persyaratan utama agar memudahkan kita melakukan instalasi n8n dan 9Router serta mengintegrasikannya dengan Telegram.

1. Punya pengetahuan dasar tentang Linux & pengelolaan server (sysadmin).  
2. Punya VPS (Virtual Private Server) dengan minimal 1 IP publik.
3. Punya domain yang sudah terhubung ke server (VPS).
4. Punya pengetahuan dasar tentang caddy.  
5. Punya pengetahuan dasar tentang Docker & Docker Compose.  
6. Punya akun Telegram.  
7. (Direkomendasikan) Bisa mengoperasikan AI Agent.  

## Plan

Di artikel ini, kita akan membuat otomatisasi yang memungkinkan kita untuk mengirim sebuah file gambar via Bot Telegram yang nanti akan di proses di n8n menggunakan model AI dari 9router dan mengirimkan output kembali sebagai pesan jawaban di Telegram berupa deskripsi gambar yang kita kirim tersebut.

Kira-kira, seperti inilah alur kerja (_workflow_)-nya:

![The plan](../images/n8n/ss3.png)

## Set Up

### Docker Engine Installation

Jika kalian belum memiliki Docker dan Docker Compose, silakan _install_ terlebih dahulu:

#### Remove Conflicting Packages

Kita akan menghapus paket-paket yang berkonflik:[^6]

```shell
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

#### Install via `apt` repository

Kita akan memasang Docker Engine via `apt` repository:

```shell
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

Kemudian, kita akan _install_ paketnya:

```shell
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Untuk instalasi lebih lanjut di beberapa distro lain seperti Archlinux, NixOS, FreeBSD, dan distro-distro linux lain, silakan merujuk ke artikel saya tentang Docker:

[[tech/docker]]

Atau ke website resmi Docker:

https://docs.docker.com/engine/install/

#### Post Installation

Setelah instalasi selesai, kita bisa verifikasi dengan:

```shell
sudo systemctl status docker
```

Jika Docker belum jalan, jalankan dengan perintah:

```
sudo systemctl start docker
sudo systemctl enable --now docker # untuk memulai docker setiap selesai booting
```

:::info[Add user to docker group]

Agar tidak terlalu sering menggunakan `sudo` ketika menggunakan Docker, tambahkan user kita ke grup docker:

```shell
sudo usermod -aG docker $USER
```

:::

Kita coba jalankan container pertama kita dengan:

```shell
sudo docker run hello-world
```

### Docker n8n

1. Buat direktori baru yang berisi 2 file: `docker-compose.yml` dan `.env`:

```shell
mkdir n8n

cd n8n
touch docker-compose.yml
touch .env
```

Berikut adalah isi file `docker-compose.yml`:

```yml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped
    environment:
      - N8N_HOST=n8n.kernelspace.my.id
      - N8N_PROTOCOL=https
      - N8N_PORT=5678
      - WEBHOOK_URL=https://n8n.kernelspace.my.id/
      - N8N_PROXY_HOPS=1
      - GENERIC_TIMEZONE=Asia/Jakarta
      - TZ=Asia/Jakarta
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
    volumes:
      - n8n_data:/home/node/.n8n
    networks:
      - caddy_default

volumes:
  n8n_data:

networks:
  caddy_default:
    external: true
```

:::info

Ganti domain **(WEBHOOK_URL)** dan **(N8N HOST)** dengan domain/url yang sudah kalian punya dan pasangkan dengan VPS.

:::

Berikut adalah isi file `.env`: 

```shell
N8N_ENCRYPTION_KEY=<MASUKKAN_KEY_KALIAN>
```

:::info

Kalau kalian belum punya key untuk di-_input_-kan ke variabel **N8N_ENCRYPTION_KEY** di `.env`, cara buatnya sangat sederhana:

```shell
echo "N8N_ENCRYPTION_KEY=$(openssl rand -hex 32)" > .env
```

:::

Kemudian, kita bisa jalankan Docker-nya:

```shell
docker compose up -d
docker compose logs -f n8n
``` 

#### Caddy Setup

Di `Caddyfile`:

```shell
n8n.kernelspace.my.id {
    reverse_proxy n8n:5678
}
```

:::info

Lagi-lagi, pastikan `n8n.kernelspace.my.id` disesuaikan dengan domain/subdomain yang kalian gunakan sebagai "tempat untuk meng-host n8n" dari server (VPS).

:::

### Docker 9Router

Buat direktori baru dan siapin _secret_-nya (`.env`):

```shell
mkdir 9router

cat > .env <<EOF
PORT=20128
HOSTNAME=0.0.0.0
DATA_DIR=/app/data
NODE_ENV=production

# ganti password dashboard
INITIAL_PASSWORD=GANTI_PASSWORD_KUAT
JWT_SECRET=$(openssl rand -hex 32)
API_KEY_SECRET=$(openssl rand -hex 32)
MACHINE_ID_SALT=$(openssl rand -hex 16)

# wajib bearer key untuk /v1/*
REQUIRE_API_KEY=true
AUTH_COOKIE_SECURE=true

BASE_URL=https://9router.kernelspace.my.id
NEXT_PUBLIC_BASE_URL=https://9router.kernelspace.my.id
EOF

chmod 600 .env
```

:::danger[INITIAL_PASSWORD]

Jangan lupa mengganti variabel **INITIAL_PASSWORD** dengan password kalian sendiri.  
Pastikan aman (tidak mudah ditebak) karena ini adalah password yang akan digunakan untuk login nanti ke halaman 9router-nya ketika pertama kali membukanya di web browser.

:::

Kemudian, kita buatkan file `docker-compose.yml`-nya:

```yml
services:
  9router:
    image: decolua/9router:latest   # lebih baik pin ke tag versi, mis. 0.5.95
    container_name: 9router
    restart: unless-stopped
    env_file: .env
    volumes:
      - 9router-data:/app/data
    networks:
      - caddy_default

volumes:
  9router-data:

networks:
  caddy_default:
    external: true
```

> Port nggak di-publish ke host karena diakses lewat Caddy di network yang sama. Jadi nggak ada port 20128 yang kebuka di VPS kita.

Selanjutnya, kita jalankan Docker-nya:

```shell
docker compose up -d
docker compose logs -f
```

#### Caddy Setup

:::info

Jangan lupa untuk menambahkan domain di portal VPS kalian / DNS records untuk 9router. Di kasus saya, saya akan menambahkan `9router.kernelspace.my.id`.

:::

Di `Caddyfile`:

```shell
9router.kernelspace.my.id {
    reverse_proxy 9router:20128
}
```

Jangan lupa reload Caddy-nya:

```shell
cd ~/caddy
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Untuk memastikan 9router sudah berjalan:

```shell
# untuk ngecek health:
curl https://9router.kernelspace.my.id/api/health

# untuk ngecek endpoint API-nya:
curl https://9router.kernelspace.my.id/v1/models \
  -H "Authorization: Bearer API_KEY_KALIAN"
```

### Telegram Bot

Sekarang, kita akan membuat Telegram Bot.  
Sebetulnya, hanya ada 1 hal yang kita perlukan dari Bot ini: **Token Bot**-nya.

Berikut adalah langkah-langkahnya:

1. Masuk Telegram. (Buat akun kalau belum punya).  
2. Di kolom pencarian, cari BotFather. Pastikan yang ada **centang biru** karena hanya itu yang official.  
3. Ikuti langkah-langkah pembuatan bot-nya sampai kalian mendapat Token Bot-nya.  
4. Copy token tersebut.  

![Creating a new telegram bot](../images/n8n/ss2.png)

Nanti, Token Bot Telegram itu akan kita inputkan di "dashboard n8n", agar n8n bisa berkomunikasi dengan Telegram dan Telegram pun dapat berkomunikasi dengan n8n juga.

## n8n Dashboard Setup

Sekarang, masuklah kita ke dashboard n8n.  
Alamat domain n8n saya adalah `https://n8n.kernelspace.my.id`.

> Ketika pertama kali membuka halaman tersebut, kalian akan diminta untuk membuat akun. Untuk password, pastikan kalian meng-_input_-kan password yang tadi sudah kalian buat di variabel `N8N_ENCRYPTION_KEY` di file `~/n8n/.env`.

Ketika sudah login, kira-kira berikut adalah tampilan dashboard-nya:

![n8n initial dashboard look](../images/n8n/ss1.png)

### Creating new workflow

Untuk membuat workflow baru, klik tombol tambah di pojok kiri atas, lalu pilih **New Workflow**.

#### First Node: Telegram Trigger

1. "Add First Step".
2. Di "search note", ketikkan Telegram.
3. Klik Telegram, kemudian pilih "On message".
4. "Create new credential" di "credential to connect with".
5. Isikan Token yang sudah kita buat di Telegram sebelumnya ke kolom "Access Token".
6. Untuk memastikan Telegram sudah terhubung ke n8n, klik "Execute step", kemudian, kirimkan pesan apapun (lebih baik jika kirim file gambar) di bot Telegram.
7. Jika berhasil, akan muncul ceklis berwarna hijau, mengindikasikan Bot Telegram sudah tersambung dan bisa berkomunikasi dengan n8n.

> Disarankan mengirim pesan gambar agar Telegram menyediakan parameter "File" yang akan kita gunakan untuk node berikutnya. Jika kita mengirimkan pesan teks saja, biasanya parameter file tidak muncul sehingga kita tidak bisa melanjutkan workflow "Cek gambar" ini.

#### Second Node: If

:::info

Node "If" akan berguna sebagai "filter" pesan/chat: kalau chat hanya berupa teks saja (tanpa gambar), maka pesan tidak akan diproses di n8n. Tapi, jika pesan/chat yang dikirim di Bot Telegram adalah file gambar, maka akan diproses di n8n.

:::

1. Tambahkan node baru: "If", sambungkan ke node pertama tadi (Telegram Trigger).
2. Parameters > Conditions: `{{ $json.message.photo[0].file_id }}` dengan tipe data "Strings" > "exists" / "is not empty". (Kondisi tersebut di drag-drop dari "Input Schema" dari Telegram trigger. Telegram biasanya akan membuat beberapa opsi gambar walaupun kita hanya kirim satu, pilih yang paling akhir karena ukuran dan resolusinya paling bagus).

#### Third Node: Telegram (Get a File)

:::info

Fungsi dari node ini adalah untuk mengambil "men-_download_" gambar dari Bot Telegram ke n8n.

:::

1. Tambahkan node baru: "Telegram" > "Get a file".
2. Harusnya, node itu otomatis tersambung ke kondisi "true" di node sebelumnya (If). Jika tidak langsung tersambung, hubungkan node "Telegram (Get a file)" itu ke kondisi "true" di node "If".
3. Di field "File ID", drag-drop `{{ $json.message.photo[2].file_id }}` dari "Input Schema" dari node "If". Sekali lagi, pastikan ambil dari file gambar terakhir agar kualitas gambar yang diambil adalah yang terbaik.
4. Pastikan field "Resource" adalah "File", bukan Chat.

#### Forth Node: Basic LLM Chain

:::info

Node ini diperlukan untuk mengatur prompt yang akan kita berikan ke model AI nanti.

:::

1. Tambahkan node baru: "Basic LLM Chain", sambungkan ke node sebelumnya (Telegram "Get a File").
2. Berikut adalah beberapa parameter untuk di-set di node ini:
- **Source for Prompt (User Message)**: `Define below`.  
- **Prompt User**: `Analisis gambar ini. Tentukan kategorinya (pemandangan, manusia, mobil, hewan, makanan, dokumen, dll), lalu jelaskan isinya secara singkat dalam bahasa Indonesia. Misalnya, "ini adalah gambar seorang laki-laki", "ini adalah gambar seekor kucing", "ini adalah gambar mobil", atau penjelasan singkat tentang gambar tersebut.`  
- **Message Type**: `Image (Binary`  

> Prompt di atas adalah prompt custom saya sendiri yang memerintahkan AI untuk mengidentifikasi objek yang terdapat di dalam gambar. Silakan sesuaikan prompt-nya dengan yang kalian perlukan.

#### Fifth Node: OpenAI Chat Model

:::info

Node ini digunakan untuk memproses (menganalisis) gambar yang sudah dikirimkan tadi berdasarkan prompt yang sudah dibuat di node "Basic LLM Chain".

:::

1. Tambahkan node baru: "OpenAI Chat Model", sambungkan ke node sebelumnya (Basic LLM Chain) di bagian "Model".
2. "Create new credential" di parameter **Credential**, kemudian masukkan API KEY dari 9router kalian ke field "API KEY", dan masukkan API endpoint 9router kalian ke field "Base URL" di n8n.
3. Pilih "From list" di parameter **Model**.
4. Untuk model AI-nya, kita akan gunakan model apapun yang gratis dari 9router: `ocz/mimo-v2.6-flash-free`. (Gunakan kata kunci "free" untuk mencari model gratis dari 9router, kecuali kalian memang berniat/sudah langganan model AI).

> Kalian bisa menemukan `API_KEY` dan `BASE_URL`-nya di 9router web kalian, atau di file `.env` 9router yang tadi sudah dibuat ketika setup 9router pertama kali.

#### Sixth Node: Telegram (Send a text message)

1. Tambahkan node baru: Telegram (Send a text message).
2. Berikut adalah parameter yang perlu diisi di node ini:
- **Chat ID**: `{{ $('Telegram Trigger').item.json.message.chat.id }}`  
- **Text**: `{{ $json.text }}`

> Value untuk "Chat ID" dan "Text" bisa didapatkan dengan drag-drop chat id dari "Telegram Trigger" > "Message" > "Chat" > "id" untuk `Chat ID` & "Telegram Trigger" > "Message" > "text" untuk `Text`.

:::note[Additional Field: Append n8n Attribution]

Saya merasa perlu menambahkan field **Append n8n Attribution** ini agar nanti pesan jawaban dari n8n dan model AI-nya tidak disertai dengan semacam "_watermark_" n8n, alias supaya pesan jawabannya bersih.

Cara menon-aktifkannya:
1. (Masih di node "Telegram Send a Text Message") Klik tanda tambah di bagian "Additional Fiels".
2. Pilih "Append n8n Attribution".
3. Disable dengan "Toggle off" di field tersebut.

:::

### Testing

Sekarang, setup n8n kita sudah selesai.  
Kurang lebih, beginilah alur workflow n8n-nya:

![n8n workflow](../images/n8n/ss4.png)

Kita bisa mencobanya dengan mengirimkan gambar ke Bot Telegram

![n8n + telegram](../images/n8n/ss5.png)




[^1]: https://github.com/n8n-io/n8n
[^2]: https://n8n.io/
[^3]: https://docs.n8n.io/
[^4]: https://aisuccesslabjuliangoldie.com/blog/9router-github
[^5]: https://github.com/decolua/9router
[^6]: https://docs.docker.com/engine/install/ubuntu/
