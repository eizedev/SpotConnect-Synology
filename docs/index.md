# SpotConnect for Synology

**Your old speakers, in the Spotify app, as real devices.**

A Synology package for [SpotConnect](https://github.com/philippe44/SpotConnect): it makes
UPnP/DLNA and AirPlay speakers appear in Spotify as genuine **Spotify Connect** devices.
Your NAS holds the stream, not your phone — so the music keeps playing when you walk out
of the door, and anyone in the house can take over from any Spotify app, Android
included.

[Install it](install.md){ .md-button .md-button--primary }
[Download the latest release](https://github.com/eizedev/SpotConnect-Synology/releases/latest){ .md-button }

!!! success "Verified"

    On a DS923+ (DSM 7.4.1): both bridges start, speakers appear individually in Spotify,
    playback works, control transfers between devices and between people, playback
    survives the controlling phone going offline, and it runs alongside AirConnect with no
    port conflict.

!!! question "Not verified"

    Whether Spotify Free works, and what re-encoding costs on an older NAS — the two
    configuration defaults marked _provisional_ depend on the latter. Synology Routers and
    other 32-bit ARM devices on an older kernel cannot run it yet; see
    [Architectures](architectures.md).

!!! warning "Known issue"

    `spotupnp` can crash after running for days, from a race in the cspot library it is
    built on. Upstream fixed the case reported here and knows of others
    ([SpotConnect#83](https://github.com/philippe44/SpotConnect/issues/83)). The package
    does not restart it on its own; restart the package if your UPnP speakers disappear
    from Spotify.

If it works, or does not, on a device not listed above, saying so in an
[issue](https://github.com/eizedev/SpotConnect-Synology/issues) is the single most useful
thing you can contribute right now.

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
no bridge that can crash. See [Known limitations](limitations.md).

Already running AirConnect? It does a different job; see
[SpotConnect or AirConnect](airconnect.md).

## How it works

Spotify Connect is not "sending audio to a speaker". It is the opposite: the **speaker**
holds a session with Spotify's servers and pulls the audio itself. Your phone only tells
it what to play. Most speakers made before roughly 2015 cannot do that. They speak
UPnP/DLNA or AirPlay and accept an audio stream, but only if something else holds the
session and does the work. SpotConnect is that something else, and this package makes
your NAS run it.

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

Two exclusions:

- **No Chromecast.** AirConnect covers Chromecast through its `aircast` binary.
  SpotConnect has no Chromecast counterpart — it ships `spotupnp` and `spotraop`, nothing
  else.
- **Sonos already does this.** Sonos speakers support Spotify Connect natively, so
  `spotupnp` skips them by default instead of adding a second entry for each. If Sonos is
  all you own, you do not need this package. To bridge them anyway, see
  [Configuration](configuration.md#sonos-speakers-are-skipped-by-default).

## Why run this on a NAS?

Nothing stops you running SpotConnect on any always-on Linux box, and upstream documents
exactly that. The argument for the NAS is that a Spotify Connect device only exists while
its bridge runs:

- A laptop sleeps. The speaker vanishes from the device list, and you are back to waking
  a machine before you can play anything — the exact dependency this was supposed to
  remove.
- A NAS is already on, usually wired. Wired matters more than it sounds: discovery is
  mDNS multicast, and a sleeping or power-saving Wi-Fi adapter is a common cause of
  speakers appearing and disappearing.
- DSM owns the lifecycle. Autostart after reboot, restart after a DSM update, install and
  upgrade through Package Center, logs through `synopkg log`. None of that has to be
  built or maintained by you.
- A Raspberry Pi does all of the above too. If you already have one running, it is a
  perfectly good host. The point is that most people with a Synology already own the
  always-on machine and do not need a second one.

What the package adds beyond "the binary, but on a NAS": a wizard instead of command-line
flags, tuned defaults instead of upstream's bare ones, log rotation, a restricted
directory for the Spotify tokens, and config that survives upgrades.

## License and credits

MIT, see [LICENSE](https://github.com/eizedev/SpotConnect-Synology/blob/main/LICENSE). The
packaged `spotupnp`/`spotraop` binaries are upstream's work and carry upstream's own MIT
license, bundled in every package.

- [philippe44](https://github.com/philippe44) for
  [SpotConnect](https://github.com/philippe44/SpotConnect) — this package is only the
  Synology wrapper around it.
- [cspot](https://github.com/feelfreelinux/cspot) for the Spotify Connect implementation
  underneath.
- Sibling project: [AirConnect-Synology](https://github.com/eizedev/AirConnect-Synology),
  whose packaging this is built on.
