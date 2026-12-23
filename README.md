# PdfToImageExtractor

A small command-line tool that renders every page of a PDF to a greyscale PNG on a white background, using PDFium
(through Docnet.Core) and ImageSharp.

```bash
PdfToImageExtractor file.pdf     # writes OutputImages/file_PAGE001.png, _PAGE002.png, ... beside the PDF
PdfToImageExtractor --version
```

Existing images of the same name are overwritten.

## Install

Download it from the [Releases](https://github.com/Harlock123/PDFToImageExtractor/releases) page: one download per system, a single program with everything inside (no .NET to install). It's a command-line
tool: run it from a terminal with the path to a PDF, and it saves every page as a greyscale PNG in an
`OutputImages` folder beside the PDF.

- **Windows** (`win-x64`, `win-x86`): unzip and run `PdfToImageExtractor.exe file.pdf`.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar and run `./PdfToImageExtractor file.pdf`.
  It isn't signed with an Apple developer ID, so the first time macOS blocks it ("Apple could not verify
  PdfToImageExtractor is free of malware"): choose **Done**, then open **System Settings › Privacy & Security**,
  scroll down to the note about PdfToImageExtractor and click **Allow Anyway** / **Open Anyway**, then run it again.
  If that doesn't work, clear the download mark once in Terminal, in the folder you unpacked it to:
  ```bash
  xattr -d com.apple.quarantine PdfToImageExtractor
  ```
- **Linux** (`linux-x64`, `linux-arm64`): untar and run `./PdfToImageExtractor file.pdf`.

`PdfToImageExtractor --version` prints its version.

## Building

```bash
dotnet build PdfToImageExtractor.csproj -c Release -warnaserror
dotnet publish PdfToImageExtractor.csproj -c Release -r linux-x64 -o publish   # one self-contained file
```

See [AGENTS.md](AGENTS.md) for how the code fits together.
