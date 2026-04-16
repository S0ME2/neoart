# neoart

Turn an image into a custom **Neofetch** logo from the terminal.

`neoart` is a small CLI that takes an image, renders ANSI-colored ASCII, converts it into a Neofetch-compatible `case` block, and can install that block directly into `/usr/bin/neofetch`.

It is built for the workflow Neofetch users actually want:

1. pick an image
2. tune the ASCII rendering
3. generate a Neofetch block
4. install it
5. restore the original file later if needed

---

## Features

* single terminal executable
* generate a full Neofetch `case` block from an image
* install custom logos directly into `/usr/bin/neofetch`
* automatic backup before install
* restore command for rolling back changes
* backup directory stored in **project root** as `./.backup`
* custom block is inserted **before `FreeMiNT`**
* bundled renderer, so users do not need to install it separately

---

## Supported platform

Current build target:

* **Linux x86_64**

This repository currently ships a Linux x86_64 executable.
Support for Windows, macOS, and other Linux architectures would require separate builds.

---

## Project structure

```text
neoart/
├── dist/
│   └── neoart
├── examples/
│   └── example.png
└── README.md
```

---

## Quick start

Make the executable runnable:

```bash
chmod +x ./dist/neoart
```

Check that the bundled renderer is available:

```bash
./dist/neoart doctor
```

Generate a Neofetch block:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -c -W 80 > mylogo.case.txt
```

Install it into `/usr/bin/neofetch`:

```bash
sudo ./dist/neoart install ./examples/example.png --name MyLogo --color -c -W 80
```

Restore the previous Neofetch file from backup:

```bash
sudo ./dist/neoart restore
```

---

## Commands

### `doctor`

Checks that `neoart` can access its bundled renderer and reports diagnostic information.

```bash
./dist/neoart doctor
```

---

### `generate`

Generates a full Neofetch `case` block and prints it to stdout.

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -c -W 80 > mylogo.case.txt
```

Use `generate` when you want to inspect the result before modifying Neofetch.

---

### `install`

Generates the block, backs up the current `/usr/bin/neofetch`, and inserts the new custom case before `FreeMiNT`.

```bash
sudo ./dist/neoart install ./examples/example.png --name MyLogo --color -c -W 80
```

Backups are stored in:

```text
./.backup
```

---

### `restore`

Restores `/usr/bin/neofetch` from the most recent available backup.

```bash
sudo ./dist/neoart restore
```

---

## Rendering options

`neoart` forwards rendering flags to its bundled ASCII renderer, so you can control how the image is transformed before the Neofetch block is generated.

### Common flags

#### Color

Use original image colors:

```bash
--color
```

Short form:

```bash
-C
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -c -W 80
```

---

#### Complex character set

Use a wider range of characters for more detail:

```bash
--complex
```

Short form:

```bash
-c
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -c -W 80
```

---

#### Width

Set output width. Height is derived automatically:

```bash
--width 80
```

Short form:

```bash
-W 80
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -c -W 80
```

---

#### Height

Set output height. Width is derived automatically:

```bash
--height 40
```

Short form:

```bash
-H 40
```

---

#### Exact dimensions

Set both width and height explicitly:

```bash
--dimensions 80,40
```

Short form:

```bash
-d 80,40
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -c -d 80,40
```

---

#### Negative

Invert the output:

```bash
--negative
```

Short form:

```bash
-n
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -n -c -W 80
```

---

#### Grayscale

Use grayscale rendering:

```bash
--grayscale
```

Short form:

```bash
-g
```

---

#### Braille

Use braille characters instead of standard ASCII:

```bash
--braille
```

Short form:

```bash
-b
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -b -W 100
```

---

#### Dither

Apply dithering, mainly useful with braille mode:

```bash
--dither
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -b --dither -W 100
```

---

#### Threshold

Set threshold for braille conversion:

```bash
--threshold 170
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -b --threshold 170 -W 100
```

---

#### Custom character map

Supply your own character ramp:

```bash
--map " .-=+#@"
```

Short form:

```bash
-m " .-=+#@"
```

Example:

```bash
./dist/neoart generate ./examples/example.png --name MyLogo --color -m " .-=+#@" -W 80
```

---

#### Horizontal flip

Flip the image horizontally:

```bash
--flipX
```

Short form:

```bash
-x
```

---

#### Vertical flip

Flip the image vertically:

```bash
--flipY
```

Short form:

```bash
-y
```

---

#### Full width

Use the largest dimensions that fill terminal width:

```bash
--full
```

Short form:

```bash
-f
```

---

## Examples

### Basic colorful output

```bash
./dist/neoart generate ./examples/example.png --name example --color -c -W 80 > example.case.txt
```

### Fixed width and height

```bash
./dist/neoart generate ./examples/example.png --name example --color -c -d 80,40 > example.case.txt
```

### Braille with dithering

```bash
./dist/neoart generate ./examples/example.png --name example --color -b --dither --threshold 170 -W 100 > example.case.txt
```

### Negative output

```bash
./dist/neoart generate ./examples/example.png --name example --color -n -c -W 80 > example.case.txt
```

### Custom character map

```bash
./dist/neoart generate ./examples/example.png --name example --color -m " .-=+#@" -W 80 > example.case.txt
```

### Install directly

```bash
sudo ./dist/neoart install ./examples/example.png --name example --color -c -W 80
```

---

## How it works

`neoart` does four things:

1. takes your input image
2. renders it into ANSI-colored ASCII using the bundled renderer
3. converts that ANSI output into Neofetch-compatible `${c1}` to `${c6}` placeholders
4. emits a full Neofetch `case` block, or installs it into `/usr/bin/neofetch`

---

## Notes

* A good default is `--color -c -W 80`
* Use `-d` when you want strict control over both width and height
* Braille mode can look great, but results depend heavily on your terminal font
* `generate` is the safest way to inspect output before patching Neofetch
* `install` is the full end-to-end workflow
* `restore` lets you roll back cleanly
* The normal workflow is: `doctor` → `generate` → `install` → `restore`

---

## Acknowledgements

This project builds on top of **ascii-image-converter** by **TheZoraiz**.

Upstream repository:

`https://github.com/TheZoraiz/ascii-image-converter`

A lot of the image-to-ASCII options exposed by `neoart` are direct passthroughs to that project.
