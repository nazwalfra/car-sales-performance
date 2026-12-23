# Car Sales Performance Dashboard

Dashboard Power BI untuk menganalisis performa penjualan mobil periode Januari 2022 sampai Desember 2023.

![Tampilan dashboard](dashboard.jpg)

## Tujuan

Melihat perkembangan revenue serta distribusi penjualan berdasarkan brand, dealer, region, gender pelanggan, dan warna mobil.

## Business Questions

1. Bagaimana perkembangan revenue dari waktu ke waktu?
2. Brand apa yang menjual mobil paling banyak?
3. Brand apa yang menghasilkan revenue terbesar?
4. Bagaimana perbandingan penjualan berdasarkan gender pada setiap brand?
5. Region mana yang penjualannya tertinggi?
6. Dealer mana yang penjualannya tertinggi?
7. Warna mobil apa yang paling banyak terjual?

## Dataset

- Sumber: [Car Sales Report (Kaggle)](https://www.kaggle.com/datasets/missionjee/car-sales-report)
- Jumlah data: 23.906 transaksi

## Tools dan Proses

- **Power Query:** mengubah tipe data, menghapus duplikat berdasarkan `Car_id`, dan membuang kolom yang tidak dipakai.
- **DAX:** `Total Dealers = DISTINCTCOUNT(CarData[Dealer_Name])`
- **Power BI:** KPI card, line chart, bar chart, column chart, dan pie chart.

## KPI Utama

| Total Revenue | Unit Terjual | Rata-rata Harga | Jumlah Dealer |
|---|---|---|---|
| $671,5 juta | 23.906 | $28.090 | 28 |

## Insight

- **Pertumbuhan:** dari 2022 ke 2023, revenue naik 23,6% dan unit terjual naik 24,6%.
- **Puncak penjualan:** Desember 2023 dengan revenue $54,28 juta.
- **Brand:** Chevrolet tertinggi dalam unit (1.819) dan revenue ($47,66 juta), disusul Ford dalam revenue ($47,23 juta).
- **Region:** Austin teratas dengan 4.135 unit.
- **Dealer:** di antara dealer yang ditampilkan pada dashboard, Star Enterprises Inc dan Tri-State Mack Inc tertinggi (masing-masing 1.249 unit).
- **Gender:** 78,6% transaksi dilakukan pelanggan laki-laki, sehingga selisih per brand perlu dibaca dengan konteks ini.
- **Warna:** Pale White 47,08%, Black 32,87%, Red 20,05%.

## Keterbatasan

- Grafik dealer memilih 5 dealer berdasarkan urutan nama, bukan jumlah penjualan. Dealer dengan penjualan tertinggi di dataset adalah Progressive Shippers Cooperative Association No (1.318 unit).
- Tidak ada data biaya, sehingga profit tidak dapat dihitung.
- Data gender menunjukkan jumlah transaksi, bukan preferensi atau alasan membeli.
- Data warna menunjukkan mobil yang terjual, bukan stok atau permintaan.
- Analisis bersifat deskriptif dan tidak menjelaskan penyebab perubahan penjualan.

## Author

**Nazwa Alifa Rahmadhani**
