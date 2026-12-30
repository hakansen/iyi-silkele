<img src="assets/silkele.svg" width="96" alt="">

# Silkele

**English** · [Türkçe](README.tr.md)

A Windows program that finds the `node_modules`, `target`, `bin` and similar folders of old projects and moves them to the Recycle Bin. It draws how much space there is to gain while it scans. The name is Turkish for "shake it off". Written in [iyi](https://iyi.dev) with [kilim](https://github.com/Tuntii/kilim). The window is in English, or in Turkish where Windows itself is in Turkish.

![Silkele with sample projects](docs/main.jpg)

## Download

`Silkele.exe` is on the [Releases](https://github.com/hakansen/iyi-silkele/releases/latest) page, for 64-bit Windows 10 and 11. There is no installer. It is not code-signed, so SmartScreen may warn you the first time: **More info > Run anyway**. `SHA256SUMS.txt` beside it is for checking the download.

## Use

- **Choose a folder or drive** picks a folder or a drive. Folders below it are looked through too.
- The panel on the right draws what was read, what can go and what the disk's free space becomes, while the scan runs.
- Tick what should go and press **Move selected**. It asks first. Ticked rows that a filter or the search hides are not moved. While they go, a strip below the list shows which folder is on its way to the bin and how many there are.
- **Old (3+ months)** shows projects unchanged for three months, **Over 1 GB** folders over 1 GB.
- Right-click a row to open the folder, copy its path or always leave that project alone.
- **Make a report** saves the result as one web page with links to the folders.
- While it scans, the status bar shows the folder being read. The info button (i) tells about the program, its developer and what it is made with.
- The space is free once you empty the Recycle Bin.
- Ctrl+O picks a folder, Ctrl+F goes to the search, F5 scans again. In the list the arrows move, Space ticks and Enter opens the folder.

## What it finds

| Kind | Folder | Looks for beside it |
| --- | --- | --- |
| Node.js | `node_modules`, `.next` | `package.json` |
| Rust | `target` | `Cargo.toml` |
| Maven | `target` | `pom.xml` |
| Gradle | `build`, `.gradle` | `build.gradle` or `build.gradle.kts` |
| .NET | `bin`, `obj` | a project file and `obj\project.assets.json` |
| Python | `.venv`, `venv` | `requirements.txt` or `pyproject.toml` |

Without those files a folder is not listed. They are checked again right before a move.

## Build

Windows 10 or 11, iyi 0.22.0 and the Visual C++ build tools.

```powershell
iyi build --release silkele.iyi -o Silkele.exe
.\Silkele.exe D:\projects
```

Tests: `iyi test test`. One of them moves a small folder of its own to the Recycle Bin.

## Limits

- Files you put in `bin` or `target` yourself go with the folder. You can restore them until the bin is emptied.
- Network and USB drives have no bin, so folders there are listed but not moved.
- Windows, Program Files, AppData and folders starting with a dot are passed over and not counted. Junctions are not followed.
- The size is the sum of the file sizes. Files shared by tools like pnpm are counted too, so less space may be freed.
- Projects left alone are kept in `%LOCALAPPDATA%\Silkele\atlananlar.txt` (Turkish for "skipped").

## Developer

[hakan.sen.com.tr](https://hakan.sen.com.tr) · [github.com/hakansen](https://github.com/hakansen)

## License

[MIT](LICENSE). Parts by others are in [THIRD-PARTY.txt](THIRD-PARTY.txt).
