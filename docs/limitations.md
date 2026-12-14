# Known limitations

## Spotify only

Everything that is not Spotify — Apple Music, YouTube, podcast apps, system audio — needs
[AirConnect](airconnect.md) instead.

## No Chromecast

Upstream ships `spotupnp` and `spotraop` only. AirConnect covers Chromecast through
`aircast`.

## Spotify Premium is probably required

cspot, the library underneath, documents "Only to be used with premium spotify accounts".
SpotConnect itself says nothing about it. This has not been tested with a free account,
and until it has, treat it as likely but unconfirmed.

## No lossless

Spotify sends this package at most 320 kbit/s Ogg Vorbis, which the NAS decodes and
re-encodes for the speaker (FLAC by default, so nothing further is lost). A speaker with
Spotify Connect built in gets what Spotify offers it directly, on Sonos S2 up to lossless.

Sound quality is not the reason to use this. Bridging over AirPlay and bridging over
Spotify Connect both end up re-encoding a lossy source once; with FLAC, do not expect to
hear a difference. The reason to use this is control and independence from the phone.

## The NAS is in the audio path

If the package or the NAS stops, so does the music, and `spotupnp` can still crash after
days of running ([SpotConnect#83](https://github.com/philippe44/SpotConnect/issues/83)).
Restart the package if your UPnP speakers disappear from Spotify.

## Re-encoding costs CPU

The NAS decodes Vorbis and re-encodes to whatever the speaker takes. FLAC is upstream's
recommendation and the most expensive; MP3 is much cheaper. How much this matters on an
older model has not been measured, so the shipped codec default is provisional; see
[Codec choice](configuration.md#codec-choice).

## The AirPlay device password is obfuscated, not encrypted

`spotraop`'s `-L` option stores an AirPlay speaker password in the config file as XOR
plus Base64. That is scrambling, not protection. Anyone who can read the file can recover
it.

## This is an unofficial Spotify integration

SpotConnect talks to Spotify through a reverse-engineered client. It is not endorsed by
Spotify, it is not covered by any guarantee from them, and a server-side change can break
it at any time. Upstream has had to react to exactly that before — the switch to an
application client ID in 0.20.0 came from Spotify closing off part of the Web API.

## Older 32-bit ARM devices cannot run it yet

Synology Routers and other 32-bit ARM devices on an older kernel cannot run this yet.
Older DSM releases on `x86_64`, `x86` and `aarch64` are covered by a bundled C++ library;
32-bit ARM is not, pending an upstream rebuild. Confirmed on an RT2600ac; tracked upstream
as [SpotConnect#78](https://github.com/philippe44/SpotConnect/issues/78). See
[Architectures](architectures.md).
