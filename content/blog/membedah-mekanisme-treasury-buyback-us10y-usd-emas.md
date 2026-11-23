---
title: "Membedah Mekanisme US Treasury Buyback, US10Y, dan Dampaknya ke USD serta Emas"
description: "Panduan menyeluruh memahami cara kerja surat utang AS (US Treasury), alasan matematis mengapa harga obligasi berbanding terbalik dengan yield (US10Y), hingga efek likuiditas buyback terhadap DXY dan XAU/USD."
slug: "membedah-mekanisme-treasury-buyback-us10y-usd-emas"
tags: ["Macroeconomics", "US10Y", "Treasury Buyback", "XAUUSD", "Fundamental Trading"]
createdAt: "2026-11-23"
updatedAt: "2026-11-23"
written: "ME & GEMINI"
pinned: false
draft: false
cover: "https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?w=800&q=80"
---

Membaca berita makroekonomi di kalender finansial sering kali memicu kebingungan ketika narasi terdengar saling bertabrakan. Salah satu kasus yang paling sering menimbulkan salah paham adalah kebijakan **US Treasury Buyback**.

Sekilas, ketika pemerintah Amerika Serikat membeli kembali surat utangnya sendiri, logika awam mungkin mengira langkah tersebut akan memperkuat posisi Dolar AS (USD). Namun di pasar finansial, mekanisme *buyback* justru menciptakan tekanan turun pada imbal hasil obligasi (**US10Y**), meningkatkan pasokan likuiditas USD yang berpotensi melemahkan **DXY**, dan menjadi katalis positif bagi **Emas (XAU/USD)**.

Artikel ini membedah secara sistematis setiap rantai mekanisme tersebut tanpa mencampuradukkan konteks pasar.

[[toc]]

## 1. Mengenal Instrumen Dasar: Apa Itu US Treasury?

**US Treasury** adalah surat utang (obligasi) yang diterbitkan oleh Departemen Keuangan Amerika Serikat (*U.S. Department of the Treasury*) untuk membiayai pengeluaran negara.

Ketika investor—seperti bank sentral negara lain, dana pensiun, perusahaan asuransi, atau *hedge fund*—membeli surat utang ini, mereka meminjamkan uang tunai kepada pemerintah AS. Sebagai imbalannya, pemerintah AS memberikan janji tertulis untuk membayar bunga rutin (disebut **kupon**) dan mengembalikan uang pokok secara utuh pada tanggal jatuh tempo.

Berdasarkan masa jatuh temponya (tenor), surat utang AS dibagi menjadi tiga kategori utama:

| Kategori Instrumen | Masa Jatuh Tempo (Tenor) | Karakteristik Utama |
| :--- | :--- | :--- |
| **Treasury Bills (T-Bills)** | 4 minggu hingga 1 tahun | Jangka pendek, tidak membayar kupon berkala (dijual dengan harga diskon). |
| **Treasury Notes (T-Notes)** | 2, 3, 5, 7, dan **10 tahun** | Jangka menengah; seri 10 tahun menjadi acuan utama pasar global (**US10Y**). |
| **Treasury Bonds (T-Bonds)** | 20 dan 30 tahun | Jangka panjang dengan pembayaran bunga setiap enam bulan sekali. |

:::info Mengapa Institusi Besar Membeli Obligasi dengan Return Kecil?
Investor ritel sering membandingkan return obligasi (misalnya $4\%$–$5\%$ per tahun) dengan saham atau aset kripto. Namun, institusi pengelola dana triliunan dolar memiliki mandat utama **menjaga keamanan pokok modal (*capital preservation*)**. US Treasury dianggap sebagai aset bebas risiko gagal bayar (*risk-free asset*) sekaligus jaminan utama (*collateral*) dalam transaksi perbankan global.
:::

---

## 2. Hukum Besi Obligasi: Mengapa Harga dan Yield Selalu Berlawanan?

Kunci utama untuk memahami pergerakan chart **US10Y** adalah memisahkan dua variabel yang berbeda: **Nominal Kupon** dan **Harga Pasar Sekunder**.

1. **Nominal Kupon Terkunci Mati:** Saat surat utang diterbitkan, nominal uang bunga per tahun sudah tertulis tetap di atas kontrak dan **tidak bisa berubah** sampai jatuh tempo.
2. **Harga Kertas Berubah di Pasar:** Setelah diterbitkan, surat utang tersebut diperjualbelikan secara bebas antar-investor di pasar sekunder (*secondary market*) layaknya saham.

Rumus untuk menghitung imbal hasil riil yang dilihat di chart (*Yield*) adalah:

$\text{Yield (US10Y)} = \frac{\text{Nominal Kupon Tetap}}{\text{Harga Pasar Obligasi}}$

