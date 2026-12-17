---
title: "Opencode 101"
published: 2026-11-25T09:14:21
updated: 2026-12-04
draft: false
image: "../images/opencode/featured.png"		
description: "How to install and effectively use opencode for coding purpose"
tags: ["opencode", "ai", "artificial intelligence", "harness", "model", "cli", "linux"]
category: "opencode"
---

## About `opencode`

Opencode adalah AI agent untuk coding yang _open source_. Kita dapat menggunakannya sebagai aplikasi Desktop, di terminal, maupun di smartphone (Android ada di [Play Store](https://play.google.com/store/apps/details?id=ai.opencode.mobilecode).[^1] Artikel ini akan fokus pada instalasi dan penggunaan opencode di Linux.

### Models

AI Model adalah "otak" dari sebuah Artificial Intelligence. "Otak" tersebut berasal dari data-data besar (big data) yang "di-_training_" di komputer dengan metode tertentu yang disesuaikan dengan tujuan pelatihan model AI tersebut. Beberapa model ada yang dibuat untuk "pintar" dalam hal coding (programming) seperti model-model yang dikembangkan oleh [Anthropic](https://www.anthropic.com/), yang lain ada yang dilatih supaya "jago" untuk men-_generate_ gambar seperti yang terdapat di [MidJourney](https://www.midjourney.com/home), beberapa yang lain sengaja didesain agar cepat berfikir dalam hal-hal umum seperti model-model di [OpenAI](https://openai.com/) dan [Google](https://ai.google/).  

Sebagai agent, Opencode sudah mengintegrasikan beberapa model di dalamnya, ada yang berbayar, tapi ada juga yang gratis. 

Beberapa **model gratis** yang tersedia langsung di `opencode` per artikel ini dibuat (25 November 2026):   
- DeepSeek V4.1 Flash Free: 200K context  
- Big Pickle: 200K context  
- Tidepool Alpha Free: 1M context  
- Hy4 flash Free: 1M context  
- Iceman Free: 262K context  
- Flint 40B Free: 262K context  
- Nemotron 3.5 Super VL Free: 1M context  
- Beam Free: 1M context  
- MiMo-V2.6-Flash Free: 200K context  
- Nemotron 3.5 Lightning Free: 262K context  

Artinya, kita dapat memanfaatkan model-model gratis tersebut untuk membantu proses ngoding kita.

:::info

Informasi lebih lanjut tentang kemampuan masing-masing model: https://opencode.ai/console/models  
Informasi lebih lanjut tentang masing-masing model secara spesifik: https://models.dev/ 

:::

#### Model's Context & Token

Istilah **"Context"** dan **"Token"** adalah dua istilah yang umum dalam dunia AI. "Context" dalam model AI adalah seluruh informasi yang diberikan ke model untuk memahami permintaan saat ini dan menghasilkan jawaban yang relevan. Kapasitas maksimum informasi yang dapat diproses model sekaligus disebut "***context window***" dan diukur dalam satuan ***token*** (potongan kata, karakter, atau tanda baca). 

Context dan Token diperlukan agar pengembang model AI dapat melihat, menjaga, dan membatasi proses penggunaan AI tidak "boros resource", terutama GPU (atau NPU di komputer-komputer terkini). Model AI diproses menggunakan GPU/NPU untuk men-_generate_ suatu output seperti hasil coding, gambar, ataupun jawaban-jawaban singkat yang kita lontarkan ke dalam "prompt". Semakin banyak kata yang kita gunakan, maka semakin sedikit "jatah token" yang kita miliki, dan semakin lama kita berinteraksi dengan model AI dalam waktu yang sama, semakin kecil juga kemampuan AI untuk mengingat informasi lama yang sudah kita berikan. Namun, itu semua tergantung pada model AI yang kita gunakan, prinsipnya: "Semakin cerdas dan canggih sebuah model AI, maka semakin efisien dan efektif hasilnya".

Sebagai ilustrasi:

(Anggap "Adi" adalah sebuah model AI)

"Adi hanya mampu mengingat 5 pesanan dengan baik dan presisi dalam 1 jam."  
"Seorang pelanggan datang dan memesan 3 pesanan di 15 menit pertama. Hasilnya sangat sesuai."  
"Di 15 menit berikutnya, dia menambah 5 pesanan lagi. Hasilnya, masih bagus."  
"Di 15 menit selanjutnya, Ketika pelanggan mau pulang dan bertanya ke Adi, apa saja yang sudah dia pesan tadi, Adi mungkin bisa menyebutkan 5 pesanan terakhir dengan akurat, tapi untuk 3 pesanan awal tadi, dia tidak dapat mengingatnya dengan jelas sehingga dia bisa saja menyebutkan nama pesanannya tapi tidak lengkap atau bahkan salah sama sekali."

## Installation

Berikut adalah cara memasang `opencode` di berbagai distro linux:

::: code-group labels=[curl, npm, bun, brew, yay]

```shell
curl -fsSL https://opencode.ai/v2/install | bash
```

```shell
npm install -g @opencode/cli
```

```shell
bun install -g --trust @opencode/cli
```

```shell
brew install anomalyco/tap/opencode-v2
```

```shell
paru -S opencode-beta
```

:::

Di NixOS, kita juga sebetulnya bisa menggunakan salah satu dari lima cara di atas. Tapi, berhubung NixOS menyediakan `opencode` di repo officialnya, berikut adalah cara instalasinya:

:::note
  
Masukkan baris berikut di file konfigurasi (`/etc/nixos/configuration.nix`):

```nix title="nix"
environment.systemPackages = [
  pkgs.opencode
];
```

Atau jika menggunakan `nix-shell`:

```shell
nix-shell -p opencode
```

:::

Untuk memastikan instalasi sudah selesai dengan baik:

```shell
opencode -v
```

### Update

Untuk meng-_update_ atau meng-_upgrade_ (sama aja, beda istilah) `opencode`, gunakan perintah:

```shell
opencode update --method <PILIH_METODENYA>
```

Terdapat beberapa metode yang bisa digunakan, tergantung cara kita pertama kali _install_ `opencode`. Nah, karena tadi saya _install_ via `curl`, maka, cara _update_-nya adalah dengan:

```shell
opencode update --method curl
```

## Usage

Jalankan `opencode` di terminal untuk mulai.

Kira-kira, seperti ini nanti UI (_user interface_) atau tampilannya:

![opencode](../images/opencode/ss1.png)

Kemudian, di prompt-nya, kita bisa mengetikkan `/` untuk melihat opsi apa saja yang bisa kita pilih. Berikut adalah opsi-opsi umum yang ada di `opencode` versi 2.4.2:

- `/models`: model-model yang tersedia (baik yang gratis, berbayar, maupun yang kita tambahkan sendiri (lokal)).  
- `/skills`: menambahkan skill.  
- `/auth`: menyambungkan integrasi (misalnya dengan 9router, dkk).  
- `/agent`: berganti agent (plan & build).  
- `/mcps`: menghubungkan MCP (model context protocol).  
- `/stats`: melihat statistik penggunaan token.  
- `/themes`: berganti tema.  
- `/sessions`: berganti sesi (jika ada lebih dari satu).  
- `/update`: meng-_update_ versi `opencode`.  
- `exit`/`quit`/`q`: keluar dari `opencode`.  

Masih ada beberapa opsi-opsi lain yang tentunya menarik untuk dicoba.




[^1]: https://opencode.ai/


