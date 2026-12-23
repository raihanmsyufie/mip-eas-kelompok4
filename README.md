# Project EAS MIP Kelompok 4, MSCI Indonesia

Halaman notebook: https://raihanmsyufie.github.io/mip-eas-kelompok4/

| File | Isi |
|---|---|
| `index.html` | Halaman pembungkus notebook dengan panel samping |
| `notebook.ipynb` | Notebook Python, satu bagian per subbab BAB IV (CAPM, APT, Markowitz, evaluasi kinerja, ARIMA–GARCH) |
| `notebook.html` | Hasil notebook yang sudah dijalankan |
| `MIP_EAS_5B_Kelompok4_MSCIID.xlsx` | Perhitungan Excel dengan rumus hidup, salinan Google Sheets kelompok |
| `data_bulanan_msci.csv` | Harga akhir bulan September 2021 sampai September 2026 |
| `data_fundamental/` | Data fundamental Project ETS (Excel) dan 27 tangkapan layar Stockbit Keystats |

Data berisi harga enam saham MSCI Indonesia (BBRI, BMRI, BBNI, ASII, UNTR, BRMS), IHSG, kurs USD/IDR, harga emas, inflasi bulanan, dan BI-Rate. Harga dan kurs dari Yahoo Finance, inflasi dari Badan Pusat Statistik, BI-Rate dari Bank Indonesia.

## Tanggal unduh data

| Data | Sumber | Tanggal unduh |
|---|---|---|
| Harga 6 saham | Yahoo Finance, Adjusted Close | 18 Oktober 2026 |
| IHSG (proxy pasar) | Yahoo Finance | 18 Oktober 2026 |
| Kurs USD/IDR | Yahoo Finance, penutupan hari terakhir tiap bulan | 6 November 2026 |
| Harga emas | Yahoo Finance, penutupan hari terakhir tiap bulan | 6 November 2026 |
| Inflasi m-to-m | Badan Pusat Statistik, melalui Kontan Pusat Data | 6 November 2026 |
| BI-Rate (Rf) | Bank Indonesia, melalui Kontan Pusat Data | 6 November 2026 |
| Data fundamental 9 saham | Stockbit, halaman Keystats | 9 Oktober 2026 |

Tabel tanggal unduh dan folder `data_fundamental/` ditambahkan pada 23 Desember 2026. Data bulanan dan hasil perhitungan tidak berubah.

Cara menjalankan ulang, buka `notebook.ipynb` di Google Colab atau Jupyter. Notebook membaca Google Sheets kelompok lewat link. Bila Sheets belum bisa dibuka, notebook memakai `MIP_EAS_5B_Kelompok4_MSCIID.xlsx` di folder yang sama.
