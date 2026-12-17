---
title: "How to (Easily) Setup BurpSuite Proxy in a Browser (Firefox)"
published: 2026-12-17T11:16:12+07:00
draft: false
pinned: false
image: "../images/burpsuiteproxysetup/featured.png"
description: "A personal, short note regarding setting up a burpsuite proxy in Firefox."
tags: ["burpsuite", "proxy", "web", "server", "firefox", "browser"]
category: "burpsuite"
---

## About BurpSuite

[**BurpSuite**](https://portswigger.net/burp) adalah aplikasi/platform untuk melakukan pengetesan keamanan pada aplikasi berbasis web yang dikembangkan oleh [**PortSwigger**](https://portswigger.net/), sebuah perusahaan keamanan web yang sudah "ada" sejak tahun 2003 dan diinisiasi oleh [Dafydd Stutard](https://x.com/DafyddStuttard).[^1]

:::note[About Dafydd Stuttard]

Silakan tonton video ini untuk mengenal pembuat BurpSuite:

<iframe width="100%" height="468"
  src="https://www.youtube.com/embed/vgYzICDaNhM"
  title="Ask me anything, with Burp Suite creator Dafydd Stuttard "
  frameborder="0" allowfullscreen>
</iframe>

:::

Per-artikel ini ditulis, ada 3 versi BurpSuite:
1. Community 
2. Professional
3. Burp AT

Umumnya, BurpSuite Community Edition sudah cukup untuk melakukan pengujian aplikasi berbasis web. 

[grid]
![BurpSuite Dark Mode](../images/burpsuiteproxysetup/ss1.png)
![BurpSuite Light Mode](../images/burpsuiteproxysetup/ss2.png)
[/grid]

## Setup Proxy 

### Setup Proxy Setting

Berikut adalah langkah-langkah melakukan setup Proxy untuk keperluan BurpSuite di Firefox:

1. Masuk ke "Proxy Settings".
2. Pilih "manual proxy configuration", dengan HTTP proxy ke "127.0.0.1" dan Port "8080".
3. Klik "OK".

![firefox proxy manual settings](../images/burpsuiteproxysetup/ss4.png)

### Installing Certificate

:::info[Why is certificate needed?]

Tanpa certificate, Firefox tidak dapat meneruskan request ke BurpSuite karena lalu lintas datanya "dianggap di-_intercept_" oleh pihak ilegal. Oleh karena itu, kita harus meng-_install_ certificate dari PortSwigger agar request dapat diteruskan oleh Browser ke proxy (127.0.0.1:8080).  

![firefox failed requesting "google.com" as burp was intercepting it](../images/burpsuiteproxysetup/ss3.png)

:::

Berikut adalah langkah-langkah instalasi sertifikat-nya:

1. Pastikan proxy sudah aktif ke opsi "Manual" yang sudah kita set sebelumnya.
2. Kunjungi 127.0.0.1:8080 di browser.
3. Klik "CA Certificate" di bagian pojok kanan atas untuk mengunduh sertifikat-nya.
4. Masuk ke "Certificate -> Manage Certificate" di Settings Firefox.
5. Pilih "Import".
6. Pilih sertifikat yang tadi sudah kita unduh (nama default-nya `cacert.der`).
7. Ceklis dua opsi: "Trust this CA to identify websites" dan "Trust this certificate to identify email users".
8. Klik "OK".
9. Pastikan sertifikat PortSwigger ada di daftar "Certificate Manager".

![succesfully instlled PortSwigger CA certificate](../images/burpsuiteproxysetup/ss5.png)

Selesai. 

Sekarang, kalau kita mengunjungi situs apapun di firefox, request-nya akan terlebih dahulu "singgah" di BurpSuite tanpa ada error seperti sebelumnya:

<script src="https://fast.wistia.com/player.js" async></script><script src="https://fast.wistia.com/embed/ryzrb3xpd8.js" async type="module"></script><style>wistia-player[media-id='ryzrb3xpd8']:not(:defined) { background: center / contain no-repeat url('https://fast.wistia.com/embed/medias/ryzrb3xpd8/swatch'); display: block; filter: blur(5px); padding-top:54.17%; }</style> <wistia-player media-id="ryzrb3xpd8" seo="false" aspect="1.8461538461538463"></wistia-player>

Referensi:

<iframe width="100%" height="468"
  src="https://www.youtube.com/embed/IXU6gmKV8Uc"
  title="Ask me anything, with Burp Suite creator Dafydd Stuttard "
  frameborder="0" allowfullscreen>
</iframe>


[^1]: https://portswigger.net/about

