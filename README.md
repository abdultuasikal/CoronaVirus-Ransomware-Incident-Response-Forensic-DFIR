# CoronaVirus-Ransomware-Incident-Response-Forensic-DFIR

Dokumentasi investigasi forensik digital dan respons insiden (Digital Forensics and Incident Response — DFIR) pada simulasi penanganan insiden ransomware CoronaVirus (varian STOP/Djvu berekstensi .ncov). Repositori portofolio ini mencatat observasi dampak infeksi pada host Windows, akuisisi bit-by-bit menggunakan Guymager 0.8.13 di CAINE, pembuatan case dan pemetaan partisi di Autopsy Forensic Browser 2.24, penelusuran artefak file terenkripsi dan metadata MFT, hingga ekstraksi sampel biner malware secara terisolasi.

---

## Ringkasan Eksekutif

Simulasi penanganan insiden dilakukan setelah host Windows terdampak eksekusi ransomware CoronaVirus (.ncov). Aktivitas serangan teramati melalui jendela pesan tebusan berjudul coronavirus@qq.com dengan ID korban 7CE85246, berkas catatan FILES ENCRYPTED.txt, serta enkripsi berkas pada direktori pengguna menjadi pola nama <nama_file>.id-7CE85246.[coronavirus@qq.com].ncov.

Untuk menjaga keutuhan barang bukti, disk /dev/sdb dikloning secara bit-by-bit dengan Guymager 0.8.13 ke format EnCase .Exx (2047 MiB per segmen) dengan verifikasi integritas hingga status Finished - Verified & ok. Selanjutnya, image diproses di Autopsy Forensic Browser 2.24 (VIRUSCORONA / PC_ABDUL), artefak pada partisi D:/ dianalisis melalui File Browsing Mode dan inspeksi Meta Data MFT, serta sampel biner diekstraksi menggunakan icat dan dinonaktifkan izin eksekusinya (chmod -x) sebagai CoronaVirus.exe (1.0 MiB / 1,062,912 bytes).

---

## Profil Target, Akuisisi & Artefak

- Perangkat Sumber: /dev/sdb — ST250DM000-1BD141, Serial 9VYG3Y97, 250,059,350,016 bytes (233GiB / 250GB), Sector size 512 bytes
- Akuisisi Guymager: GUYMAGER 0.8.13 (CAINE), format .Exx (2047 MiB), Case VIRUSCORONA, Examiner TUASIKAL, status Finished - Verified & ok
- Lokasi Hasil Kloning: /media/ventoy/datakorban/ABDUL.Exx (MD5 dan SHA-256 aktif, verifikasi image aktif, durasi 03:09:08, 0 bad sectors)
- Autopsy Case & Host: VIRUSCORONA (TUASIKAL), Host PC_ABDUL (Asia/Jakarta, timeskew 0)
- Konfigurasi Partisi Image: ewf1-disk (raw), C:/ (ewf1-2048-206847, fat32), raw (ewf1-206848-239615), D:/ (ewf1-239616-132049380, ntfs), E:/ (ewf1-133120000-488394751, ntfs)
- Volume Terpilih di Autopsy: D:/ (ewf1-239616-132049380, ntfs) pada menu Open Image
- Artefak Utama di Image: CoronaVirus.exe (1,062,912 bytes), FILES ENCRYPTED.txt (170 bytes), desktop.ini.id-7CE85246.[coronavirus@qq.com].ncov (522 bytes), Microsoft Edge.lnk.id-7CE85246.[coronavirus@qq.com].ncov (2,600 bytes), ntuser.ini.id-7CE85246.[coronavirus@qq.com].ncov (264 bytes), Screenshot (1).png (175,613 bytes), Screenshot (2).png (103,417 bytes), serta berkas dokumen dan foto berekstensi .ncov
- Sampel Biner Terekstrak: /home/kali/malware/CoronaVirus.exe (1.0 MiB / 1,062,912 bytes, diekstrak via icat dari offset 239616 pada inode 115204-128-4)

---

## Tahapan Investigasi & Temuan

