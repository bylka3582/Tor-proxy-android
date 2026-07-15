<div align="center">

# Tor-proxy — Android

### *by bylka*

Open blocked sites and apps through the **Tor** network. Turn it on, wait, tick
the apps that need it. Nothing else to configure.

</div>

> **This is not the official Orbot.** Tor-proxy is an independent, modified build
> of [Orbot](https://orbot.app) (© 2009–2026 Nathan Freitas, The Guardian
> Project). It is not endorsed by or affiliated with The Guardian Project or the
> Tor Project. If you want upstream Orbot, get it from
> [orbot.app](https://orbot.app) or
> [guardianproject/orbot-android](https://github.com/guardianproject/orbot-android).

## What is different from Orbot

Orbot already does the hard part — Tor, Snowflake, per-app VPN routing. This fork
narrows it to one job and removes the decisions:

| | Orbot | Tor-proxy |
|---|---|---|
| Scope of routing | selected apps, or the **whole device** if none are chosen | **only** the apps you tick — never the whole device |
| First connection | pick a transport yourself | Smart mode by default: it finds a working bridge on its own |
| Guide | — | a step-by-step Instructions tab (Russian) |
| Extras | Kindness mode, onion services, client auth | removed — out of scope here |

The per-app change is the important one. In `OrbotVpnManager.doAppBasedRouting`,
upstream falls back to routing everything when no app is selected; here that
fallback is gone and `setupTun2Socks` returns before `establish()`, so with
nothing ticked the tunnel is never raised and no traffic is captured at all.

There is also a **Windows client** with the same purpose, built as a local SOCKS5
proxy instead of a VPN: [bylka3582/Tor-proxy](https://github.com/bylka3582/Tor-proxy).

## Download

APKs ship from the main repository's releases:

- [**Tor-proxy-by-bylka-arm64.apk**](https://github.com/bylka3582/Tor-proxy/releases/latest/download/Tor-proxy-by-bylka-arm64.apk) — for almost every modern phone
- [**Tor-proxy-by-bylka-universal.apk**](https://github.com/bylka3582/Tor-proxy/releases/latest/download/Tor-proxy-by-bylka-universal.apk) — if the first one refuses to install

Android 7.0 or newer. All releases: <https://github.com/bylka3582/Tor-proxy/releases>

## Reading the changes

The `tor-proxy` branch is a single commit on top of the upstream tag
`17.9.0-BETA-3-tor-0.4.8.22`, so the entire diff against Orbot is readable in one
view. `master` is left as untouched upstream code.

## Building

Requires JDK 21, Android SDK 36, NDK 28.2, and `git` on PATH (the build calls
`git describe`). The signing config is read from `keystore.properties` in the
repo root — not committed, see [.gitignore](.gitignore).

```bash
git clone --recursive https://github.com/bylka3582/Tor-proxy-android
cd Tor-proxy-android
./gradlew assembleFullpermRelease
```

Two things worth knowing if you build this yourself:

- **On Windows**, clone with symlinks enabled (`git clone -c core.symlinks=true --recursive`).
  Without it the headers inside the `hev-socks5-tunnel` submodule arrive as small
  text stubs instead of links, and the native build fails with errors like
  `unknown type name HevObjectAtomic`.
- The build does **not** refresh `builtin-bridges.json` from
  `bridges.torproject.org`: that host is blocked on the very networks this app is
  meant for, so the build must never depend on reaching it. The committed bridge
  list is the one known to work.

Native code comes from [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel)
as a submodule, exactly as upstream.

## Viewing logs

`tor` runs as its own Linux process, so its logs do not appear in Android Studio:

```bash
adb logcat --pid=$(adb shell pidof -s "com.bylka.torproxy") -v color      # app
adb logcat --pid=$(adb shell pidof -s "com.bylka.torproxy:tor") -v color  # tor
```

## License

The Tor-proxy changes, interface and branding are **MIT**, © 2026 bylka.

The underlying Orbot code stays under its own **3-clause BSD** license — see
[LICENSE](LICENSE), which also carries the notices for Tor and the other bundled
components. Those notices are reproduced inside the app under **More → About**.

**Copyright &#169; 2009-2026, Nathan Freitas, The Guardian Project**