### Simulasi Matematis Skala Kecil

Bayangkan pemerintah menerbitkan selembar surat utang seharga **$\$200$** dengan janji kupon tetap sebesar **$\$10$ per tahun**.

;;tabs

## Kondisi Normal
* **Harga Beli di Pasar:** $\$200$
* **Kupon Tahunan:** $\$10$ (Tetap)
* **Kalkulasi Yield:** $\frac{\$10}{\$200} = \mathbf{5\%}$

Investor yang membeli di harga ini mendapatkan imbal hasil riil sebesar **$5\%$ per tahun**.

## Kondisi Diborong (Harga Naik)
* **Aksi Pasar:** Banyak pembeli masuk (atau terjadi *buyback*), harga kertas terdorong naik menjadi **$\$500$**.
* **Kupon Tahunan:** $\$10$ (Tetap, tidak ikut naik)
* **Kalkulasi Yield:** $\frac{\$10}{\$500} = \mathbf{2\%}$

Karena harga belinya mahal sementara uang bunga yang diterima tetap $\$10$, persentase imbal hasilnya **turun menjadi $2\%$**.

## Kondisi Dibuang (Harga Turun)
* **Aksi Pasar:** Investor ramai-ramai menjual obligasi lama, harga kertas jatuh menjadi **$\$100$**.
* **Kupon Tahunan:** $\$10$ (Tetap)
* **Kalkulasi Yield:** $\frac{\$10}{\$100} = \mathbf{10\%}$

Karena kertas bisa dibeli dengan harga diskon sementara uang bunganya tetap $\$10$, persentase imbal hasilnya **melonjak menjadi $10\%$**.

;;

:::tip Kesimpulan Prinsip Dasar
* **Obligasi Dibeli / Diborong** $\rightarrow$ Harga Obligasi Naik $\rightarrow$ **US10Y Turun**
* **Obligasi Dijual / Dibuang** $\rightarrow$ Harga Obligasi Turun $\rightarrow$ **US10Y Naik**
:::

---

## 3. Memisahkan Dua Entitas: The Fed vs. US Treasury vs. Chart US10Y

Miskonsepsi yang sering terjadi adalah menganggap bank sentral AS (**The Fed**) atau pemerintah dapat langsung mengubah angka di chart `US10Y` secara sepihak. Ketiganya memiliki peran yang terpisah:

* **The Fed (Bank Sentral AS):** Mengatur **Fed Funds Rate**, yaitu suku bunga pinjaman kilat satu malam (*overnight*) antarbank. Kebijakan ini diputuskan dalam rapat FOMC.
* **US Treasury (Departemen Keuangan AS):** Bertugas mencetak dan melelang surat utang negara baru (*primary market*) serta mengelola profil utang pemerintah.
* **Chart US10Y (Pasar Sekunder):** Angka persentase yang bergerak *real-time* 24 jam di platform *charting*. Angka ini murni hasil transaksi *bid/ask* pasar bebas pada seri obligasi 10 tahun terbaru yang paling aktif diperdagangkan (*on-the-run Treasury*).

### Rantai Reaksi Data Ekonomi (Contoh: NFP) ke Chart US10Y

Ketika data ketenagakerjaan seperti *Non-Farm Payrolls* (NFP) dirilis jauh lebih kuat dari perkiraan, pasar tidak menunggu pemerintah mengubah angka US10Y. Reaksi berantai terjadi melalui ekspektasi pelaku pasar:

```text
[Data NFP Rilis Panas / Kuat]
              |
              v
[Pasar Memprediksi Inflasi Tinggi & The Fed Akan Menaikkan Suku Bunga]
              |
              v
[Ekspektasi: Obligasi Baru Mendatang Akan Menawarkan Kupon Lebih Besar]
              |
              v
[Aksi Nyata: Investor Menjual (Dump) Obligasi Lama yang Bunganya Kecil]
              |
              v
[Pasokan Obligasi Melimpah -> Harga Obligasi di Pasar Jatuh]
              |
              v
[Rumus: Kupon Tetap / Harga Jatuh -> Chart US10Y Melonjak Naik]
```

---

## 4. Mekanisme US Treasury Buyback dan Efeknya pada Likuiditas USD

**Treasury Buyback** adalah operasi di mana Departemen Keuangan AS masuk ke pasar sekunder untuk membeli kembali surat utang seri lama (*off-the-run*) yang masih beredar di tangan bank dan investor.

### Mengapa Pemerintah Melakukan Buyback & Investor Mau Menjual?

* **Tujuan Pemerintah:** Menjaga likuiditas pasar surat utang agar tetap lancar, menarik kembali seri-seri lama yang kurang aktif diperdagangkan, serta merapikan struktur jatuh tempo utang negara.
* **Alasan Investor Menjual:** Investor melepaskan surat utang seri lama (yang umumnya memiliki kupon lebih rendah) untuk mendapatkan uang tunai (*cash*) segera agar modal tersebut dapat diputar ke instrumen baru dengan imbal hasil lebih tinggi.

