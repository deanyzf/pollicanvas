# PolliCanvas — AI Image Studio

A tiny, single-file image generation app powered by [Pollinations](https://pollinations.ai).

Describe an image, sign in with Pollinations, and generate it with your own Pollen balance — no API key pasting needed.

## How it works

- Sign-in uses the official `<polli-connect>` component from `@pollinations/ui`, so visitors spend from their own Pollinations balance.
- Generation calls `https://gen.pollinations.ai/v1/images/generations` with the model `tongyi-mai/z-image-turbo`.
- Size options: 1024×1024, 1152×2048, 1536×1536.

## Run it

Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).

## Powered by

[![Pollinations](https://img.shields.io/badge/Powered%20by-Pollinations-7c5cff)](https://pollinations.ai)

## Powered by

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

