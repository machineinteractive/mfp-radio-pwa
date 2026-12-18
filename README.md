# \_mfp-radio\_

![_mfp-radio_](public/screenshot.png)

## About

\_mfp-radio\_ is a PWA remix of [musicforprogramming.net](https://musicforprogramming.net).

All the episode data comes from the [musicforprogramming.net RSS feed](https://musicforprogramming.net/rss.xml).

Thank you [Datassette](https://datassette.net/) for all the years of amazing music.

Details on how to support [Datassette](https://datassette.net/) and the episode artists can be found here:

[https://musicforprogramming.net/credits](https://musicforprogramming.net/credits)

NOTE: This app is not affiliated with [musicforprogramming.net](https://musicforprogramming.net).

The PWA can be found here:

[https://mfp-radio.netlify.app/](https://mfp-radio.netlify.app/)

## Install

### Requirements

- Node.js 22.x
- Python 3.13.x

### 1. Create Python virtual environment and install Python dependencies

```bash
cd /path/to/mfp-radio-pwa
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Install Node dependencies

```bash
cd /path/to/mfp-radio-pwa
npm install
```

## Run mfp; locally

```bash
soruce .venv/bin/activate
npm run dev
```

## Fetch latest musicforprogramming.net episodes and rebuild the index.html and episodes.json

```bash
npm run mfp-fetch-and-build
```

## Rebuild PWA assets

```bash

```

```bash
# build icons
npm run icons

# apple-touch-180
cd /path/to/mfp-radio-pwa/public/
cp assets/apple-icon-180.png apple-touch-icon-180x180.png

# build favicons using ImageMagick
cd /path/to/mfp-radio-pwa/public/
magick -background none favicon.svg -define icon:auto-resize=48,32,16 favicon.ico


# build iOS splash screens
npm run splash
```

## Note

I strongly suggest using VSCode for editing and managing the development environment.
