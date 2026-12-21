# Sejarah Tingkatan 4 KSSM — Mindmap Notes

Mindmap study notes for the KSSM Sejarah Tingkatan 4 textbook (Malaysia), covering Bab 1–10.

**Release:** [v1.0](CHANGELOG.md) — initial public release.

Each chapter folder contains:

- **XMind map** (`.xmind`) — full topic tree: content sections plus Inti Pati, Elemen Kewarganegaraan & Nilai Sivik, KPS, Glosari, and Soalan Ulang Kaji
- **FreeMind map** (`.mm`) — XML mindmap, importable into FreeMind or XMind
- **Printable pack** (`-print.pdf`, A4 landscape) — overview mindmap, one page per section, and an *Ulang Kaji Pantas* revision sheet
- **Black & white print pack** (`-print-bw.pdf`) — same layout, grayscale-optimised for mono laser printers (solid black root, dark-gray branch bars, white leaf cards, no colour tints)
- **HTML sources** (`-print.html`, `-print-bw.html`) — print-ready sources for the PDFs

## Chapters

| Bab | Tajuk | Sections | Topics | Print | B&W |
|---:|---|---:|---:|---|---|
| 01 | [Warisan Negara Bangsa](bab-01-warisan-negara-bangsa/) | 4 | 179 | [PDF](bab-01-warisan-negara-bangsa/bab-01-warisan-negara-bangsa-print.pdf) | [PDF](bab-01-warisan-negara-bangsa/bab-01-warisan-negara-bangsa-print-bw.pdf) |
| 02 | [Kebangkitan Nasionalisme](bab-02-kebangkitan-nasionalisme/) | 8 | 200 | [PDF](bab-02-kebangkitan-nasionalisme/bab-02-kebangkitan-nasionalisme-print.pdf) | [PDF](bab-02-kebangkitan-nasionalisme/bab-02-kebangkitan-nasionalisme-print-bw.pdf) |
| 03 | [Konflik Dunia dan Pendudukan Jepun di Negara Kita](bab-03-konflik-dunia-dan-pendudukan-jepun/) | 9 | 198 | [PDF](bab-03-konflik-dunia-dan-pendudukan-jepun/bab-03-konflik-dunia-dan-pendudukan-jepun-print.pdf) | [PDF](bab-03-konflik-dunia-dan-pendudukan-jepun/bab-03-konflik-dunia-dan-pendudukan-jepun-print-bw.pdf) |
| 04 | [Era Peralihan Kuasa British di Negara Kita](bab-04-era-peralihan-kuasa-british/) | 7 | 201 | [PDF](bab-04-era-peralihan-kuasa-british/bab-04-era-peralihan-kuasa-british-print.pdf) | [PDF](bab-04-era-peralihan-kuasa-british/bab-04-era-peralihan-kuasa-british-print-bw.pdf) |
| 05 | [Persekutuan Tanah Melayu 1948](bab-05-persekutuan-tanah-melayu-1948/) | 4 | 200 | [PDF](bab-05-persekutuan-tanah-melayu-1948/bab-05-persekutuan-tanah-melayu-1948-print.pdf) | [PDF](bab-05-persekutuan-tanah-melayu-1948/bab-05-persekutuan-tanah-melayu-1948-print-bw.pdf) |
| 06 | [Ancaman Komunis dan Perisytiharan Darurat](bab-06-ancaman-komunis-dan-darurat/) | 4 | 196 | [PDF](bab-06-ancaman-komunis-dan-darurat/bab-06-ancaman-komunis-dan-darurat-print.pdf) | [PDF](bab-06-ancaman-komunis-dan-darurat/bab-06-ancaman-komunis-dan-darurat-print-bw.pdf) |
| 07 | [Usaha Ke Arah Kemerdekaan](bab-07-usaha-ke-arah-kemerdekaan/) | 5 | 194 | [PDF](bab-07-usaha-ke-arah-kemerdekaan/bab-07-usaha-ke-arah-kemerdekaan-print.pdf) | [PDF](bab-07-usaha-ke-arah-kemerdekaan/bab-07-usaha-ke-arah-kemerdekaan-print-bw.pdf) |
| 08 | [Pilihan Raya](bab-08-pilihan-raya/) | 4 | 201 | [PDF](bab-08-pilihan-raya/bab-08-pilihan-raya-print.pdf) | [PDF](bab-08-pilihan-raya/bab-08-pilihan-raya-print-bw.pdf) |
| 09 | [Perlembagaan Persekutuan Tanah Melayu 1957](bab-09-perlembagaan-persekutuan-tanah-melayu-1957/) | 4 | 201 | [PDF](bab-09-perlembagaan-persekutuan-tanah-melayu-1957/bab-09-perlembagaan-persekutuan-tanah-melayu-1957-print.pdf) | [PDF](bab-09-perlembagaan-persekutuan-tanah-melayu-1957/bab-09-perlembagaan-persekutuan-tanah-melayu-1957-print-bw.pdf) |
| 10 | [Pemasyhuran Kemerdekaan](bab-10-pemasyhuran-kemerdekaan/) | 5 | 191 | [PDF](bab-10-pemasyhuran-kemerdekaan/bab-10-pemasyhuran-kemerdekaan-print.pdf) | [PDF](bab-10-pemasyhuran-kemerdekaan/bab-10-pemasyhuran-kemerdekaan-print-bw.pdf) |

