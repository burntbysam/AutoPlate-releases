# AutoPlate

AutoPlate turns the PDF print of a rating plate drawing into PNG "flats",
one per plate in the drawing's chart, ready for the laser engraver. Each
flat is named after its part number, and its equipment tag box is filled
from the chart.

This page holds the download and how to use it. Nothing else is published
here.

## Download

**[AutoPlate.exe](https://github.com/burntbysam/AutoPlate-releases/releases/download/windows-latest-build/AutoPlate.exe)**
(Windows, one file). The [release page](https://github.com/burntbysam/AutoPlate-releases/releases/tag/windows-latest-build)
lists its version, size and SHA-256.

There is nothing to install and no admin rights are needed. Put the file
anywhere and run it.

The first time, Windows shows "Windows protected your PC", because the file
is not code-signed. Click **More info**, then **Run anyway**.

## Making flats

1. Open AutoPlate.exe. You can also drop a PDF onto its icon.
2. Drop the PDF prints into the list, or use **Add PDFs...**.
3. Choose an output folder with **Browse...**. It is remembered.
4. Press **Make flats**.
5. Check every flat before it is engraved. Select a flat's row: the top
   picture shows that flat's chart row cut from the print, over the tag box
   on the flat. The whole flat is shown below it. The tag on the flat must
   be the tag in the chart row.

Each print gets a new folder inside the output folder, named
`<print name> FLATS`. The print name stops before "SHT" and anything after
it, so `T9000 REV 3 SHT 1 OF 1.pdf` gives `T9000 REV 3 FLATS`.
Nothing is ever overwritten: running the same print again, or another sheet
of the same drawing, makes `... FLATS (2)`. The folder holds:

- one PNG per flat, named after its part number. Black where engraved,
  clear elsewhere. The image is the plate, edge to edge, at its full size
  (the size is stored in the file), with no border to delete;
- `preview/`: the same flats on white, smaller, for looking at;
- `check/`: the check pictures from step 5;
- a copy of the PDF the flats came from, under its own name;
- `report.md`: what was read from the print, every warning, and the tag
  each flat got and where it came from (`report.json` holds the same for
  programs).

## When a print is not converted

AutoPlate stops on a print rather than guess. The print's row reads
**STOPPED** with the reason; select the row to see the details. The same is
written to `report.md` in that print's folder. One print that stops never
stops the others.

A warning means the flats were made but something deserves a look. Warnings
are shown on their row and listed again when the run ends.

## Updates

When AutoPlate starts it checks this page for a newer version and offers
**Update now**. A download replaces the program only after its checksum
matches and it passes its own self-test; otherwise the program you have is
kept. **Help > Check for updates** checks at any time, and **Help > About**
shows the version and build.

## If something goes wrong

- Every run is logged in the folder `AutoPlate Logs` in your user folder.
- `AutoPlate.exe --selftest` converts a made-up print carried inside the
  program and checks the result, pixel for pixel. It writes what it found
  to `AutoPlate selftest.txt` in the Windows temp folder.
- Settings are kept in `%APPDATA%\AutoPlate\config.json`.

## Third-party software

AutoPlate.exe carries the open-source software below. The licence texts are
in the [licenses](licenses) folder.

- [Poppler](https://poppler.freedesktop.org) 24.02.0, which draws the flats,
  under the GNU General Public License (GPL-2.0, GPL-3.0). The Windows build
  used is
  [poppler-windows 24.02.0-0](https://github.com/oschwartz10612/poppler-windows/releases/tag/v24.02.0-0),
  which also carries the libraries Poppler uses (FreeType, libpng, zlib,
  LittleCMS, OpenJPEG, libtiff and others), each under its own licence.
  Poppler's source is at <https://poppler.freedesktop.org/poppler-24.02.0.tar.xz>;
  the build's sources are listed on its release page.
- [Qt for Python (PySide6)](https://doc.qt.io/qtforpython/) 6.12.1 and the Qt
  libraries, under the GNU Lesser General Public License v3 (LGPL-3.0). Their
  source is at <https://code.qt.io>.
- [Python](https://www.python.org) 3.11 (PSF licence, `Python.txt`),
  [Pillow](https://python-pillow.org) 13.0.0 (MIT-CMU, `Pillow.txt`) and
  [pypdf](https://github.com/py-pdf/pypdf) 7.3.0 (BSD, `pypdf.txt`).
