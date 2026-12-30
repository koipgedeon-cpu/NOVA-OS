# NOVA OS — Build environment

## Goal

Run a genuine AOSP-based NOVA OS image in a virtual Android phone before considering physical-device support.

## Development split

- Galaxy S24: browser-based repository management, editing, and monitoring.
- GitHub: source control, documentation, and lightweight CI.
- Linux x86_64 host: AOSP source checkout and build.
- Cuttlefish: virtual Android device runtime.

The phone is not expected to compile the full AOSP tree locally.

## Official AOSP workstation requirements

The current AOSP setup documentation specifies a 64-bit x86 Linux workstation, at least 400 GB of free disk space, and at least 64 GB of RAM for a full source checkout and build. A 64-bit Linux distribution with glibc 2.17 or later is required; Ubuntu 18.04 or later is specified for Android 11+ builds.

These requirements make a standard free CI runner unsuitable for assuming a complete AOSP build will succeed.

## Source branch and target

The official AOSP getting-started guide currently documents the `android-latest-release` branch and a Cuttlefish x86_64 phone target:

```bash
repo init --partial-clone --no-use-superproject \
  -b android-latest-release \
  -u https://android.googlesource.com/platform/manifest
repo sync -c -j8
source build/envsetup.sh
lunch aosp_cf_x86_64_only_phone-aosp_current-userdebug
m
```

Before running a build, confirm the target is present in the selected branch's current build configuration.

## Cuttlefish runtime requirements

Cuttlefish requires a Linux host with KVM virtualization available. Cloud hosts may require provider-specific nested-virtualization support. Confirm KVM availability before downloading large images or setting up the runtime.

## Staged approach

1. Validate whether a suitable Linux/KVM host with enough RAM and disk is available.
2. If a full build host is not available, use matching prebuilt AOSP Cuttlefish image and host artifacts from the official Android CI build page for an initial unmodified Android boot test.
3. Only after a successful baseline boot, introduce NOVA-specific overlays and applications.
4. Keep build artifacts and source revisions pinned so results can be reproduced.

## Current status

No AOSP source checkout, custom system image, or Cuttlefish instance has been created by this repository documentation change. Cloud compute availability and free-tier suitability remain to be verified.
