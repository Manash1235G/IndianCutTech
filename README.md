# IndianCutTech

> A free, open-source video editor built for Android users.

IndianCutTech is an open-source video editing application (with a companion website) designed to give Android users a fast, simple and powerful way to create videos on their phones — with no watermarks, no paywalls and no ads.

## Why IndianCutTech?

Many popular mobile video editors are closed-source, show watermarks or lock core tools behind subscriptions. IndianCutTech aims to be a community-driven alternative that is transparent, lightweight and works well on budget and mid-range Android devices.

## Planned Features

- **Timeline editing** – trim, split, merge, reorder and delete clips
- **Multi-track support** – video, audio, text and sticker layers
- **Speed control** – slow motion and time-lapse
- **Transitions & effects** – fades, slides, zooms, filters and color adjustments
- **Text & subtitles** – custom fonts (including Indic scripts), animations, auto-captions
- **Audio tools** – background music, voice-over, volume control, fade in/out
- **Aspect ratios** – 9:16, 16:9, 1:1, 4:5 for Reels, Shorts, YouTube and more
- **Export** – 720p / 1080p / 4K, selectable frame rate and bitrate, no watermark
- **Offline first** – editing works fully without an internet connection
- **Multi-language UI** – English, Hindi, Odia, Bengali, Tamil, Telugu and more

## Tech Stack (proposed)

| Area | Technology |
|------|------------|
| Android app | Kotlin, Jetpack Compose |
| Video processing | Media3 (ExoPlayer, Transformer), FFmpeg (FFmpegKit alternative) |
| Architecture | MVVM, Kotlin Coroutines & Flow, Hilt |
| Local storage | Room, DataStore |
| Website | HTML, CSS, JavaScript (GitHub Pages) |
| CI/CD | GitHub Actions |

## Project Structure

```
IndianCutTech/
├── app/                  # Android application module
├── core/                 # Shared video-processing and utility modules
├── website/              # Project website (GitHub Pages)
├── docs/                 # Documentation and design notes
├── .github/              # Issue templates, workflows
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── .gitignore
```

## Getting Started

### Requirements

- Android Studio (latest stable)
- JDK 17
- Android SDK 34 or newer
- Android device or emulator running Android 8.0 (API 26) or higher

### Build & Run

```bash
git clone https://github.com/<your-username>/IndianCutTech.git
cd IndianCutTech
```

1. Open the folder in Android Studio.
2. Let Gradle sync finish.
3. Select a device or emulator and click **Run**.

## Roadmap

- [ ] Project setup and basic architecture
- [ ] Media import and preview player
- [ ] Timeline with trim, split and merge
- [ ] Text, stickers and audio tracks
- [ ] Filters, effects and transitions
- [ ] Export pipeline
- [ ] Project website
- [ ] First public beta (APK)

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## License

Released under the [MIT License](LICENSE).

## Contact

Maintained by the IndianCutTech community. Open an issue for bugs, ideas or questions.