### Dampak Ganda Buyback terhadap US10Y dan DXY

Ketika US Treasury mengeksekusi *buyback*, terjadi pertukaran dua arah antara **surat utang** dan **uang tunai USD**:

```text
                       [ US TREASURY BUYBACK ]
                                  |
         +------------------------+------------------------+
         |                                                 |
         v                                                 v
[Sisi Pasar Obligasi]                             [Sisi Likuiditas Uang]
Pemerintah Menarik Surat Utang                    Pemerintah Menyetor Cash USD
         |                                                 |
         v                                                 v
Permintaan Naik, Barang Berkurang                 Pasokan USD di Perbankan Bertambah
         |                                                 |
         v                                                 v
Harga Obligasi Naik                               Likuiditas USD Melimpah & Yield Rendah
         |                                                 |
         v                                                 v
[ US10Y TURUN ]                                   [ USD / DXY MELEMAH ]
```

1. **Penurunan US10Y:** Masuknya pembeli institusional raksasa (pemerintah AS) mendorong permintaan obligasi. Harga obligasi terangkat naik, yang secara matematis menekan imbal hasil (**US10Y turun**).
2. **Tekanan pada DXY (Indeks Dolar AS):** Untuk membayar surat utang yang dibeli kembali, pemerintah AS mengalirkan miliaran dolar tunai ke sistem perbankan dan institusi finansial. Bertambahnya pasokan likuiditas USD yang beredar, dikombinasikan dengan turunnya imbal hasil obligasi AS, mengurangi daya tarik memegang Dolar AS sehingga **DXY cenderung melemah**.

:::warning Catatan Konteks Sentimen Pasar
Dalam kondisi pasar nyata, pelemahan USD akibat likuiditas *buyback* sering kali berhadapan dengan sentimen lain seperti permintaan *safe haven* saat terjadi krisis geopolitik. Oleh karena itu, pelaku pasar memantau apakah penurunan **US10Y** dan **DXY** benar-benar terkonfirmasi pada pergerakan harga secara bersamaan.
:::

---

## 5. Korelasi Akhir: Dampak ke Harga Emas (XAU/USD)

Emas tidak memberikan bunga atau dividen (*non-yielding asset*) dan diperdagangkan secara global dalam denominasi Dolar AS (**XAU/USD**). Akibatnya, pergerakan emas sangat sensitif terhadap dua variabel: **nilai tukar USD** dan **tingkat imbal hasil obligasi riil**.

| Variabel Makro | Arah Pergerakan Saat Buyback Aktif | Dampak terhadap Emas (XAU/USD) | Alasan Fundamental |
| :--- | :---: | :---: | :--- |
| **US10Y (Yield)** | **Turun** | **Bullish (Naik)** | Biaya peluang (*opportunity cost*) memegang aset tanpa bunga seperti emas menjadi lebih rendah karena obligasi tidak lagi menawarkan imbal hasil tinggi. |
| **DXY (Dolar AS)** | **Turun** | **Bullish (Naik)** | Likuiditas USD yang bertambah membuat nilai tukar dolar melemah, sehingga harga emas yang diukur dalam USD terdorong naik. |

Ketika **US10Y** turun bersamaan dengan melemahnya **DXY**, emas mendapatkan dukungan fundamental dari sisi likuiditas maupun rendahnya imbal hasil aset pesaingnya. Sebaliknya, apabila institusi besar melepas obligasi secara masif hingga **US10Y** melonjak tajam, daya tarik imbal hasil Dolar AS kembali meningkat dan menekan harga emas.

---

## Referensi

* U.S. Department of the Treasury. (2024). *Treasury Buybacks: Program Overview and Operational Details*. TreasuryDirect & U.S. [Treasury Office of Debt Management.](https://home.treasury.gov/policy-issues/financing-the-government/quarterly-refunding/treasury-buybacks)
* Board of Governors of the Federal Reserve System. (2024). *Interest Rates and Monetary Policy Implementation (Fed Funds Rate vs. Treasury Yields)*. [Federal Reserve.](https://www.federalreserve.gov/monetarypolicy.htm)
* Securities Industry and Financial Markets Association (SIFMA). (2024). *Understanding Bond Prices, Coupons, and Yields in Secondary Markets*. [SIFMA Research.](https://www.sifma.org/resources/research/)
* World Gold Council. (2024). *Gold Return Attribution Model (GRAM): Opportunity Cost, Real Yields, and the US Dollar*. [Goldhub Research.](https://www.gold.org/goldhub/research)