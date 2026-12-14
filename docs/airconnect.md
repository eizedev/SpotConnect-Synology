# SpotConnect or AirConnect

If you run [AirConnect](https://github.com/eizedev/AirConnect-Synology), your old speakers
already show up in the Spotify app. That is real — but what you are seeing there is an
**AirPlay output**, not a **Spotify Connect device**. The Spotify app lists both in the
same picker, which is why they look identical and behave completely differently.

The difference is who holds the stream:

- **AirConnect:** Spotify servers → your iPhone (which decodes and plays) → AirPlay →
  the bridge → your speaker. Your phone is a link in the audio chain, because AirPlay is
  a push protocol: the source sends.
- **SpotConnect:** Spotify servers → your NAS (which decodes and re-encodes) → your
  speaker. Your phone is a remote control and is not in the audio path at all.

## Two audio paths, side by side

Say you own an old Denon receiver on the network and you also run AirConnect.

**Playing to it from Spotify over AirPlay (what AirConnect gives you):**

```text
Spotify servers
      |
      v
  your iPhone            <- decodes the stream, plays it, must stay connected
      |  AirPlay (push)
      v
  AirConnect on the NAS
      |  UPnP
      v
  the Denon
```

The phone is a link in the chain. Walk out of Wi-Fi range and the chain breaks.

**Playing to it as a Spotify Connect device (what this package gives you):**

```text
Spotify servers
      |
      v
  SpotConnect on the NAS  <- holds the session, decodes Vorbis, re-encodes
      |  UPnP
      v
  the Denon

  your phone  ---- control messages only ---->  (not in the audio path)
```

The phone is a remote. It can go flat, go away, or be replaced by a completely different
device mid-song.

## What follows from that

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

[^1]: Only with stored sign-ins, which is the default — see [Spotify sign-ins](sign-ins.md).

[^2]: Not yet verified; see [Known limitations](limitations.md#spotify-premium-is-probably-required).

**In one line:** AirConnect gets everything to your speaker as long as your Apple device
stays in the loop. SpotConnect gets only Spotify there — but without your phone.

Day to day, that means:

- Tap `Kitchen+` in Spotify in the morning and take the phone with you into the bathroom.
  The music stays in the kitchen.
- The amplifier in the workshop keeps playing while the phone charges in another room.
- A guest opens Spotify on their own phone and takes over the speaker. No pairing, no
  "please connect to our Wi-Fi first" beyond being on the network.
- An **Android** household gets this at all. AirPlay does not exist there, so bridging
  Spotify through AirPlay is simply not an option — this is the single clearest reason to
  add SpotConnect next to AirConnect.
- Home automation can drive it. Because a signed-in speaker registers itself with
  Spotify's servers, it is addressable from Spotify's Web API and from integrations built
  on it, so "play this playlist on the old amplifier at 07:00" becomes something you can
  script. Routing phone audio can never be scripted that way.
- You can start playback from outside the house. The audio still comes from the NAS on
  your LAN; it is the control that is remote.

The last two only work with stored sign-ins, which is the default. See
[Spotify sign-ins](sign-ins.md) for what is stored and why no password is involved.

## Running both on one NAS

This is the normal case, not an edge case, and the two do different jobs:

| You want …                                               | Use                                           |
| -------------------------------------------------------- | --------------------------------------------- |
| Spotify, controlled from any platform, phone-independent | SpotConnect                                   |
| Apple Music, YouTube, a podcast app, system audio        | AirConnect                                    |
| Chromecast devices                                       | AirConnect (`aircast`)                        |
| Spotify on a Sonos                                       | Neither — Sonos does Spotify Connect natively |

A speaker bridged by both then shows up in two places in the Spotify app on an iPhone:
under **Bluetooth and AirPlay** as AirConnect's AirPlay output, and in the device list as
SpotConnect's Spotify Connect device. Both are called `Living Room+`: the trailing `+` is
the upstream default of both projects (`-N "%s+"`). Pick the one in the device list. If you
prefer other names, `SPOTUPNP_NAME_FORMAT` and `SPOTRAOP_NAME_FORMAT` take any C format
string with `%s` for the speaker's name.

Sonos speakers are not bridged by `spotupnp` by default, because they have Spotify Connect
built in; see [Configuration](configuration.md#sonos-speakers-are-skipped-by-default).

**Ports.** Both packages run a UPnP stack and both would otherwise want the same default
port. This package ships defaults that stay out of AirConnect's way:

| Package                | UPnP port | HTTP/RTP range |
| ---------------------- | --------- | -------------- |
| AirConnect `airupnp`   | 49154     | 49155–49282    |
| SpotConnect `spotupnp` | 49300     | 49301–49428    |
| SpotConnect `spotraop` | —         | 49430–49557    |

Coexistence on one NAS is **verified**: on a DS923+ running both packages, all four
processes (`spotupnp`, `spotraop`, `airupnp`, `aircast`) run at the same time with no port
conflict, and each speaker shows up twice in the Spotify picker — once plain, once with
the `+`. If you do hit a conflict after changing ports yourself, `SPOTUPNP_PORT` is the
knob, and it must stay above 49152.
