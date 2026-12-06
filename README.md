# cleanFrameTV

A family-friendly **step forward from [CleanFrame](https://github.com/nthnclrk/CleanFrame)** for Samsung The Frame. It keeps CleanFrame's quiet home screen — your apps, a photograph and the time, driven by the TV remote — and takes it further for a household: a **child lock**, **curated apps**, a **larger wallpaper set**, an **HDMI Source** tile, and a tile for our own companion app **myTV** — without the questionable show and movie recommendations.

![cleanFrameTV Home — Netflix, Disney+, Hulu, Prime Video, Plex and an HDMI Source tile over a coastal wallpaper](docs/images/cleanframetv-home.jpg)

> **Built on [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame) v0.7.0** (tag `upstream-0.7.0-baseline`), used and modified under the MIT licence. All credit for the original launcher goes upstream; this fork adds the family-friendly changes. See **[what's different in this fork](docs/family-features.md)** for the full feature tour, and **[docs/my-tvs/](docs/my-tvs/README.md)** for the per-TV compatibility check, rollout steps and rollback plan.
> **Companion app:** we're building **myTV**, a personal IPTV player for Samsung The Frame, to accompany it. myTV has its own tile in the launcher here (work in progress; the app itself lives in a separate project).

CleanFrame was built for one TV — a single Samsung The Frame running Tizen — and shared as a starting point to build on. cleanFrameTV is that build: the same foundation, adapted for family use and shared in turn so other households can fork it and go further.

**Use it at your own risk.** The web launcher targets Tizen 5.0 and later for installation, with [owner reports](docs/compatibility.md) across several models. That minimum is not a promise that every device flow is verified. The TV setup scripts and native Home helpers still reflect specific computers and firmware, so adapt them and test on your own hardware.

I highly recommend forking it and building on top of it, ideally with a coding agent that can help you understand and adapt the setup. Start with the browser preview, make the interface your own, then work through TV installation when you're ready. Native Home/startup changes need particular care; the setup guide covers the risks and recovery steps.

## What's different in this fork

Here's each family addition in turn. Everything is driven by the TV remote and previewed live from one Settings screen.

The captures below are **browser previews** using the bundled public fonts — not photographs of a TV, and not proof of on-device compositing. App launches and Samsung screens need a real TV.

### One Settings screen

Background, Layout, Typography and Focus, plus the family additions **Apps on Home** and **Child lock** — all in one remote-friendly list.

![CleanFrame Settings, including Apps on Home and Child lock](docs/images/family-settings.jpg)

### Child lock

Set a 4-digit PIN, then choose which apps require it before they open.

![Child lock — set a 4-digit PIN](docs/images/family-child-lock.jpg)

### Apps on Home

Reorder the apps on Home and move them between **Home** and **More**, with undo. The **myTV** tile sits at the top of More with its own mark.

![Apps on Home editor with the myTV tile in More](docs/images/family-apps-mytv.jpg)

### Wallpaper gallery

Fifteen bundled backgrounds, browsed with a live Home preview; your selection and rotation are saved locally.

![Wallpaper gallery with a live Home preview](docs/images/family-wallpapers.jpg)

### Background

Choose a photo, light or dark background, pick a wallpaper and a rotation mode — all previewed live.

![Background settings with live preview](docs/images/family-background.jpg)

Full write-up: **[what's different in this fork](docs/family-features.md)**. For the per-TV compatibility check, rollout steps and rollback plan, see **[docs/my-tvs/](docs/my-tvs/README.md)**.

## Try the interface

You need Node.js 22.13+ (22 LTS), or 24+, and Python 3.10+ to run the browser preview.

```sh
git clone https://github.com/nathanburrows/cleanFrameTV.git
cd cleanFrameTV
npm ci
npm run dev:public
```

Open [localhost:4795/home/](http://localhost:4795/home/). Use the arrow keys, Enter and Escape, or click the controls. App launches and Samsung screens require a TV; the preview reports that limitation when you select them.

The public preview uses the included Manrope, Geist and Newsreader fonts.

## What you can change

- Choose a List or Dock layout, with icons, names or both.
- Use a photograph, light or dark background, with a simple 12-hour clock.
- Adjust typography, focus and glass materials through the same Settings interface.
- Choose and reorder Home apps, move apps between Home and More with undo, and discover installed apps on the TV.
- Set a 4-digit child-lock PIN and pick which apps require it before they open.
- Select from fifteen wallpapers and save your preferences locally.
- Open Settings → Samsung → Inputs to choose a discovered HDMI source.

The glass and blur are rendered ahead of time. The TV loads the finished images and uses transforms and opacity for focus feedback.

## Use a coding agent

Open this repo in a local coding agent and give it a bounded change:

```text
Read AGENTS.md, docs/development.md and docs/interaction-behaviour.md.
Help me adapt CleanFrame. Start with the public-font browser preview.
My first change is: <describe one change>.
Preserve remote navigation, saved preferences and the ES5 runtime.
Run the source checks and relevant browser checks. Show the result.
This task is browser-only: do not connect to a TV, sign or install a
package, or change Home/startup settings.
```

See [working with an agent](docs/for-agents.md) for the TV setup prompt and the distinction between UI work, app installation and native Home changes. An agent needs local computer access for TV work; a hosted chat cannot reach your TV merely by reading this repo.

## Put it on a TV

Use the staged [Samsung The Frame setup guide](docs/agent-tv-setup-guide.md) to understand the process used on my TV and adapt it to yours. It covers the remote's Developer Mode sequence, official Samsung tools, your own certificates and app identity, installation, visible checks and recovery.

The [latest release](https://github.com/nthnclrk/CleanFrame/releases/latest) includes an unsigned, public-font widget for inspection and adaptation. For your installation, build from source using your own identity in `.local/signing.json` and sign with your own certificates. The download is not a ready-to-install signed package.

Signing supports an ignored `.local/signing.json` based on `signing.example.json`: select your SDK, existing certificate profile and your own SDK-generated app identity. See [local signing setup](docs/development.md#local-tv-tools-and-signing). The TV installation commands and native Home helper still contain reference-machine assumptions. Your agent must check the installed-app IDs and each device stage with you. Installing the app and assigning the remote Home button are separate steps.

| Area | Evidence and limits |
| --- | --- |
| Reference hardware | Samsung QA55LS03DAWXXY / LS03D, firmware 2130.0, Tizen 9.0, 32-bit ARM |
| App installation | Signed installation and launch commands succeeded through 0.6.1. Latest rendering and remote feel still need physical observation. |
| App launch and Home | Netflix/YouTube launch and physical Home from Netflix were confirmed on the reference setup. |
| Still open | Normal power-on after streaming/Art Mode, corrected Smart Hub escape and native Art Mode destinations need definite physical checks. |
| Other TVs | Web installation target: Tizen 5.0+. See the attributed [device reports](docs/compatibility.md) for tested flows and omissions. Android TV, Google TV, LG webOS and Roku need separate implementations. |

The optional [2020 LS03T profile](scripts/native-home/frame-2020/README.md) supplies experimental owner-configured native source. It leaves the reference helper unchanged and is not an unattended installer.

The detailed [device record](docs/tv-status.md) separates observed results from SDK responses. Native Home/startup uses undocumented, guarded helpers; it is optional and can fail after firmware changes. Keep a recovery baseline before attempting that work. The app can be opened manually without it.

## Develop and check

```sh
npm run check
npm run check:tools
npx playwright install chromium
CLEANFRAME_PUBLIC_FONTS=1 npm run check:browser
npm run check:public
npm run export:public
```

`npm run check`, including its `check:device` command, runs only source checks and synthetic device-adapter tests. It never connects to a TV. The browser checks use isolated Chromium profiles and a loopback preview. They never contact a TV. The public export creates `dist/CleanFrame-public-unsigned.wgt`, with public fonts and notices. It needs your own identity and signing before installation. It does not certify asset redistribution rights or device compatibility.

| Location | Purpose |
| --- | --- |
| `app/` | Current packaged UI and runtime assets |
| `scripts/` | Preview, validation, asset generation and reference TV tools |
| [Development](docs/development.md) / [testing](docs/testing.md) | Runtime map, preferences, checks and device boundaries |
| [Assets](docs/assets.md) / [third-party notices](THIRD_PARTY_NOTICES.md) | Rendering recipes, font separation and asset provenance |
| [Asset sources](docs/asset-sources.md) | Photo credits and verification of the bundled third-party assets |
| `.local/`, `dist/` | Ignored private setup, recovery data, generated files and packages |

## Contribute

Fork it, experiment and build something that suits your TV. If you find a useful fix or improve the setup instructions, contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before a larger change. Reports should include model, firmware and the observed result, with private identifiers removed.

## Licence and credits

**cleanFrameTV is a fork of [CleanFrame](https://github.com/nthnclrk/CleanFrame) by Nathan Clark ([@nthnclrk](https://github.com/nthnclrk)), used and modified under the MIT licence.** All credit for the original launcher goes to the upstream project; this fork only adds the family-friendly changes described in [what's different in this fork](docs/family-features.md). The original copyright is retained in the [LICENSE](LICENSE).

CleanFrame's original code and documentation use the [MIT licence](LICENSE). Fonts, photographs and logos retain their own terms; read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Paid Pangram binaries are excluded from Git and public exports. A local package may include them, so keep personal builds separate from public downloads.

The [release review](docs/public-release.md) records the publication checks. Third-party assets retain the terms listed in their notices. CleanFrame is an independent project with no Samsung or streaming-service affiliation.

[TV Detox](https://github.com/Ansub/tv-detox) is a useful example of making an agent-assisted TV project approachable. Its Android setup is a different implementation; the prompts and instructions here are written for CleanFrame and Tizen.
