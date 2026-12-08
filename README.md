# Analisis Kompetitif Sunscreen Azarine vs. Wardah di Shopee (Business Intelligence)

Proyek analisis Business Intelligence menggunakan **Microsoft Excel (PowerPivot, DAX, Formula, PivotTable, & Interactive Slicer)** untuk membandingkan strategi harga, portofolio varian, kepuasan pelanggan, saluran distribusi, serta hubungan harga terhadap popularitas produk sunscreen **Azarine** dan **Wardah** di Shopee.

## Ringkasan Dataset & Arsitektur Data
* **Data Awal (Raw Scraping):** 1.420 baris data hasil *web scraping* Shopee.
* **Data Bersih (`Master_Data`):** 285 produk unik (**169 Wardah** dan **116 Azarine**) setelah proses eliminasi data parsial dan penghapusan duplikat (`0` error).
* **Model Data:** *Star Schema* di PowerPivot yang menghubungkan tabel dimensi **`Dim_Brand`** ke tabel fakta **`Table1`**.

## Temuan Utama Analisis
1. **Strategi Harga Kemasan vs. Efisiensi per 10 ml:** Rata-rata harga per kemasan hampir setara (**Azarine Rp44.299** vs. **Wardah Rp44.472**), namun Azarine lebih ekonomis secara volume dengan rata-rata **Rp9.008 / 10 ml** dibandingkan Wardah **Rp10.771 / 10 ml**.
2. **Peta Kekuatan Varian & SPF:** Wardah mendominasi segmen *Acne/Calming* (912.269 ulasan/terjual), *Tone Up/Brightening* (661.428), dan *UV Shield/Aqua* (628.240). Azarine memimpin jauh pada segmen *Hydrasoothe/Gel* (914.053).
3. **Kepercayaan & Penilaian Konsumen:** Wardah meraih total 2.516.567 ulasan (rata-rata **14.891** per *listing*; rating **4,91**), sedangkan Azarine meraih 1.634.334 ulasan (rata-rata **14.089** per *listing*; rating **4,86**).
4. **Saluran Distribusi:** Penjualan didominasi oleh jaringan toko **Non-Official sebesar 96,6%** (4.011.039 unit) dibandingkan **Official Store sebesar 3,4%** (139.862 unit).
5. **Korelasi Harga per 10 ml vs. Jumlah Ulasan:** Koefisien korelasi sebesar **$r = 0{,}1034$** menunjukkan hubungan positif sangat lemah—harga per mililiter yang lebih murah bukan penentu utama tingginya ulasan/penjualan produk.

## Struktur File (`BI_Sunscreen_Shopee.xlsx`)
* `Azarine`, `Wardah`, `Extra`: Dataset mentah hasil *web scraping*.
* `Master_Data`: 285 data produk bersih beserta kalkulasi harga, volume (ml), dan harga per 10 ml.
* `Dim_Brand`: Tabel dimensi merek untuk relasi *Star Schema*.
* `Pivot`: 5 PivotTable analisis dan perhitungan koefisien korelasi (`=CORREL`).
* `Dashboard`: Visualisasi interaktif lengkap dengan 4 Kartu KPI, 5 Grafik Utama, dan Slicer `Brand`.
