# Mobile Attendance App

Prototype aplikasi absensi karyawan berbasis React.

## Included workflows

- Tampilan dashboard karyawan dan admin.
- Alur clock-in / clock-out dan ringkasan durasi kerja.
- Riwayat absensi dengan filter tanggal dan status.
- Pengajuan izin atau cuti.
- Ringkasan kehadiran karyawan.
- Ekspor data ke Excel dan PDF.

## Technology

- React 18
- Create React App
- Tailwind CSS
- React DatePicker
- SheetJS (XLSX)
- jsPDF

## Run locally

```bash
npm install
npm start
```

Build:

```bash
npm run build
```

## Prototype boundary

Komponen saat ini memuat data contoh dan state aplikasi di sisi frontend. Jangan gunakan data contoh sebagai catatan absensi resmi. Integrasi backend, autentikasi, dan penyimpanan terpusat perlu disediakan sebelum digunakan operasional.
