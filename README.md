<div align="center">

<img src="img/icon.jpg" width="120" alt="Pratama Patcher icon">

# Pratama Patcher

**A script installer for Mobile Legends, powered by Shizuku.**<br>
No storage permission. No root required. Add a script, tap **RUN**, done.

<br>

<a href="https://github.com/4crul/pratama.patcher/raw/refs/heads/main/release/pratama-patcher.apk"><img src="https://img.shields.io/badge/DOWNLOAD-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
&nbsp;
<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/TUTORIAL-NYA-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

<br>

![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?logo=android&logoColor=white)
![Requires Shizuku](https://img.shields.io/badge/requires-Shizuku-6d4aff)
![Version](https://img.shields.io/badge/version-1.0-blue)
![Package](https://img.shields.io/badge/package-com.fourcrul.prapatch-lightgrey)

[Overview](#overview) · [Installation](#installation) · [Usage](#usage) · [Architecture](#architecture) · [Writing scripts](#writing-scripts) · [4script reference](#4script-reference) · [Security](#security-model) · [Troubleshooting](#troubleshooting)

</div>

<br>

<table>
  <tr>
    <td width="33%" align="center"><img src="img/ss1.png" width="100%" alt="Home screen"></td>
    <td width="33%" align="center"><img src="img/ss2.png" width="100%" alt="Script added"></td>
    <td width="33%" align="center"><img src="img/ss3.png" width="100%" alt="Script page"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Home</b></sub></td>
    <td align="center"><sub><b>Script added</b></sub></td>
    <td align="center"><sub><b>Script page</b></sub></td>
  </tr>
</table>

## Overview

Pratama Patcher lets script authors distribute Mobile Legends modifications (texture packs, config tweaks, and similar) as a single zip file. Users add the zip, press RUN, and use the page the author built. The app takes care of everything in between: safe extraction, a controlled web view, and file operations through a Shizuku shell.

| | |
| --- | --- |
| **No storage permission** | Scripts are added through the system file picker and stored in the app's own folder. |
| **Shizuku-powered** | Commands run through a persistent `rish` shell, so Android's `Android/data` restriction doesn't get in the way. |
| **Scripts are web pages** | Each script ships its own HTML, CSS, JS and images. The author decides the layout and the number of buttons. |
| **4script** | A small scripting language with 16 file commands: copy, move, edit, extract zip, make zip, search and more. |
| **Limited file access** | File commands only reach the Mobile Legends data folder and the script's own folder. |
| **Online scripts** | Script pages can send `http` and `https` requests, with `fetch()` or `four.http()`. |
| **Fullscreen** | Portrait and landscape, a full-screen background, and system bars that stay hidden until you swipe from an edge. |
| **Simple management** | Add, run and delete scripts from the home screen. Delete needs a second tap to confirm. |

## Installation

**Requirements**

- Android 5.0 (API 21) or newer
- [Shizuku](https://shizuku.rikka.app) installed and **running** (via wireless debugging or root)
- Mobile Legends installed. The target path is fixed to `com.mobile.legends`

**Steps**

1. Download the APK from [`release/`](release) and install it.
2. Start Shizuku.
3. Open Pratama Patcher and allow it in Shizuku when asked.

## Usage

1. Check the status panel on the home screen. **`Rish: Ready`** means you're good to go. If it shows `Not ready, tap`, start Shizuku and tap the panel to re-check. Returning from the Shizuku app re-checks automatically.
2. Tap **Tambah script** and pick a script zip.
3. Tap **Run** on the script you want.
4. Use the buttons on the script's page.

To remove a script, tap **Hapus**. The button changes to `Yakin?`. Tap it again within 3 seconds to confirm.

The gear icon opens Settings, which shows the app version and a link to the YouTube channel.

> [!WARNING]
> Deleting a script only removes it from the app. Files it already placed in the game folder stay there. Run the script's restore action first if it has one.

## Architecture

```mermaid
flowchart TD
    A[Script zip] --> B[App folder]
    B --> C[popup]
    C --> D[4script engine]
    D --> E[Command executor]
    E --> F[Shizuku rish]
    F --> G[(com.mobile.legends)]
```

1. **Add.** The zip is extracted into the app's private external folder (`Android/data/com.fourcrul.prapatch/files/scripts/sXXXX`). It must contain `config.js` at its root or inside a single top-level folder. Zips with `..` paths are rejected.
2. **Run.** A popup opens with the script's icon, name and author, and loads `control.html` in an iframe. The page is served from a virtual host, `https://sXXXX.script.local`. `http`/`https` requests to other hosts go to the internet, but external web pages can't be opened inside the app.
3. **Inject.** Before the page is shown, the app extracts every `<4script>...</4script>` block from the HTML and injects the built-in 4script engine. The page then has a global `four` object.
4. **Execute.** A button calls `four.run('blockname')`. The engine runs the block's lines one by one. Each line is sent to the app's command executor, which validates the paths (only `/root` and `/script` are accepted) and runs the real command through the shell. The result returns as JSON and resolves a JavaScript Promise.
5. **Shell.** On launch the app copies `rish` and `rish_shizuku.dex` from its assets and starts them as one long-lived shell session. It then runs `id -u`: a result of `2000` (shell) or `0` (root) means **Rish: Ready**. The check times out after 12 seconds.

## Writing scripts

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

| Key | Description | Default |
| --- | --- | --- |
| `scname` | Name shown in the list and in the popup | folder name (`sXXXX`) |
| `scauthor` | Author name | empty |
| `icon` | Path of the icon inside the zip | built-in icon |
| `control` | Path of the control page | `/control.html` |

### control.html

This is the page shown in the third screenshot. It is **a regular web page**. There's no required layout: use as many buttons as you like, show images, add text, build your own design. Anything HTML, CSS and JavaScript can do works, including CDN files, remote images and web APIs. Bundle anything that has to work offline.

You only need to do two things:

1. Write 4script blocks inside a `<4script>` tag.
2. Call a block from JavaScript with `four.run('block-name')`.

Images, CSS and JS files from your zip are served as normal files, so `<img src="/src/photo.png">` and `<script src="/app.js">` work as expected.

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

When PASANG is pressed, `extractzip /script/src/pasang.zip /root timpa` extracts the zip bundled in the script into `/root`, which is `Android/data/com.mobile.legends`. The zip contains `files/dragon2017/assets/Scenes/android/...`, so the file lands exactly in the game's folder and overwrites the old one. COPOT does the reverse with `copot.zip`.

> **Tip:** build the zip so its folder structure matches the folder you want to overwrite inside `/root`.

</details>

<details>
<summary><b>Example 2: more buttons and an image</b></summary>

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

Four buttons, one image, one shared handler. Add or remove blocks and buttons freely.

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

- **Blocks** are declared as `name:` on their own line (letters, digits, `_`, `-`). Lines below belong to that block until the next one starts. Lines before any block belong to a block named `main`.
- **Execution order.** Steps run one at a time from the top. If a step fails, the block stops and `four.run()` rejects with the error message.
- **Comments** are lines starting with `//` or `#`.
- **Arguments** are separated by spaces. Wrap an argument containing spaces in double quotes. Inside quotes, `\"` is a quote and `\n` is a newline.
- **`timpa`** (or `overwrite`) at the end of a line allows overwriting existing files. Without it, commands that write to an existing path fail with `sudah ada (pakai timpa)`. `extractzip` is the exception: without `timpa` it skips existing files instead of failing.
- Command names are case-insensitive. Paths and file names are case-sensitive.

### Commands

Every `PATH`, `SRC` and `DST` must start with `/root` or `/script`.

| Command | Usage | Description |
| --- | --- | --- |
| `copy` | `copy SRC DST [timpa]` | Copy a file or folder (recursive). If `DST` ends with `/`, the item is placed inside that folder. |
| `move` | `move SRC DST [timpa]` | Move. `DST` behaves like in `copy`. |
| `edit` | `edit FILE FIND REPLACE` | Replace every occurrence of `FIND` in a text file. Fails if `FIND` isn't found. |
| `delete` | `delete PATH` | Delete a file, or a folder with its contents. |
| `addfile` | `addfile PATH [TEXT] [timpa]` | Create a file, optionally with content. Parent folders are created. |
| `adddir` | `adddir PATH` | Create a folder and its parents. |
| `cat` | `cat PATH` | Read a text file. |
| `extractzip` | `extractzip ZIP DSTDIR [timpa]` | Extract a zip. Zips containing `../` are rejected. |
| `makezip` | `makezip DESTZIP SRC... [timpa]` | Pack one or more sources into a zip. |
| `rename` | `rename PATH NEWNAME [timpa]` | Rename. `NEWNAME` is a name only, without `/`. |
| `list` | `list PATH` | List a folder. Folder names end with `/`. |
| `info` | `info PATH` | File info as JSON: `name`, `type` (`file`/`dir`), `size`, `mtime`. |
| `exists` | `exists PATH` | `true` or `false`. |
| `search` | `search NAME [DIR]` | Find files and folders by name (case-insensitive, max 200 results). Searches `/root` if `DIR` is omitted. |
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
four.http(url, options) // http/https request, returns a Promise

four.root               // "/root"
four.script             // "/script"
four.version            // "1.0"
```

Every command in the table is also a function returning a Promise, with the same arguments as in 4script:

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

Result types: `list` and `search` return an array of strings, `info` and `getdir` return an object, `exists` returns a boolean, and everything else returns a string.

### Internet requests

Plain `fetch()` works when the server allows cross-origin (CORS) requests. If it doesn't, use `four.http()`, which sends the request from Java and isn't subject to CORS.

```js
four.http('https://example.com/api', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ a: 1 })
}).then(function (r) {
  // r: { status, headers, body }
}, function (e) {
  four.toast(e.message);
});
```

| Option | Description | Default |
| --- | --- | --- |
| `method` | HTTP method (`PATCH` isn't supported) | `GET` |
| `headers` | Object of request headers | none |
| `body` | Request body as a string | none |
| `base64` | `true` returns the response body as base64, for binary files | `false` |

An HTTP error status such as 404 still resolves, so check `r.status`. Responses are limited to 10 MB. The connect timeout is 15 seconds and the read timeout is 30 seconds.

### Paths and limits

| Alias | Resolves to |
| --- | --- |
| `/root` | `/storage/emulated/0/Android/data/com.mobile.legends` |
| `/script` | The script's own folder |

- Any other path is rejected, and so is any path containing `..`.
- The `/root` and `/script` folders themselves can't be deleted, moved, renamed or overwritten. Their contents can.

## Security model

- **File access.** File commands can reach `/root` and `/script`, nothing else.
- **Network access.** Script pages can use the internet, including unencrypted `http`. A script can therefore read files in `/root` and send them to any server.
- **No external pages.** Web pages from other hosts can't be opened in the app, neither as the main page nor in a frame (so embeds such as YouTube won't load). Remote JavaScript that a script includes does run with the same access as the script.
- **Safe extraction.** Zips with `..` path entries are rejected, both when adding a script and in `extractzip`.
- **`INTERNET` permission.** Used for the Shizuku connection and for script requests.

> [!CAUTION]
> Scripts modify game files and can go online. Only run scripts from authors you trust, and use them at your own risk. Pratama Patcher is only the bridge. The content of a script is the responsibility of whoever made it.

## Troubleshooting

<details>
<summary><b>Rish shows "Not ready, tap"</b></summary>

Shizuku isn't running, or Pratama Patcher hasn't been allowed in Shizuku. Start Shizuku, grant the permission, then tap the status panel (or just return to the app) to re-check.

</details>

<details>
<summary><b>System shows "Not Ready"</b></summary>

The app's built-in engine failed to load. Uninstall the app and install the latest APK again from the download button above.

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

`edit` couldn't find the text to replace. Check the exact spelling, spaces and line breaks.

</details>

<details>
<summary><b>"path harus diawali /root atau /script"</b></summary>

Every path in 4script must start with `/root` or `/script`. Absolute device paths like `/storage/...` aren't accepted.

</details>

<details>
<summary><b>The app shows a crash report on launch</b></summary>

If the previous run crashed, the next launch shows the stack trace instead of the home screen. Take a screenshot of it, then reopen the app to return to normal.

</details>

## Repository contents

```
.
├── Example/               example script (config.js, control.html, src/)
├── release/               ready-to-install APK
└── img/                   icon and screenshots used in this README
```

## App info

| | |
| --- | --- |
| Package | `com.fourcrul.prapatch` |
| Version | 1.0 |
| Min Android | 5.0 (API 21) |
| Target SDK | 29 |

<br>

<div align="center">

<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/SUBSCRIBE-YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

**Made By Fourcrul**

</div>
