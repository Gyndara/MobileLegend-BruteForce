# Mobile Legends Item Optimizer (Brute Force)

Aplikasi web berbasis **Streamlit** yang mencari kombinasi **item magic terbaik** untuk hero *Mage* di Mobile Legends menggunakan algoritma **Brute Force**. Pengguna memilih hero, lalu aplikasi menguji seluruh kombinasi item dan menampilkan hasil terbaik beserta perbandingan *power* dan *cooldown* skill sebelum dan sesudah memakai item.

## Fitur

- Memilih hero Mage dari daftar (32 hero).
- Pencarian kombinasi item terbaik (maksimal 3 item) dengan brute force.
- Penyesuaian aturan pencarian berdasarkan tipe hero (`burst` atau `cd`) dan tipe serangan (`skill` atau `basic attack`).
- Tampilan foto hero dan ikon setiap item terpilih.
- Perbandingan **Power** dan **Cooldown** tiap skill sebelum dan sesudah memakai item.

## Cara Kerja Algoritma

Dari 16 item magic yang tersedia, program mengevaluasi **semua** kombinasi 1, 2, dan 3 item tanpa pengulangan, yaitu `C(16,1) + C(16,2) + C(16,3) = 16 + 120 + 560 = 696` kombinasi. Masing-masing kombinasi dihitung total *cooldown reduction*, *magic power*, dan *attack speed*-nya, lalu dibandingkan dengan kombinasi terbaik sejauh ini menggunakan tiga loop bersarang.

Batasan yang dipakai:

| Parameter | Nilai |
|---|---|
| Jumlah item maksimal | 3 |
| Batas *cooldown reduction* hero `burst` | 30% |
| Batas *cooldown reduction* hero `cd` | 25% |
| Batas *attack speed* (hero `basic attack`) | 20 |

Aturan pemilihan:

- **Hero skill**: hanya item tanpa *attack speed*, dengan prioritas *cooldown reduction* tertinggi lalu *magic power* tertinggi.
- **Hero basic attack**: hanya item yang punya *attack speed* dalam batas yang ditentukan, dengan prioritas *attack speed* dan *magic power*.

Hasil akhir dihitung dengan rumus:

```
Power akhir    = Power dasar skill + total magic power item   (jika power dasar > 0)
Cooldown akhir = Cooldown dasar × (1 − total cooldown reduction / 100)
```

## Teknologi

- Python 3
- [Streamlit](https://streamlit.io/) untuk antarmuka web
- Pandas dan openpyxl untuk membaca data Excel
- Pillow untuk pengolahan gambar

## Struktur Proyek

```
MobileLegend-BruteForce/
├── MobileLegend-BruteForce.py   # program utama (UI + algoritma brute force)
├── data/
│   ├── hero_mage.xlsx           # data hero: cooldown dan power skill, tipe hero, tipe serangan
│   └── Item_magic.xlsx          # data item: cooldown reduction, magic power, attack speed
└── img/
    ├── <nama_hero>.png          # foto hero
    └── items/                   # ikon item
```

## Instalasi

1. Clone repositori:

   ```bash
   git clone https://github.com/<username>/MobileLegend-BruteForce.git
   cd MobileLegend-BruteForce
   ```

2. (Opsional) Buat virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. Pasang dependensi:

   ```bash
   pip install streamlit streamlit-folium pandas openpyxl pillow
   ```

## Menjalankan Aplikasi

```bash
streamlit run MobileLegend-BruteForce.py
```

Aplikasi akan terbuka di browser pada `http://localhost:8501`.

> **Catatan:** kode membaca file `data/item_magic.xlsx` (huruf kecil), sedangkan nama file di repositori adalah `Item_magic.xlsx`. Pada Windows ini tidak bermasalah, tetapi di Linux/macOS nama file harus disamakan agar aplikasi tidak error.

## Cara Penggunaan

1. Pilih hero pada kotak **Pilih Hero**.
2. Aplikasi menampilkan foto hero dan **kombinasi item terpilih**.
3. Lihat bagian **Detail Skill Setelah Menggunakan Item** untuk membandingkan power dan cooldown skill sebelum dan sesudah memakai item.
