<div align="center">

# Goat Browser

**An Android Chromium browser core focused on extensions and privacy.**

Goat Browser Core is the engine and integration layer for the Goat Browser project. It contains Chromium patches, build configuration, Java APIs, and the native/Java bridge.

</div>

## Project status

This repository is the **browser core**, not a complete standalone Android application. The full browser experience also requires the companion Android UI/application layer and its integration. Building this repository alone does not produce a ready-to-install, branded Goat Browser APK.

The project is maintained as a fork/adaptation of the upstream Aerium Browser Core. Goat Browser is an independent project and is not endorsed by or affiliated with the upstream project.

## What's inside

```
patches/     Chromium edits, organized as individual patches
defaults/    Goat Browser engine defaults
api/         Java interface exposed to the Android application
bridge/      Java and native engine bridge
build.sh     fetch, patch, and compile Chromium
chromium.pin pinned Chromium revision
```

## Building

The build scripts fetch Chromium source from `chromium.googlesource.com` and apply the patches in this repository. The full application build additionally expects the companion UI layer and the required GitHub Actions configuration/secrets. Review the workflow and scripts before starting a build.

The default configuration targets Android arm64.

## Package identity

The core's Android manifest package is `com.goat.browser.core`. The final installable application's application ID should be `com.goat.browser` in the companion Android application project. These identifiers serve different purposes.

## Upstream and licensing

This project retains upstream Chromium and Aerium-derived work. Copyright notices, `LICENSE`, `NOTICE`, third-party attributions, and applicable upstream license terms must remain intact. See those files before redistributing builds or source changes.

## Contributing

Please submit focused changes with a clear description of the affected Chromium revision, patch behavior, and Android integration impact. Test patch application and compilation where possible before proposing changes.
