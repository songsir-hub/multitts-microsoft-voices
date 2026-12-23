# multitts-microsoft-voices

_Official Microsoft OneCore offline neural voices for Android, repackaged for [MultiTTS](https://github.com/nobody011/MultiTTS) — natural Xiaoxiao / Yunxi / Aria / Guy, fully offline, no data leaves the device._

> **Made with ♥ by [Boya Reader](https://github.com/songsir-hub/tf-html-reader) (博雅阅读)** — the lightweight offline reader (EPUB / DOCX / PDF / HTML / Markdown). Pair these voices with Boya Reader on Android for offline read-aloud with real neural voices.

## What is MultiTTS

**MultiTTS** is an open-source Android TTS engine (`org.nobody.multitts`, [nobody011/MultiTTS](https://github.com/nobody011/MultiTTS)). It supports **multiple TTS engines installed side by side** (system, iFlytek, Microsoft OneCore, …) with free switching between them, and ships a built-in **"Import data"** feature: drop in an official Microsoft offline neural voice pack and you get natural voices like Xiaoxiao / Yunxi on Android, **fully offline, no data leaves the device**.

This repository provides **importable Microsoft offline voice packs** for MultiTTS — four voices, split into two zips by gender, each under 100 MB so they ship fine over LAN disk or GitHub.

## Packs

| File | Voices | Language | Gender | Size |
|---|---|---|---|---|
| `voices/microsoft-offline-voices-zh-female.zip` | Xiaoxiao (晓晓) | zh-CN | Female | 65.5 MB |
| | Aria | en-US | Female | (combined) |
| `voices/microsoft-offline-voices-en-male.zip` | Yunxi (云希) | zh-CN | Male | 65.5 MB |
| | Guy | en-US | Male | (combined) |

Each zip's top level is `config.yaml` + `engines.yaml` + voice dirs — **drop straight into MultiTTS, no unzip needed**.

## Install

1. Install **MultiTTS** ([GitHub](https://github.com/nobody011/MultiTTS), free & open source).
2. Open MultiTTS → **"Import data"**.
3. Pick **one** zip from `voices/` (female or male; import both if you want all four).
4. The voices appear in MultiTTS's voice list — set as primary or dialog engine.

> **Import rule**: MultiTTS requires `config.yaml` at the zip's top level. Both zips here satisfy it out of the box.

## Voice list

| Code | Display name | Language | Gender | Notes |
|---|---|---|---|---|
| `zh-CN-XiaoxiaoNeural` | Xiaoxiao (晓晓) | zh-CN | Female | Microsoft's primary Chinese female voice |
| `en-US-AriaNeural` | Aria | en-US | Female | Microsoft English female voice |
| `zh-CN-YunxiNeural` | Yunxi (云希) | zh-CN | Male | Microsoft Chinese male voice |
| `en-US-GuyNeural` | Guy | en-US | Male | Microsoft English male voice |

Voice binaries are **unmodified Microsoft official offline voices** (OneCore Neural). This repo only **repackages + splits by gender**; no voice content is altered.

## Use with Boya Reader

These voices are built to pair with **[Boya Reader](https://github.com/songsir-hub/tf-html-reader)** (博雅阅读), a lightweight offline e-book reader for Android (EPUB / DOCX / PDF / HTML / Markdown, zero telemetry). Import a pack into MultiTTS, set it as the active engine, and Boya Reader's **per-paragraph bilingual read-aloud** will speak Chinese passages in Xiaoxiao / Yunxi and English passages in Aria / Guy — **fully offline**.

- Boya Reader (Android APK + MultiTTS offline voice pack): see the project's release notes.
- Reader home: `https://songsir-hub.github.io/boya/`

_Made with care by the Boya Software team (松朗 / Songsir). GPL-3.0, same license family as the reader._

---

## License

- Voice binaries: Microsoft official, governed by their original terms.
- This repo's packaging / docs: **GPL-3.0** (see `LICENSE`).
- Modify & commercial use allowed; keep `LICENSE` and `README.md` when redistributing.

## Layout

```
voices/
├─ microsoft-offline-voices-zh-female.zip   # female: Xiaoxiao + Aria
└─ microsoft-offline-voices-en-male.zip     # male:   Yunxi + Guy
```

_Boya Software · Songsir_
