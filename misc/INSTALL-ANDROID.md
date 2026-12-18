# Panduan Instalasi — Android (Bahasa Indonesia)

Zip Android ini berisi terjemahan Bahasa Indonesia untuk game yang dijalankan
dengan port ONScripter-RU di Android.

## Isi zip

- `idn.file` — file skrip terjemahan utama.
- `idn.txt` — sumber skrip terjemahan (hanya diperlukan bila port memintanya).
- `default.cfg`, `game.hash` — file pendukung.
- `INSTALL-ANDROID.md` — panduan ini.

Perbedaannya dengan zip desktop: zip desktop berisi `idn.file default.cfg
game.hash`, sedangkan zip Android juga menyertakan `idn.txt` dan panduan ini.

## Cara memasang

1. Ekstrak zip Android ke folder sementara, misalnya dengan pengelola file.
2. Salin `idn.file` dari hasil ekstraksi.
3. Tempelkan (timpa file lama bila ada) ke folder data game port
   ONScripter-RU Android di perangkatmu. Nama file harus persis huruf kecil:
   `idn.file`.
4. Bila port yang kamu pakai meminta `idn.txt`, salin juga `idn.txt` dengan
   cara yang sama ke folder data game tersebut, menimpa file lama.
5. Tutup game sepenuhnya, lalu jalankan kembali game-nya.

## Catatan

- Jangan mengganti nama `idn.file` menjadi huruf besar atau menambah ekstensi
  lain — port mencarinya dengan nama persis huruf kecil `idn.file`.
- Jangan mengubah isi file setelah disalin. Bila game error, salin ulang file
  dari zip dan pastikan kamu menempelkannya di folder data game yang benar.
