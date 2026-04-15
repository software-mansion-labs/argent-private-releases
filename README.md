# argent-private-releases

This repository holds releases of pre-built, Apple-signed native binaries for [Argent](https://github.com/software-mansion-labs/argent).

## Contents

Each release contains the following binaries:

| File | Description |
|------|-------------|
| `libNativeDevtoolsIos.dylib` | Core native devtools iOS simulator dylib |
| `libKeyboardPatch.dylib` | Keyboard patch dylib for iOS simulator |
| `libArgentInjectionBootstrap.dylib` | Injection bootstrap dylib for iOS simulator |
| `ax-service` | Accessibility service binary for iOS simulator |

All binaries are universal (arm64 + x86_64) where applicable and signed with an Apple Developer certificate.

## Release tags

| Tag | Description |
|-----|-------------|
| `argent-main` | Latest build from the `main` branch |
| `argent-daily` | Pre-release daily build |
| `argent-v*` | Tagged release builds |

## License

The binaries in this repository are proprietary. See [LICENSE](LICENSE) for terms.
