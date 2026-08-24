---
name: import-rom
description: Inspect a downloaded ROM or disc-image archive for malware, file it under the matching system folder in the ROM library, and delete the original download. Use when a game archive has been downloaded and needs vetting, filing, and cleanup.
---

# Import a downloaded ROM

## Purpose

Take a downloaded game archive, confirm it carries nothing executable, extract it into the right system folder of the ROM library, and remove the original download once the copy is verified.

## When to use

Use when someone reports downloading a ROM, disc image, or game archive and wants it checked and filed. Typical phrasing is "I downloaded a game, put it in the right place."

## Prerequisites

The inspection steps below assume macOS. `file` and `unzip` exist everywhere, but two commands do not:

- `tar -tvf` reads 7z and zip because macOS ships bsdtar. GNU tar cannot. On Linux use `7z l` from p7zip.
- `mdls -name kMDItemWhereFroms` reads download provenance from Spotlight and is macOS only. Elsewhere, check the browser download history or skip the provenance step and note that it was skipped.

## Required context

Read the library root from the emulator configs rather than assuming a path. These are the macOS locations:

- Dolphin: `~/Library/Application Support/Dolphin/Config/Dolphin.ini`, key `ISOPath0`
- RetroArch: `~/Library/Application Support/RetroArch/retroarch.cfg`, key `rgui_browser_directory`

On Linux, RetroArch keeps the same key in `~/.config/retroarch/retroarch.cfg`. Both point inside a library laid out as `<root>/ROMs/<SYSTEM>/`. If neither config resolves, ask for the library root instead of guessing.

The library usually sits on an external volume. Confirm it is mounted before writing anything.

## Workflow

1. Locate the archive. Use the newest item in `~/Downloads` unless a path is given. Show the candidate before acting on it.

2. Inspect without extracting. Extracting an unvetted archive is the risk this step guards against. List only.
   - `file <archive>` for the real type, which may disagree with the extension
   - `.zip`: `unzip -l <archive>`
   - `.7z`: `tar -tvf <archive>`. macOS bsdtar reads 7z and zip natively, so p7zip is not needed
   - `mdls -name kMDItemWhereFroms <archive>` for the download origin

3. Apply the reject rules below. On any hit, stop. Do not extract and do not delete. Report what was found.

4. Map the ROM extension to its system folder.

5. Confirm the volume is mounted and the destination folder exists.

6. Extract only the ROM member, not the whole archive. Archives commonly carry a site advertisement text file that does not belong in the library.

7. Confirm the extracted file is at the destination. Check its byte size against the size the listing reported.

8. Delete the original download only after step 7 passes.

9. Report.

## Parsing the listing

ROM filenames carry spaces, commas, and parentheses, so naive field-splitting mangles them. In `tar -tvf` output the byte size is field 5 and the filename starts at field 9 and runs to end of line:

```
-rw-r--r--  0 0      0   134217728  1 jan  2024 Example Game, The - Subtitle (USA, Canada).nds
                        ^ size                  ^ name starts here, spaces and all
```

Quote every path in every command. An unquoted path splits on its first space, which turns a verification into a false pass and can point a deletion at the wrong target.

## Reject rules

Stop on any of these:

- Executables or scripts: `.exe` `.app` `.dmg` `.msi` `.pkg` `.scr` `.bat` `.cmd` `.com` `.sh` `.jar` `.vbs` `.ps1`
- Double extension where the final one is not a ROM extension, such as `.gba.exe`
- An archive nested inside the archive
- `file` output disagreeing with the extension, such as a `.zip` reporting as an executable
- ROM size far outside the ranges below
- More files than one ROM plus an optional readme

## Extension to folder

| Extension | Folder |
|---|---|
| `.gb` | `GB` |
| `.gbc` | `GBC` |
| `.gba` | `GBA` |
| `.nds` `.dsi` `.ids` | `NDS` |
| `.3ds` `.cia` | `3DS` |
| `.rvz` `.iso` `.ciso` `.gcm` `.gcz` `.wia` | `GC` |

`.nkit.iso` is a trap. It ends in `.iso` so it looks supported, but Dolphin has no NKit decoder and cannot read it. Flag it and recommend re-downloading as `.rvz`.

## Size sanity

| System | Expected range |
|---|---|
| GB / GBC | 32 KiB to 8 MiB |
| GBA | 4 to 32 MiB |
| NDS | 8 to 512 MiB |
| GameCube | up to 1.36 GiB raw, less for compressed formats |

Cartridge ROMs are mask-ROM dumps, so a size landing exactly on a power of two suggests a clean dump. Something with a payload appended usually misses. Treat it as a signal, not proof. Compressed disc images like RVZ never land on one.

## Deletion rule

The download is the only copy until you verify the extraction. Never delete before step 7 passes. If the check fails, keep the original and report why.

## Expected output

A short report covering:

- What the archive contained, with byte sizes
- The security verdict and the evidence behind it
- Where the ROM now lives
- Confirmation the original was deleted, or why it was kept

## Completion criteria

- You listed the archive and never extracted it before reaching a verdict
- Any reject-rule hit stopped the workflow
- The ROM sits in the correct system folder at the size the listing reported
- You deleted the original only after checking that size
- The report names the verdict and the destination
