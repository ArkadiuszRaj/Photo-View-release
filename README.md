<p align="center">
  <img src="photo-viewer.svg" width="112" alt="Photo View">
</p>

<h1 align="center">Photo View</h1>

<p align="center">Lightroom catalogs: the photos, their previews, develop settings, history and export</p>

Viewer and developer of photo catalogs (`.lrcat`) for Linux and Windows: the photos
by folder, collection, keyword, camera and lens, the catalog's own previews, EXIF, and the
develop settings ("recipes") with their history and snapshots; the photos developed by
ciq-worker with the settings edited in a Develop panel, saved into the
catalog, exported for the screen or for print; photo files added to the catalog. React +
TypeScript in the
browser, a small Node.js server (fastify) on localhost reading the catalog with the
SQLite built into Node.js, packaged as a `.deb`, an AppImage and a Windows installer and
zip, each with a bundled Node.js, the same way as CAD View.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/Photo-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `photo-viewer-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu; "Open with" of `.lrcat`. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `photo-viewer-<version>-win64.zip` | unzip anywhere, run `photo-viewer.exe` |
| Debian, Ubuntu | `photo-viewer_<version>_amd64.deb` | `sudo apt install ./photo-viewer_<version>_amd64.deb`; the menu entry, `photo-viewer` on the command line |
| any Linux | `photo-viewer-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `photo-viewer-<version>-macos-arm64.zip` | Photo View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The manual as PDF:
[Photo-View-manual.pdf](https://github.com/ArkadiuszRaj/Photo-View-release/releases/latest/download/Photo-View-manual.pdf),
[Photo-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/Photo-View-release/releases/latest/download/Photo-View-podrecznik.pdf).

## Updates

Photo View looks for a newer release by itself and offers it at the bottom right: **Upgrade** fetches it, checks it against the SHA-256 of the release and installs it, **Start the new version** opens the same files in it. **Later** and **Skip this version** keep it as it is. The server fetches it, not the browser (it is not in the browser's downloads). On Windows the installer can replace the files only once the application is closed, so right after the fetch it closes (its other windows too, asked if open), runs `setup.exe /S` and opens the new version; its steps in `%LOCALAPPDATA%\photo-viewer\photo-viewer-upgrade.log`.

## Running it

```sh
photo-viewer catalog.lrcat          # opens the browser on the catalog
photo-viewer --app catalog.lrcat    # in a window of its own (Edge, Chrome, Chromium; else the browser)
photo-viewer                        # opens the browser; catalogs are opened from the page
photo-viewer catalog.lrcat --no-open   # only the server: open the printed address yourself
```

## Using it

The window and every command: the manual, docs/manual.md (Polish:
docs/podrecznik.md), also in the program (Help › Manual, F1). The window
speaks English or Polish (View › Language; at first the browser's language). It is laid out by the interface manifest of the family (View-Shell's `docs/manifest-interfejsu.md`, 2.1):

![Photo View: the Library](img/window.png)

- the **menu bar**: File, Edit, View, Help; every command in a menu with its key, a greyed one
  with its reason; the **toolbar** under it: open, save · undo, redo · zoom in, zoom out, fit, 1:1,
  turn left, turn right · **Grid | Loupe | Develop** · previous, next · before, before and after ·
  export · find; what does not fit a narrow window in **»**
- **File › Open…** (Ctrl+O): the folders of the computer the server runs on, the mounted disks
  and shares; **File › Open Recent** and the start screen: the recent catalogs
- the **rail** at the right with one panel open: **Catalog** (Folders: the root folders with their
  folder tree and the number of photos; Collections with their sets, a smart collection showing its
  rules, the catalog does not list its photos; Keywords; Cameras; Lenses; a filter over the tree),
  **Info**, **Settings**, **History**, **Adjust**, **View**, **Help** (the manual)
- the row of the filters over the grid: search (file name, folder, virtual copy name; Ctrl+F),
  rating, flag, colour label, developed or not, sort (capture time, name, rating, folder, added)
- the grid: the catalog's previews, turned as the photo is (`orientation`); where the catalog has
  none (deleted to save space), previews made from the original: the JPEGs raw files carry
  (DNG, NEF, CR2, ARW, SRW, RAF, X3F, the thumbnail of a PSD, a frame of an AVI/MOV), the EXIF
  thumbnail or the file of a JPEG; made smaller by ciq-worker when it is installed (`$CIQ`,
  `/opt/ciq/bin`, PATH; it also makes those of the TIFFs), kept in `~/.cache/photo-viewer/previews`; ✎ marks a
  developed photo (more than one state of the settings in its history), ⧉ a virtual copy;
  the arrow keys, Home/End, PageUp/PageDown move, Enter or a double click opens the loupe
  (← → the next ones, Esc or G back); + and - the size of the thumbnails
- the loupe and Develop: the photo zoomed (+, -, the wheel, two fingers), fitted (F), at 1:1 (Z, a
  double click or a double tap), turned a quarter left or right ([, ]) on the screen only; a finger
  swiped sideways is the next photo. The **filmstrip** at the bottom (a click selects, ← → step
  through it); **Tab** puts the panel away and back, **Shift+Tab** the filmstrip too
- **Info** (I): the file (and whether it is here), capture time, size, rating, flag, label, EXIF
  (camera, lens, shutter, aperture, ISO, focal length, GPS), IPTC, keywords, collections, virtual
  copies; **Settings**: the stored settings by the panels of the Develop module (Basic, Tone Curve,
  HSL / Color, Color Grading, Detail, Lens Corrections, Transform, Effects, Calibration, Crop, Masks
  and Local Adjustments, Other), **changed** (since the import, the value before shown struck
  through) or **all**; point curves drawn; masks and brushes as a tree (the dabs of a brush
  counted, not listed); copy or save as JSON
- **Develop** (D): the photo developed by ciq-worker from its original with the settings of the
  **Adjust** panel, made again a moment after each change (a quick preview, made smaller first);
  **View › After**, **Before** (`\`) and **Before and after** side by side (Y), the "before" being
  the stored settings developed the same way or the catalog's own preview (rendered by the program
  that made it; chosen in the View panel); without ciq-worker the catalog's preview is shown. The
  **History** panel: the steps and snapshots (**edit from here** takes the settings of a step up into
  Develop). The **Adjust** panel: the **histogram** (red, green, blue; the clipping marks at its
  corners), then the panels — Basic (White Balance, Tone, Presence), Tone Curve, HSL (Hue,
  Saturation, Luminance), Black & White, Detail, Lens Corrections, Effects, Crop — each opened or
  closed (**solo**, or Alt+click: that one alone), with a **switch** (the preview without it, the
  settings stay), the number of its settings changed and a ↺ back to the stored ones. A slider:
  the name and the value on one line (type over the value), the track under them; a double click
  on the name goes back to the stored value, on the track to the default; focused, it follows the
  mouse wheel and the arrow keys (Shift: ten steps). **Edit › Undo** (Ctrl+Z) and **Redo**
  (Ctrl+Shift+Z) (a slider dragged is one step), **Edit › Reset the settings**, **File › Export…**
  and **File › Save** (Ctrl+S: into the catalog, a history step "Photo View: Exposure, …", a backup
  of the catalog made first); the **ciq-worker** panel says what it does with every setting (done,
  approximated, left out) and gives its command line to copy
- by touch as by a mouse: targets of 44 px, a finger held on a button shows its tooltip, the panel
  over the photos in a window narrower than 900 px
- the **Tone Curve** panel: the **point curve** as a graph (the histogram behind it): drag the
  points, click the curve to add one, drag one out of the graph or double click it to remove it,
  the arrow keys move the selected one (Shift: ten), Delete removes it; one curve for RGB and one
  per channel (R, G, B; PV2012), the presets Linear, Medium Contrast and Strong Contrast; the
  **parametric curve**: Highlights, Lights, Darks and Shadows as sliders or dragged up and down in
  their regions of the graph, the splits between the regions dragged under it (a double click: back
  to 25 / 50 / 75). The curves are drawn with the monotone cubic spline through the points that
  ciq-worker's `curve` uses (as the point curve of Camera Raw behaves), so the preview matches the graph
- **File › Export…**: the photo developed at full size, for the screen (longer side in px) or for
  a print (cm at a DPI, written into the file), JPEG with a quality or TIFF 8/16 bit,
  sRGB, Adobe RGB, Display P3 or (TIFF 16 bit) ProPhoto RGB (its ICC profile embedded; JPEG 4:4:4 if chosen), output sharpening for screen, matte or
  glossy paper; into a folder, a new name when the file is there
- **File › Add photos…**: the photo files of a folder (and its subfolders) that are not in the catalog
  yet, added in place (the files stay where they are): under the root folder of the catalog
  that holds them here (the path written as the catalog has it, e.g. `/Volumes/FOTO/2023/`),
  else a new root folder; with their EXIF (camera, lens, exposure, date, orientation), the
  default develop settings of similar photos of the catalog and an import step
- **History** (H): the steps, the newest first, with their date and value; a step shows
  what it changed (or the whole settings at that step), a snapshot what changed since it
- the root folders keep the paths of the computer the catalog was made on
  (`/Volumes/TESTY/premium/` of a Mac). The same disk or share is found here by the end
  of the path under `/media`, `/mnt`, `/run/media/<user>`, the home folder or the drive
  letters (`/media/opty/testy/premium/`); else **locate…** next to the path of a photo
  sets it by hand (kept in `~/.local/share/photo-viewer/roots.json`, Windows
  `%APPDATA%\photo-viewer\roots.json`). With the file found, the loupe shows a JPEG, PNG,
  GIF or WebP original when the catalog has no preview of it.

## The family's shared code

The shared code of the window (`src/view-shell/shell/`) and of the update
(`src/view-shell/upgrade/`) is the git submodule `src/view-shell` (the View-Shell repository)
and is not changed here: fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`; its `*.test.ts` run with `npm test`);
after a clone `git submodule update --init` (make does it). The interface manifest is there
too, `src/view-shell/docs/manifest-interfejsu.md`.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (Node.js, fastify, React; ciq-worker's OpenCV, giflib,
nlohmann/json and LibRaw, used under the CDDL-1.0): its THIRD-PARTY-NOTICES.

