# AGENTS.md

Notes for anyone, human or AI agent, changing this code. README.md is for users (install, run); this file says how
the code fits together and how to build and change it.

## What this is

A small .NET 9 console tool that renders every page of a PDF to a greyscale PNG on a white background. It uses
Docnet.Core (PDFium) to render and SixLabors.ImageSharp to process and save. Everything is in `Program.cs`.

## Commands

```bash
dotnet build PdfToImageExtractor.csproj -c Release -warnaserror   # net9.0; CI uses the 10.0.401 SDK
dotnet run -- "SampleFiles/COB TEST_PROF (1).pdf"   # one argument: the PDF to convert
dotnet run -- --version                             # prints "PdfToImageExtractor <version>"
dotnet publish PdfToImageExtractor.csproj -c Release -r linux-x64 -o publish   # one self-contained file
```

- Output goes to an `OutputImages` folder beside the input PDF, one file per page, named
  `<pdf name>_PAGE001.png`, `_PAGE002.png` and so on. Existing files are overwritten.
- There are no tests. `.github/workflows/build.yml` builds with warnings as errors, renders the sample PDF, publishes
  one single file per platform (win-x64, win-x86, linux-x64, linux-arm64, osx-x64, osx-arm64: the ones Docnet ships
  PDFium for), checks PDFium is packed inside (`tools/check_single_file.py`) and the .exe has its icon
  (`tools/check_exe_icon.py`), and runs the linux-x64 and osx-arm64 builds on the sample. Pushes to main refresh
  the `latest` pre-release; a `v*` tag makes a release whose notes start with `packaging/release-install.md`.
- The version is set in one place, `<Version>` in the project file; tag releases `v<that>`.

## Layout

- `Program.cs`: argument check, then for each page:
  - render at the `PageDimensions(1080, 1920)` bounds;
  - swap the BGRA bytes Docnet returns into RGBA;
  - apply `Grayscale()`;
  - flatten onto white and save as PNG.
- `Assets/`: the icon (see below).
- `SampleFiles/`: two sample PDFs to try it on, and a Word document of example output images.

## Rules that keep it working

- **Pixel order.** Docnet's `GetImage()` returns BGRA; ImageSharp is loaded as `Rgba32`. Keep the swap if either
  side changes.
- **Flatten onto white.** PDFium leaves the page background transparent, so drawing onto a white image is what makes
  the PNGs readable. A commented-out `BinaryThreshold` line is there for black-and-white output.
- **Unused package.** `PDFium.NET` is referenced but not used; Docnet.Core brings its own PDFium native libraries.
- **The icon.** `Assets/AppIcon.svg` (and `AppIcon-small.svg` for 24 px and under) is the source; run
  `Assets/make-icons.sh` after changing either and commit the `.ico`, `.png` and `.icns` it writes. The `.ico` is
  embedded in the Windows .exe through `<ApplicationIcon>`. It shows a PDF page turning into a grey picture: keep
  it saying what the tool does. It's a console program, so there is no window, app bundle or desktop entry.
- **One self-extracting file.** The publish settings are in the project file (self-contained, single file,
  native libraries and all content packed inside). CI fails if anything sits beside the program. Not native AOT
  or trimmed.
- **ImageSharp stays on 3.1.x.** 3.2.0 and later refuse to build without a Six Labors licence key. The project
  suppresses six ImageSharp advisories (fixed only in 3.2.0) that are about decoding, TIFF, ICC profiles and
  HistogramEqualization, none of which this tool uses. Look at them again before adding any of those.
- **Sample files are real-looking health claims.** The PDFs and the Word document in `SampleFiles/` hold claim
  data (dates of birth, diagnosis codes, provider and claim numbers). Never put them in a release; don't add more.
