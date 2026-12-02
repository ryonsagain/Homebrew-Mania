# Homebrew Mania

A native hardware-accelerated four-panel rhythm game for PlayStation 4 homebrew, inspired by [StepMania](https://github.com/stepmania/stepmania), [ITGmania](https://github.com/itgmania/itgmania) and [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5).

Developed by **SBUXSURG with AI assistance**. Inspired by [StepMania](https://github.com/stepmania/stepmania), [ITGmania](https://github.com/itgmania/itgmania) and [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5).

## Development baseline

Version 1.45 — build 0192. Native PS4 package compiled; hardware validation pending.

## Features

- SM/SSC charts, single, doubles and two-player gameplay
- Custom controller and dance pad mappings
- Timing modifiers, profiles and persistent scores
- Integrated song pack downloads and song management
- Offline-first gameplay with optional GrooveStats integration

## License

Homebrew Mania's intended project license is **GNU General Public License v3.0 or later (GPL-3.0-or-later)**. See [LICENSE](LICENSE) for the full license text and [third-party notices](THIRD_PARTY_NOTICES.md) for dependency and asset licensing. Third-party materials retain their applicable licenses; this notice does not grant rights to redistribute materials not owned or authorized by the project. Public distribution remains pending compatibility and asset review. Corresponding source and build scripts must accompany or be made available with GPL-covered binary releases as required by the license.

## Project status

PS4 maintenance and release preparation. Switch and PS5 are future research targets, not supported releases.

See [credits](CREDITS.md), [changelog](CHANGELOG.md) and [development notes](docs/DEVELOPMENT.md).

Source and binary publication are pending licensing, asset and hardware validation. No song packs are distributed by this repository.

## Upstream projects and acknowledgments

- [StepMania](https://github.com/stepmania/stepmania) — foundational four-panel rhythm game, chart formats and gameplay conventions. [Website](https://www.stepmania.com/).
- [ITGmania](https://github.com/itgmania/itgmania) — gameplay, timing and evaluation reference. [Website](https://www.itgmania.com/).
- [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5) — theme, interface and visual design reference.

Thank you to the developers, artists and contributors of all three projects. Homebrew Mania is an independent homebrew project, not an official release of these projects. Third-party code and assets remain subject to their respective licenses; these acknowledgments do not replace required license notices or source obligations.

## Public release candidate

Build 0192 is the current development baseline. It introduces automatic WebP-to-PNG artwork caching with original-file preservation and decoding fallback. A Linux development kit has been assembled with OpenOrbis and PS4 FFmpeg dependencies; a clean relocated build remains unverified. It is distributed without bundled playable songs or SM/SSC charts. Users can import their own songs or use Download Content. Hardware testing and remaining asset licensing review are pending. The complete source archive is not yet uploaded to this repository.
