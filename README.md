# W8BDCR-Vercel-OCR

OCR API on Vercel (serverless). Send a base64 image, get the text back — Bengali + English.

## How it works

Serverless function (`api/ocr.py`) running Tesseract OCR (`ben+eng`, `--psm 7`). `install.sh` installs Tesseract with Bengali and English language data at build time.

## API

`POST /api/ocr`

```json
{ "image": "<base64-encoded image>" }
```

Returns `{"text": "..."}`. POST only — other methods return `{"error": "POST only"}`.

## Deploy

Push to Vercel — `vercel.json` wires the build (`bash install.sh`) and the Python runtime.

## 📊 Stars

[![Star History](https://api.star-history.com/svg?repos=w8bdcr-official/W8BDCR-Vercel-OCR&type=Date)](https://www.star-history.com/?repos=w8bdcr-official%2FW8BDCR-Vercel-OCR&type=date)

Star history chart for this repo — it fills in as people star it.

## 🌍 StarMapper

[![StarMapper](https://starmapper.bruniaux.com/api/map-image/w8bdcr-official/W8BDCR-Vercel-OCR)](https://starmapper.bruniaux.com/w8bdcr-official/W8BDCR-Vercel-OCR)

*W8BDCR's own StarMapper map — dots appear on the world map as people from around the world star this repo. The map is empty until the repo has stars.*
