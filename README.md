# SpotConnect package for Synology NAS and Synology Router

| Release                                                                                                                                                          | Release date                                                                                                                                             | Downloads                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Release](https://img.shields.io/github/v/release/eizedev/SpotConnect-Synology?include_prereleases)](https://github.com/eizedev/SpotConnect-Synology/releases) | [![Release date](https://img.shields.io/github/release-date-pre/eizedev/SpotConnect-Synology)](https://github.com/eizedev/SpotConnect-Synology/releases) | [![Downloads](https://img.shields.io/github/downloads/eizedev/SpotConnect-Synology/total)](https://github.com/eizedev/SpotConnect-Synology/releases) |

| License                                                                                         | Lint                                                                                                                                                                            | Security scan                                                                                                                                                                        | Issues                                                                                                                                     |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| [![License](https://img.shields.io/github/license/eizedev/SpotConnect-Synology.svg)](./LICENSE) | [![Lint](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/linter.yml/badge.svg)](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/linter.yml) | [![Semgrep](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/semgrep.yml/badge.svg)](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/semgrep.yml) | [![Issues](https://img.shields.io/github/issues-raw/eizedev/SpotConnect-Synology)](https://github.com/eizedev/SpotConnect-Synology/issues) |

![SpotConnect-Synology](docs/assets/header.png)

**Your old speakers, in the Spotify app, as real devices.**

A Synology package for [SpotConnect](https://github.com/philippe44/SpotConnect): it makes
UPnP/DLNA and AirPlay speakers appear in Spotify as genuine **Spotify Connect** devices.
Your NAS holds the stream, not your phone — so the music keeps playing when you walk out
of the door, and anyone in the house can take over from any Spotify app, Android
included.

**Documentation: [spotconnect-synology.eize.dev](https://spotconnect-synology.eize.dev/)**

> **Verified** on a DS923+ (DSM 7.4.1), alongside AirConnect. **Not verified:** Spotify
> Free, and re-encoding on an older NAS. Synology Routers and other 32-bit ARM devices on
> an older kernel cannot run it yet. **Known issue:** `spotupnp` can crash after running
> for days ([SpotConnect#83](https://github.com/philippe44/SpotConnect/issues/83)); restart
> the package if your UPnP speakers disappear from Spotify. Details on the
> [overview](https://spotconnect-synology.eize.dev/).

## Install

1. Download the `.spk` for your architecture from the
   [latest release](https://github.com/eizedev/SpotConnect-Synology/releases/latest) —
   `x86_64` for any recent Intel/AMD-based NAS. Not sure? See
   [Architectures](https://spotconnect-synology.eize.dev/architectures/).
2. In **Package Center**, click **Manual Install**, upload the file and follow the wizard.
3. Open Spotify: your speakers appear with a `+`, such as `Living Room+`. Play to each
   one once so it stays signed in. The NAS and the speakers must share one layer-2
   network: discovery does not cross VLANs or guest networks.

Step by step, with screenshots: [Install](https://spotconnect-synology.eize.dev/install/).

## Documentation

- [Do I need this?](https://spotconnect-synology.eize.dev/#do-i-need-this) — and what it can connect
- [SpotConnect or AirConnect](https://spotconnect-synology.eize.dev/airconnect/) — how the two differ, and running both
- [Spotify sign-ins](https://spotconnect-synology.eize.dev/sign-ins/) — no password, and how to sign in again
- [Configuration](https://spotconnect-synology.eize.dev/configuration/) — every setting and upstream's `config.xml`
- [Troubleshooting](https://spotconnect-synology.eize.dev/troubleshooting/)
- [Known limitations](https://spotconnect-synology.eize.dev/limitations/) — Spotify Premium probably required
- [Building the package](https://spotconnect-synology.eize.dev/build/) and
  [Packaging conventions](https://spotconnect-synology.eize.dev/conventions/)

## License

MIT, see [LICENSE](./LICENSE). The packaged `spotupnp`/`spotraop` binaries are upstream's
work and carry upstream's own MIT license, bundled in every package.

## Credits

- [philippe44](https://github.com/philippe44) for
  [SpotConnect](https://github.com/philippe44/SpotConnect) — this package is only the
  Synology wrapper around it.
- [cspot](https://github.com/feelfreelinux/cspot) for the Spotify Connect implementation
  underneath.
- Sibling project: [AirConnect-Synology](https://github.com/eizedev/AirConnect-Synology),
  whose packaging this is built on.
