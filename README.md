# NOVA OS

**NOVA OS** is an Android-based operating system project built on the Android Open Source Project (AOSP), with a distinctive **Frutiger Aero** visual identity.

The first milestone is a bootable NOVA OS image running in a virtual Android device. Development begins with documentation, design foundations, and small verifiable changes before attempting a full AOSP build.

## Project goals

- Preserve compatibility with ordinary Android APK applications through the Android platform runtime and framework.
- Build a coherent Frutiger Aero interface: aqua blues, glass-like surfaces, soft reflections, nature-inspired visuals, and fluid motion.
- Develop NOVA components for the launcher, settings, privacy, AI, multitasking, and app discovery.
- Keep user data local by default and make sensitive permissions explicit.
- Avoid requiring Google Play Store or Google Mobile Services. Apps that depend on Google services may have reduced functionality.

## Current status

**Milestone:** 0.1 — Foundation  
**Status:** Planning and repository setup. No custom system image has been built yet.

## Repository layout

- `docs/` — architecture, roadmap, and design system
- `platform/` — planned AOSP overlays and platform customizations
- `nova/` — planned NOVA applications and services
- `device/` — virtual-device configuration
- `build/` — build scripts and configuration
- `.github/workflows/` — automation and validation

This repository contains NOVA project files; it does not contain the full AOSP source tree.

## Build strategy

AOSP builds require a substantial Linux build environment and storage. GitHub Actions may be used for lightweight checks and automation, but a full AOSP build is not assumed to fit within free runner limits. The initial virtual-device target will be evaluated against the current AOSP/Cuttlefish documentation.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Design system](docs/DESIGN_SYSTEM.md)

## License

Licensing will be defined per component after reviewing the upstream AOSP licenses and the dependencies used by NOVA OS.
