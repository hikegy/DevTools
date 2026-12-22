# DevPocket

**A pocket-sized developer workbench by hikegy.**

DevPocket is a collection of browser-based utilities for everyday development tasks. No account, no uploads and no backend required.

## Included tools

### Text
- Text Diff — line-based comparison of two text blocks
- Case Converter — uppercase, lowercase, title, camel, Pascal, snake and kebab case
- Text Counter — characters, words, lines and UTF-8 bytes
- Duplicate Remover — deduplicate lines while preserving order

### Encoders
- Base64 Encoder / Decoder — UTF-8 aware
- URL Component Encoder / Decoder

### Generators
- UUID v4 Generator — generate up to 100 IDs
- Password Generator — configurable length and character sets

### Developer
- JSON Formatter — format, minify and validate
- Hash Generator — SHA-256, SHA-384 and SHA-512
- Timestamp Converter — Unix seconds/milliseconds and date strings
- Color Converter — HEX, RGB and HSL

## Features

- Responsive dark interface with purple accents
- Global search (`Ctrl` / `Cmd` + `K`)
- Favorites and recently used tools
- Light appearance toggle
- Local processing; no account or backend

## Run locally

No dependencies or build step are required. Open `index.html` in a modern browser.

Or start a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push the project files to a GitHub repository.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.

## Privacy and security

Input is processed locally in the browser and is not uploaded. Favorites and recently used tools are stored in localStorage on this device. Base64 is encoding, not encryption. SHA digests are not encryption. Password generation uses the browser cryptographic random number generator. Hashing requires HTTPS or localhost.

## Version

**v1.0.0** — Initial release.

Made with curiosity by **hikegy**.

Build. Explore. Experiment. Repeat.
