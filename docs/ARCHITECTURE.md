# NOVA OS — Initial architecture

## 1. Platform foundation

NOVA OS is planned as an AOSP-based system. AOSP provides the Android framework, ART runtime, package management, permission model, system services, and hardware abstraction layers.

The initial milestone targets a virtual device rather than physical-device installation. A Galaxy S24 port is out of scope for milestone 0.1 because it would require device-specific kernel, boot-chain, and vendor support.

## 2. Logical layers

### Android platform (AOSP)
- Android framework and system services
- ART and APK application runtime
- Package manager and permission infrastructure
- Linux kernel and hardware abstraction layers supplied by the target device

### NOVA system experience
- NOVA Launcher
- NOVA System UI customizations
- NOVA Settings
- NOVA visual assets and theme resources

### NOVA services and applications
- NOVA AI: assistant interface and provider integration
- NOVA Privacy: understandable privacy controls and data-use visibility
- NOVA Flow: multitasking and interaction improvements
- NOVA Apps: file manager, store/catalogue, notes, gallery, and browser

These are planned modules, not implemented features.

## 3. Application compatibility

The project intends to retain standard Android APK compatibility by preserving the AOSP application runtime and framework.

No Google Play Store or Google Mobile Services dependency is planned. Applications requiring Google Play Services, proprietary APIs, or licensing checks may not work fully.

NOVA Store must use trustworthy sources, show provenance, and avoid claiming that it provides every Play Store application.

## 4. Privacy and AI principles

- Local storage by default where practical.
- Clear permission requests before sensitive operations.
- Explain when information is sent to an external AI provider.
- Do not silently upload personal files or conversation data.
- Provide user controls for memory, deletion, and provider selection.

## 5. Virtual development target

Cuttlefish is the leading candidate for running a custom AOSP virtual device. Its host requirements, supported AOSP branch, and launch procedure must be validated before the build pipeline is committed.

## 6. Repository boundaries

This repository stores NOVA-specific code, configuration, and documentation. AOSP source is obtained separately using the official AOSP source workflow and remains subject to its own licenses.
