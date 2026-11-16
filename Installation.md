## The command

### macOS and Linux

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/Abdulkader-Safi/s-md-slides/releases/latest/download/s-md-slides-cli-installer.sh | sh
```

### Windows (PowerShell)

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/Abdulkader-Safi/s-md-slides/releases/latest/download/s-md-slides-cli-installer.ps1 | iex"
```

The installers put `s-md-slides` in `~/.cargo/bin` (`%USERPROFILE%\.cargo\bin` on Windows). Open a new terminal if the command isn't found.

### With Rust

```sh
cargo install s-md-slides-cli
```

This builds from source and needs Rust 1.95 or newer. On Linux, install fontconfig first (`sudo apt-get install libfontconfig1-dev` on Debian and Ubuntu).

### By hand

The [releases page](https://github.com/Abdulkader-Safi/s-md-slides/releases) has an archive for each platform: macOS (Apple silicon and Intel), Linux (x86_64 and ARM) and Windows. Each holds the binary, its license, the bundled fonts' license and third-party notices, with a `.sha256` checksum beside it.

### Check it works

```sh
s-md-slides --version
```

## The library

```sh
cargo add s-md-slides            # parse, edit, HTML and SVG export
cargo add s-md-slides-render     # PNG, JPEG, GIF and PDF
```

Then read [[Library: getting started|Library getting started]].