### 1. Observasi Dampak & Akuisisi Disk (Batch 1 — 10 Gambar)
- Jendela Ransom Note coronavirus@qq.com: Jendela pemberitahuan tampil dengan pesan "All your files have been encrypted!", mencantumkan ID korban 7CE85246, instruksi menghubungi email coronavirus@qq.com untuk pembayaran tebusan Bitcoin, serta penawaran dekripsi gratis untuk 1 berkas berukuran di bawah 1 MB.
- Enkripsi Berkas pada Direktori Pengguna: Teramati berkas FILES ENCRYPTED.txt dan pintasan terenkripsi pada desktop, serta 64 item foto dan video di direktori New Volume (D:) \ foto studio yang seluruhnya berubah menjadi ekstensi .id-7CE85246.[coronavirus@qq.com].ncov.
- Akuisisi & Verifikasi Guymager 0.8.13: Disk /dev/sdb (ST250DM000-1BD141, 9VYG3Y97) dikloning ke format EnCase .Exx (2047 MiB) ke /media/ventoy/datakorban/ABDUL dengan MD5 dan SHA-256 aktif, terpantau berjalan pada progres 7% (33,79 MB/s) hingga selesai 100% (Finished - Verified & ok, 0 bad sectors, durasi 03:09:08).
- Inisiasi Autopsy Forensic Browser 2.24 & Pembuatan Case: Layanan dijalankan melalui sudo autopsy pada port 9999 dan dibuka di http://localhost:9999/autopsy untuk membuat case VIRUSCORONA oleh investigator TUASIKAL serta menambahkan host PC_ABDUL dengan time zone Asia/Jakarta dan timeskew 0.

### 2. Analisis Partisi D:/, Artefak Sistem & Ekstraksi Sampel (Batch 2 — 10 Gambar)
- Pemilihan Volume & Artefak Root D:/: Pada halaman Open Image dipilih volume D:/ (ewf1-239616-132049380, ntfs), menampilkan FILES ENCRYPTED.txt (170 bytes) serta berkas terenkripsi desktop.ini dan Microsoft Edge.lnk pada File Browsing Mode.
- Inspeksi Dokumen Terenkripsi & Artefak Registri: Di direktori D:/Users/Cybersecurity/Documents teridentifikasi dokumen pribadi (surat_lamaran.jpeg, surat_pernyataan.jpeg, TRANSKIP NILAI, AKREDITASI 2.jpeg) yang telah terenkripsi .ncov dengan konten biner acak, serta artefak registri ntuser.dat.LOG1, ntuser.dat.LOG2, berkas transaksi .regtrans-ms, dan ntuser.ini.id-7CE85246.[coronavirus@qq.com].ncov.
- Bukti Tangkapan Layar & Metadata MFT: Di direktori D:/Users/Cybersecurity/Pictures/Screenshots teridentifikasi Screenshot (1).png (175,613 bytes) dan Screenshot (2).png (103,417 bytes), masing-masing berupa PNG image data, 1360 x 768, 8-bit/color RGBA, non-interlaced dengan thumbnail tampilan ransom note, serta verifikasi metadata MFT Entry 106181-144-6 (D:/Users/Cybersecurity:\$I30, MD5 c5daaa151f9d101e79fb9aeb266f02a8).
- Ekstraksi & Verifikasi Sampel Biner: Pada partisi D:/ ditemukan biner utama CoronaVirus.exe (1,062,912 bytes, inode 115204-128-4), diekstraksi menggunakan sudo icat -o 239616 /mnt/ewf/ewf1 115204-128-4 > CoronaVirus.exe, dinonaktifkan izin eksekusinya dengan chmod -x CoronaVirus.exe, dan terkonfirmasi sebagai PE32 executable for MS Windows 5.01 (GUI), Intel i386, 8 sections berukuran 1.0 MiB di direktori /home/kali/malware.

---

## Daftar 20 Bukti Visual

