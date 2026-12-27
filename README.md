# SIGAP Frontend (Admin)

Antarmuka web SIGAP untuk admin dan pimpinan: dashboard, absensi, LKH, dan penilaian kinerja.

![Halaman masuk admin](docs/sigapadm.png)

## Kegunaan

- Dashboard ringkas per peran.
- Pengelolaan absensi, LKH, dan penilaian kinerja.
- Peta sebaran dan ekspor laporan ke PDF.

## Tech stack

| Lapis | Teknologi |
|---|---|
| Framework | Vue 3 + Vue Router + Pinia |
| UI | CSS kustom, Fontsource Inter dan Outfit |
| Grafik | ApexCharts |
| Peta | Leaflet |
| Ekspor | jsPDF + AutoTable |

## Alur singkat

1. Pengguna login, menu menyesuaikan peran.
2. Data diambil dari API SIGAP.
3. Aksi validasi dan penilaian dilakukan dari tabel dan formulir.
4. Laporan dapat diekspor.

## Ringkasan

| | |
|---|---|
| Mulai dikembangkan | Mei 2026 |
| Status | Aktif dipakai |

> Kode sumber tidak dipublikasikan. Repo ini hanya menjelaskan kegunaan, stack, dan alur kerja. Tidak ada data pengguna, data pasien, atau kredensial di sini.
