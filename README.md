# Thermal Analyzer for HIKMICRO

**English** · [Deutsch](README.de.md)

Browser-based analysis of **radiometric JPEG photos from HIKMICRO thermal cameras** – an alternative to the Windows-only HIKMICRO Analyzer that runs on macOS, Windows and Linux. It is a single HTML file: no installation, no server, no account. Images never leave your computer.

**[▶ Open the app](https://voltmeister.github.io/hikmicro-thermal-analyzer/)** (with an example image) · or [download the HTML file](https://github.com/voltmeister/hikmicro-thermal-analyzer/releases/latest) and open it locally

![Screenshot](docs/screenshot-en.png)

> **Unofficial tool – not affiliated with HIKMICRO.** Measurements are calculated from the data stored in the image; verify critical values with the camera.

## Tested with

**HIKMICRO B10** (firmware V5.5.62) on macOS with Chrome.

Other HIKMICRO handheld cameras that save radiometric JPEGs (e.g. **B20**) very likely use the same file format, but are untested. Feedback with an example file is very welcome – as an issue or pull request.

## Getting started

1. Connect the camera via USB and choose **USB Drive** on the camera, or copy the photos from the SD card.
2. Open the app and drag the photos (`HM….jpeg`) into the window – or click **Open images**. Visual photos (`HM….VIS.jpeg`) selected at the same time are paired automatically.
3. Move the mouse over the image to read temperatures, add spots, lines and areas.

No camera at hand? Click **Load example** in the online version, or download the files from [`samples/`](samples).

Works in all current desktop browsers (Chrome, Edge, Firefox, Safari). Installing as an app and the example button only work via `https://` (e.g. the link above), not with a locally opened file.

## Features

- **Temperature under the cursor** and at the mouse pointer, for every pixel of the sensor (e.g. 192 × 256).
- **Measurements:** spots, lines with profile chart, areas with min/max/mean; hot and cold spot marked automatically.
- **Palettes** (iron, rainbow, white hot, black hot, lava, arctic) and temperature scale automatic or manual – after the fact, independent of the camera setting.
- **Emissivity and reflected (ambient) temperature** adjustable afterwards (approximation via radiation law).
- **Visual photo** side by side or blended, with zoom/offset alignment for the parallax between the two lenses.
- **Export:** temperature matrix as CSV, overview of all images and measurements as CSV, report as PNG (image with measurements, colour scale, visual photo and camera data).
- **Several images** at once, sorted by capture time, switch with the arrow keys.
- **German and English**, number format (decimal comma/point, CSV separator), light/dark mode.
- Keyboard: `1`–`4` tools, `Del` deletes the selected measurement, arrow keys switch images.

## How accurate are the values?

The tool reads the raw sensor values and converts them to °C using the minimum and maximum temperature that the camera stores in the file. Compared with the camera display, the deviation was **≤ 0.2 °C** for typical scenes (temperature span up to about 15 K). For large spans (e.g. room temperature next to a 150 °C part) the conversion is linear and therefore an approximation – the camera's own calibration data is not evaluated.

The emissivity correction recalculates every pixel with the Stefan–Boltzmann law. On bare metal (low emissivity) this is only a rough estimate; measure on insulating tape or paint (ε ≈ 0.95) instead.

## Data and privacy

Images are processed only locally in the browser. The tool loads no external content, sets no cookies and uses no tracking. Only settings (language, palette, layout) are stored in the browser (`localStorage`, key `hmta.settings`).

Note: HIKMICRO photos contain the camera's serial number. The example file in `samples/` has been anonymized.

## Development

Everything is in [`index.html`](index.html) (HTML, CSS, JavaScript, no build step, no dependencies). [`manifest.webmanifest`](manifest.webmanifest), [`sw.js`](sw.js) and [`icons/`](icons) make it an installable, offline-capable app when served via https.

File format in brief (as found in B10 files): behind the visible JPEG (after `FF D9`) follows a block starting with `HDRI`. At offset 12/16 it holds width and height (uint32 LE), at offset 20 the size of the raw data; from offset 44 the raw values follow as uint16 LE, row by row. After the raw data a parameter block starts (`HIDR`); relative to its start: emissivity at 160, humidity at 168, reflected temperature at 180, distance at 184, max/min temperature of the image at 248/252, measuring range at 260/264 (all float32 LE). Model, serial number and firmware follow as text.

Bug reports and pull requests are welcome – please state camera model and firmware version, ideally with an example file.

## See also

- [Thermal Live for HIKMICRO](https://github.com/voltmeister/hikmicro-thermal-live) – live view, recording and time-lapse from the camera via USB.

## License

[MIT](LICENSE) © 2026 Daniel Ettenhuber ([voltmeister.de](https://voltmeister.de/))

“HIKMICRO” is a trademark of its respective owner. This project is not affiliated with or endorsed by HIKMICRO.