### Batch 1 (Gambar 01–10)
- 01-windows-ransom-note-coronavirus.png — Jendela pesan tebusan coronavirus@qq.com dengan ID korban 7CE85246 pada host Windows
- 02-windows-d-foto-studio-ncov.png — Berkas foto dan video terenkripsi .ncov pada direktori New Volume (D:) \ foto studio
- 03-guymager-device-selection-sdb.png — Pemilihan perangkat sumber /dev/sdb (ST250DM000-1BD141, 9VYG3Y97, 250GB) pada Guymager 0.8.13 di CAINE
- 04-guymager-acquisition-config.png — Konfigurasi akuisisi format .Exx (2047 MiB) untuk case VIRUSCORONA ke /media/ventoy/datakorban/ABDUL dengan MD5 dan SHA-256
- 05-guymager-acquisition-running.png — Proses akuisisi image /dev/sdb berjalan pada progres 7% dengan kecepatan 33,79 MB/s
- 06-guymager-finished-verified-ok.png — Status akuisisi dan verifikasi selesai 100% (Finished - Verified & ok, 0 bad sectors, durasi 03:09:08)
- 07-autopsy-cli-launch.png — Menjalankan Autopsy Forensic Browser 2.24 melalui sudo autopsy pada port 9999
- 08-autopsy-browser-home.png — Tampilan awal Autopsy Forensic Browser 2.24 di http://localhost:9999/autopsy
- 09-autopsy-create-new-case.png — Form pembuatan case baru VIRUSCORONA oleh investigator TUASIKAL
- 10-autopsy-add-new-host.png — Pengisian host PC_ABDUL dengan time zone Asia/Jakarta dan timeskew 0

### Batch 2 (Gambar 11–20)
- 11-autopsy-open-image-select-d.png — Halaman Open Image dengan pemilihan volume D:/ (ewf1-239616-132049380, ntfs)
- 12-autopsy-d-root-files-encrypted.png — File Browsing Mode pada root D:/ menampilkan FILES ENCRYPTED.txt dan berkas terenkripsi .ncov
- 13-autopsy-documents-encrypted-ncov.png — Inspeksi berkas dokumen terenkripsi .ncov beserta tampilan isi biner acak pada AKREDITASI 2.jpeg
- 14-autopsy-ntuser-hive-artifacts.png — Penemuan artefak registri ntuser.dat.LOG1, ntuser.dat.LOG2, .regtrans-ms, dan ntuser.ini terenkripsi .ncov
- 15-autopsy-screenshots-thumb-1.png — Inspeksi Screenshot (1).png pada D:/Users/Cybersecurity/Pictures/Screenshots beserta thumbnail
- 16-autopsy-screenshots-thumb-2.png — Inspeksi Screenshot (2).png pada D:/Users/Cybersecurity/Pictures/Screenshots beserta thumbnail
- 17-autopsy-mft-entry-metadata.png — Detail metadata MFT Entry 106181-144-6 (D:/Users/Cybersecurity:\$I30) beserta hash MD5 dan SHA-1
- 18-autopsy-d-coronavirus-exe.png — Penemuan biner utama CoronaVirus.exe (1,062,912 bytes, inode 115204-128-4) pada partisi D:/
- 19-icat-extract-coronavirus-exe.png — Ekstraksi biner CoronaVirus.exe via sudo icat, pencabutan izin eksekusi (chmod -x), dan pengecekan header PE32
- 20-thunar-malware-folder-verified.png — Konfirmasi file hasil ekstraksi CoronaVirus.exe (1.0 MiB / 1,062,912 bytes) di direktori /home/kali/malware

---

## Struktur Direktori
```text
CoronaVirus-Ransomware-Incident-Response-Forensic-DFIR/
├── README.md
└── screenshots/
    ├── 01-windows-ransom-note-coronavirus.png
    ├── 02-windows-d-foto-studio-ncov.png
    ├── 03-guymager-device-selection-sdb.png
    ├── 04-guymager-acquisition-config.png
    ├── 05-guymager-acquisition-running.png
    ├── 06-guymager-finished-verified-ok.png
    ├── 07-autopsy-cli-launch.png
    ├── 08-autopsy-browser-home.png
    ├── 09-autopsy-create-new-case.png
    ├── 10-autopsy-add-new-host.png
    ├── 11-autopsy-open-image-select-d.png
    ├── 12-autopsy-d-root-files-encrypted.png
    ├── 13-autopsy-documents-encrypted-ncov.png
    ├── 14-autopsy-ntuser-hive-artifacts.png
    ├── 15-autopsy-screenshots-thumb-1.png
    ├── 16-autopsy-screenshots-thumb-2.png
    ├── 17-autopsy-mft-entry-metadata.png
    ├── 18-autopsy-d-coronavirus-exe.png
    ├── 19-icat-extract-coronavirus-exe.png
    └── 20-thunar-malware-folder-verified.png
```
