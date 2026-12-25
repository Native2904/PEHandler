# PEHandler

**See what is inside an EXE or DLL, right in the preview pane of Windows Explorer.**

<img width="1920" height="1047" alt="2026-12-25_171119" src="https://github.com/user-attachments/assets/6cf98aa9-88ea-461c-9af2-08b102016c6a" />


Select a program file and PEHandler shows how it is built: architecture, security features, sections, imports, exports, version, manifest, .NET data, hashes and the digital signature. No window to open, nothing to start.

A program file is like a sealed parcel. PEHandler reads the label, the customs form and the seal. It never opens the parcel: the file is only read, never loaded or run.

## Why PEHandler?

- Instant access to PE file information in the preview pane.
- No separate application to launch.
- No administrator rights required.
- No additional runtime or framework required.
- No internet connection or uploads.
- Does not execute or modify the inspected file.
- Clean uninstall.

## Where it works

PEHandler is a standard Windows preview handler, so it works in programs that support those. It was tested on Windows 11 with:

| Program | Notes |
|---|---|
| Windows Explorer | Preview pane, <kbd>Alt</kbd>+<kbd>P</kbd> |
| Everything 1.5 | Preview pane |
| XYplorer | Preview panel and floating preview |

The package contains two DLLs: `PEHandler.dll` for 64-bit programs and `PEHandler32.dll` for 32-bit programs. `Install.cmd` registers both.

## What it shows

Tabs without content are left out.

| Tab | Content |
|---|---|
| **Overview** | Kind of file, architecture, build date, entry point, entropy, appended data; security features (ASLR, DEP, Control Flow Guard, SafeSEH, stack cookies, CET, requested admin rights); MD5, SHA-1, SHA-256, Imphash, Authentihash; signature status; hints about packers, installers and unusual structure |
| **Headers** | DOS, COFF and optional header, data directories, relocations, load configuration, TLS, debug directory, Rich header |
| **Sections** | A bar that shows how the file is laid out; addresses, sizes, access rights and entropy |
| **Imports** | Functions grouped by DLL, including delay-loaded ones |
| **Exports** | Ordinals, names and forwarders |
| **Resources** | Types, count and size |
| **Icons** | Every icon as a picture, with its sizes and colour depth |
| **Version** | Version information of the file |
| **Manifest** | Summary and the full XML |
| **.NET** | Runtime, target framework, platform, assembly, references |
| **Signature** | Result, signer, timestamp and every certificate in the chain |

A hint is a fact worth a look, not a verdict. Many harmless installers are packed and have high entropy.

### Keys

| Key | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Find in all tabs; every tab shows its number of hits, <kbd>Esc</kbd> closes the search |
| <kbd>Ctrl</kbd>+mouse wheel, <kbd>Ctrl</kbd>+<kbd>+</kbd> / <kbd>-</kbd> | Larger or smaller text, <kbd>Ctrl</kbd>+<kbd>0</kbd> for the default size |
| Click on a heading, <kbd>←</kbd> / <kbd>→</kbd> | Collapse or expand the group |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Copy the selected rows |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | Select all rows |
| <kbd>Ctrl</kbd>+<kbd>Tab</kbd>, <kbd>Ctrl</kbd>+<kbd>PgUp</kbd> / <kbd>PgDn</kbd> | Switch tabs |
| Click on a column header | Sort sections, imports, exports or resources |

Searching, text size and collapsing all groups are also in the context menu (right click). The colours follow the host program or the light and dark setting of Windows.

### File types

`.exe` `.dll` `.sys` `.ocx` `.cpl` `.scr` `.drv` `.efi` `.mui` `.ax` `.acm` `.ime` `.tlb` `.winmd` `.pyd` `.node` `.msstyles` and Total Commander plugins (`.wlx` `.wfx` `.wcx` `.wdx`, each also with `64`).

## What it does on your computer

- **No network.** Hashes and signatures are computed locally. Nothing is uploaded or looked up.
- **No administrator rights.** All registry entries are in `HKEY_CURRENT_USER`: the handler itself, its entry in the list of preview handlers and one entry per file type under `SystemFileAssociations`. What happens when you double-click a file is not changed.
- **No log, one setting.** Only if you change the text size, it is saved in `AppData\LocalLow\PEHandler\PEHandler.ini`.
- **One temporary copy.** Explorer and Everything hand over the content of a file without its path, but Windows needs a real file to check a signature. If the file carries a signature or a Windows catalog lists it, PEHandler writes a copy to `AppData\LocalLow\PEHandler\tmp`, checks it and deletes it at once. The copy is as large as the file; if less than 1 GB would stay free on the disk, the signature is not checked.
- **Clean removal.** `Uninstall.cmd` removes the registry entries and that folder.

The DLLs use only parts of Windows itself, with no framework and no runtime to install. They have no digital signature, because a certificate costs money every year. If you prefer not to trust a finished file, build it yourself, see below.

## Installation

1. Download the ZIP. Before you unpack it, right-click it, choose **Properties**, tick **Unblock** and confirm. Windows otherwise marks every unpacked file as "from the internet".
2. Unpack it to a folder where it can stay. Windows loads the DLLs from there.
3. Run `Install.cmd`. It needs no administrator rights.
4. Close and reopen Explorer windows that were already open.

**Moved the folder?** Run `Install.cmd` again from the new place.

**Uninstall:** run `Uninstall.cmd`, then delete the folder. If Windows says that a DLL is still in use, close the program that shows previews and try again.

## Limits

- Certificate revocation is not checked, because that would need the network.
- Hashes, entropy and signature need the whole file. For very large files they appear some seconds after the rest.
- 16-bit and DOS programs are recognised but not analysed.

## Problems

**"The file you are attempting to preview could harm your computer":** Windows blocks previews of files from the internet. This applies to every preview handler. If you trust the file, open its **Properties** and tick **Unblock**.

## Building

You need [MinGW-w64](https://www.mingw-w64.org/) and nothing else.

- Windows: `build.bat` builds both. It looks for the compilers in `C:\mingw64\bin` (64-bit) and `C:\mingw64\mingw32\bin` (32-bit), then on the `PATH`. Other folders can be set at the top of the file.
- Linux: `sh build.sh` builds both.

With `debug` as argument the DLL also writes a log to `AppData\LocalLow\PEHandler\PEHandler.log`. Please attach it when you report a problem.

| File | Task |
|---|---|
| `pe.cpp`, `pe.h` | Reads the PE format; plain C++ without Windows functions |
| `sign.cpp`, `sign.h` | Hashes and signature check |
| `source.cpp`, `source.h` | Reads files and streams piece by piece |
| `pehandler.cpp` | Preview handler, display and registration |
| `ordnames.h` | Function names for ordinals, needed for the Imphash |

## Contributing

Bug reports, ideas and pull requests are welcome. For a file that is shown wrongly, please say which file it is and where it can be obtained, and do not attach malware. PEHandler is meant to inform only, so it should stay offline and never change a file.

## License

[MIT](LICENSE). You may use, change and share PEHandler, also commercially, as long as the copyright notice stays with it. Parts of other projects are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Version 1.1.0 · MIT License · B.D. ([Native2904](https://github.com/Native2904))
