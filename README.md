<div align="center">

<img src="img/icon.jpg" width="120" alt="Pratama Patcher">

# PRATAMA PATCHER

**Pasang script Mobile Legends tanpa izin storage, lewat Shizuku.**
Tambah zip script, tap RUN, pencet tombol. Selesai.

<!-- TODO: isi href di bawah dengan link raw APK -->
<a href=""><img src="https://img.shields.io/badge/DOWNLOAD-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/SUBSCRIBE-YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe YouTube @fourcrul"></a>

![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?logo=android&logoColor=white)
![Package](https://img.shields.io/badge/package-com.fourcrul.prapatch-555)
![Versi](https://img.shields.io/badge/versi-1.0-blue)
![Shizuku](https://img.shields.io/badge/butuh-Shizuku-6d4aff)

</div>

<table>
  <tr>
    <td align="center"><img src="img/ss1.png" width="260" alt="Halaman utama"><br><sub>Halaman utama, belum ada script</sub></td>
    <td align="center"><img src="img/ss2.png" width="260" alt="Script sudah ditambah"><br><sub>Script sudah ditambah, siap RUN</sub></td>
  </tr>
</table>

## Daftar isi

- [Apa ini](#apa-ini)
- [Cara kerja](#cara-kerja)
- [Kebutuhan](#kebutuhan)
- [Cara pakai](#cara-pakai)
- [Bikin script sendiri](#bikin-script-sendiri)
- [Sintaks 4script](#sintaks-4script)
- [Daftar perintah](#daftar-perintah)
- [Pakai dari JavaScript](#pakai-dari-javascript)
- [Aturan path dan batasan](#aturan-path-dan-batasan)
- [Struktur repo](#struktur-repo)
- [Build dari source](#build-dari-source)
- [Credits](#credits)

## Apa ini

Pratama Patcher itu pemasang script. Isi script-nya biasanya file modifikasi, contohnya texture, yang harus ditaruh di folder data Mobile Legends (`Android/data/com.mobile.legends`). Di Android 11 ke atas folder itu dikunci, jadi biasanya orang harus pakai file manager khusus atau SAF yang ribet.

Di sini jalurnya lain: app jalanin perintah lewat **rish** (shell Shizuku), jadi nggak perlu izin storage sama sekali. Kamu tinggal:

1. Add script (file zip).
2. Tap **RUN**.
3. Pencet tombol **PASANG** atau **COPOT** yang dibikin si pembuat script.

Tampilan kontrol tiap script itu HTML biasa, jadi pembuat script bebas bikin tombolnya sendiri.

## Cara kerja

```mermaid
flowchart LR
    A[Zip script] -->|ADD SCRIPT| B[Folder khusus app]
    B -->|RUN| C[Popup HTML<br/>control.html]
    C -->|four.run| D[Engine 4script<br/>JS]
    D -->|FourBridge| E[Four.java<br/>cek path]
    E -->|rish| F[Shell Shizuku]
    F --> G[(Android/data/<br/>com.mobile.legends)]
```

Penjelasan per langkah:

**1. Add script.** Tombol `+ ADD SCRIPT` buka file picker bawaan sistem. Zip yang kamu pilih diekstrak ke folder khusus app (`Android/data/com.fourcrul.prapatch/files/scripts/sXXXX`), makanya app nggak butuh izin storage. Zip harus punya `config.js` di root, atau di dalam satu folder. Kalau nggak ada, ditolak. Zip yang isinya path `..` juga ditolak.

**2. RUN.** App buka popup dengan icon, nama, dan author script, lalu memuat `control.html` dari script itu di dalam iframe. Halaman ini disajikan dari server palsu `https://sXXXX.script.local`. Semua request ke host lain diblok (403), jadi script **nggak bisa akses internet** dan nggak bisa ngintip file app lain.

**3. Suntik engine.** Sebelum halaman tampil, app ngambil isi tag `<4script>...</4script>` dari HTML, mencabutnya dari halaman, lalu nyuntik tiga file di `assets/function/` (`system.crul`, `connection.crul`, `4script.crul`) di depan halaman. Hasilnya, di JavaScript halaman udah ada objek `four`.

**4. Eksekusi.** Tombol manggil `four.run('pasang')`. Engine jalanin baris 4script satu-satu, tiap baris dikirim lewat `FourBridge` ke `Four.java`. Di situ path dicek dulu (cuma `/root` dan `/script` yang boleh), baru dijalanin lewat shell rish. Hasilnya balik sebagai JSON dan jadi Promise di JavaScript.

**5. Rish.** Saat app dibuka, `rish` dan `rish_shizuku.dex` disalin dari assets ke folder app lalu dijalankan jadi satu sesi shell yang terus hidup. App ngetes dengan `id -u`; kalau hasilnya `2000` (shell) atau `0` (root), status jadi **Rish: Ready**. Batas waktu ngecek 12 detik.

Izin `INTERNET` ada di manifest karena koneksi ke Shizuku butuh itu. Halaman script sendiri tetap terkunci, lihat poin 2.

## Kebutuhan

- Android 5.0 (API 21) ke atas.
- [Shizuku](https://shizuku.rikka.app) terpasang dan sudah **aktif** (via wireless debugging atau root).
- Pratama Patcher sudah dikasih izin di Shizuku.
- Mobile Legends terpasang (path tujuan di-hardcode ke `com.mobile.legends`).

## Cara pakai

1. Install APK dari tombol **DOWNLOAD** di atas.
2. Nyalakan Shizuku, lalu buka Pratama Patcher dan kasih izin kalau Shizuku nanya.
3. Cek kotak status di atas. Kalau muncul `Rish: Ready` berarti aman. Kalau `Not Ready (tap)`, nyalakan Shizuku lalu tap kotak status buat ngecek ulang. Balik dari app Shizuku juga otomatis ngecek ulang.
4. Tap `+ ADD SCRIPT`, pilih zip script.
5. Tap **RUN** di script yang mau dipakai, lalu pencet tombol di popup.
6. Mau buang script dari app? Tap **HAPUS**, tombolnya berubah jadi `YAKIN?`, tap sekali lagi dalam 3 detik. Ini cuma hapus script dari app, file yang sudah terpasang ke game nggak ikut dibalikin. Pakai tombol COPOT dulu kalau perlu.

Ikon gear di pojok buat buka setting: versi app, link GitHub, dan link YouTube.

## Bikin script sendiri

Script itu zip dengan struktur kayak gini (contoh lengkapnya ada di folder [`Example/`](Example)):

```
nama-script.zip
├── config.js        <- wajib
├── control.html     <- tampilan + 4script
└── src/
    ├── icon.png     <- icon script (opsional)
    ├── pasang.zip   <- isi yang mau ditaruh ke game
    └── copot.zip
```

### config.js

Format `kunci=nilai`, satu per baris. Baris yang diawali `#` dianggap komentar, termasuk baris pertama `#!/fourcrul/prapatch/js`.

```
#!/fourcrul/prapatch/js

scname=Script Texture 8x8
scauthor=Fourcrul Testing
icon=/src/aang.png
control=/control.html
```

| Kunci | Fungsi | Default |
| --- | --- | --- |
| `scname` | Nama yang tampil di daftar dan popup | nama folder (`sXXXX`) |
| `scauthor` | Nama pembuat | kosong |
| `icon` | Path icon di dalam zip | icon bawaan app |
| `control` | Path halaman kontrol | `/control.html` |

> Contoh `Example/config.js` juga punya `srcpath=/src`. Kunci ini belum dibaca app versi 1.0, jadi boleh dibuang.

### control.html

HTML biasa. Taruh kode 4script di dalam tag `<4script>`, lalu panggil dari JavaScript pakai `four.run('nama-blok')`. Ini isi lengkap `Example/control.html`:

```html
<!doctype html><html><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>body{margin:0;padding:14px;color:#fff;font:700 16px monospace;text-align:center}
button{display:block;width:100%;height:48px;margin:10px 0;color:#fff;font:700 18px monospace;border:3px solid #fff;background:rgba(0,0,0,.15)}
#o{margin-top:12px;font-size:14px}</style></head>
<body>
<button id="p">PASANG</button><button id="c">COPOT</button><div id="o">Siap.</div>

<4script>
pasang:
  extractzip /script/src/pasang.zip /root timpa
copot:
  extractzip /script/src/copot.zip /root timpa
</4script>

<script>
function go(n){
  var o=document.getElementById('o');
  o.textContent='Proses '+n+'...';
  four.run(n).then(
    function(){o.textContent=n+' selesai';four.toast(n+' selesai')},
    function(e){o.textContent='Gagal: '+e.message}
  )
}
document.getElementById('p').onclick=function(){go('pasang')};
document.getElementById('c').onclick=function(){go('copot')};
</script></body></html>
```

Yang terjadi pas tombol PASANG ditekan: baris `extractzip /script/src/pasang.zip /root timpa` ngekstrak `pasang.zip` (yang ada di dalam script) ke `/root`, alias `Android/data/com.mobile.legends`. Di dalam zip itu ada path `files/dragon2017/assets/Scenes/android/...`, jadi file hasil ekstrak mendarat persis di folder game dan menimpa file yang lama. COPOT kebalikannya: ngekstrak `copot.zip` yang isinya file buat balikin kondisi semula.

Jadi kunci bikin script: **susun isi zip kamu sesuai struktur folder yang mau ditimpa di dalam `/root`**.

## Sintaks 4script

4script itu bahasa kecil, satu perintah per baris.

```
// komentar
# komentar juga

pasang:
  extractzip /script/src/pasang.zip /root timpa
  addfile /root/files/catatan.txt "baris 1\nbaris 2" timpa

copot:
  delete /root/files/catatan.txt
```

Aturannya:

- **Blok** ditulis `nama:` di baris sendiri (huruf, angka, `_`, `-`). Baris di bawahnya masuk blok itu sampai ketemu blok baru.
- Baris yang nggak punya blok masuk ke blok bernama `main`.
- **Urutan**: langkah jalan satu-satu dari atas. Kalau ada satu yang gagal, blok berhenti di situ dan `four.run()` ngasih error berisi pesannya.
- **Komentar**: baris yang diawali `//` atau `#`.
- **Argumen** dipisah spasi. Kalau mengandung spasi, bungkus pakai tanda kutip ganda `"..."`. Di dalam kutip, `\"` jadi tanda kutip dan `\n` jadi baris baru.
- **`timpa`** (atau `overwrite`) di ujung baris artinya boleh menimpa yang sudah ada. Tanpa itu, perintah yang nulis ke path yang sudah ada akan error `sudah ada (pakai timpa)`. Khusus `extractzip`, tanpa `timpa` file yang sudah ada dilewati, nggak diganti.
- Nama perintah nggak peka huruf besar-kecil, tapi path dan nama file iya.

## Daftar perintah

`PATH`, `SRC`, `DST` semuanya harus diawali `/root` atau `/script`.

| Perintah | Pakai | Fungsi |
| --- | --- | --- |
| `copy` | `copy SRC DST [timpa]` | Salin file atau folder (rekursif). Kalau `DST` diakhiri `/`, hasilnya ditaruh di dalam folder itu. |
| `move` | `move SRC DST [timpa]` | Pindah. Aturan `DST` sama dengan `copy`. |
| `edit` | `edit FILE CARI GANTI` | Cari teks di file, ganti semua kemunculannya. Error kalau teks `CARI` nggak ketemu. |
| `delete` | `delete PATH` | Hapus file atau folder beserta isinya. |
| `addfile` | `addfile PATH [ISI] [timpa]` | Bikin file baru, boleh langsung diisi teks. Folder induk dibuat otomatis. |
| `adddir` | `adddir PATH` | Bikin folder (termasuk induknya). |
| `cat` | `cat PATH` | Baca isi file teks. |
| `extractzip` | `extractzip ZIP DSTDIR [timpa]` | Ekstrak zip ke folder tujuan. Zip yang isinya `../` ditolak. |
| `makezip` | `makezip DESTZIP SRC... [timpa]` | Bungkus satu atau lebih sumber jadi zip. |
| `rename` | `rename PATH NAMA_BARU [timpa]` | Ganti nama. `NAMA_BARU` cuma nama, nggak boleh ada `/`. |
| `list` | `list PATH` | Isi folder. Nama folder diakhiri `/`. |
| `info` | `info PATH` | Info file: `name`, `type` (`file`/`dir`), `size`, `mtime` (JSON). |
| `exists` | `exists PATH` | `true` atau `false`. |
| `search` | `search NAMA [DIR]` | Cari nama file/folder (nggak peka huruf besar-kecil), maksimal 200 hasil. Kalau `DIR` kosong, cari di `/root`. |
| `getfile` | `getfile PATH` | Isi file dalam base64 (maksimal 20 MB). |
| `getdir` | `getdir PATH` | Semua file di folder jadi JSON `{ "path/relatif": "base64" }` (folder maksimal 20 MB). |

Perintah yang ngebaca atau nulis teks (`cat`, `edit`, `addfile`) dibatasi 4 MB.

## Pakai dari JavaScript

Di halaman script tersedia objek `four`:

```js
four.run('pasang')            // jalanin blok 4script, return Promise
four.blocks()                 // daftar nama blok, mis. ['pasang','copot']

four.toast('Halo')            // toast bawaan Android
four.close()                  // tutup popup

four.root                     // "/root"
four.script                   // "/script"
four.version                  // "1.0"
```

Semua perintah di tabel juga bisa dipanggil langsung sebagai fungsi yang me-return Promise. Argumennya persis sama dengan di 4script:

```js
four.exists('/root/files/dragon2017').then(function (ada) {
  // ada: true / false
});

four.list('/root/files').then(function (baris) {
  // baris: array nama file/folder
});

four.info('/root/files/dragon2017').then(function (i) {
  // i: { name, type, size, mtime }
});

four.copy('/script/src/a.png', '/root/files/', 'timpa');
```

Tipe hasil: `list` dan `search` jadi array string, `info` dan `getdir` jadi object, `exists` jadi boolean, sisanya string.

## Aturan path dan batasan

- Cuma ada dua pintu: **`/root`** = `/storage/emulated/0/Android/data/com.mobile.legends`, dan **`/script`** = folder script itu sendiri. Path lain ditolak.
- `..` di dalam path ditolak.
- Folder `/root` dan `/script` sendiri nggak bisa dihapus, dipindah, di-rename, atau ditimpa. Yang boleh cuma isinya.
- Halaman script nggak bisa buka internet. Semua host selain `app.local` dan `*.script.local` diblok.
- Script cuma bisa nyentuh folder data Mobile Legends dan folder script-nya sendiri. Nggak bisa ke storage lain.

> **Catatan.** Script ngubah file game. Pakai di akun dan HP sendiri, risikonya tanggung sendiri. Pratama Patcher cuma jembatan, isi script jadi tanggung jawab yang bikin.

## Struktur repo

```
.
├── Example/               contoh script (config.js, control.html, src/)
├── Release/               APK siap pasang
├── img/                   icon dan screenshot buat README
└── source/                project AIDE
    └── app/src/main/
        ├── java/com/fourcrul/prapatch/
        │   ├── MainActivity.java   WebView, server lokal, jembatan JS
        │   ├── Four.java           eksekutor perintah 4script
        │   ├── Rish.java           sesi shell Shizuku
        │   ├── Store.java          simpan dan baca script
        │   └── Ui.java             HTML tampilan (disimpan di kode Java)
        └── assets/
            ├── function/           system.crul, connection.crul, 4script.crul
            ├── shizuku/            rish dan rish_shizuku.dex
            └── img/                background dan icon
```

## Build dari source

Project ini dibuat di **AIDE CMODS** dengan tipe project App Compat, tanpa dependency tambahan.

| | |
| --- | --- |
| Package | `com.fourcrul.prapatch` |
| compileSdk / targetSdk | 29 |
| minSdk | 21 |
| Build tools | 29.0.3 |

Buka folder `source/` di AIDE, lalu build seperti biasa.

## Credits

| | |
| --- | --- |
| **Fourcrul** | Konsep, skema, prompt |
| **Claude AI** | Coding |

<div align="center">

<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/SUBSCRIBE-YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe YouTube @fourcrul"></a>

[GitHub](https://github.com/4crul) · [YouTube](https://youtube.com/@fourcrul)

**Made By Fourcrul**

</div>
