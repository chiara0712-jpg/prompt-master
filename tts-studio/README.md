# Voiceover Studio

A one-page text-to-speech site for making video voiceovers. No build step and no server: it's a single `index.html`.

## What it does

- **Script editor**: put a blank line between scenes, and each scene is recorded as its own take.
- **Three voice engines**
  - **Free voices**: the voices built into your device and browser (often 20 to 100+ across many languages). They play live, but browsers can't save them as files.
  - **ElevenLabs**: loads every voice in your ElevenLabs account and lets you set stability, clarity, style, speed and model. Saves MP3s.
  - **OpenAI**: 11 voices (alloy, ash, ballad, coral, echo, fable, nova, onyx, sage, shimmer, verse), with optional delivery notes such as "warm and upbeat". Saves MP3s.
- **Takes reel**: play each scene's take, download it, download every take, or download one combined MP3.
- **Captions**: exports an `.srt` file timed to the recorded takes, ready for CapCut, Premiere, DaVinci Resolve and similar editors.

## API keys

Your keys are kept in your browser's localStorage and sent only to the provider (`api.elevenlabs.io` or `api.openai.com`). They never go into this repository. Don't hard-code a key into `index.html`, because the site is public.

## Run it locally

Open `tts-studio/index.html` in Chrome, Edge or Safari, or serve the folder:

```bash
cd tts-studio && python3 -m http.server 8000
```

## Publish it on GitHub Pages

The workflow at `.github/workflows/tts-studio-pages.yml` deploys this folder every time it changes on `main`.
Once it's merged to `main`, open **Settings → Pages** and set **Source** to **GitHub Actions** if it isn't already. The site will then be live at:

`https://chiara0712-jpg.github.io/prompt-master/`
