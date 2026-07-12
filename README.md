# Smart Multi-Parser PDF Pipeline for Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/weyennn/smart-multiparser-pdf-colab/blob/main/notebooks/smart_multiparser_pdf_colab.ipynb)

Batch PDF parsing pipeline yang menggabungkan PyMuPDF, OCRmyPDF, Docling, serta fallback opsional Marker atau MinerU. Dirancang untuk dokumen digital maupun hasil scan, pemrosesan batch dari Google Drive, checkpoint/resume, dan laporan kualitas per dokumen.

## Fitur

- Preflight cepat dengan PyMuPDF: halaman, text coverage, indikasi scan, dan status enkripsi.
- OCR selektif dengan OCRmyPDF + Tesseract (`ind+eng`).
- Docling sebagai parser utama untuk Markdown, JSON, dan HTML.
- Marker atau MinerU sebagai fallback opsional untuk dokumen kompleks.
- Mode `FAST`, `AUTO`, dan `DEEP`.
- Pemrosesan rekursif seluruh PDF di subfolder.
- Checkpoint `_SUCCESS.json`, error log, manifest JSONL, dan resume otomatis.
- Output permanen di Google Drive.
- Quality report per PDF dan ZIP hasil.

## Buka di Google Colab

Klik badge **Open in Colab** di bagian atas README. Colab akan memuat notebook publik dari repository ini:

- `notebooks/smart_multiparser_pdf_colab.ipynb`

Pengguna sebaiknya memilih **File > Save a copy in Drive** agar konfigurasi dan perubahan notebook tersimpan di akun Google masing-masing. Repository ini tidak memerlukan akses ke notebook atau Drive milik pembuat.

## Arsitektur

```text
PDF dari Google Drive
        |
        v
PyMuPDF preflight
  |-- halaman dan metadata teknis
  |-- text coverage
  |-- rasio halaman kosong
  `-- deteksi scan/enkripsi
        |
        +-- scan/mixed PDF --> OCRmyPDF + Tesseract
        |
        v
Docling (parser utama)
  |-- Markdown
  |-- JSON
  `-- HTML
        |
        +-- hasil terlalu pendek / mode DEEP
                |
                +-- Marker (opsional), atau
                `-- MinerU (opsional)
        |
        v
Quality report + manifest + checkpoint
```

## Quick start

1. Buka notebook di Google Colab.
2. Pilih `Runtime > Change runtime type > T4 GPU` bila tersedia.
3. Jalankan cell setup.
4. Mount Google Drive.
5. Taruh PDF di:

```text
MyDrive/SmartPDF/input
```

6. Gunakan konfigurasi awal:

```python
MODE = "AUTO"
FALLBACK_ENGINE = "NONE"
OVERWRITE = False
```

7. Jalankan preflight dan batch parser.
8. Ambil hasil dari:

```text
MyDrive/SmartPDF/output
```

## Mode pemrosesan

| Mode | Perilaku | Kapan digunakan |
|---|---|---|
| `FAST` | Docling tanpa OCR/fallback otomatis | PDF digital bersih dan kebutuhan cepat |
| `AUTO` | OCR hanya jika scan terdeteksi; fallback jika hasil terlalu pendek | Pilihan default untuk batch campuran |
| `DEEP` | OCR mixed-document dan fallback aktif jika dipilih | Dokumen sulit atau QC lanjutan |

## Pemilihan fallback

| Engine | Penggunaan |
|---|---|
| `NONE` | Default, paling cepat dan hemat storage |
| `MARKER` | Paper dengan formula, layout kompleks, atau Markdown Docling kurang baik |
| `MINERU` | Dokumen sangat kompleks; model/dependensi lebih berat |

Pilih hanya satu fallback berat dalam satu runtime. Marker dan MinerU dipasang di environment terpisah untuk mengurangi konflik Torch/Transformers. Docling dipasang langsung pada kernel Colab agar setup lebih cepat.

## Struktur output

```text
MyDrive/SmartPDF/output/
├── manifest.jsonl
├── last_run_summary.json
└── nama_dokumen/
    ├── docling/
    │   ├── *.md
    │   ├── *.json
    │   └── *.html
    ├── ocr_input.pdf          # hanya jika OCR digunakan
    ├── marker/                # hanya jika Marker dijalankan
    ├── mineru/                # hanya jika MinerU dijalankan
    ├── ocr.log
    ├── docling.log
    ├── quality_report.json
    ├── _SUCCESS.json
    └── _ERROR.json            # hanya jika gagal
