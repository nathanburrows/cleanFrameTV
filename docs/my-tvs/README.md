# My Frame TVs: rollout and rollback plan

Goal: give each Frame TV in the house a calm, family-friendly home screen that shows only the apps we choose, instead of Samsung's recommendation rows. If it doesn't work on a TV, put that TV back exactly how it was.

This fork is based on upstream [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame) at **v0.7.0** (commit `845f332`). The `upstream-0.7.0-baseline` git tag marks that exact code.

![Preview at 1920×1080](preview-home.jpg)

## The three levels of risk

Each TV moves through these levels one at a time. **Stop at Level 1 until every TV has passed it.**

| Level | What it does | Risk | How to undo |
| --- | --- | --- | --- |
| **0. Browser preview** | Runs the UI on your computer | None. No TV is touched | Nothing to undo |
| **1. Install as a normal app** | CleanFrame appears in Apps; you open it like Netflix | Low. Samsung Home, startup and Art Mode are unchanged | Delete the app and turn Developer Mode off |
| **2. Make it the Home button** (optional) | The remote's Home button opens CleanFrame | **High.** Uses undocumented settings, and a firmware update can break it | Run the saved restore command **before** uninstalling. See below |

Level 1 already gives most of the benefit: one tap from Apps to a clean screen. Level 2 is the only step that can leave a TV in a confusing state, so treat it as a separate decision for each TV.

## Step 1: Will it work on each TV?

On each TV, open **Settings → Support → About This TV**. Note the **model code** and the **software version**, then fill in the table.

The model code tells you the year. The second-to-last letter of `LS03_` is the year letter:

| Year letter | Year | Tizen at launch | CleanFrame status |
| --- | --- | --- | --- |
| `LS03`**N** / LS003 | 2018 / 2017 | 4.0 / 3.0 | ❌ Below the Tizen 5.0 minimum. Someone ran an adapted build on a 2018 TV, but this is not supported |
| `LS03`**R** | 2019 | 5.0 | ⚠️ Minimum. Owners report it works in adapted builds; SDB connection can be finicky |
| `LS03`**T** | 2020 | 5.5 | ✅ Owner-reported working. Experimental Home profile available |
| `LS03`**A** | 2021 | 6.0 | ✅ Should install (Tizen 5.0 or later). No Frame-specific report yet |
| `LS03`**B** | 2022 | 6.5 | ✅ Owner-reported working |
| `LS03`**C** | 2023 | 7.0 | ✅ Should install. No Frame-specific report yet |
| `LS03`**D** | 2024 | 8.0, later 9.0 | ✅ Maintainer's reference TV (QA55LS03DAWXXY, firmware 2130.0) |
| `LS03`**F** | 2025 | 9.0 | ✅ App should install. ⚠️ Level 2 Home routes were **blocked** on one LS03F |

The Tizen version confirmed over the developer connection (Stage 3 of the setup guide) is the real answer; the table above is only a first guess. The evidence comes from [docs/compatibility.md](../compatibility.md).

### My TVs

