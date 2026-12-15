<p align="center"><img src="docs/app-icon.png" width="88" alt="T.Music icon"></p>

# T.Music

**A private music library designed for older adults.**

T.Music makes it easier to add a recording, find it again and start listening. The mobile-first interface keeps the main actions in three places: **My music**, **Find** and **Downloads**. A separate player gives playback its own screen with clear controls.

[**Open T.Music**](https://kitloon.github.io/music-library/)

<p align="center"><img src="docs/t-music-workflow.gif" width="720" alt="T.Music workflow. Upload a recording or identify a song from a video link or clip. Saved tracks appear in My music and play through a temporary signed link."></p>

## What you can do

| Feature | How it works for the listener |
| --- | --- |
| Add your own audio | Choose **Add audio file**, pick a recording and find it under **My music**. |
| Find a song | Use **Find** to identify music from a supported public link or an uploaded clip. Preview the versions that are available. |
| Save and listen | Save supported versions, follow their status in **Downloads**, then open a ready track in the player. |
| Open it from your home screen | Add T.Music from Safari or Chrome so it can be opened like an app. |

The first visit creates a private library for that browser without a sign-up form. Keep the same browser and its site data to return to the same collection.

## Get started

1. Open [T.Music](https://kitloon.github.io/music-library/) on a phone, tablet or computer.
2. In **My music**, choose **Add audio file** and select a recording.
3. Select the new track to open its player.

On **iPhone or iPad**, open the site in Safari, tap **Share**, then **Add to Home Screen**. On **Android**, open the Chrome menu and choose **Add to Home screen** or **Install app**, whichever appears.

## How I built it

```text
Flutter Web on GitHub Pages
  │  HTTPS requests and a browser session token
  ▼
FastAPI on Render
  ├── FFmpeg processes and checks audio
  ├── PostgreSQL stores identities, library records and job status
  └── Private Supabase Storage holds the audio files
```

### 1. A simple interface with a separate audio engine

I built the interface in Flutter and compiled it to JavaScript for GitHub Pages. The web app manifest gives T.Music a home-screen icon and a standalone window. The service worker caches the app files. Audio and API replies stay outside that cache.

A JavaScript bridge keeps one HTML audio element alive as the listener moves around the app. It sends playback events and progress to Flutter, lets the player continue across screens, and connects supported browsers to system media controls.

### 2. A private library without a sign-up form

On the first visit, Flutter calls `POST /api/session` and saves the token in browser storage. FastAPI stores a hash of the token and resolves the browser's identity on later requests. Library queries are scoped to the track owner, so each browser sees its own collection.

### 3. Audio that is checked before it appears as ready

When a listener uploads a recording, FastAPI sends it through FFmpeg to check that it can be decoded and convert it to M4A. The backend records the duration, file size and SHA-256 checksum. A track is marked ready after the audio has been stored successfully.

Song recognition uses a job that the frontend polls for results. Supported downloads run as background jobs. The server stores their state in PostgreSQL so a submitted batch can keep processing after the browser closes.

### 4. Playback that keeps the audio bucket private

The backend checks the listener owns the track before issuing a short-lived playback link. Opening that link verifies its signature and redirects the player to a signed Supabase URL. Flutter then uses the audio bridge to play the recording and show its progress.

## Run the published frontend locally

Run these commands from the directory where you want to keep the clone:

```sh
git clone https://github.com/kitloon/music-library.git
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/music-library/](http://127.0.0.1:8000/music-library/). This previews the compiled UI. A working local library requires a compatible backend that allows your local web origin. The hosted API is configured for the official site.

## Repository map

| File | Role |
| --- | --- |
| [`index.html`](https://github.com/kitloon/music-library/blob/main/index.html) | Loads the published Flutter app. |
| [`audio_bridge.js`](https://github.com/kitloon/music-library/blob/main/audio_bridge.js) | Connects Flutter to browser audio and media controls. |
| [`manifest.json`](https://github.com/kitloon/music-library/blob/main/manifest.json) | Defines the installable web app. |
| [`music_sw.js`](https://github.com/kitloon/music-library/blob/main/music_sw.js) | Caches the public app files. |

The public repository contains the deployed frontend. The Python backend and its deployment configuration are maintained separately.
