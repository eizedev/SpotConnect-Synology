# SpotConnect package for Synology NAS and Synology Router

| Release                                                                                                                                                          | Release date                                                                                                                                             | Downloads                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Release](https://img.shields.io/github/v/release/eizedev/SpotConnect-Synology?include_prereleases)](https://github.com/eizedev/SpotConnect-Synology/releases) | [![Release date](https://img.shields.io/github/release-date-pre/eizedev/SpotConnect-Synology)](https://github.com/eizedev/SpotConnect-Synology/releases) | [![Downloads](https://img.shields.io/github/downloads/eizedev/SpotConnect-Synology/total)](https://github.com/eizedev/SpotConnect-Synology/releases) |

| License                                                                                         | Lint                                                                                                                                                                            | Security scan                                                                                                                                                                        | Issues                                                                                                                                     |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| [![License](https://img.shields.io/github/license/eizedev/SpotConnect-Synology.svg)](./LICENSE) | [![Lint](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/linter.yml/badge.svg)](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/linter.yml) | [![Semgrep](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/semgrep.yml/badge.svg)](https://github.com/eizedev/SpotConnect-Synology/actions/workflows/semgrep.yml) | [![Issues](https://img.shields.io/github/issues-raw/eizedev/SpotConnect-Synology)](https://github.com/eizedev/SpotConnect-Synology/issues) |

![SpotConnect-Synology](doc/res/header.png)

**Your old speakers, in the Spotify app, as real devices.**

A Synology package for [SpotConnect](https://github.com/philippe44/SpotConnect): it makes
UPnP/DLNA and AirPlay speakers appear in Spotify as genuine **Spotify Connect** devices.
Your NAS holds the stream, not your phone — so the music keeps playing when you walk out
of the door, and anyone in the house can take over from any Spotify app, Android
included.

> **Verified** on a DS923+ (DSM 7.4.1): both bridges start, speakers appear individually
> in Spotify, playback works, control transfers between devices and between people,
> playback survives the controlling phone going offline, and it runs alongside AirConnect
> with no port conflict.
>
> **Not verified:** whether Spotify Free works, and what re-encoding costs on an older
> NAS — the two defaults marked _provisional_ below depend on the latter. Synology Routers
> and other 32-bit ARM devices on an older kernel cannot run it yet; see
> [Which package do I need?](#which-package-do-i-need).
>
> **Known issue:** `spotupnp` can crash after running for days, from a race in the cspot
> library it is built on. Upstream fixed the case reported here and knows of others
> ([SpotConnect#83](https://github.com/philippe44/SpotConnect/issues/83)). The package does
> not restart it on its own; restart the package if your UPnP speakers disappear from
> Spotify.
>
> If it works, or does not, on a device not listed above, saying so in an issue is the
> single most useful thing you can contribute right now.

## Table of contents

- [Do I need this?](#do-i-need-this)
- [How it works](#how-it-works)
- [What can I connect?](#what-can-i-connect)
- [I already have AirConnect — do I need this?](#i-already-have-airconnect--do-i-need-this)
- [Why run this on a NAS?](#why-run-this-on-a-nas)
- [Which package do I need?](#which-package-do-i-need)
- [Install](#install)
- [Spotify sign-ins](#spotify-sign-ins)
- [Configuration](#configuration)
- [Known limitations](#known-limitations)
- [Building from source](#building-from-source)
- [License](#license)
- [Credits](#credits)

## Do I need this?

**Does your speaker already show up in the Spotify app on its own? Then no.** This package
gives Spotify Connect to speakers that do not have it. It adds nothing to a speaker that
does.

| Your speaker                                                                                          | Use this package?                                                          |
| ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| No Spotify of its own: an older AV receiver, a DLNA streamer, an AirPort Express, an AirPlay-only box | **Yes.** It becomes a Spotify Connect device.                              |
| Sonos                                                                                                 | No. Sonos has Spotify Connect built in; `spotupnp` skips Sonos by default. |
| A current smart speaker, a TV or streamer with Spotify or Google Cast, a game console                 | No. Use what it has built in.                                              |

Built-in Spotify Connect is as good or better wherever it exists: the music keeps playing
after your phone leaves on any Spotify Connect device, not only on this one, and a built-in
one can play lossless where the speaker supports it, has no NAS in the audio path and has
no bridge that can crash. See [Known limitations](#known-limitations).

## How it works

1. Install the package on your NAS and pick which bridge you need in the wizard.
2. SpotConnect scans your network and finds the speakers you already own — the Denon
   receiver, the Yamaha, the AirPort Express. For each one it creates a virtual Spotify
   Connect device.
3. Open Spotify on your phone and tap the device button. **Your speakers are in the list
   — by name, one entry each. Not your NAS: the actual speakers.** They carry a `+`
   (`Living Room+`), which tells them apart from devices that have Spotify built in.
4. Pick a song and tap `Living Room+`. Spotify hands the stream to your NAS; the NAS
   decodes it and feeds the Denon. Music plays.
5. Your phone now just says _Playing on Living Room+_. It is a remote control, nothing
   more. **Lock it, pocket it, walk out the front door — the music keeps playing.**
6. Someone else opens Spotify on their **Android** phone, taps the same speaker and takes
   over. No pairing, no AirPlay, no handover dance.

Steps 5 and 6 are the point of the whole thing. They are what a real Spotify Connect
speaker does, and what routing phone audio to a speaker cannot do.

## What can I connect?

**UPnP/DLNA renderers** — handled by `spotupnp`. Network receivers and streamers from
before Spotify Connect existed. Upstream explicitly names Sonos, Bose SoundTouch and
Pioneer/Phorus/Play-Fi. As a rule of thumb: if
[AirConnect](https://github.com/eizedev/AirConnect-Synology)'s `airupnp` finds a speaker
today, this finds it too — the discovery stack is the same. That is an expectation, not a
guarantee.

**AirPlay receivers** — handled by `spotraop`. An AirPort Express feeding an old hi-fi,
AirPlay-capable speakers, and Apple TV after a one-time pairing step.

Two honest exclusions:

- **No Chromecast.** AirConnect covers Chromecast through its `aircast` binary.
  SpotConnect has no Chromecast counterpart — it ships `spotupnp` and `spotraop`, nothing
  else.
- **Sonos already does this.** Sonos speakers support Spotify Connect natively, so
  `spotupnp` skips them by default instead of adding a second entry for each. If Sonos is
  all you own, you do not need this package. To bridge them anyway, see
  [CONFIG.md](doc/CONFIG.md#sonos-speakers-are-skipped-by-default).

## I already have AirConnect — do I need this?

If you run AirConnect, your old speakers already show up in the Spotify app. That is real
— but what you are seeing there is an **AirPlay output**, not a **Spotify Connect
device**. The Spotify app lists both in the same picker, which is why they look identical
and behave completely differently.

The difference is who holds the stream:

- **AirConnect:** Spotify servers → your iPhone (which decodes and plays) → AirPlay →
  the bridge → your speaker. Your phone is a link in the audio chain, because AirPlay is
  a push protocol: the source sends.
- **SpotConnect:** Spotify servers → your NAS (which decodes and re-encodes) → your
  speaker. Your phone is a remote control and is not in the audio path at all.

Everything else follows from that:

|                                                  | AirConnect          | SpotConnect                   |
| ------------------------------------------------ | ------------------- | ----------------------------- |
| Your speaker becomes …                           | an AirPlay target   | a real Spotify Connect device |
| Who holds the stream                             | your iPhone         | your NAS                      |
| Phone leaves Wi-Fi or battery dies               | music stops         | **music keeps playing**       |
| Control from Android / Windows / Linux / web     | no                  | **yes**                       |
| Someone else takes over from their own phone     | no                  | yes                           |
| Start it from outside the house, home automation | no                  | yes [^1]                      |
| Apple Music, YouTube, podcasts, system audio     | **yes**             | no                            |
| Chromecast devices                               | **yes** (`aircast`) | no                            |
| Spotify Free                                     | yes                 | probably not [^2]             |

[^1]:
    Only with stored sign-ins, which is the default — see
    [Spotify sign-ins](#spotify-sign-ins).

[^2]:
    Not yet verified. The cspot library SpotConnect builds on documents "Only to be used
    with premium spotify accounts"; SpotConnect itself claims nothing either way. Treat
    this row as unconfirmed until it has been tested.

**In one line:** AirConnect gets everything to your speaker as long as your Apple device
stays in the loop. SpotConnect gets only Spotify there — but without your phone.

The two are complementary, and running both is the normal case. On an iPhone your speaker
then appears twice in Spotify, both times as `Living Room+`: under **Bluetooth and AirPlay**
as AirConnect's AirPlay output, and in the device list as SpotConnect's Spotify Connect
device. Pick the one in the device list. See [doc/OVERVIEW.md](doc/OVERVIEW.md) for running
both on one NAS.

## Why run this on a NAS?

A Spotify Connect device exists only while the bridge behind it is running. On a PC or
laptop that means: machine off, lid closed, asleep — and the speaker disappears from the
Spotify app. You would have to go wake a computer before you could play anything, which
trades the whole point ("my phone does not need to be involved") for a different device
that does need to be involved.

Your NAS is already on. It is usually wired, so mDNS discovery is stable and there is no
sleeping Wi-Fi adapter. DSM starts the package by itself after a reboot, a power cut or a
DSM update. The result is that your speakers sit in the Spotify device list permanently,
the same way a Spotify Connect speaker you bought would.

## Which package do I need?

1. Check your device's CPU architecture on Synology's
   [What kind of CPU does my Synology NAS have?](https://www.synology.com/en-us/knowledgebase/DSM/tutorial/Compatibility_Peripherals/What_kind_of_CPU_does_my_NAS_have)
   page — or just try `x86_64` first if you have any recent Intel/AMD-based NAS, which is
   by far the most common case.
2. Download the matching `SpotConnect-dsm7-<architecture>-<version>.spk` from the
   [latest release](https://github.com/eizedev/SpotConnect-Synology/releases).
3. Install it (see [Install](#install)).

**Running a Synology Router (SRM)?** Use the `arm` package.

**Full architecture matrix and the `-static` fallback:** see
[doc/ARCHITECTURES.md](doc/ARCHITECTURES.md).

> **Older DSM releases are covered.** SpotConnect needs a newer C++ library than older DSM
> releases ship. For `x86_64`, `x86` and `aarch64` the package brings its own and switches to
> it automatically when needed — verified on a DS415+ running DSM 7.1.1, which could not run
> this at all before. **Synology Routers and other 32-bit ARM devices on an older kernel
> cannot run it yet**; that depends on an upstream fix
> ([#78](https://github.com/philippe44/SpotConnect/issues/78)). The package checks at start
> and tells you in plain words if your device is affected. Details in
> [doc/ARCHITECTURES.md](doc/ARCHITECTURES.md).

## Install

1. Open **Package Center** on your Synology device.
2. Click **Manual Install** and upload the `.spk` file.
3. DSM will warn that the publisher is unknown — the package is not signed with a
   Synology developer certificate. Continue.
4. Choose which programs to install. If you are not sure, keep the default and install
   both; each one simply ignores speakers that are not its kind.

   ![Choosing which bridges to install](doc/res/install_selection.png)

5. Confirm the address to bind to and the UPnP port. Both are pre-filled — the IP with
   your NAS's primary address, the port with a value chosen to stay clear of AirConnect
   on the same NAS.

   ![Connection properties](doc/res/install_connection.png)

6. Leave **Keep my speakers signed in** ticked unless you have a reason not to. This is
   what lets a speaker stay in your Spotify device list when no Spotify app is nearby.
   No password is involved — see [Spotify sign-ins](#spotify-sign-ins).

   ![Keeping your speakers signed in](doc/res/install_signin.png)

7. Finish, and start the package if it did not start by itself.

Then open Spotify, play something to your speaker once, and you are done — see
[Spotify sign-ins](#spotify-sign-ins) for why that one playback matters.

**If it will not start**, the package says why in Package Center and in its own log,
rather than leaving you with "Failed to start". The most likely reason on an older device
is covered under [Which package do I need?](#which-package-do-i-need).

**Logs:** `synopkg log SpotConnect`, or read
`/var/packages/SpotConnect/target/log/spotconnect.log` over SSH. Each time the package starts,
it moves a log over 50 MB to a single backup. Between starts the log keeps growing, faster
at a debug level.

### Uninstalling

Everything this package created lives inside its own package folder, so removing the
package removes all of it — settings, log, any custom `config-*.xml`, and the stored
Spotify tokens. No shared folder is left behind, and your speakers are not changed in any
way; they simply stop appearing as Spotify Connect devices.

![What uninstalling removes](doc/res/uninstall_notice.png)

## Spotify sign-ins

**You never enter a Spotify password.** This package deliberately offers no
username/password option, because passing credentials on a command line makes them
readable by every local user through `ps`.

Instead, Spotify issues a reusable, device-specific token the first time you play to a
speaker. SpotConnect stores that token, and from then on the speaker registers itself
with Spotify's servers whenever the package starts. That is what keeps it in your device
list when no Spotify app is nearby, and what makes it reachable from outside your network
or from home automation. Without stored tokens the speaker only appears while a Spotify
app discovers it locally.

The tokens are written to a package-private directory with mode `0700`, owned by the
unprivileged `spotconnect` user the daemons run as. Upstream writes each file `0600`
([#76](https://github.com/philippe44/SpotConnect/issues/76)); the directory is a second
layer, and the reason its location is fixed rather than configurable — a configurable
path invites pointing it at a shared folder, which is the one place they must never be.

**To sign in again** — after switching Spotify accounts, or if a speaker stops responding
— discard the stored token and let a fresh one be issued:

- **From the GUI:** on the next package update, tick **Forget stored Spotify sign-ins**
  in the upgrade wizard. The step is skipped entirely when nothing is stored.
- **By reinstalling:** uninstalling deletes the tokens.
- **Over SSH:** `sudo rm /var/packages/SpotConnect/target/credentials/*.json`, then
  restart the package.

Afterwards, play to each speaker once and it is signed in again.

## Configuration

Most setups need nothing here. Settings live in
`/var/packages/SpotConnect/target/spotconnect.conf`, a plain `KEY=value` file read at
start; restart the package after editing.

| Key                               | Default               | What it does                                      |
| --------------------------------- | --------------------- | ------------------------------------------------- |
| `SYNO_IP`                         | your NAS's IP         | Address both programs bind to                     |
| `SPOTUPNP_ENABLED`                | `1`                   | Run the UPnP/DLNA bridge                          |
| `SPOTUPNP_PORT`                   | `49300`               | UPnP port. Must be above 49152                    |
| `SPOTUPNP_PORTRANGE`              | `49301:128`           | HTTP/RTP port range, for firewall rules           |
| `SPOTUPNP_CODEC`                  | `flc` _(provisional)_ | Format sent to the player                         |
| `SPOTUPNP_CONTENTLENGTH_MODE`     | `0` _(provisional)_   | HTTP content-length handling                      |
| `SPOTUPNP_RATE`                   | `320`                 | Spotify bitrate. Upstream defaults to 160         |
| `SPOTUPNP_NAME_FORMAT`            | `%s+`                 | How devices are named. `%s` is the speaker's name |
| `SPOTUPNP_LOGLEVEL`               | `all=info`            | Log verbosity                                     |
| `SPOTRAOP_ENABLED`                | `1`                   | Run the AirPlay bridge                            |
| `SPOTRAOP_PORTRANGE`              | `49430:128`           | HTTP/RTP port range                               |
| `SPOTRAOP_CODEC`                  | `alac`                | `alac` or `pcm`                                   |
| `SPOTRAOP_RATE`                   | `320`                 | Spotify bitrate                                   |
| `SPOTRAOP_NAME_FORMAT`            | `%s+`                 | How devices are named                             |
| `SPOTRAOP_LOGLEVEL`               | `all=info`            | Log verbosity                                     |
| `SPOTCONNECT_CREDENTIALS_ENABLED` | `1`                   | Store reusable Spotify sign-ins                   |

The port defaults are chosen so this package does not collide with AirConnect on the same
NAS. Full reference, including the upstream `config.xml` and the per-speaker options that
are not exposed here: [doc/CONFIG.md](doc/CONFIG.md).

## Known limitations

- **Spotify only.** Everything that is not Spotify — Apple Music, YouTube, podcast apps,
  system audio — needs AirConnect instead.
- **No Chromecast.**
- **Spotify Premium is probably required** and not yet verified; see the footnote above.
- **No lossless.** Spotify sends this package at most 320 kbit/s Ogg Vorbis, which the NAS
  decodes and re-encodes for the speaker (FLAC by default, so nothing further is lost). A
  speaker with Spotify Connect built in gets what Spotify offers it directly, on Sonos S2
  up to lossless.
- **The NAS is in the audio path.** If the package or the NAS stops, so does the music, and
  `spotupnp` can still crash after days of running
  ([SpotConnect#83](https://github.com/philippe44/SpotConnect/issues/83)).
- **The AirPlay device password (`-L` upstream) is obfuscated, not encrypted.** It is
  XOR plus Base64 in the config file. Do not treat it as a secret at rest.
- **Re-encoding costs CPU** on the NAS, and FLAC costs more than MP3. How much this
  matters on older models has not been measured yet.
- **This is an unofficial, reverse-engineered Spotify integration.** It is not endorsed
  by Spotify, and a change on their side can break it without warning.
- **Synology Routers and other 32-bit ARM devices on an older kernel cannot run this
  yet.** Older DSM releases on `x86_64`, `x86` and `aarch64` are covered by a bundled C++
  library; 32-bit ARM is not, pending an upstream rebuild. Confirmed on an RT2600ac;
  tracked upstream as [#78](https://github.com/philippe44/SpotConnect/issues/78). See
  [doc/ARCHITECTURES.md](doc/ARCHITECTURES.md).

## Building from source

See [doc/BUILD.md](doc/BUILD.md). Note that the packaged binaries come from upstream's
releases and are **not** built here, for a reason explained in that document: the Spotify
client credentials SpotConnect needs are compiled into upstream's release binaries only.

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
