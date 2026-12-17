GUITAR BUDDY PWA
================

WHAT'S INCLUDED
- Installable responsive web app (PWA)
- Song search shortcuts to Google, Ultimate Guitar search and YouTube
- Personal song library saved in browser localStorage
- Add your own chords, strumming pattern, fingerstyle/solo tablature
- Chord diagrams and synthesized chord playback
- Microphone pitch-detection tuner (HTTPS/localhost required)
- Metronome, note playback and E minor scale reference
- Offline app shell through service worker

HOW TO USE LOCALLY
1. Extract this ZIP.
2. For a quick test, run a local web server in this folder:
   python -m http.server 8000
3. Open http://localhost:8000 in Chrome.
   Microphone access works on localhost.

HOW TO PUBLISH / INSTALL ON PHONE
1. Upload the contents of this folder to an HTTPS static host (for example GitHub Pages, Netlify, or another static web host).
2. Open the published HTTPS URL in Chrome (Android) or Safari (iPhone).
3. Android Chrome: menu > Add to Home screen / Install app.
4. iPhone Safari: Share > Add to Home Screen.

IMPORTANT
- This is a client-side starter PWA. It is not yet hosted at a public URL.
- Online song search opens external search pages; it does not import or scrape third-party song pages.
- Personal songs are stored only in the current browser/device. Export/sync is not included yet.
- Audio playback uses synthesized reference tones, not original commercial recordings.
- Only add song lyrics/tabs/arrangements that you own or are permitted to use.