```

## Checkpoint dan resume

Jika `_SUCCESS.json` sudah ada dan `OVERWRITE=False`, dokumen dilewati pada eksekusi berikutnya. Ini menjaga progres ketika runtime Colab terputus.

Untuk memproses ulang seluruh dokumen:

```python
OVERWRITE = True
```

Gunakan dengan hati-hati karena folder hasil dokumen akan dibuat ulang.

## Quality control

Pipeline mencatat:

- jumlah halaman;
- jumlah karakter text layer;
- karakter per halaman;
- rasio halaman tanpa teks;
- indikasi kebutuhan OCR;
- OCR/fallback yang digunakan;
- panjang Markdown hasil Docling;
- waktu proses dan status.

Parser dokumen tidak menjamin tabel, formula, superscript, merged cells, atau angka hasil OCR 100% benar. Untuk data penelitian dan angka penting, bandingkan hasil dengan PDF asli.

## Efisiensi Colab

- Mulai dengan `AUTO + NONE`.
- Jangan memasang Marker/MinerU jika Docling sudah memadai.
- `OCR_JOBS=2` lebih aman untuk RAM Colab.
- Model pertama kali dapat membutuhkan download tambahan.
- Marker/MinerU memakai `virtualenv` yang kompatibel dengan runtime Python 3.12 Colab; environment setengah jadi dibersihkan otomatis sebelum retry.
- Setiap eksekusi mempunyai `run_id` di manifest agar retry dan record duplikat dapat dibedakan.
- Kegagalan fallback membuat status dokumen gagal, bukan sukses semu; detailnya tersedia pada log terkait.
- Isi `/content` hilang ketika runtime reset; hasil di Google Drive tetap tersimpan.
- Jangan menyimpan dokumen sensitif pada Drive atau runtime yang tidak sesuai kebijakan organisasi.

## Troubleshooting

### Instalasi terlihat lama

Yang lama biasanya instalasi dependensi dan download model, bukan pembuatan folder. Docling kini dipasang langsung ke kernel agar memanfaatkan environment Colab.

### Notebook masih menunjukkan cell lama

Refresh tab atau gunakan `Runtime > Restart session`, kemudian jalankan ulang dari cell pertama.

### `Docling failed rc=...`

Buka `docling.log` pada folder dokumen. Pastikan disk cukup, file tidak terenkripsi, dan setup selesai.

### OCR gagal

Buka `ocr.log`. Periksa bahasa Tesseract (`ind+eng`), kualitas PDF, dan ruang disk.

### Runtime kehabisan RAM/VRAM

Gunakan `FALLBACK_ENGINE="NONE"`, proses lebih sedikit file dengan `MAX_FILES`, atau reset runtime sebelum mencoba fallback berat.

## Komponen open source

- Docling: https://github.com/docling-project/docling
- PyMuPDF: https://github.com/pymupdf/PyMuPDF
- OCRmyPDF: https://github.com/ocrmypdf/OCRmyPDF
- Tesseract OCR: https://github.com/tesseract-ocr/tesseract
- Marker: https://github.com/datalab-to/marker
- MinerU: https://github.com/opendatalab/MinerU

Masing-masing komponen memiliki lisensi sendiri. Lisensi repository ini hanya mencakup kode dan dokumentasi yang dibuat di repository ini.

## Batasan

- Belum ada semantic reconciliation antara output Docling dan fallback.
- Fallback disimpan sebagai hasil pembanding, bukan otomatis dijadikan canonical output.
- Belum ada table-level accuracy scoring terhadap ground truth.
- Kecepatan bergantung pada jenis GPU, ukuran PDF, model cache, dan beban Colab.

## License

MIT. Lihat `LICENSE`.
