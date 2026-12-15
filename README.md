<div align="center">

<img src="img/icon.jpg" width="128" alt="Pratama Patcher icon">

# PRATAMA PATCHER

**Install Mobile Legends scripts without storage permission, powered by Shizuku.**<br>
Add a script zip, tap RUN, press a button. Done.

<br>

<!-- TODO: put the raw APK link in the href below -->
<a href=""><img src="https://img.shields.io/badge/DOWNLOAD-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
&nbsp;
<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/SUBSCRIBE-YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

<br>

![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?logo=android&logoColor=white)
![Package](https://img.shields.io/badge/package-com.fourcrul.prapatch-555)
![Version](https://img.shields.io/badge/version-1.0-blue)
![Requires Shizuku](https://img.shields.io/badge/requires-Shizuku-6d4aff)
![Built with](https://img.shields.io/badge/built%20with-AIDE%20CMODS-orange)

[Features](#features) ·
[How it works](#how-it-works) ·
[Install](#install) ·
[Usage](#usage) ·
[Make a script](#make-a-script) ·
[4script reference](#4script-reference) ·
[Troubleshooting](#troubleshooting) ·
[Build](#build-from-source)

</div>

<br>

<table>
  <tr>
    <td align="center"><img src="img/ss1.png" width="230" alt="Home screen"><br><sub><b>Home</b><br>no scripts yet</sub></td>
    <td align="center"><img src="img/ss2.png" width="230" alt="Script added"><br><sub><b>Script added</b><br>ready to RUN</sub></td>
    <td align="center"><img src="img/ss3.png" width="230" alt="Script page"><br><sub><b>Script page</b><br>an example <code>control.html</code></sub></td>
  </tr>
</table>

## Features

| | |
| --- | --- |
| **No storage permission** | Scripts are added through the system file picker and kept in the app's own folder. |
| **Runs through Shizuku** | Commands go through a persistent `rish` shell, so Android's `Android/data` lock doesn't get in the way. |
| **Scripts are plain web pages** | Each script ships its own HTML, CSS, JS and images. The author decides what the page looks like and how many buttons it has. |
| **4script** | A tiny scripting language with 16 file commands (copy, move, edit, extract zip, make zip, search...). |
| **Sandboxed** | Scripts can only touch the Mobile Legends data folder and their own folder. Script pages have no internet access. |
| **Manage in-app** | Add, run and delete scripts from the home screen. Delete asks for a second tap. |

## How it works

```mermaid
flowchart LR
    A[Script zip] -->|ADD SCRIPT| B[App folder]
    B -->|RUN| C[Popup page<br/>control.html]
    C -->|four.run| D[4script engine<br/>JavaScript]
    D -->|FourBridge| E[Four.java<br/>path checks]
    E -->|rish| F[Shizuku shell]
    F --> G[(Android/data/<br/>com.mobile.legends)]
```

**1. Add.** `+ ADD SCRIPT` opens the system file picker. The zip is extracted into the app's private external folder (`Android/data/com.fourcrul.prapatch/files/scripts/sXXXX`), which is why no storage permission is needed. The zip must have `config.js` at its root or inside a single top-level folder. Zips containing `..` paths are rejected.

**2. Run.** RUN opens a popup showing the script's icon, name and author, with its `control.html` loaded inside an iframe. The page is served from a fake local host, `https://sXXXX.script.local`. Every request to any other host is blocked with a 403, so a script page can't reach the internet or other apps' files.

**3. Inject.** Before the page is shown, the app pulls the contents of every `<4script>...</4script>` tag out of the HTML, and injects the three engine files from `assets/function/` (`system.crul`, `connection.crul`, `4script.crul`) in front of the page. From that point the page has a global `four` object.

**4. Execute.** A button calls `four.run('blockname')`. The engine runs the block's lines one by one. Each line goes through `FourBridge` to `Four.java`, which validates the paths (only `/root` and `/script` are allowed) and then runs the real command through the shell. The result comes back as JSON and resolves a JavaScript Promise.

**5. Rish.** On launch the app copies `rish` and `rish_shizuku.dex` from its assets, starts them as one long-lived shell session, and tests it with `id -u`. A result of `2000` (shell) or `0` (root) means **Rish: Ready**. The check times out after 12 seconds.

> [!NOTE]
> The manifest declares the `INTERNET` permission because the connection to Shizuku needs it. Script pages stay locked down regardless, see step 2.

## Install

**Requirements**

- Android 5.0 (API 21) or newer
- [Shizuku](https://shizuku.rikka.app) installed and **running** (wireless debugging or root)
- Mobile Legends installed. The target path is hardcoded to `com.mobile.legends`

**Steps**

1. Download the APK with the **DOWNLOAD** button above and install it.
2. Start Shizuku.
3. Open Pratama Patcher and allow it in Shizuku when asked.

## Usage

1. Check the status box at the top. `Rish: Ready` means you're good. If it says `Not Ready (tap)`, start Shizuku and tap the box to check again. Coming back from the Shizuku app re-checks automatically.
2. Tap `+ ADD SCRIPT` and pick a script zip.
3. Tap **RUN** on the script you want.
4. Use the buttons on the script's page.

To remove a script, tap **HAPUS**. The button turns into `YAKIN?`, tap it again within 3 seconds.

> [!WARNING]
> Deleting a script only removes it from the app. Files it already put into the game folder stay there. Run its restore action first if the script has one.

The gear icon opens settings: app version, the GitHub repo and the YouTube channel.

## Make a script

A script is a zip. This is the layout of the bundled example in [`Example/`](Example):

```
my-script.zip
├── config.js        required
├── control.html     the page shown after RUN
└── src/             anything your page needs
    ├── icon.png
    ├── pasang.zip
    └── copot.zip
```

### config.js

One `key=value` per line. Lines starting with `#` are comments, including the first line `#!/fourcrul/prapatch/js`.

```
#!/fourcrul/prapatch/js

scname=Script Texture 8x8
scauthor=Fourcrul Testing
icon=/src/aang.png
control=/control.html
```

| Key | What it does | Default |
| --- | --- | --- |
| `scname` | Name shown in the list and in the popup | folder name (`sXXXX`) |
| `scauthor` | Author name | empty |
| `icon` | Path of the icon inside the zip | built-in icon |
| `control` | Path of the control page | `/control.html` |

> [!NOTE]
> `Example/config.js` also has `srcpath=/src`. App version 1.0 doesn't read that key, so you can drop it.

### control.html

This is the page in the third screenshot above. It is **just a web page**. Nothing forces you to have an install button and an uninstall button: put as many buttons as you want, show photos, add text, build your own layout. Whatever you can do with HTML, CSS and JavaScript works, as long as everything is bundled inside the zip (no CDN, no remote fonts, the page can't reach the internet).

You do two things:

1. Write 4script blocks inside a `<4script>` tag.
2. Call a block from JavaScript with `four.run('block-name')`.

Images, CSS and JS files from your zip are served as normal files, so `<img src="/src/photo.png">` and `<script src="/app.js">` just work.

<details>
<summary><b>Example 1: the bundled page (2 buttons)</b></summary>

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

When PASANG is pressed, `extractzip /script/src/pasang.zip /root timpa` extracts the zip that ships inside the script into `/root`, which is `Android/data/com.mobile.legends`. The zip contains `files/dragon2017/assets/Scenes/android/...`, so the extracted file lands exactly in the game's folder and overwrites the old one. COPOT does the opposite with `copot.zip`.

The trick to making scripts: **build the zip so its folder structure matches the folder you want to overwrite inside `/root`.**

</details>

<details>
<summary><b>Example 2: a page with more buttons and a photo</b></summary>

```html
<!doctype html><html><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
  body{margin:0;padding:14px;color:#fff;font:16px sans-serif;text-align:center}
  img{width:100%;border-radius:6px}
  button{width:48%;height:44px;margin:4px 0;color:#fff;font-weight:700;border:2px solid #fff;background:rgba(0,0,0,.2)}
</style></head>
<body>
<img src="/src/preview.png" alt="">
<h3>Texture pack</h3>
<button data-run="hd">HD</button>
<button data-run="low">LOW</button>
<button data-run="backup">BACKUP</button>
<button data-run="restore">RESTORE</button>
<p id="log">Ready.</p>

<4script>
hd:
  extractzip /script/src/hd.zip /root timpa
low:
  extractzip /script/src/low.zip /root timpa
backup:
  copy /root/files/dragon2017/assets/Scenes/android/PVP_049_extlow_add.unity3d /root/backup/ timpa
restore:
  copy /root/backup/PVP_049_extlow_add.unity3d /root/files/dragon2017/assets/Scenes/android/ timpa
</4script>

<script>
document.querySelectorAll('[data-run]').forEach(function (b) {
  b.onclick = function () {
    var n = b.getAttribute('data-run'), log = document.getElementById('log');
    log.textContent = 'Running ' + n + '...';
    four.run(n).then(
      function () { log.textContent = n + ' done'; four.toast(n + ' done'); },
      function (e) { log.textContent = 'Failed: ' + e.message; }
    );
  };
});
</script></body></html>
```

Four buttons, one image, one shared handler. Add or remove blocks and buttons as you like.

</details>

## 4script reference

### Syntax

```
// comment
# also a comment

install:
  extractzip /script/src/pack.zip /root timpa
  addfile /root/files/note.txt "line 1\nline 2" timpa

remove:
  delete /root/files/note.txt
```

- **Blocks** are written as `name:` on their own line (letters, digits, `_`, `-`). Lines below belong to that block until the next block starts.
- Lines that come before any block belong to a block called `main`.
- **Order.** Steps run one at a time from the top. If one fails, the block stops there and `four.run()` rejects with the error message.
- **Comments** are lines starting with `//` or `#`.
- **Arguments** are separated by spaces. Wrap an argument containing spaces in double quotes. Inside quotes, `\"` is a quote and `\n` is a newline.
- **`timpa`** (or `overwrite`) at the end of a line allows overwriting what already exists. Without it, commands that write to an existing path fail with `sudah ada (pakai timpa)`. `extractzip` is the exception: without `timpa` it skips files that already exist instead of failing.
- Command names are case-insensitive. Paths and file names are not.

### Commands

Every `PATH`, `SRC` and `DST` must start with `/root` or `/script`.

| Command | Usage | What it does |
| --- | --- | --- |
| `copy` | `copy SRC DST [timpa]` | Copy a file or folder (recursive). If `DST` ends with `/`, the item is placed inside that folder. |
| `move` | `move SRC DST [timpa]` | Move. `DST` works like in `copy`. |
| `edit` | `edit FILE FIND REPLACE` | Replace every occurrence of `FIND` in a text file. Fails if `FIND` isn't in the file. |
| `delete` | `delete PATH` | Delete a file or a folder with its contents. |
| `addfile` | `addfile PATH [TEXT] [timpa]` | Create a file, optionally with content. Parent folders are created. |
| `adddir` | `adddir PATH` | Create a folder (and its parents). |
| `cat` | `cat PATH` | Read a text file. |
| `extractzip` | `extractzip ZIP DSTDIR [timpa]` | Extract a zip. Zips containing `../` are rejected. |
| `makezip` | `makezip DESTZIP SRC... [timpa]` | Pack one or more sources into a zip. |
| `rename` | `rename PATH NEWNAME [timpa]` | Rename. `NEWNAME` is a name only, no `/`. |
| `list` | `list PATH` | List a folder. Folder names end with `/`. |
| `info` | `info PATH` | File info as JSON: `name`, `type` (`file`/`dir`), `size`, `mtime`. |
| `exists` | `exists PATH` | `true` or `false`. |
| `search` | `search NAME [DIR]` | Find files/folders by name (case-insensitive, max 200 results). Searches `/root` if `DIR` is omitted. |
| `getfile` | `getfile PATH` | File contents as base64 (max 20 MB). |
| `getdir` | `getdir PATH` | All files in a folder as JSON `{ "relative/path": "base64" }` (folder max 20 MB). |

Commands that read or write text (`cat`, `edit`, `addfile`) are limited to 4 MB.

### JavaScript API

Every script page has a global `four` object:

```js
four.run('install')     // run a 4script block, returns a Promise
four.blocks()           // block names, e.g. ['install', 'remove']

four.toast('Hello')     // native Android toast
four.close()            // close the popup

four.root               // "/root"
four.script             // "/script"
four.version            // "1.0"
```

Every command from the table is also a function that returns a Promise, with the same arguments as in 4script:

```js
four.exists('/root/backup/file.bin').then(function (found) {
  // found: true / false
});

four.list('/root/files').then(function (lines) {
  // lines: array of names
});

four.info('/root/files').then(function (i) {
  // i: { name, type, size, mtime }
});

four.copy('/script/src/a.png', '/root/files/', 'timpa');
```

Result types: `list` and `search` give an array of strings, `info` and `getdir` give an object, `exists` gives a boolean, everything else gives a string.

### Path rules and limits

- There are only two entry points: **`/root`** = `/storage/emulated/0/Android/data/com.mobile.legends`, and **`/script`** = the script's own folder. Any other path is rejected.
- `..` in a path is rejected.
- The `/root` and `/script` folders themselves can't be deleted, moved, renamed or overwritten. Their contents can.
- Script pages can't open the internet. Every host except `app.local` and `*.script.local` is blocked.
- Scripts only reach the Mobile Legends data folder and their own folder, nothing else on the device.

> [!CAUTION]
> Scripts modify game files. Use them at your own risk. Pratama Patcher is only the bridge, the content of a script is the responsibility of whoever made it.

## Troubleshooting

<details>
<summary><b>Rish says "Not Ready (tap)"</b></summary>

Shizuku isn't running, or Pratama Patcher hasn't been allowed in Shizuku. Start Shizuku, grant the permission, then tap the status box (or just come back to the app) to check again.

</details>

<details>
<summary><b>System says "Not Ready"</b></summary>

One of the engine files in `assets/function/` (`system.crul`, `connection.crul`, `4script.crul`) is missing or its first-line marker (`/*crul:system*/`, `/*crul:connection*/`, `/*crul:4script*/`) was changed. Rebuild with the original files.

</details>

<details>
<summary><b>"config.js tidak ada di zip" when adding a script</b></summary>

The zip needs `config.js` at its root, or inside exactly one top-level folder.

</details>

<details>
<summary><b>"sudah ada (pakai timpa)"</b></summary>

The target already exists. Add `timpa` at the end of the line.

</details>

<details>
<summary><b>"teks tidak ketemu"</b></summary>

`edit` couldn't find the text you asked it to replace. Check the exact spelling, spaces and line breaks.

</details>

<details>
<summary><b>"path harus diawali /root atau /script"</b></summary>

Every path in 4script must start with `/root` or `/script`. Absolute device paths like `/storage/...` aren't accepted.

</details>

<details>
<summary><b>The app shows a crash report on launch</b></summary>

If the previous run crashed, the next launch shows the stack trace instead of the home screen. Take a screenshot of it, then open the app again to get back to normal.

</details>

## Project structure

```
.
├── Example/               example script (config.js, control.html, src/)
├── Release/               ready-to-install APK
├── img/                   icon and screenshots used in this README
└── source/                AIDE project
    └── app/src/main/
        ├── java/com/fourcrul/prapatch/
        │   ├── MainActivity.java   WebView, local server, JS bridge
        │   ├── Four.java           4script command executor
        │   ├── Rish.java           Shizuku shell session
        │   ├── Store.java          script storage
        │   └── Ui.java             HTML of the UI (kept inside Java)
        └── assets/
            ├── function/           system.crul, connection.crul, 4script.crul
            ├── shizuku/            rish and rish_shizuku.dex
            └── img/                background and icons
```

## Build from source

Built with **AIDE CMODS**, project type App Compat, no extra dependencies.

| | |
| --- | --- |
| Package | `com.fourcrul.prapatch` |
| compileSdk / targetSdk | 29 |
| minSdk | 21 |
| Build tools | 29.0.3 |

Open the `source/` folder in AIDE and build as usual.

## Credits

| | |
| --- | --- |
| **Fourcrul** | Concept, scheme, prompts |
| **Claude AI** | Coding |

<br>

<div align="center">

<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/SUBSCRIBE-YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

[GitHub](https://github.com/4crul) · [YouTube](https://youtube.com/@fourcrul)

**Made By Fourcrul**

</div>
