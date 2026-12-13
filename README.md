# PS1 Launcher Compiler (ePSXe) — Windows GUI

<p align="center">
  <img src="./preview.jpg" alt="PS1 Launcher Compiler GUI" width="700" />
</p>

Aplikasi Windows GUI standalone untuk membuat file launcher executable (`.exe`) yang menjalankan file image **PlayStation 1** (`.bin`, `.cue`, `.iso`, `.img`, `.pbp`, `.chd`, `.ccd`, `.mdf`, `.ecm`) secara langsung melalui emulator **ePSXe** menggunakan path relatif.

> **Catatan:** Repositori ini hanya berisi utilitas pembuat launcher (compiler GUI & skrip rebuild). Tidak ada file game, ROM/ISO, atau file BIOS konsol yang disertakan.

---

## Fitur Utama

- **Standalone (Tanpa File `.cs` Terpisah):** Template sumber C# untuk ePSXe sudah tertanam langsung di dalam `Launcher_kompilasi.exe`. *(Jika ingin kustomisasi, letakkan `PS1Launcher.cs` di folder yang sama sebagai override opsional.)*
- **3 Mode Lokasi Konten (Dukung Subfolder):**
  - **Folder Isos (`isos\`):** Memindai secara rekursif file image PS1 di dalam `isos\` termasuk subfolder (`isos\[Subfolder\NamaFile.bin]`).
  - **Folder Games (`games\`):** Untuk struktur `games\[Subfolder\NamaFile.bin]`.
  - **Path Relatif Kustom:** Input bebas atau browse langsung file target di dalam folder ePSXe.
- **Opsi Peluncuran ePSXe & Proteksi Resolusi Desktop:**
  - `Fullscreen (-fullscreen)`
  - `Tanpa GUI (-nogui)`
  - `Slow Boot (-slowboot)`
  - `Keluar via Stik (Select + Start)` — mengirim sinyal tutup jendela halus (`CloseMainWindow()`) sebelum fallback `Kill()`, lalu otomatis memulihkan resolusi layar desktop asli melalui `EnumDisplaySettings` / `ChangeDisplaySettings` jika resolusi masih tertinggal di mode fullscreen ePSXe.
- **Icon Multi-Resolusi Hybrid (Fit Tanpa Crop):** Mengonversi `.png`, `.jpg`, `.bmp`, atau `.ico` menjadi `.ico` berisi 7 ukuran (`16–48 px` DIB/BMP 32-bit + AND mask, dan `64–256 px` PNG) secara proporsional tanpa memotong gambar.
- **Rincian Properti Program Windows (Tab Details):** Mengisi *File Description*, *File Version*, *Product Name*, *Product Version*, *Copyright*, *Language* (LCID resmi seperti Indonesia `0x0421`, English US `0x0409`, Bahasa Netral `0x0000`, dll.), *Company*, dan *Comments*.
- **Drag & Drop & Auto-Save Preset:** Seret gambar atau file image langsung ke jendela GUI; pengaturan terakhir tersimpan di `%LocalAppData%\PS1LauncherCompiler\settings.ini`.

---

## Daftar File

| File | Fungsi |
| :--- | :--- |
| `Launcher_kompilasi.exe` | Aplikasi GUI utama (standalone) untuk mengompilasi launcher `.exe`. |
| `Rebuild_Launcher_kompilasi.bat` | Skrip opsional untuk mengompilasi ulang `Launcher_kompilasi.exe` dari kode sumber. |
| `icon.png` | Ikon default dari folder root yang otomatis dimuat oleh GUI. |
| `Launcher_readme.pdf` | Panduan pemakaian versi PDF. |

---

## Persyaratan Sistem

- Windows 10 / Windows 11 (64-bit atau 32-bit).
- **.NET Framework v4.0.30319** (bawaan Windows) dengan `csc.exe` di `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` (atau `Framework\`).
- Saat menjalankan file `.exe` hasil kompilasi, tempatkan bersama `ePSXe.exe` di folder root ePSXe:

```text
Folder_ePSXe/
├── ePSXe.exe
├── MyAppLauncher.exe                <-- Output launcher hasil kompilasi
├── bios/                            <-- Folder BIOS pribadi
├── plugins/
└── isos/
    └── MyTitleFolder/               <-- Subfolder opsional
        ├── MyDiscImage.bin          <-- File image (.bin / .cue / .iso)
        └── MyDiscImage.cue
```

---

## Cara Pakai

1. Jalankan **`Launcher_kompilasi.exe`**.
2. Pilih mode lokasi (`Folder Isos`, `Folder Games`, atau `Path Relatif Kustom`) lalu ketik atau pilih file image.
3. Masukkan nama output `.exe` (atau klik **`= Nama Game`**) dan pilih opsi ePSXe (`-fullscreen`, `-nogui`, `-slowboot`, `Select + Start`).
4. Atur ikon (default `icon.png` atau `Browse...`) serta isi properti program Windows.
5. Klik **`Kompilasi Launcher (.exe)`**, lalu pindahkan file `.exe` hasil kompilasi ke folder root ePSXe.

### Rebuild GUI Compiler (Opsional)

Jika Anda memodifikasi kode sumber di dalam `Rebuild_Launcher_kompilasi.bat`:
1. Tutup `Launcher_kompilasi.exe` jika sedang terbuka.
2. Jalankan `Rebuild_Launcher_kompilasi.bat` (mendukung flag CLI `--launch` dan `--no-pause`).

---

## Disclaimer

Proyek ini dibuat semata-mata sebagai alat bantu kompilasi launcher untuk emulator ePSXe. Pengguna bertanggung jawab penuh atas legalitas konten dan file cadangan pribadi yang digunakan bersama emulator.
