# Changelog

Changes to the **SpotConnect-Synology packaging** — installer scripts, build pipeline,
config handling. For changes to `spotupnp`/`spotraop` themselves, see the upstream
[SpotConnect CHANGELOG](https://github.com/philippe44/SpotConnect/blob/master/CHANGELOG)
(bundled in each release). Format loosely follows
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

The first sentence of each entry in the newest release section becomes the "What's New"
text Package Center shows for an update (see `src/dsm7/info_changelog.sh`), so lead with
what changes for the person installing it. Only the Keep a Changelog categories
(`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`) and `Known issues`
are used; changes that don't affect the installed package go under `### Internal`, which
is left out of that text like any other subsection.

## [Unreleased]

## [0.21.5-20261223] - 2026-12-23

### Changed

- **"What's New" now also lists the changes of SpotConnect versions that were skipped between
  two packages.** It showed only the bundled version's own entries, so an update from 0.21.2
  to 0.21.5 would have left out 0.21.3 and 0.21.4.

### Internal

- The documentation moves to a website, [spotconnect-synology.eize.dev](https://spotconnect-synology.eize.dev/),
  built from `docs/` with Zensical by the new `docs.yml` workflow. The pages from `doc/` move
  to `docs/`, the README's sections move onto the site's pages, and the README keeps a short
  introduction, the install steps and links to the site.
- CI starts `spotupnp` and `spotraop` (x86 builds) and stops the release when one does not
  stay up or reports another version than the package. After an update pull request is
  merged, all checks run before the release is tagged. Both programs that CI starts and
  those it packages come from the new `fetch-upstream.sh`, which checks the download first.
  These changes and the "What's New" one are shared with AirConnect-Synology.

## [0.21.2-20261214] - 2026-12-14

### Changed

- **SpotConnect 0.21.2: Spotify reads a UPnP speaker's volume from the speaker itself.**
  Updated from 0.20.11. `spotupnp` no longer keeps a second copy of the volume next to the
  speaker's own. `spotraop` fixes several volume and mute cases. It also gains `-e` to
  encrypt audio by default; the package does not pass it, so encryption stays as
  `config-raop.xml` sets it (`encryption`, off unless you changed it). Details in the
  [upstream CHANGELOG](https://github.com/philippe44/SpotConnect/blob/master/CHANGELOG).

### Fixed

- **Spotify Connect's own log lines now go to the package log, at the level you set.** The
  cspot library inside both programs used to write them, debug lines included, to DSM's
  general package log in `/var/log/packages`
  ([#25](https://github.com/eizedev/SpotConnect-Synology/issues/25)). They are now the
  `cspot` and `bell` logs in `SPOTUPNP_LOGLEVEL` and `SPOTRAOP_LOGLEVEL`.

### Added

- **Synology models with the `epyc7003` and `epyc7003ntb` platforms can install the
  `x86_64` package.** SynoCommunity added the two platform codes for upcoming models.

### Known issues

- **Sonos speakers still appear a second time through `spotraop`**, as
  `Sonos-XXXXXXXXXXXX+`. Upstream's `spotraop` can now exclude AirPlay devices by name or
  host name (`-n`), but the package does not pass that option yet
  ([#54](https://github.com/eizedev/SpotConnect-Synology/issues/54)). Set
  `SPOTRAOP_ENABLED=0` if all your AirPlay receivers are Sonos.

### Internal

- The stale bot only closes issues labelled `needs-info`, that is issues waiting on the
  reporter. It had closed tracked work and parked defects
  ([#37](https://github.com/eizedev/SpotConnect-Synology/issues/37),
  [#38](https://github.com/eizedev/SpotConnect-Synology/issues/38),
  [#41](https://github.com/eizedev/SpotConnect-Synology/issues/41)), which are reopened.
- Dependabot sends minor and patch updates of the GitHub Actions as one pull request, as in
  AirConnect-Synology; major updates stay separate.

## [0.20.11-20261017] - 2026-10-17

First regular release, no longer a pre-release. It ships the upstream fixes the
pre-release was waiting for.

### Added

- **Older DSM releases can now run the package.** SpotConnect needs `GLIBCXX_3.4.29`, which
  DSM only ships from later 7.x releases, and the `-static` builds are no way out on older
  kernels ([SpotConnect#78](https://github.com/philippe44/SpotConnect/issues/78)). The
  dynamic `x86_64`, `x86` and `aarch64` packages now bundle a matching libstdc++, and
  `start-stop-status` switches to it only when the device's own is too old - decided by an
  actual run, not by comparing versions, so a current DSM keeps its system library. Verified
  end to end on a DS415+ with DSM 7.1.1, which previously could run neither build: installed
  through Package Center, started, played. Adds roughly half a megabyte per package; the
  library is stripped in CI from about 12 MB to about 1.7 MB.

  Pinned by commit and SHA256 in `libstdcxx.json`, like `upstream.json`. Only libstdc++ is
  bundled, never glibc. Ships with its licence (GPLv3 with the GCC Runtime Library
  Exception) and a pointer to its exact source. `validate_spk.sh` checks the library
  matches its package's architecture, and CI fails if a package's library presence
  disagrees with the pin file. Not bundled for `arm` (the only available build predates a
  thread-safety fix in the upstream toolchain), `armv5` or `powerpc` (untested).

### Changed

- **SpotConnect updated from 0.20.8 to 0.20.11.** Upstream now writes stored Spotify
  sign-ins readable only by their owner
  ([SpotConnect#76](https://github.com/philippe44/SpotConnect/issues/76)), no longer puts
  its built-in Spotify client credentials into generated config files
  ([#79](https://github.com/philippe44/SpotConnect/issues/79)), and fixes a crash of
  `spotupnp` while reconnecting to Spotify
  ([#83](https://github.com/philippe44/SpotConnect/issues/83)). The package's `0700`
  directory for the sign-ins stays as a second layer. Details in the
  [upstream CHANGELOG](https://github.com/philippe44/SpotConnect/blob/master/CHANGELOG).

- **Sonos speakers no longer get a second Spotify Connect entry from `spotupnp`.** They
  have Spotify Connect built in, so `Living Room+` next to `Living Room` only doubled the
  list. The new `SPOTUPNP_EXCLUDE_MODELS` key (default `Sonos`) skips them, and an update
  adds it to your config. To bridge them anyway, set it to `""` and restart the package.

### Fixed

- **"What's New" for an automatically published update lists that update's changes.** It
  would have shown the previous release's instead, because the build ran on the commit
  before the release's `CHANGELOG.md` section was added.
- **An update stops when it cannot carry your settings over, instead of continuing
  without them.** If `spotconnect.conf` is missing or cannot be saved, DSM shows a message
  asking for an uninstall and reinstall, and the installed version stays. Edited
  `config-upnp.xml`/`config-raop.xml` are treated the same way. Stored Spotify sign-ins
  still do not stop an update, because a lost one only means playing to that speaker once
  more ([#12](https://github.com/eizedev/SpotConnect-Synology/issues/12)).
- **Package Center shows SpotConnect as running whenever it runs, and Stop always works.**
  Without its config file the package would be shown as stopped while `spotupnp` and
  `spotraop` kept running, with neither Stop nor Run able to do anything. Only starting
  needs the config now.
- **Run after one of the two programs crashed no longer starts the other one twice.**
  Whatever is still running is stopped first.
- With both programs switched off in the config, the package is no longer shown as
  running.

### Known issues

- **`spotupnp` can still crash after running for days.** Upstream fixed the race reported
  in [SpotConnect#83](https://github.com/philippe44/SpotConnect/issues/83) and knows of
  similar ones in the cspot library it builds on. The package does not restart it by
  itself; if your UPnP speakers disappear from Spotify, restart the package. See
  [Troubleshooting](https://spotconnect-synology.eize.dev/troubleshooting/#upnp-speakers-disappear-from-spotify-after-a-few-days).

- **Sonos speakers with AirPlay 2 still appear as `Sonos-<id>+`** through `spotraop`, which
  names them after their host name and cannot recognise them as Sonos. If all your
  AirPlay receivers are Sonos, switch `spotraop` off (`SPOTRAOP_ENABLED=0`).

### Internal

- A merged pull request that changes `upstream.json` without changing the upstream version
  or checksum - such as a fix for an upstream tag that moved - updates the pin without
  publishing a release, as in AirConnect-Synology
  ([AirConnect-Synology#271](https://github.com/eizedev/AirConnect-Synology/issues/271)).
  The upstream bump pull request says when only the tag changes and when the pinned tag
  has no release any more.
- `build.sh` is POSIX `sh` again, like its counterpart in AirConnect-Synology, instead of
  being declared and checked as bash although it uses no bash features. That leaves
  `fetch-libstdcxx.sh` as the only bash script, which `doc/CONVENTIONS.md` now records
  along with the reason.
- `doc/CONVENTIONS.md` records where this package deliberately departs from
  AirConnect-Synology, whose own `doc/CONVENTIONS.md` describes the conventions the two
  share. The design notes that used to sit at the bottom of this file moved there, so the
  information exists in one place.
- The package version is now read from `upstream.json`'s `version` field instead of being
  passed in as the upstream tag. Both are the same string today, but upstream publishes
  pre-release tags such as `0.20.9-0` that carry version `0.20.9`, and the release tag was
  already built from `version` - so a release would have shipped a git tag and a package
  version that disagreed.
- `build.sh` now lists the packages it actually built instead of printing an example
  filename with the project name, architecture and version typed into it.
- Package Center now shows a "What's New" text for an update, generated at build time by
  `src/dsm7/info_changelog.sh` from the newest released section of this file plus
  upstream's entries for the bundled version. Taken over unchanged from
  AirConnect-Synology so both projects behave identically; everything project-specific is
  an argument, and the Makefile derives names and URLs from `INFO` and `upstream.json`
  rather than repeating them. `validate_spk.sh` now treats `INFO`'s `changelog` field as
  mandatory, so a build that loses the text fails instead of shipping quietly.
- Documentation: troubleshooting now covers a speaker appearing twice in Spotify when
  SpotConnect runs on two machines on the same network.
- The release and release-date badges showed "no releases or repo not found" even though a
  release existed: GitHub's "latest release" deliberately skips pre-releases, and so do the
  default shields.io badges. They now use `?include_prereleases` and the `release-date-pre`
  variant, and links point at the releases list rather than through `/releases/latest`.
- A tag ending in `-pre`, `-rc*`, `-beta*` or `-alpha*` now publishes as a GitHub
  pre-release on its own. The first one had to be marked by hand after the fact.
- The weekly upstream check names the package after the version in the upstream asset
  name, not the upstream tag, and warns in the bump pull request when the two disagree or
  the version would not go up
  ([#13](https://github.com/eizedev/SpotConnect-Synology/issues/13)).
- The GitHub release text names the upstream version rather than its tag.
- `tests/upgrade_state.sh`, ported from AirConnect-Synology, runs `preupgrade`, the upgrade
  wizard and `postupgrade` against prepared installations in CI: sign-ins kept or
  forgotten, a config predating current keys, and the cases where the update has to stop
  ([#12](https://github.com/eizedev/SpotConnect-Synology/issues/12)).
- `tests/start_stop_status.sh`, ported from AirConnect-Synology, runs
  `status`/`stop`/`start` against broken states in CI.

- Settings and stored sign-ins are parked in `/tmp/<package>-upgrade` during an update when
  the system provides no upgrade folder, as SRM does not; same change as AirConnect-Synology
  ([AirConnect-Synology#277](https://github.com/eizedev/AirConnect-Synology/issues/277)).
  No router can run this package yet, so nothing changes for users today.

## [0.20.8-20260917-pre] - 2026-09-17

First release, deliberately published as a **pre-release**. The packaging is complete and
verified end to end on a DS923+ (DSM 7.4.1), but compatibility beyond that one device is
largely unmeasured, and an upstream problem decides whether older Synology hardware can run
this build at all - see Known issues below.

### Added

- DSM 7 package for upstream SpotConnect 0.20.8. The pinned release is verified against a
  SHA256 checksum before anything is built from it. Twelve architecture packages:
  `arm`, `armv5`, `aarch64`, `powerpc`, `x86`, `x86_64`, each with a `-static` twin.
- Install wizard for choosing `spotupnp`, `spotraop` or both, the bind address and the
  UPnP port.
- Spotify sign-ins are stored so speakers stay in your device list, in a package-private
  directory only this package can read. Upstream writes those
  files with no `chmod` of its own, so the directory is what protects them. The path is
  derived rather than configurable, so it cannot be pointed at a shared folder.
- Upgrade wizard option to forget stored sign-ins, for switching Spotify accounts or
  re-acquiring a token that stopped working. The step is skipped when nothing is stored.
- Config and stored sign-ins survive package upgrades.
- Tuned defaults, so nothing has to be looked up. Bitrate 320 where upstream defaults to
  160, fixed HTTP/RTP port ranges for firewall rules, and ports chosen to stay clear of
  AirConnect on the same NAS.
- The package now says why it cannot start, instead of a bare "Failed to start". It runs
  the binary once before starting it and, if it
  cannot run on this device, puts the real reason into the package log and into Package
  Center instead of a bare "Failed to start" with the cause buried in
  `/var/log/packages/`. It distinguishes a too-old libstdc++ (answer: install the
  `-static` package) from a binary that crashes outright (answer: this device cannot run
  this build), and reports the signal when a binary dies without printing anything.

### Known issues

- **Some older devices cannot run SpotConnect 0.20.8 at all**, and this is upstream rather
  than packaging. The dynamic builds need `GLIBCXX_3.4.29`, which older DSM releases do
  not ship; the `-static` builds, which would otherwise solve that, terminate with
  `SIGSEGV` on startup on kernels below the 4.4.255 they declare. Measured: DS923+
  (DSM 7.4.1, kernel 4.4.302+) works; DS415+ (DSM 7.1.1, kernel 3.10.108) and RT2600ac
  (SRM 1.3.2, kernel 4.4.60) fail both ways. Reported as
  [SpotConnect#78](https://github.com/philippe44/SpotConnect/issues/78). The same crash
  affects AirConnect's static builds on the same hardware, so it is not specific to this
  project.
  Upstream has looked at it and has no fix yet, having not changed its build tools.
- Three smaller upstream issues found while packaging are already fixed in SpotConnect
  0.20.9. That release is still a pre-release upstream, so this package continues to ship
  0.20.8 and the behaviour below is what it has today:
  [#76](https://github.com/philippe44/SpotConnect/issues/76) credential files written
  world-readable (the package's `0700` directory covers this, and will remain as a second
  layer), [#77](https://github.com/philippe44/SpotConnect/issues/77) `-t` exiting 1 on
  success, and [#79](https://github.com/philippe44/SpotConnect/issues/79) the built-in
  Spotify client credentials being written into generated config files in clear text.

### Internal

Not part of the installed package, so none of this reaches Package Center.

- `tests/validate_elf.py` and `tests/validate_spk.sh`, carried over from
  AirConnect-Synology. `validate_elf.py` was extended to also collect `GLIBCXX_` and
  `CXXABI_` symbol versions, not just `GLIBC_`. That was a real gap rather than a nicety:
  `"GLIBCXX_3.4.29".startswith("GLIBC_")` is false, so the C++ requirements were silently
  dropped and the tool reported `max_glibc=2.17` — "runs anywhere" — for binaries that
  cannot start on DSM 7.1.
- CI: build and validate every architecture on each push and pull request; publish a
  release with `SHA256SUMS` on a tag; super-linter; a tokenless Semgrep scan; and a weekly
  upstream check that opens a version-bump PR when philippe44/SpotConnect publishes a new
  release. That last one exists because the sibling project sat two years behind upstream
  without anyone noticing. The bump PR is never auto-merged, and it names the Linux
  architectures present in the new upstream archive so a changed build matrix is visible
  before merging rather than after.
- Documentation: README plus `doc/OVERVIEW.md`, `doc/ARCHITECTURES.md`, `doc/CONFIG.md`,
  `doc/TROUBLESHOOTING.md`, `doc/BUILD.md`.

Where this package deliberately differs from AirConnect-Synology — no shared folder, no
username/password option, a separate command line per binary, no DSM 5/6 line — is
recorded in [Packaging conventions](https://spotconnect-synology.eize.dev/conventions/), with the reason for each.