| Room | Model code | Year | Firmware (software version) | Tizen (from SDB) | Level reached | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TV 1 | QN55LS03BDFXZA | 2022 | 1720 | 6.5 (armv7) | **2 ✅** (2026-12-06) | Level 1 passed (2026-12-05), then Level 2 applied and kept (2026-12-06). All Level 1 checks pass. HDMI device names are not reported to apps (PS5 showed only as "HDMI 1 · Active"), so inputs are named manually. Power-on reopens the last app (Samsung's Autorun Last App) and the PS5 can take over via HDMI-CEC. Debug launch is refused on this TV. A brief date overlay in Art Mode appears from Samsung's own Art Mode too. Native-home prep is per-TV in `.local/native-home/` (git-ignored): firmware guard verified from `/etc/prd_info.ini`; helper built on **netcoreapp3.1** (TV ships .NET Core 3.1); TV 1's **own** snapshot captured (stock Home `com.samsung.tv.csfs`, startup `org.tizen.tv-viewer`, autostart 0) and backed up before apply. Rollback is the saved per-TV restore command |
| TV 2 | QN65LS03DDFXZA | 2024 | 2130.0 | 9 (armv7) | **2 ✅** (2026-12-05) | Level 1 passed, then Level 2 applied and kept (owner-confirmed Home button → CleanFrame). Same generation as the maintainer's reference TV (LS03D / Tizen 9). Native-home prep is per-TV in `.local/native-home/` (git-ignored): firmware guard verified `T-PTMDAKUC-0090-2130.0` from `/etc/prd_info.ini`; helper rebuilt on **net6.0** (TV reports `NETCore.App 6.0.9`); TV 2's **own** snapshot captured (stock Home `com.samsung.tv.csfs`, startup `org.tizen.tv-viewer`, autostart 0) and backed up to the Desktop. Apply→restore→re-apply cycle tested: restore returns Home to Samsung and `booting_appid_backup` is preserved as the tuner. **Rollback caveat:** a full restore leaves the volatile `startup_appid` on Samsung Home (`com.samsung.tv.csfs`) rather than the tuner, so a cold boot after rollback may land on Samsung Home instead of Live TV — both Samsung-native. The volatile `booting_appid_backup` must read `org.tizen.tv-viewer` for apply; idle the TV on Samsung Home briefly if a recent app launch moved it |
| TV 3 | QN55LS03ADFXZA | 2021 | 2301.1 | 6.0 (armv7) | **2** (2026-12-06) — settings-verified, **physical Home-button confirm pending** | The 2021 LS03A / Tizen 6.0 generation — older than TV 1 (6.5) and TV 2 (9.0). CleanFrame installed (Level 1); the Level 1 couch checklist is not yet owner-passed. Level 2 applied and verified at the settings level (Home operation and `home_appid` read back as CleanFrame, autostart 1); owner still needs to confirm the physical Home button opens CleanFrame (reboot if it doesn't take live). Native-home prep is per-TV in `.local/native-home/` (git-ignored): helper built on **netcoreapp3.1** (TV reports `NETCore.App 3.1.3`); firmware guard verified from `/etc/prd_info.ini`; TV 3's **own** snapshot captured and backed up; rollback is the saved per-TV restore command. **Two Tizen-6.0 deltas vs TV 1 / TV 2** (needed on this and any older Frame): the Home operation is read via `app_operation_get_current_app` because 6.0's `libaul.so.0` has no `aul_get_default_app`; and `db/appfw/startup_appid` does not exist on 6.0, so it is dropped from the helper's keys |
| | | | | | 0 | |

Don't commit DUIDs, IP addresses or serial numbers here. Those go in `.local/`, which git ignores.

### Known limit: Home/Back from native Art Mode go to Samsung Home

Confirmed on TV 2 (QN65LS03DDFXZA, Tizen 9) on 2026-12-06, with Level 2 active. When you open CleanFrame's **Art Mode** tile you enter Samsung's own native Art app (`org.tizen.art-app`); pressing **Home _or_ Back** from inside it lands on **Samsung Home**, not CleanFrame. This is Samsung's own Art‑Mode wake routing — it ignores the Level 2 Home‑app assignment, because CleanFrame has no code running while the native Art app is foreground.

This is **not fixable from the launcher**, and it was probed on‑device to be sure: we tried alternate app‑control launch parameters (caller‑identity keys `caller`/`callerAppId`/`caller_appid`, and a reply callback to catch the exit) — none changed the destination, matching the decompiled Art‑app contract, which exposes no return/caller parameter. Replicating the native ambient‑lighting look inside CleanFrame is also not viable: a Tizen web app can't drive the panel backlight/white‑balance pipeline.

**Workaround (double‑press):** from Samsung Home, press **Home** again and Level 2 returns you to CleanFrame. Keeping native Art Mode is the right trade — it's what gives the real adaptive "painting" look.

## Our family Home (changes from upstream)

Every TV starts with the same Home, so nobody has to set it up with the remote:

| Position | Tile | What it does |
| --- | --- | --- |
| 1–5 | Netflix · Disney+ · Hulu · Prime Video · Plex | Opens the app |
| 6 | HDMI Source | Opens a quick picker of the TV's HDMI inputs (Connected, Active or asleep) and switches to the one you choose. If the TV reports a device name (for example Apple TV, PlayStation 5 or Nintendo Switch), the picker shows it, and the tile then shows the last chosen device's name and icon. Samsung's documented API reports only port numbers, so names may not appear; to be checked on the first TV. Either way, **Name HDMI inputs** (in the picker, or Settings → Samsung) lets you give each port a device and icon: Apple TV, PlayStation, Nintendo Switch, Xbox, Cable box or Streaming stick. Your name wins over anything the TV reports |
| 7 | **+ More** | Opens a gallery: the Home apps on top, then a **More** bar with Spotify · Apple TV app · Peacock · Paramount+ · YouTube (only those installed on that TV) · AirPlay (a how-to screen; AirPlay itself is started from the iPhone or Mac). It opens scrolled to More; press Up for the Home apps |

**Console icons (private).** Nintendo Switch and Xbox marks come from a Vecteezy free-licence file and are trademarks, so they live only in git-ignored `.local/brand-icons/` and are added to personal TV builds and the local preview. Public exports use a generic controller icon. When they are present, Settings shows "Console icons: Vecteezy.com" as the licence requires. Keep `.local/brand-icons/` backed up with the certificates.

**Settings → Apps on Home** manages both lists. On Home rows: OK picks up to reorder, Right → **Move to More**. More rows: OK picks up to reorder, Right → **Add to Home**. Below More, **Other installed apps**: OK adds the app to More. Apps in neither list only appear under All apps. Home holds up to ten tiles.

**Child lock.** Settings → Child lock sets a 4-digit PIN and picks which apps ask for it; locked tiles show a small lock. Five wrong tries pause entry for a minute, and changing the lock needs the PIN. It only guards opening apps from CleanFrame: Samsung's own Home, the Source button and voice still open apps, so for a real lock use Samsung's **Settings → General → Parental Controls (App Lock)** as well. Forgotten PIN: reinstalling CleanFrame from the Mac clears it, along with all other CleanFrame settings.

Removed from upstream's catalogue: Stremio, ABC iview, SBS On Demand and Apple Music. Home now holds ten tiles, including More.

Verified on TV 1's installed-app list: every family app ID, including **Plex** (`kIciSQlYEM.plex`) and **Paramount+** (`rJyOSqC6Up.CBSAllAccess`, its old CBS All Access ID). Hulu and Peacock have no bundled logo, so they show the TV's own app icon.

## Step 2: Try it in the browser (Level 0)

```bash
npm ci
```

```bash
npm run dev:public
```

Open http://localhost:4795/home/ and use the arrow keys, Enter and Escape as the remote. Settings lets you pick the layout, background, and which apps appear. Remove anything you don't want the kids to see.

## Step 3: Install on the first TV (Level 1)

Start with the TV you'd mind least being down for an evening. Follow [agent-tv-setup-guide.md](../agent-tv-setup-guide.md), **Stages 1–6 only**. This must run from a computer on the home network, not from a cloud session.

Tips for several TVs:

- Create **one** Samsung certificate profile and add **every TV's DUID** to its distributor certificate. You can add a DUID later by regenerating the distributor certificate.
- Use **one** app identity (`package_id` and `app_id` in `.local/signing.json`) for every TV. The same signed `.wgt` file then installs on all of them.
- **Back up the author certificate** (`.p12` plus its password). You need it for every future update, and losing it means uninstalling and reinstalling on every TV.

### Level 1 pass checklist (per TV)

- [ ] The app installs and opens from Apps
- [ ] Arrow, OK and Back on the remote behave as expected; focus is always visible
- [ ] Each Home shortcut opens the right app (test at least two)
- [ ] Back or Home from a streaming app returns somewhere sensible
- [ ] Settings changes, such as the app list and wallpaper, survive closing and reopening the app
- [ ] Settings → Samsung → Inputs switches to an HDMI device, if you use one
- [ ] AirPlay from an iPhone or Mac takes over the screen while CleanFrame is open, and the TV returns afterwards
- [ ] Art Mode, standby and a normal power-on still behave **exactly as before**, because Level 1 doesn't touch them
- [ ] Text, the glass effect and the clock look right from the couch

If a check fails, note it in the table and roll that TV back (below). Other TVs aren't affected.

## Rollback plan

### Undo Level 1 on a TV (app only)

Nothing native was changed, so this is a full, clean revert:

1. On the TV, open **Apps**, highlight CleanFrame, open **Settings → Delete**. Or uninstall from the computer with the SDK's `tizen uninstall` command, using the package ID from `.local/signing.json`.
2. Turn Developer Mode off: **Apps → App Settings → 1 2 3 4 5 on the number pad → Developer Mode Off**, then restart the TV.
3. Check that Home opens Samsung's normal Smart Hub and Art Mode works.

### Undo a bad code change (any level)

- To go back to the known-good upstream code, run `git checkout upstream-0.7.0-baseline`, rebuild, sign, and install over the top. Keep the same app ID and author certificate.
- To undo one commit, run `git revert <commit>`.
- To pull upstream fixes later, run `git fetch upstream` and then `git merge upstream/main`.
- Updating in place keeps saved preferences. Uninstalling clears them.

### Level 2 safety rules (only if you go there)

Read Stages 7–8 of the setup guide first. Non-negotiables:

1. **Capture that TV's original values first** and keep a separate snapshot for each TV in `.local/` plus an off-computer backup. Never reuse one TV's snapshot on another.
2. **Test restore immediately** after the first apply, before you keep it.
3. The restore command is `python3 scripts/native-home/run.py restore`, and the original values are saved in `.local/native-home/original.json`. Copy that file to a backup **for each TV** before you apply anything.
4. **Always restore before uninstalling** CleanFrame or changing its app ID. Otherwise the Home button points at an app that no longer exists.
5. **Before a firmware update**, restore that TV to stock first, then re-check compatibility afterwards. The guarded helper may refuse to run, even to restore, on firmware it doesn't recognise.
6. If a restore fails, **stop**. Don't keep retrying writes; save the output.
7. Last resort: Samsung's **Settings → General → Reset** returns the TV to factory state. It erases sign-ins, apps and Art Mode settings, so it isn't a troubleshooting step.

## Content filtering note

CleanFrame removes Samsung's home-screen recommendations. Inside each streaming app, the app's own rows still appear, so also set up kids or restricted profiles in Netflix, YouTube and the others. For stronger lock-down, use Samsung's **Settings → General → Parental Controls**, which is separate from CleanFrame.
