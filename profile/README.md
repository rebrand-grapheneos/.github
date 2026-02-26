# rebrand-grapheneos

A sample/educational project demonstrating how to maintain a customized Android OS based on [GrapheneOS](https://grapheneos.org/) using a set of custom tools.

## What Is This?

Android OS source trees are 100+ GB. Forking entire repositories to GitHub is impractical without LFS. This project solves that problem with a **git2** system that tracks only modified files as a lightweight overlay on top of upstream repositories, combined with Android's **local_manifests** mechanism to seamlessly integrate custom changes into the build.

This is a complete, working example of:

- Managing large-scale Android OS customization with minimal storage
- Custom branding (boot logo, setup wizard icon)
- Build signing and release generation
- OTA update server deployment
- Multi-device key management

## Repository Map

| Repository | Description |
|---|---|
| [local_manifests](https://github.com/rebrand-grapheneos/local_manifests) | Setup scripts, manifest, git2 tools, and **[full documentation](https://github.com/rebrand-grapheneos/local_manifests#readme)** |
| [script](https://github.com/rebrand-grapheneos/script) | Build and release scripts (key generation, signing) |
| [platform_frameworks_base](https://github.com/rebrand-grapheneos/platform_frameworks_base) | Framework customizations (boot logo) |
| [platform_packages_apps_SetupWizard2](https://github.com/rebrand-grapheneos/platform_packages_apps_SetupWizard2) | Setup wizard branding (icon) |
| [platform_build](https://github.com/rebrand-grapheneos/platform_build) | Build system overrides |
| [ota-server](https://github.com/rebrand-grapheneos/ota-server) | OTA update server reference implementation |

## Getting Started

See the **[complete guide in local_manifests](https://github.com/rebrand-grapheneos/local_manifests#readme)** for step-by-step instructions covering setup, building, signing, and deployment.
