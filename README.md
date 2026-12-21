# Awesome AI Audio & Vocal Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, practical directory of open-source models, desktop apps, browser tools, and creator resources for **vocal isolation**, **background music removal**, **BPM & musical key detection**, **podcast audio cleanup**, and **copyright-safe soundtracks**.

Maintained by the [RemoveBackgroundMusic.app](https://removebackgroundmusic.app/) team. Contributions and PRs are always welcome!

---

## Contents

- [Quick Comparison: Vocal & Background Music Removal](#quick-comparison-vocal--background-music-removal)
- [Open-Source Vocal & Stem Separation Models](#open-source-vocal--stem-separation-models)
- [Browser-Based Vocal & BGM Removal Tools](#browser-based-vocal--bgm-removal-tools)
- [BPM, Musical Key & Camelot Wheel Tools](#bpm-musical-key--camelot-wheel-tools)
- [Podcast & Speech Enhancement](#podcast--speech-enhancement)
- [Audio Editing & CLI Utilities](#audio-editing--cli-utilities)
- [Royalty-Free Music Libraries (YouTube, TikTok & Podcasts)](#royalty-free-music-libraries-youtube-tiktok--podcasts)
- [Camelot Wheel Quick Reference](#camelot-wheel-quick-reference)
- [Contributing](#contributing)

---

## Quick Comparison: Vocal & Background Music Removal

| Tool | Runs On | Video (MP4/MOV) Input | Setup Required | Best For |
| :--- | :--- | :---: | :--- | :--- |
| **[Ultimate Vocal Remover (UVR5)](https://github.com/Anjok07/ultimatevocalremovergui)** | Local Desktop (Win/Mac/Linux) | Audio first | Desktop install + GPU recommended | Power users who want fine-grained model selection locally |
| **[Demucs (Meta Research)](https://github.com/facebookresearch/demucs)** | Local CLI (Python) | Audio via FFmpeg | Python + PyTorch setup | Developers, batch scripts, and research pipelines |
| **[RemoveBackgroundMusic.app](https://removebackgroundmusic.app/)** | Web Browser | Yes (MP4, MOV, MP3, WAV, M4A) | Zero install | Creators needing fast AI speech isolation & BGM removal online |
| **[Spleeter (Deezer)](https://github.com/deezer/spleeter)** | Local CLI (Python) | Audio via FFmpeg | Python environment | Fast legacy 2/4/5-stem splitting in custom pipelines |
| **[Audacity + OpenVINO](https://www.audacityteam.org/)** | Local Desktop | Via FFmpeg plugin | Desktop app + plugin | Free all-in-one local multitrack editing |

---

## Open-Source Vocal & Stem Separation Models

- **[Ultimate Vocal Remover GUI (UVR5)](https://github.com/Anjok07/ultimatevocalremovergui)** — Popular open-source desktop app bundling MDX-Net, Demucs, and VR Architecture models for high-accuracy vocal and instrumental separation.
- **[Demucs](https://github.com/facebookresearch/demucs)** — Hybrid Transformer music source separation model by Meta Research (vocals, drums, bass, other).
- **[python-audio-separator](https://github.com/nomadkaraoke/python-audio-separator)** — Easy CLI and Python package wrapping UVR models (MDX-Net, Roformer, Demucs) for automated audio workflows.
- **[Spleeter](https://github.com/deezer/spleeter)** — Deezer's well-known source separation library supporting 2, 4, and 5 stems.
- **[Open-Unmix](https://github.com/sigsep/open-unmix-pytorch)** — PyTorch reference implementation for music source separation benchmarks.
- **[MSST-WebUI](https://github.com/SUC-DriverOld/MSST-WebUI)** — Web UI for BS-RoFormer, Mel-Band RoFormer, and SCNet music source separation models.

---

## Browser-Based Vocal & BGM Removal Tools

- **[RemoveBackgroundMusic.app](https://removebackgroundmusic.app/)** — Browser-based AI tool designed specifically to [remove background music from video](https://removebackgroundmusic.app/) and audio files (MP4, MOV, MP3, WAV, M4A) while preserving natural dialogue for YouTube, podcasts, and Reels.
- **[VocalRemover.org](https://vocalremover.org/)** — Simple web utility for splitting songs into vocal and karaoke tracks.
- **[LALAL.AI](https://www.lalal.ai/)** — Commercial AI stem splitter supporting vocals, drums, piano, and guitar extraction.
- **[Moises](https://moises.ai/)** — Musician-focused web & mobile app with stem separation, chord detection, and smart metronome.

---

## BPM, Musical Key & Camelot Wheel Tools

- **[Key & BPM Finder (Web)](https://removebackgroundmusic.app/key-bpm-finder)** — Free online tool to detect song tempo (BPM), musical key, and Camelot wheel code directly in the browser.
- **[BPM & Key Finder – Tap Tempo (Chrome Extension)](https://chromewebstore.google.com/detail/bpm-key-finder-%E2%80%93-tap-temp/lpklajhjhmkibgkkegfblldapdmmkjmm)** — Free Chrome extension for local BPM, key, Camelot notation, and tap tempo; audio files never leave your computer.
- **[Essentia](https://github.com/MTG/essentia)** — Open-source C++/Python library for audio analysis, rhythm/BPM extraction, and tonal key detection.
- **[librosa](https://github.com/librosa/librosa)** — Standard Python library for music information retrieval (MIR), beat tracking, and spectral analysis.
- **[Mixxx](https://github.com/mixxxdj/mixxx)** — Free open-source DJ software with built-in BPM, beatgrid, and musical key analysis.
- **[KeyFinder](https://github.com/mixxxdj/libkeyfinder)** — Open-source C++ library and desktop utility for estimating musical keys of digital audio.

---

## Podcast & Speech Enhancement

- **[DeepFilterNet](https://github.com/Rikorose/DeepFilterNet)** — Low-complexity open-source speech enhancement framework for real-time noise suppression.
- **[RNNoise](https://github.com/xiph/rnnoise)** — Lightweight recurrent neural network noise suppression library from Xiph.Org.
- **[Whisper (OpenAI)](https://github.com/openai/whisper)** — Robust open-source speech recognition model (works even better when paired with clean, music-free vocal tracks).
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — CTranslate2 reimplementation of Whisper running up to 4x faster with lower memory usage.
- **[Adobe Podcast Enhance Speech](https://podcast.adobe.com/enhance)** — Web-based speech cleanup tool that makes voice recordings sound closer to a studio mic.
- **[Auphonic](https://auphonic.com/)** — Automated loudness normalization, leveling, and post-production for podcasters.

---

## Audio Editing & CLI Utilities

- **[FFmpeg](https://ffmpeg.org/)** — Essential open-source CLI tool for extracting audio tracks from video, remuxing cleaned audio back into MP4, and format conversion.
- **[Audacity](https://www.audacityteam.org/)** — Free, cross-platform open-source audio editor and recorder.
- **[Tenacity](https://github.com/tenacityteam/tenacity)** — Community-driven open-source audio editor forked from Audacity.
- **[Producer MCP](https://github.com/AceDataCloud/ProducerMCP)** — Separates vocals and accompaniment or replaces a specified time range through a metered API.
- **[SoX (Sound eXchange)](https://sourceforge.net/projects/sox/)** — Swiss Army knife command-line utility for audio processing, EQ, and batch conversion.
- **[WaveSurfer.js](https://github.com/katspaugh/wavesurfer.js)** — Interactive customizable JavaScript audio waveform renderer built on Web Audio API.

---

## Royalty-Free Music Libraries (YouTube, TikTok & Podcasts)

When you strip a copyrighted song from a video, use these creator-safe libraries to re-score your clip:

- **[YouTube Audio Library](https://studio.youtube.com/)** — Free music tracks and sound effects cleared for YouTube monetization.
- **[Pixabay Music](https://pixabay.com/music/)** — Large library of royalty-free background music tracks and sound effects.
- **[Incompetech (Kevin MacLeod)](https://incompetech.com/music/royalty-free/)** — Classic Creative Commons background music catalog widely used by YouTubers and podcasters.
- **[Free Music Archive (FMA)](https://freemusicarchive.org/)** — Curated Creative Commons music across electronic, lo-fi, acoustic, and ambient genres.
- **[Freesound](https://freesound.org/)** — Collaborative database of Creative Commons licensed sound effects and ambient field recordings.

---

## Camelot Wheel Quick Reference

Use compatible Camelot codes for smooth harmonic mixing (stay on the same code, move ±1 on the wheel, or switch between `A` and `B` at the same number):

| Camelot | Minor Key (`A`) | Camelot | Major Key (`B`) |
| :---: | :--- | :---: | :--- |
| `1A` | A-Flat Minor | `1B` | B Major |
| `2A` | E-Flat Minor | `2B` | F-Sharp Major |
| `3A` | B-Flat Minor | `3B` | D-Flat Major |
| `4A` | F Minor | `4B` | A-Flat Major |
| `5A` | C Minor | `5B` | E-Flat Major |
| `6A` | G Minor | `6B` | B-Flat Major |
| `7A` | D Minor | `7B` | F Major |
| `8A` | A Minor | `8B` | C Major |
| `9A` | E Minor | `9B` | G Major |
| `10A` | B Minor | `10B` | D Major |
| `11A` | F-Sharp Minor | `11B` | A Major |
| `12A` | D-Flat Minor | `12B` | E Major |

---

## Contributing

Know a great open-source audio model, vocal isolator, DJ utility, or royalty-free resource?

1. Fork this repository.
2. Add your link in alphabetical order under the matching section with a concise, objective one-line description.
3. Open a Pull Request!

### Related Guides

- [RemoveBackgroundMusic Blog](https://removebackgroundmusic.app/blog/) — Practical workflows for audio cleanup and creator editing.
- [Official Project Hub (GitHub Pages)](https://removebackgroundmusic.github.io/)
- [Quick AI Removal Overview](https://remove-background-music.lovable.app/)
