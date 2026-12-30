# Techniques in Python Data Visualization

Penerapan teknik visualisasi data dengan Matplotlib dan Seaborn menggunakan dataset `tips` (transaksi restoran).

**Penulis:** Fatih Putra Maulana

## Latar belakang bisnis

Restoran mencatat total tagihan, tip, hari, waktu makan, jumlah tamu, dan profil pembayar di setiap transaksi. Data ini dapat membantu pengelola memahami kapan penjualan terjadi dan apa yang berkaitan dengan besar tagihan serta tip. Sampel berisi 244 transaksi pada hari Kamis sampai Minggu, dengan total tagihan 4.827,77.

## Problem bisnis

Penjualan tidak merata antar hari. Pengelola perlu mengetahui hari yang paling berkontribusi dan menyajikannya dengan visual yang mudah dibaca, agar keputusan jadwal staf, stok, dan promosi lebih tepat.

## Pertanyaan bisnis

1. Hari apa yang menghasilkan total tagihan terbesar?
2. Apakah total tagihan yang lebih besar diikuti tip yang lebih besar?
3. Bagaimana hubungan tagihan dan tip berbeda menurut hari dan jenis kelamin pembayar?
4. Teknik visual apa yang membuat jawaban tersebut paling mudah dipahami?

## Analisis dan insight

### 1. Keterbacaan: grafik default dan grafik yang diperbaiki

| Default | Diperbaiki |
|---|---|
| ![Grafik default](images/1-default-bar.png) | ![Grafik diperbaiki](images/2-improved-bar.png) |

**Insight:** warna per hari dan label nilai membuat angka bisa dibaca tanpa menebak dari sumbu. Sabtu (1.778,40) dan Minggu (1.627,16) menyumbang sekitar 71% total tagihan, sedangkan Jumat hanya 7%.

### 2. Fill untuk menekankan nilai

![Fill di atas 1500](images/3-fill-highlight.png)

**Insight:** area berwarna menonjolkan Sabtu dan Minggu yang totalnya di atas 1.500. Karena hari adalah data kategorikal, area di antara dua titik bisa menyesatkan, sehingga bar chart lebih aman untuk laporan.

### 3. Warna diskrit dan kontinu

![Palet diskrit](images/4-discrete-color.png)

![Heatmap korelasi](images/5-correlation-heatmap.png)

**Insight:** palet diskrit cocok untuk membedakan hari, sedangkan gradasi cocok untuk nilai korelasi. Total tagihan berkorelasi cukup kuat dengan tip (0,68) dan dengan jumlah tamu (0,60). Korelasi tidak menunjukkan sebab akibat.

### 4. Facet untuk membandingkan subkelompok

![Facet hari dan jenis kelamin](images/6-facet-day-sex.png)

**Insight:** tip cenderung naik seiring tagihan. Pembayar pria pada Sabtu dan Minggu memiliki sebaran tagihan dan tip yang lebar. Kelompok hari Jumat berisi sedikit data (10 pria dan 9 wanita), sehingga polanya belum kuat.

### Temuan tambahan

Angka berikut dihitung dari dataset yang sama dan tidak ada di notebook.

| Ukuran | Temuan |
|---|---|
| Rata-rata tagihan per hari | Minggu 21,41, Sabtu 20,44, Kamis 17,68, Jumat 17,15 |
| Jumlah transaksi per hari | Sabtu 87, Minggu 76, Kamis 62, Jumat 19 |
| Rata-rata tagihan per waktu | Dinner 20,80, Lunch 17,17 |
| Rata-rata persentase tip | 2 tamu 16,6%, 4 tamu 14,6% |

## Rekomendasi action

| Prioritas | Action | Dasar | Ukuran keberhasilan |
|---|---|---|---|
| 1 | Tambah staf dan siapkan stok lebih banyak pada Sabtu dan Minggu | 71% total tagihan terjadi di akhir pekan | Waktu tunggu dan stok habis di akhir pekan |
| 2 | Uji promo khusus Jumat selama beberapa minggu | Jumlah transaksi Jumat paling sedikit | Jumlah transaksi dan total tagihan Jumat |
| 3 | Tawarkan menu berbagi atau tambahan untuk meja berisi banyak tamu | Tagihan berkaitan dengan jumlah tamu | Rata-rata tagihan per tamu |
| 4 | Gunakan bar chart berlabel pada laporan untuk tim non-teknis | Paling mudah dibaca untuk perbandingan antar hari | Laporan dipahami tanpa penjelasan tambahan |

## Keterbatasan

- Sampel kecil (244 transaksi) dan memuat 1 baris duplikat yang belum dihapus.
- Tidak ada tanggal, sehingga tren dan musim tidak bisa dianalisis.
- Tidak diketahui apakah semua transaksi dicatat, sehingga perbedaan antar hari perlu dikonfirmasi dengan data penjualan lengkap.

## Isi project

| File | Keterangan |
|---|---|
| [python_data_visualization.ipynb](python_data_visualization.ipynb) | Notebook latihan visualisasi |
| [requirements.txt](requirements.txt) | Library yang dibutuhkan |

## Cara menjalankan

```bash
pip install -r requirements.txt
jupyter notebook python_data_visualization.ipynb
```

## Sumber data

Dataset `tips` dari [seaborn-data](https://github.com/mwaskom/seaborn-data), dimuat dengan `sns.load_dataset("tips")`, sehingga memerlukan koneksi internet saat pertama kali dijalankan. Problem bisnis dirumuskan untuk keperluan analisis ini.
