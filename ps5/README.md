# Homebrew Mania PS5 compatibility

Developer: Ryonsagain. Baseline: PS4 0211 (v1.65), as documented in main README. Target hardware: PS5 firmware 13.60; support unverified.

## Diagnostic 0001

Validate native ELF launch and logging before graphics. Then independently validate EGL/OpenGL context, textured sprites and alpha blending, monotonic clock and frame pacing, controller and USB HID, audio output and OGG decoding, filesystem and networking. Record SDK revision, firmware, launch method, return codes and test results. Do not claim PKG support until verified.

## Integration gates

Recover matching PS4 source and build scripts. Inventory Piglet and sce API calls. Introduce a source-level platform interface for graphics, audio, input, timing, filesystem and networking. Preserve PS4 implementation and gameplay semantics. Use PS5 native backend only after diagnostics pass. Do not modify main or release binaries. Review third-party licenses before redistribution.

After 2–4 unsuccessful attempts at any subsystem, isolate it in a minimal diagnostic. Keep last verified build and SHA256. No PS5 compilation or hardware validation has been completed yet.
