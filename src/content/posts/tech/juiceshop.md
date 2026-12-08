---
title: "A Simple Guide on Setting Up Juice Shop (with SSH tunneling)"
published: 2026-12-03T15:59:17+07:00
draft: false
pinned: false
image: "../images/juiceshop/featured.png"
description: "A note of setting up web app hacking lab (OWASP Juice Shop) on a local machine (or VPS) with SSH tunneling."
tags: ["juiceshop", "web", "hacking", "docker"]
category: "juice shop"
---

## About "Juice Shop"

**Juice Shop** adalah web yang sengaja dibuat rentan oleh OWASP, sebuah organisasi non-profit yang bergerak dalam bidang cyber security melalui proyek-proyek [open source](https://opensource.org/), komunitas global, dan pendidikan.[^1] OWASP sendiri mendeskripsikan Juice Shop-nya dengan:

> ## Probably the most modern and sophisticated insecure web application for security trainings, awareness demos and CTFs. 

### Sources:

Link repo github-nya:  
::github{repo="juice-shop/juice-shop"}

Dokumentasi:  
https://pwning.owasp-juice.shop/companion-guide/latest/

OWASP Juice Shop site:  
https://juice-shop.github.io/

## Installation

Nah, kali ini, instalasi Juice Shop akan saya lakukan di VPS (_virtual private server_) Ubuntu saya sendiri secara lokal di `localhost` via Docker sehingga tidak ada yang dapat mengaksesnya dari luar. Agar saya bisa mengaksesnya, saya akan menggunakan SSH tunneling.

Oleh karena itu, kalian pun juga dapat menginstall OWASP Juice Shop ini sendiri di komputer/laptop pribadi kalian jika tidak memiliki VPS, syaratnya hanya 1: ter-_install_ Docker.

### Docker Engine Installation

Jika kalian belum memiliki Docker dan Docker Compose, silakan _install_ terlebih dahulu:

#### Remove Conflicting Packages

Kita akan menghapus paket-paket yang berkonflik:[^2]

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

### Setting Up Compose

Buat direktori khusus untuk Compose Juice Shop:

```shell
mkdir juiceshop
```

Kemudian, buat `docker-compose.yml` dengan isi file berikut:

```yml
services:
  juice-shop:
    image: bkimminich/juice-shop
    container_name: juice-shop
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
```

Untuk menjalankan:

```shell
docker compose up -d
```

Selesai.  
Kita bisa mengaksesnya di `localhost:3000`

### SSH Tunneling

Jika kalian juga memasangnya di VPS, tentu kalian tidak bisa mengakses Juice Shop itu dari komputer/laptop kalian di `localhost:3000`. Agar kalian dapat mengakses `localhost:3000` di komputer/laptop kalian dan menampilkan OWASP Juice Shop tersebut, kalian memerlukan SSH Tunneling.

Perintahnya:[^3]

```shell
ssh -fN -i ~/.ssh/vs0 -p 2222 -L 3000:localhost:3000 <username>@<IP_VPS>
```

:::info[Keterangan]

- `-f`: jalan di background  
- `-N`: cuma bikin tunnel, tidak buka shell
- `-i`: login SSH pake public key, jadi tidak perlu password  
- `-p`: port SSH (kalau tidak default/22, kalian perlu menambahkan opsi ini)  
- `-L`: port yang di-tunnel (3000 di awal adalah port di komputer/laptop kita, 3000 di akhir adalah port di VPS yang jalanin OWASP Juice Shop)  

:::

Perintah tersebut berhasil jika kalian sudah men-setup SSH key-nya terlebih dahulu. Kalau tidak punya / belum setup SSH key, gunakan password SSH untuk login dengan perintah:

```shell
ssh -fN -p 2222 -L 3000:localhost:3000 <username>@<IP_VPS>
```

#### Notes

Perintah tersebut biasanya saya buatkan alias di `~/.bashrc` agar saya tidak perlu repot mengetikkan perintah panjang itu untuk membuat tunnel.

```shell
alias tunnel="ssh -fN -i ~/.ssh/vs0 -p 2222 -L 3000:localhost:3000 <username>@<IP_VPS>"
```

Dengan terbangunnya SSH tunneling, kita bisa mengakses `localhost:3000` di browser komputer/laptop kita, dan OWASP Juice Shop akan tampil di sana.

![OWASP Juice Shop with Docker and SSH tunneling](../images/juiceshop/ss1.png)

Jika sudah selesai, kita bisa memutuskan SSH tunnel-nya dengan perintah:

```shell
# mencari PID-nya baru mematikan proses menggunakan PID
pgrep -fa "ssh -fN"
pkill -P <PID>

# atau langsung mematikan semua proses yang jalan dengan perintah "ssh -fN"
pkill -f "ssh -fN"
```

Selesai.






[^1]: https://owasp.org/projects/juice-shop
[^2]: https://docs.docker.com/engine/install/ubuntu/
[^3]: https://claude.ai