See [docs/PROJECT-OVERVIEW.md](docs/PROJECT-OVERVIEW.md) for the full section list and file links per chapter.

## Repository layout

```text
.
├── README.md
├── docs/
│   └── PROJECT-OVERVIEW.md
├── bab-01-warisan-negara-bangsa/
│   ├── bab-01-warisan-negara-bangsa.xmind
│   ├── bab-01-warisan-negara-bangsa.mm
│   ├── bab-01-warisan-negara-bangsa-print.pdf
│   ├── bab-01-warisan-negara-bangsa-print-bw.pdf
│   ├── bab-01-warisan-negara-bangsa-print.html
│   └── bab-01-warisan-negara-bangsa-print-bw.html
├── bab-02-kebangkitan-nasionalisme/
│   └── …
├── bab-10-pemasyhuran-kemerdekaan/
│   └── …
└── tools/
    └── make_bw.py               # regenerate the B&W packs
```

Files follow the pattern `bab-<nn>-<slug>.{xmind,mm}` and `bab-<nn>-<slug>-print{,-bw}.{pdf,html}`.

## How to use

- **XMind**: open the `.xmind` file directly (XMind 2020+ / v26–27).
- **FreeMind**: open the `.mm` file in FreeMind, or import it into XMind (`File → Import → FreeMind`).
- **Print (colour)**: open `-print.pdf` and print at **100% scale**, A4 landscape (297 × 210 mm), no fit-to-page scaling. To print from a browser, open `-print.html` and use the browser's print dialog (A4 landscape, margins off, background graphics on).
- **Print (black & white)**: open `-print-bw.pdf` — same pages and layout, tuned for mono printers (black root, dark-gray branches, white leaf cards, black text, no colour tints).

## Rebuilding the B&W packs

```bash
python3 tools/make_bw.py            # all 10 chapters
python3 tools/make_bw.py bab-01     # one chapter
```

Requires Python 3 with Playwright + Chromium and `pdfinfo` (Poppler). The script reads each `-print.html`, rewrites the colours to the grayscale palette, and renders `-print-bw.pdf` with the same A4 landscape settings.

## Source and usage

Built from the Buku Teks Digital Sejarah KSSM Tingkatan 4 chapter PDFs linked on [Bumi Gemilang](https://www.bumigemilang.com/buku-teks-digital-sejarah-kssm-tingkatan-4/). Textbook content © Kementerian Pendidikan Malaysia; these notes are a study aid derived from the textbook for personal revision.
