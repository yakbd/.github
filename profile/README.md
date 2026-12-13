<p align="center">
  <img src="../icon.png" alt="YAKBD logo" width="200">
</p>

<h1 align="center">YAKBD</h1>

<p align="center">
  <strong>Y</strong>et <strong>A</strong>nother <strong>K</strong>ey<strong>B</strong>oard <em>layout</em> <strong>D</strong>esigner<br>
  One file defines a keyboard layout. You add the targets it is built for.
</p>

<p align="center">
  <a href="https://yakbd.github.io/"><strong>Website and documentation</strong></a> ·
  <a href="https://yakbd.github.io/guide/">Install</a> ·
  <a href="https://github.com/yakbd/yakbd-cli/releases/latest">Download</a>
</p>

---

YAKBD is an open-source keyboard layout designer. A layout lives in one open file, [`.kbl.json`](https://yakbd.github.io/spec/).
The file adds the targets it is built for; each target is a translation with its own settings that reports what it
loses. YAKBD builds each added target into native, installable layouts and converts existing layouts into the file.

| target | state |
|---|---|
| Windows, macOS, Linux, ChromeOS, Android, iOS, Keyman | today |
| programmable keyboards: QMK `keymap.json`, VIA and Vial saved layouts; Kanata | today |
| `.dof` and akl.gg layout files (read and written) | today |

| repository | what it is |
|---|---|
| [`yakbd-cli`](https://github.com/yakbd/yakbd-cli) | `yakbd`, the command-line tool that converts and builds layouts |
| [`yakbd-gui`](https://github.com/yakbd/yakbd-gui) | the YAKBD Editor, a desktop editor for Windows, macOS and Linux |
| [`kbl-spec`](https://github.com/yakbd/kbl-spec) | the `.kbl.json` format, its JSON Schema and checker |
| [`yakbd.github.io`](https://github.com/yakbd/yakbd.github.io) | the website |

Free and open source (MIT-0). [Contributing](https://yakbd.github.io/contributing).
