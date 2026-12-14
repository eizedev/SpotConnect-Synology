# Install

## Which package do I need?

1. Look up your device's CPU architecture on Synology's
   [What kind of CPU does my Synology NAS have?](https://www.synology.com/en-us/knowledgebase/DSM/tutorial/Compatibility_Peripherals/What_kind_of_CPU_does_my_NAS_have)
   page — or just try `x86_64` first if you have any recent Intel/AMD-based NAS, which is
   by far the most common case.
2. Download the matching `SpotConnect-dsm7-<architecture>-<version>.spk` from the
   [latest release](https://github.com/eizedev/SpotConnect-Synology/releases/latest).

The packages need **DSM 7 or newer**. [Architectures](architectures.md) has the full
list of platform codes, the Synology Routers, and the `-static` variant.

!!! note "Older DSM releases are covered"

    SpotConnect needs a newer C++ library than older DSM releases ship. For `x86_64`, `x86`
    and `aarch64` the package brings its own and switches to it automatically when
    needed — verified on a DS415+ running DSM 7.1.1. **Synology Routers and other 32-bit
    ARM devices on an older kernel cannot run it yet**; that depends on an upstream fix
    ([SpotConnect#78](https://github.com/philippe44/SpotConnect/issues/78)). The package
    checks at start and tells you in plain words if your device is affected.

## Install the package

1. Open **Package Center** on your Synology device.
2. Click **Manual Install** and upload the `.spk` file.
3. DSM will warn that the publisher is unknown — the package is not signed with a
   Synology developer certificate. Continue.
4. Choose which programs to install. If you are not sure, keep the default and install
   both; each one simply ignores speakers that are not its kind.

    ![Choosing which bridges to install](assets/install_selection.png)

5. Confirm the address to bind to and the UPnP port. Both are pre-filled — the IP with
   your NAS's primary address, the port with a value chosen to stay clear of AirConnect
   on the same NAS.

    ![Connection properties](assets/install_connection.png)

6. Leave **Keep my speakers signed in** ticked unless you have a reason not to. This is
   what lets a speaker stay in your Spotify device list when no Spotify app is nearby.
   No password is involved — see [Spotify sign-ins](sign-ins.md).

    ![Keeping your speakers signed in](assets/install_signin.png)

7. Finish, and start the package if it did not start by itself.

Then open Spotify, play something to your speaker once, and you are done — see
[Spotify sign-ins](sign-ins.md) for why that one playback matters.

**If it will not start**, the package says why in Package Center and in its own log,
rather than leaving you with "Failed to start". The most likely reason on an older device
is covered under [Which package do I need?](#which-package-do-i-need). Everything else is
in [Troubleshooting](troubleshooting.md).

## Logs

`synopkg log SpotConnect`, or read `/var/packages/SpotConnect/target/log/spotconnect.log`
over SSH. Each time the package starts, it moves a log over 50 MB to a single backup.
Between starts the log keeps growing, faster at a debug level.

## Uninstalling

Everything this package created lives inside its own package folder, so removing the
package removes all of it — settings, log, any custom `config-*.xml`, and the stored
Spotify tokens. No shared folder is left behind, and your speakers are not changed in any
way; they simply stop appearing as Spotify Connect devices.

![What uninstalling removes](assets/uninstall_notice.png)
