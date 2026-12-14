# Stay On — Handover

Endless arcade night-driving game ("Stay On"), synthwave/outrun aesthetic. Native iOS app via Capacitor, plus a parallel web build. Last updated 2026-12-13 (**the feedback-note fix (PR #42) is on `main` but in no App Store build yet**; **Trev-HQ now collects Instagram post stats daily; the first 3 Reels got ~110 views each and no likes, comments, saves or shares**; **1.0.2 is live on the App Store** as "Stay On Driving: Neon Racer", including the EU, with new App Store listing text (ASO) and the Sentry fix; AdMob app-ads.txt **verified**, AdMob app **approved**, EU consent message **published**; ads show on a real device). **Marketing went live the same day:** the first batch of 3 Instagram Reels (B-001) is approved and set to post through Trev-HQ → Buffer from Thu 2026-11-12. See *Marketing: AI team pilot*.

## Current status (2026-11-18) — start here

### On `main`, not shipped yet (2026-12-13)

- **Feedback note fix (PR #42, merge commit `40f556c`).** The crash screen's Quick Feedback "Anything else?" note was never sent; only the reason was. `feedback_submitted` now also carries `note` (only when non-empty) and `distance_metres`. iOS only: the browser build already sent both to `/api/testing`.
  - Type-checked (`npx tsc -b`) and the cleanup logic tested on sample inputs. **Not run on a device.** Ships with the next TestFlight/App Store build; check a test feedback event in PostHog after that.
- **`GAME_BREAKDOWN.md`** (repo root, same PR): rules, steering, difficulty curve, run flow, features, monetization and open issues.

### 1.0.2: live since 2026-11-19

- **Approved and released 2026-11-19 17:25 UTC** (release type `AFTER_APPROVAL`, so it went out on its own). The "ready for distribution" email names the app "Stay On Driving: Neon Racer".
- **Listing checked 2026-11-21:**
  - The iTunes lookup shows version 1.0.2, the name **"Stay On Driving: Neon Racer"** and the 1.0.2 What's New text.
  - The ASC API shows the en-US subtitle **"Endless Retro Arcade Racer"** on the `READY_FOR_SALE` app info.
  - The listing still has 0 ratings.
- **PR #35 merged** 2026-11-21 (merge commit `889614c`), so `main` matches the shipped 1.0.2 (`package.json` version `1.0.2`).
- **ASO comparison window:** the new keywords took effect 2026-11-19. Compare search impressions and downloads before and after that date.
- 1.0.2 is the first App Store build with the Sentry environment fix (PR #23). Simulator and Debug runs no longer report as `production`.

#### Submission record (2026-11-18)

- **Why:** the 2026-11-18 numbers (see "Early numbers" below) show the bottleneck is installs, so 1.0.2 is mainly an **App Store search (ASO) update**. Apple's search only uses name, subtitle and keywords; Apple locks those, and the description, on a live version, which is why a new version was needed.
- **Listing text** (set through the API on the 1.0.2 draft and read back before submitting; full text and reasoning in `Stay_On_iOS/release-notes/1.0.2.md` on `release/1.0.2`):
  - **Name:** `Stay On Driving` → **`Stay On Driving: Neon Racer`** (27/30). Only the App Store listing changes; the home-screen name stays the same.
  - **Subtitle:** `Retro Arcade Driving Challenge` → **`Endless Retro Arcade Racer`** (26/30).
  - **Keywords:** 67/100 with 4 words duplicated from the name and subtitle → **`synthwave,outrun,highway,road,car,steer,swerve,reflex,tap,casual,offline,80s,vaporwave,speed,lane`** (97/100, no overlap with the name or subtitle).
  - **Description:** rewritten around the one-touch controls, three difficulty levels, synthwave soundtrack, Top 5 board, offline play and the one-time Remove Ads purchase (670 chars).
  - **What's New:** "• Stability and crash-reporting improvements. • Minor fixes."
- **Promotional text** (130/170) was set on the **live 1.0.1** listing on 2026-11-18. That field doesn't need review. It was carried into 1.0.2: "Hold to steer left, release to steer right. How far can you stay on the neon road? Pick Easy, Medium or Hard and chase your Top 5."
- **App code:** only the Sentry environment fix (`5aac4b8`, PR #23).
- **Build:** 1.0.2 / **`202611182248`** from `release/1.0.2` @ `c3f8e9b`, using the same CLI archive and `xcodebuild -exportArchive` upload as 1.0.1.
  - Checks: `npm run build`, `npx cap sync ios`, and the iOS 27.0 simulator (still running 15 s after launch, no crash report). The simulator was **shut down afterwards** to avoid the Sentry "App Hang" noise from 1.0.1's simulator run.
  - Processing reached `VALID` in about 3 min. It was tracked with the `v1/builds` + `filter[version]` query (see the 1.0.1 gotcha below).
  - The build was attached, the fields checked (name, subtitle, keywords, What's New, Marketing URL, review notes, contact), then submitted 2026-11-18. Release type `AFTER_APPROVAL`.
- **PR #35** (`release/1.0.2`): merged 2026-11-21 after approval (see above).
- **Next:**
  1. ~~When 1.0.2 is live, check the listing shows the new name and subtitle, merge PR #35, and update this file.~~ Done 2026-11-21.
  2. Around 2026-12-03 to 12-17 (2–4 weeks after 11-19), compare search impressions and downloads before and after the new keywords (App Store Connect → Analytics).
  3. The next biggest boost to downloads: use all 10 screenshots (only 5 now, all 6.7") and add an App Preview video. Ship them with a later version.

### Launch metrics (checked 2026-11-18)

The first week was very quiet. See also "Early numbers" under Earlier status for AdMob and RevenueCat. PostHog (project 574372, "Default project") has the per-player numbers:

| Source (`build_channel`) | Players | Runs | Window |
|---|---|---|---|
| `appstore` | 4 (one is Trevor's phone, installed 11/09) | 17 | 2026-11-09 → 11-12 |
| TestFlight, simulator, `unknown`, untagged | ~4 | 13 | 2026-11-05 → 11-12 |

- About **3 outside players** in week one. This matches RevenueCat's 9 new customers in 28 days, most of them test installs.
- **No PostHog events after 2026-11-12 22:36 UTC.** That is about 1.5 h before the first Reel was due (Nov 13 00:00 UTC). Nothing shows the Reels brought anyone in.
- **Is PostHog still recording? Yes (checked 2026-11-21).** Trevor played a run on 1.0.2 from the App Store and it arrived within seconds (`run_started` 17:52 UTC, `build_channel = appstore`).
  - App Store events per day: Nov 10: 31 events, 7 runs, 1 player. Nov 11: 19, 4, 2. Nov 12: 12, 4, 1. **Nov 13–20: none.** Nov 21: 11, 3, 1 (all Trevor's test runs).
  - So the empty Nov 13–20 most likely means nobody played. This fits the Reels (about 110 views each, no likes, comments, saves or shares). The bottleneck is installs, not tracking.
  - **Not fully ruled out:** a recording gap on 1.0.1 only (today's test ran on 1.0.2), and AdMob's 8 impressions in the 7 days to 11-18, which may all be from Nov 11–12. If any were Nov 13–18, someone played unrecorded.
  - Earlier checks: the app's `VITE_POSTHOG_KEY` (in `.env` and in the built bundle) matches the project, and PostHog accepts it.
- `build_channel` is already on PostHog events in 1.0.1. Filter on `build_channel = 'appstore'` for real players. `$app_version` and `$device_model` are not recorded.
- App Store listing: **0 ratings** (iTunes lookup).

**Metrics we can't see yet, and why:**
- **App Store impressions, page views and downloads.**
  - The ASC API key in `fastlane/.env` gets **403** on `analyticsReportRequests`. Those reports need an **Admin** key, and the first report takes 24–48 h after it's requested.
  - `salesReports` isn't refused, but it needs the **vendor number** (App Store Connect → Payments and Financial Reports). The number isn't recorded anywhere yet.
  - Until then, use ASC → Analytics by hand. Sources → Campaigns shows the bio-link `ct` values `b001-1/2/3`.
- **Website visits:** Vercel Web Analytics has been **on since 2026-11-21**. See the `stayondriving` project's Analytics tab. Visits before then weren't counted.
  - The site is plain HTML. PR #39 added Vercel's two-line script (`/_vercel/insights/script.js`) to every page, and a "This website" section to `/privacy`. Ignore the dashboard's `import { Analytics } from "@vercel/analytics/next"` snippet: it's for Next.js apps.
  - The first visit was counted on 2026-11-21 (`count_pageviews`: 1 visitor, 1 page view).
  - **Deploy gotcha:** the project's Root Directory was set to `Marketing/site`, so `vercel --prod` from inside `Marketing/site` failed ("Root Directory … does not exist"). It's now cleared (set to null with `vercel api … PATCH`), so the site README's deploy from `Marketing/site` works again. Clearing the field in the dashboard didn't stick.
- **Instagram views:** now collected daily by Trev-HQ (see *Post stats in Trev-HQ* below).

**Post stats in Trev-HQ (live since 2026-11-21).**
- **First numbers (Buffer, refreshed 2026-11-21 07:03 UTC).** All three B-001 Reels posted. None got any likes, comments, saves or shares:

  | Reel | Sent (UTC) | Views | Reach | Avg. watch |
  |---|---|---|---|---|
  | B-001-1 | 11-13 00:03 | 111 | 103 | 5.08 |
  | B-001-2 | 11-15 00:02 | 122 | 110 | 5.18 |
  | B-001-3 | 11-17 00:03 | 112 | 108 | 4.7 |

  - Each Reel reached about 100 people, and viewers left after about 5 (Buffer gives watch time only as a "count", likely seconds).
  - This fits PostHog: nothing shows the Reels brought in players.
- **What was built** (Trev-HQ PR #12, merged as `08f644c` and deployed to production 2026-11-21):
  - Migration `0016_post_stats`: one row per post per UTC day, keyed to `publish_actions`, with Buffer's `metrics` stored as returned. A missing metric stays missing, never 0.
  - `lib/publisher/stats.ts`: a read-only collection step in the 14:00 UTC run and in Run now, for posts sent in the last 30 days. It's skipped when the kill switch is on.
  - Inbox → Publishing shows a stats line under each post, with the change in views since the previous day.
  - The weekly brief has a "Post stats from Buffer" section.
- **Feeding the drafting agents:** AI_Team PR #27 tells agents that draft or plan posts to read that section of the newest `briefs/` file. **Open, needs merging.**
- **Buffer key:** a personal key is in Vercel (Production, Sensitive) and in `~/Projects/Trev-HQ/.env.local`. Buffer Free **does** return post metrics.
- **Gotchas:**
  - After a deploy, reload the Inbox before clicking Run now. A tab opened before the deploy runs the old code; this happened on the first try.
  - Commands run with Claude Code's `!` prefix can't take typed input, so a `read -rs` key prompt fails silently. Run it in a real Terminal instead.
  - To read the stats by hand: `supabase db query --linked "select ... from post_stats"` from `~/Projects/Trev-HQ`.

**More social channels.**
- Accounts exist on Instagram, TikTok, YouTube and X, all `@stayondriving` with 2FA on.
- Only **Instagram** is connected to Buffer. Buffer Free allows 3 channels.
- Trev-HQ's publisher supports `instagram`, `tiktok` and `youtube` (YouTube needs a `title`). It does **not** support X.
- To add TikTok and YouTube:
  1. Trevor connects them in Buffer. Agents never connect accounts.
  2. Trevor approves widening the pilot beyond one channel (`AI_Team/NEEDS-FROM-TREVOR.md`).
  3. The agents draft batches for each network.

### Earlier status (2026-11-09 to 11-18)

- **1.0.1 is live.** App Store Connect shows **Ready for Distribution**, and the public listing shows 1.0.1 with a **Developer Website** link (`stayondriving.com`). This broke the AdMob deadlock described below.
- **AdMob app-ads.txt verified** on 2026-11-09 ("Your pub ID was found and app-ads.txt verified"), after one **Check for updates**. App approval status is now **"Getting ready"** (Google's app review, usually a few days).
- **PR #19 merged** to `main` on 2026-11-09 (merge commit `8c1ad93`), so `main` matches the shipped 1.0.1.
- **`main` was ahead of 1.0.1** by the Sentry environment fix (PR #23, see below). It ships in **1.0.2** (submitted 2026-11-18; see above).
- **AdMob approved the app** on the evening of 2026-11-09.
- **EU consent message published** 2026-11-09 (Privacy & messaging → European regulations → Messages; "Untitled European regulations message", app Stay On Driving, English, Status **Published**). The message editor had **no privacy policy URL field**: selecting the app under Setup → Your apps was enough. If a URL is ever needed, look in the **Settings** tab on that page.
  - It shows only to users in the EEA, UK and Switzerland, so a US device never sees it.
  - "Do not consent" is a dropdown labeled **Select**; Publish stays grey until it has a value.
- **Real-device ad test**: on 2026-11-09 the user installed 1.0.1 from the App Store and reported ads "seem to work". This was a quick check only. The airplane-mode relaunch and the offline fresh install were not reported.
- **Monitoring check 2026-11-10**: Sentry `stay-on` had **no unresolved issues in 14 days** and no issue seen in the last 24 h, so the real-device ad test caused no crash or error. Vercel `stayondriving` had no toolbar comments and **no runtime errors in 7 days**. The production deploy of PR #25 (`60d3271`) is READY.
- **Do not tap ads on your own device** (AdMob policy; can suspend the account). Register the phone first: AdMob → **Settings → Test devices → Add test device**, with the phone's IDFA. Not done yet.
- **Remaining**:
  1. **Register the test device in AdMob: still open** (the user isn't sure it was ever done; as of 2026-11-18 they'll check AdMob → Settings → Test devices). It was blocked because the ID couldn't be copied from the phone. Workaround: run the app on the device from Xcode, search the Xcode console for `testDeviceIdentifiers`, and copy the quoted ID on the Mac.
- **Done (reported by the user 2026-11-18)**:
  - The full ad test: airplane-mode relaunch and offline fresh install.
  - AdMob Payments → Payments info.
  - The EU consent message check.
- **EU trader status accepted; app live in the EU.** Checked 2026-11-18: `itunes.apple.com/lookup?id=6801365584&country=de` (and `fr`, `it`) each return the listing.
- **Early numbers (2026-11-18)**:
  - AdMob, last 7 days: $0.06 from 8 impressions (9 requests, 100% match rate). The week before was about $0.31 from 18 impressions, which included the 11-09 launch and the user's own testing.
  - RevenueCat, last 28 days: 10 active users, 9 new customers, $0 revenue (no Remove Ads purchases yet).
  - The setup works end to end. **The bottleneck is installs**, not monetization.
- **Sentry noise from the simulator**: issues STAY-ON-2, STAY-ON-3 and STAY-ON-6 ("App Hang") were all from the **iOS 27 simulator on this Mac** (`build_type: simulator`), running 1.0.1, launched 2026-11-07 18:08 UTC during the simulator pass and left in the foreground. They were resolved on 2026-11-09 and the simulator was no longer booted. Simulator builds reported as `environment: production` because the web bundle is always a production Vite build. **Fixed after 1.0.1** (PR #23, merged to `main` 2026-11-09 as `3481151`): `BuildChannel.buildInfo()` returns compile-time `simulator`/`debug` flags at once, and `mobile/src/main.tsx` waits for it before `Sentry.init`. The environment is now `simulator`, `development` (Debug device builds) or `production`. Every event also gets a `build_channel` tag (`appstore`/`testflight`/`xcode`/`simulator`). It ships with the next App Store build; 1.0.1 still reports simulator runs as production. Checked on the iOS 27 simulator: `buildInfo` returned `{"simulator":true,"debug":true}` before `initNativeSdk`.
- **Build env 2026-11-09**:
  - The context-mode plugin's hooks need **Node 24.15+**. With Homebrew Node 24.1.0 its hook failed (`NODE_TOO_OLD`) and blocked every Bash and WebFetch call. Fixed by `brew upgrade node` (now **26.13.0**). Homebrew also replaced `npm`/`npx`, backing up the old ones to `~/Library/Caches/Homebrew/Backup`.
  - Empty Finder custom-icon files (`Icon\r`, 0 bytes, icon stored in the resource fork) are in most folders of the repo, including **128 inside `.git`** (`.git/refs/Icon\r` was dated 2026-11-09 08:32). Their source is unknown; a sync or folder-icon tool is likely. Git fails on them ("fatal: bad object refs/Icon?"). They were deleted from `.git` only (`find .git -name $'Icon\r' -size 0 -delete`). If git errors like that come back, run the same command. The ones in the working tree are untracked and harmless.
  - The 2026-11-07 handover commit `7c49d76` (branch `docs/handover-20261107b`) was pushed without a PR. It was carried into the 2026-11-09 handover branch.

## Status as of 2026-11-07 (kept for history)

### 1.0.1

- **PR #19** (`release/1.0.1`, merged 2026-11-09) contains:
  - the ad consent fallback (`43f4b63`, see step 4 below);
  - `MARKETING_VERSION` **1.0.1** and build **`202611061430`** (Debug + Release; `package.json` and `package-lock.json` also at 1.0.1);
  - the latest `main` at the time (merge `c81ab71`);
  - release notes in `Stay_On_iOS/release-notes/1.0.1.md` (`9b8388a`).
  PR #16 was closed in favor of #19; its branch `fix/banner-consent` is kept on GitHub.
- **Checks done**:
  - `npm run build` and `npx cap sync ios` pass.
  - **iOS 27.0 simulator** (iPhone 18 Pro), Debug build, 2026-11-07: reached the home screen and was still running 15 s after launch with no crash report. `Info.plist` has `App.SceneDelegate`. The AdMob **test** banner loaded, and the log had no consent, AdMob or purchase errors. Simulators always get Google's test ads, so this doesn't prove production ads serve.
  - **Skipped on purpose**: a real-device ad test (see "Why 1.0.1 ships before AdMob approval" below).
- **Archived and uploaded 2026-11-07** from `release/1.0.1` @ `9b8388a`:
  - Release archive: 1.0.1 / `202611061430`, with `App.SceneDelegate`, `GADApplicationIdentifier` and `ITSAppUsesNonExemptEncryption` = false.
  - Uploaded with the CLI `xcodebuild -exportArchive` flow from the TestFlight section ("Upload succeeded", symbols included). `fastlane beta` was not used because it bumps the build number.
  - Before archiving, App Store Connect's highest build was still `202610151246`.
- **Submitted for review 2026-11-07**, all through the App Store Connect API (Spaceship):
  - The build reached `VALID` (processed). Export compliance was already answered (`usesNonExemptEncryption` = false).
  - The build was attached to 1.0.1 with `select_build`. Before submitting, these were checked: minimal What's New; Marketing and Support URLs; review notes (1,992 chars, cover Remove Ads); contact email and phone.
  - A new review submission was created with 1.0.1 as its only item and submitted. Afterwards both the submission and the version showed **`WAITING_FOR_REVIEW`**.
  - Approved and released automatically by 2026-11-09 (see Current status).
- **Gotcha when checking whether a build has finished processing:** `Spaceship::ConnectAPI::Build.all(app_id:, version: "…")` returned nothing for the new build, so a polling loop built on it waited a full hour for a build that was already `VALID`. `Build.all(sort: "-uploadedDate", limit: 3)` also ignored its arguments and returned the oldest builds. Query the API directly instead: `tunes_request_client.get("v1/builds", { "filter[app]" => app.id, "filter[version]" => "<build number>" })`, then read `attributes.processingState`.
- **App Store Connect**: version **1.0.1** (now `READY_FOR_SALE`; release type `AFTER_APPROVAL`):
  - What's New was switched through the API on 2026-11-07 to the **minimal** notes: "• Better handling of ad privacy consent, including when offline. • Minor fixes and stability improvements." The full notes claim "Ads load more reliably", which isn't true before AdMob approval. Both versions are in `Stay_On_iOS/release-notes/1.0.1.md`.
  - Marketing URL is **`https://stayondriving.com`**. It was first saved with a trailing period, then fixed.
- **Why 1.0.1 ships before AdMob approval**: on 2026-11-07 AdMob showed **"We couldn't verify Stay On Driving (iOS)"** ("your details don't match the information in your AdMob account"). The file is fine: `stayondriving.com/app-ads.txt` serves exactly AdMob's line as `text/plain`, with no BOM or CR; `http://`, `www` and `http://www` all 308-redirect to it; `robots.txt` blocks nothing. The live 1.0 listing has no developer website (the iTunes lookup has no `sellerUrl`), so AdMob can't find the file. App verification probably has to pass before AdMob approves the app, which made a deadlock. 1.0.1 breaks it by shipping the Marketing URL. The consent fix fails safe (no stored consent means no ads) and passed the iOS 27 simulator run.
- **Why the Marketing URL matters**: 1.0 shipped with **no Marketing URL**, so the App Store listing shows no developer website. AdMob looks for `app-ads.txt` on that website, so verification can't succeed until 1.0.1 (which has the URL) is live. `https://stayondriving.com/app-ads.txt` itself is live and correct (`google.com, pub-4738248194115302, DIRECT, f08c47fec0942fa0`). The Marketing URL can't be changed on a live version, so it needs an update. Whether AdMob would fall back to the Support URL's domain is unconfirmed.
- **The plan as of 2026-11-07, and what happened** (details in Current status):
  1. ~~Build processed → attach it to 1.0.1 → submit for review.~~ Done 2026-11-07.
  2. ~~When 1.0.1 is live, check the listing shows the developer website, then **Check for updates** in AdMob.~~ Done 2026-11-09: app-ads.txt verified.
  3. ~~AdMob approval shows **Ready**, then publish the EU consent message.~~ Done 2026-11-09.
  4. Real-device ad test: only a quick check so far (ads "seem to work" on 2026-11-09). The airplane-mode relaunch and the offline fresh install are still untested.
  5. ~~Merge PR #19 once 1.0.1 is approved.~~ Merged 2026-11-09 (`8c1ad93`).

### AdMob (as of 2026-11-07)

- **App Store listing linked** on 2026-11-06. Searching by name in App store details didn't find the app at first, but it showed up later the same day.
- **App verification failed on 2026-11-07** ("We couldn't verify Stay On Driving (iOS)"). The cause is the missing developer website on the 1.0 listing, not the file; see "Why 1.0.1 ships before AdMob approval" above. Don't edit `app-ads.txt` and don't keep clicking **Check for updates**. Click it once, after 1.0.1 is live.
- **Approval status**: waiting on app verification. *(2026-11-09: verified; status now "Getting ready".)*
- **Payments info**: not yet confirmed.
- Ad IDs: app `ca-app-pub-4738248194115302~8030224710` (in `Info.plist`, `GADApplicationIdentifier`); banner `…/4821502245`; interstitial `…/3809716597`.

### 1.0 launch

- **1.0 is live**: https://apps.apple.com/us/app/stay-on-driving/id6801365584 ("Stay On Driving", `com.trevorseitz.stayon`, 1.0, Free). Apple approved it and it went `READY_FOR_SALE` on 2026-11-05. The release type was `AFTER_APPROVAL`, so it released on its own.
- **Why the listing took hours to appear:** **Pricing and Availability had never been saved**, so the app was approved but offered in no country or region. The listing returned 404 and `itunes.apple.com/lookup?id=6801365584` gave 0 results. The App Store Connect API showed the same: `v1/apps/6801365584/appAvailabilityV2` answered "There is no resource of type 'appAvailabilities'". The listing went live a few hours after availability was saved on 2026-11-05. It now reads back with `availableInNewTerritories: true`. **For future apps, set Pricing and Availability before submitting.**
- **EU storefronts**: not available until Apple accepts the **trader status** declaration (EU Digital Services Act). It was **submitted 2026-11-07 and is in review** (App Store Connect → Business → Compliance → Digital Services Act). Availability is already set to all countries, so EU storefronts open automatically once it's accepted. Check, for example, `apps.apple.com/de/app/id6801365584`.
- **Marketing site**: PR #10 (launch-day copy and social links) merged 2026-11-05 as `b805130`, and production updated within about 20 s. The "Coming soon — 1.0 is in review" captions are gone, and the Download button goes to the live listing. The `~/Projects/Stay_On-launchday` worktree and the local `site/launch-day` branch were removed on 2026-11-07.
- **Other open to-dos**:
  - EU trader status: in review since 2026-11-07; confirm acceptance and EU availability.
  - AdMob Payments → Payments info: not yet confirmed.
- **Done 2026-11-07**:
  - The Remove Ads IAP (`com.trevorseitz.stayon.removeads`, non-consumable) is **`APPROVED`**, per the App Store Connect API (`v1/apps/6801365584/inAppPurchasesV2`).
  - `AGENTS.md` is committed. It's the Codex copy of the gstack skill routing rules in `CLAUDE.md` (same content). gstack wrote it alongside `CLAUDE.md` because the repo has a Codex config (`.codex/config.toml`). **Keep the two files in sync.**
- **Local build environment (2026-11-06/07)**:
  - `npx cap sync ios` failed at `pod install` because a stale `mobile/ios/App/build/` folder from 2026-10-13 was in the way ("Could not delete … because it was not created by the build system"). The folder held an exported `App.ipa` and `App.app.dSYM.zip`, probably from the rejected duplicate build `202610131852`. It was **moved** to `~/Projects/Stay_On-artifacts/ios-build-20261013`, not deleted. After that, `cap sync` passes.
  - Xcode also reported "CoreSimulator is out of date" (1171.7 vs 1174.21), which disabled the simulators. It had cleared by 2026-11-07, most likely after Xcode installed its components or a restart.
- **Browser automation can't sign in to AdMob from Claude Code on this Mac.** gstack's `cookie-import-browser` (Chrome `Profile 2`, "Trevor-AI") waits forever on the "Chrome Safe Storage" Keychain prompt, and the prompt never reaches the screen from that session. `security find-generic-password` timed out there too, even after "Always Allow". The visible-window fallback (`$B handoff`) needs `npx playwright install`, which was not run. Do AdMob console steps by hand.
- The pre-approval history below is kept for reference.
- **Checked 2026-10-27 via the App Store Connect API**: version 1.0 was **`WAITING_FOR_REVIEW`**. To re-check without opening the website, run a small Spaceship script from `mobile/ios/App` with `bundle exec ruby`. It builds a token from `fastlane/.env`, then calls `Spaceship::ConnectAPI::App.find('com.trevorseitz.stayon').get_app_store_versions` and reads each version's `app_store_state`.
- **(Done 2026-11-05; kept for history)** Open work that was waiting on approval: draft PR #10 (`site/launch-day`, checked out in the worktree `~/Projects/Stay_On-launchday`) holds the launch-day site copy and social links. Merge it only after Apple approves; it replaces the "Coming soon" TODO in "Marketing site". The AdMob steps and the `showBannerAd` consent fix below have not been started; `App.tsx` still calls `AdMob.requestConsentInfo()` with no `canRequestAds` check.

- **App Review**: build `202609231310` was **rejected because it crashed at launch on iOS 27.0**. Without a scene manifest, UIKit traps at launch (`_UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption`). The fix is PR #11 (commit `9917b14`), described in "iOS 27 scene lifecycle" below.
- **New build uploaded 2026-10-15**: **1.0 (`202610151246`)**, built from `main` @ `57eac24`. Build `202610131852` (the number in PR #11) was **already used** in App Store Connect, so the upload was rejected as a duplicate and the build number was bumped. The bump was committed in PR #12 (commit `a21f3c6`, merged to `main` as `edbd494`).
- **Verified before upload**: on 2026-10-15 the Debug build launched on the **iOS 27.0 simulator** (iPhone 18 Pro) and reached the home screen. It was still running after 12 seconds with no crash report. The archived Release `Info.plist` contains `UIApplicationSceneManifest` → `App.SceneDelegate`. **Not yet run on a real iOS 27 device.** The 2026-10-15 device test was on iOS 26.6.2, which never crashed and so proves nothing about the fix. The old build was not run on the simulator to confirm the simulator reproduces the crash.
- **Resubmitted 2026-10-23**: version 1.0 (build `202610151246`) and the Remove Ads IAP ("Stay On RevenueCat", `com.trevorseitz.stayon.removeads`) were submitted together, **2 items** in one submission. Now waiting for App Review. The iOS 27 fix explanation was meant to go in the version's App Review **Notes**, because the old submission's message thread closed before a reply was sent. Check that the line is there if Apple asks.
- **Earlier rejection (2026-09-23, Guideline 2.1(b))**: the app referenced Remove Ads but the IAP had never been submitted. An app's **first** IAP can only be submitted *with* an app version — RevenueCat's `submit-products-to-store` skips it for that reason. See "App Store submission gotchas" below for the App Store Connect flow that finally worked.
- **If 1.0 is rejected again**: read the App Review message, fix the issue, and resubmit both items together using the flow in "App Store submission gotchas". A TestFlight install on a real iOS 27 device is still untested and worth doing first if the rejection is another crash.
- **AdMob**: ads currently **do not load** on device — `requestConsentInfo` fails ("Request consent info failed") and interstitials return "Publisher data not found". **Corrected 2026-09-26**: this is *not* a payment-verification block — AdMob Payments → Verification confirmed identity verification only triggers once earnings reach a threshold, and earnings are $0.00, so nothing is pending there. The real blocker is that AdMob **App settings → App store details** shows unlinked ("Add") and **Approval status: Requires review**, which can't be resolved until Apple approves the 1.0 resubmission and the App Store listing exists to link. The **Privacy & messaging → European regulations** consent message's **Publish** button is also greyed out, consistent with the app itself still being in "Requires review." Not related to the Capacitor 8 upgrade (ads loaded on the upgraded build earlier the same day; app ID/ad unit IDs unchanged).
- **After Apple approves 1.0, in order** (approved 2026-11-05; status as of 2026-11-07: 1 done and AdMob review pending, 2–3 not started, 4 in draft PR #19, 5 done):
  1. ~~AdMob → Apps → Stay On Driving → App settings → App store details → **Add** (link the App Store listing).~~ Linked 2026-11-06. The name search can lag a day behind the App Store; searching by `6801365584` or pasting the store URL also works. Now AdMob reviews the app (a few days) until it shows **Ready**.
  2. Once the app clears review: AdMob → Privacy & messaging → European regulations → Settings tab → select Stay On Driving → enter Privacy policy URL `https://stayondriving.com/privacy` → Messages tab → publish the consent message (Publish was greyed out on 2026-09-26 while the app was still "Requires review").
  3. Then reinstall from Xcode on a device and confirm banner + interstitial load. If not, grab `AdMob initialization failed` / `Interstitial prepare failed` lines from the Xcode console.
  4. In `mobile/src/App.tsx` `showBannerAd`, stop a failed consent request from aborting the banner attempt entirely, while staying privacy-correct. **Implemented** in commit `43f4b63`, which now ships in **draft PR #19** (`release/1.0.1`). PR #16 was closed in favor of #19. Not on `main` yet. The new `resolveCanRequestAds()` saves `canRequestAds` under the localStorage key `stay-on-can-request-ads` after each successful consent request. If a request fails, it uses the saved value, and with nothing saved it shows no ads. Banner and interstitial loading both require it. `npm run build` passes and the iOS 27 simulator run on 2026-11-07 was clean, but it has not been run on a device. Test after steps 1–3: ads load; a relaunch in airplane mode uses the cached value; a fresh install while offline requests no ads.
  5. ~~Marketing site TODO: swap the "Coming soon" App Store caption once 1.0 is live.~~ Done 2026-11-05 (PR #10).

## Directory map

- **`Stay_On_iOS/mobile/`** — the active iOS app (Capacitor 8, React + Vite). This is what ships to TestFlight/App Store. App ID `com.trevorseitz.stayon`.
- **`Stay_On_iOS/source/`** — parallel web build (Next.js/vinext-based), same game logic, **no ads/IAP** (gated out via `Capacitor.isNativePlatform()` checks since it's browser-only).
- **`Marketing/site/`** — static marketing site (plain HTML/CSS, no build step), **live in production at https://stayondriving.com**. See "Marketing site" section below.
- **`GAME_BREAKDOWN.md`** — plain-language rules and features of the game, written from `mobile/src/App.tsx` (2026-12-11). Update it when gameplay changes.
- **`Music/`** — Suno-generated soundtrack masters (WAV, licensed for commercial use) plus OGG/MP3 conversions. `Neon Drift Circuit` is the official in-game soundtrack.
- `Source_Files/` was removed from git on 2026-08-31. It held an archival `Stay_On_Source_v9/` snapshot (a near-duplicate of `Stay_On_iOS/source/`) plus two zipped snapshots, and `git log` still has them. An untracked leftover folder was deleted from disk on 2026-10-27. Its only file was a copy of `Stay_On_iOS/source/build/sites-vite-plugin.ts`.
- `.codex/config.toml` is the Codex config that registers the Artlist MCP server. It contains no secrets.
- `Stay_On_iOS-oldish/` no longer exists — it was the pre-rename version of `Stay_On_iOS/`, fully removed as of the 2026-08-21 commit.

## Core game logic

Both `Stay_On_iOS/mobile/src/App.tsx` and `Stay_On_iOS/source/app/page.tsx` contain near-duplicate implementations of the same canvas-based driving game (state machine: `ready → countdown → playing → crashed`). **When changing gameplay, audio, or ad logic, mirror the change in both files** unless it's native-only (ads/IAP are mobile-only, so those only touch `mobile/src/App.tsx`).

## Shipped iOS gameplay and marketing facts

- **Progression (1.0.2):** difficulty steps every 300 m. Easy flashes **FASTER** at the first step. Keep 500 m as a score target only.
- **Ads (1.0.2):** eligible free players can see a top banner. The game attempts a full-screen ad after every second counted crash (counter persists across launches), only if one is ready. Remove Ads disables both formats.
- For App Store copy, screenshots and short-form captions, use [the marketing copy guide](Marketing/GAMEPLAY_COPY.md). Verify against the shipped build whenever a mechanic or monetization claim changes.

## What's implemented (as of 2026-08-23)

- **Soundtrack**: `Neon Drift Circuit.mp3` loops in the background (`public/audio/neon-drift-circuit.mp3` in both builds), starts on first touch (iOS autoplay requirement), toggled via a bottom-right speaker icon. Preference persists in `localStorage` (`stay-on-muted`).
- **Banner ad** (AdMob): requested on native iOS when the player does not own Remove Ads and the consent/eligibility check permits requests. Display depends on ad availability. Real ad unit: `ca-app-pub-4738248194115302/4821502245`.
- **Interstitial ad** (AdMob): attempted after every second counted crash (`INTERSTITIAL_RUN_INTERVAL = 2` in `App.tsx`), only if preloaded and the player has not unlocked Remove Ads; count persists across launches. Real approved ad unit: `ca-app-pub-4738248194115302/3809716597`.
- **"Remove Ads" IAP** (RevenueCat, `@revenuecat/purchases-capacitor@13.6.1` / RevenueCat iOS SDK 5.90.2 since the 2026-09-25 Capacitor 8 upgrade — see "Capacitor 8 upgrade" below): one-time non-consumable purchase ($2.99), button + "Restore purchase" link on the crash screen. **Fully wired and verified working end-to-end** via sandbox purchase test on a real device (2026-08-23): real RevenueCat API key in place, Apple product `com.trevorseitz.stayon.removeads` created in App Store Connect and imported/attached to the `ad_free` entitlement in RevenueCat, package matched via `current?.lifetime` (RevenueCat auto-assigns lifetime packages the reserved identifier `$rc_lifetime` — don't try to match on a custom package name string).
  - The button label shows the localized store price when the offering loads (`REMOVE ADS · $2.99`, from the package's `product.priceString`), falling back to a plain `REMOVE ADS` label. Price is fetched once during `initPurchases` into the `adFreePrice` state.
  - As of 2026-08-29: package lookup goes through an `adFreePackage()` helper (`offering.lifetime ?? availablePackages[0] ?? null`) so a dashboard slot mismatch can't disable the button; `Purchases.setLogLevel` is set (DEBUG in dev, INFO in prod) so TestFlight offering failures are diagnosable in device logs.
  - `ios/App/StayOn.storekit` + the committed shared `App.xcscheme` (`ios/App/App.xcodeproj/xcshareddata/xcschemes/`) let the **simulator** load the offering and run a StoreKit *test* purchase — but only when launched from Xcode (Run the App scheme). A plain `xcodebuild`/`simctl` launch does not apply the StoreKit config, so the button falls back to the label with no price there. Release builds ignore the `.storekit` file entirely.
  - **Sandbox testing on a real device requires the StoreKit config OFF** (Edit Scheme → Run → Options → StoreKit Configuration = None). With it on, purchases go to Xcode's local fake store (`StoreKitTest_Transaction_…` IDs in RevenueCat), and deleting the app wipes them, so "Restore purchase" then reports "Nothing to restore". On 2026-09-25 this was turned off in the working copy of the shared `App.xcscheme` **but deliberately not committed**. That working-copy edit was **reverted on 2026-10-15**, along with a RevenueCat build entry Xcode had added on its own. The scheme now matches the committed version, which references `StayOn.storekit`, so turn the StoreKit config off again before any device sandbox test.
  - The sandbox Apple account on the dev iPhone **already owns** Remove Ads (real sandbox purchase 2026-08-23, transaction `2000001225677784`). So tapping Remove Ads there shows **no payment sheet**: StoreKit returns the existing purchase and the button disappears. That's correct behavior. To see the sheet again, App Store Connect → Users and Access → Sandbox → tester → Clear Purchase History (or use a new tester). The direct URL for sandbox testers is `https://appstoreconnect.apple.com/access/users/sandbox`.
  - Verified 2026-09-25 on Capacitor 8: fresh install shows ads-free=false + $2.99 offering; restore after reinstall re-grants `ad_free`.
- **Steering hint on crash screen**: the decorative steering-wheel hint (`.steering-control` + "PLACE THUMB HERE") is now hidden whenever `showFeedback` is true, so it no longer overlaps the Quick Feedback / Remove Ads buttons on the crash screen. Mobile-only change (`mobile/src/App.tsx`).
- App Store Connect **Paid Apps Agreement + tax/banking** are now signed/submitted (previously only had the Free Apps Agreement, which silently blocks StoreKit from returning any IAP product — this was the root cause of a long RevenueCat error 23 "offerings empty" debugging session before it resolved).
- **Difficulty levels** (2026-08-29): Easy / Medium / Hard segmented picker shown on the ready + crash screens (hidden mid-run), selection persisted in `localStorage` (`stay-on-difficulty`, default `easy`). Each difficulty sets the level the run *starts* on — displayed LEVEL 1 / 5 / 10 (`DIFFICULTY_START_LEVEL` = 0 / 4 / 9, 0-indexed — Hard starts fast but not at the 420 speed cap). The in-run level-up formula became `startLevel + Math.floor(distance / 3000)`, so speed/road-narrowing scale off the elevated start. Top speed caps (420) by ~LEVEL 4 and road width bottoms out (118px) by ~LEVEL 11–12 on a typical phone; past that, `roadCenter()` adds a continuous secondary sine "weave" (ramps in over `progress` 27k→51k where `progress = startLevel*3000 + worldY`, capped to remaining on-screen headroom) so higher levels keep getting harder via more/sharper turns rather than plateauing. Mirrored in both `mobile/src/App.tsx` and `source/app/page.tsx` (+ `.difficulty-select` CSS in `mobile/src/styles.css` and `source/app/globals.css`). Mobile emits `difficulty_changed`, and adds `difficulty` / `start_level` to `run_started` + `run_ended` PostHog events.
- **Quick Feedback note** (2026-12-13, PR #42, mobile only): `cleanFeedbackNote()` in `mobile/src/App.tsx` strips control characters (keeping tab and newline) and bidi overrides, trims, and caps the note at 600 characters without splitting emoji. This only tidies what real players type: the PostHog key is public, so anyone can send `feedback_submitted` events directly. Treat notes as untrusted wherever they're read: render as text, guard CSV exports against formula injection (`=`, `+`, `-`, `@`), and tell an AI summarizer they're data, not instructions. Players may also type personal details despite the form's "Anonymous" line. The browser build's `/api/testing` validates and uses bound SQL parameters but has **no rate limit**.
- **Crash sound**: a synthesized noise-burst + low-frequency "thud" (Web Audio API, `AudioContext` — no external audio asset) plays the instant the car crashes, in both `mobile/src/App.tsx` and `source/app/page.tsx`. Respects the existing mute toggle via a `mutedRef` (the mute `useState` isn't in the main game effect's dependency array, so a ref mirrors it for the closure to read live). The `AudioContext` is created lazily on first crash and closed on effect cleanup.

## Observability & tooling (added 2026-08-29, mobile build only)

- **Sentry crash reporting**: `@sentry/capacitor` + `@sentry/react`, initialized in `mobile/src/main.tsx`, DSN-gated on `VITE_SENTRY_DSN` (in `mobile/.env`, git-ignored). Native iOS crashes captured automatically by the Capacitor plugin; JS errors via the React SDK. Sentry project `stay-on` under org `personal-evw`. **`@sentry/react` is pinned to the exact version in `@sentry/capacitor`'s `peerDependencies`** (currently `10.69.0`) — a floating `@latest` pulls a duplicate nested `@sentry/browser` and breaks `tsc` with a TS2345 in `main.tsx`. Re-pin on any bump.
- **Sentry source maps**: `@sentry/vite-plugin` in `mobile/vite.config.ts` uploads maps on every build where `SENTRY_AUTH_TOKEN` is set (org auth token, `org:ci` scope, in `mobile/.env`), then deletes the `.map` files from `dist` so they never ship. `build.sourcemap` is gated on the token — no token, no maps emitted. CI/other machines skip the upload silently.
- **iOS deployment target bumped 14.0 → 15.0** (`mobile/ios/App/Podfile`) — `SentryCapacitor` requires 15. iOS 15 covers the same device list as 14, and the app target was already 18.6, so zero user impact. Since 2026-09-25 the Podfile `post_install` also forces every **pod target** below 15.0 up to 15.0. Some pods declare 14.0, which Xcode 27 rejects ("supported deployment target versions is 15.0 to 27.0.x"). Don't try to fix this in the Pods project in Xcode: `pod install` regenerates it.
- **Export compliance** (2026-08-30): `ITSAppUsesNonExemptEncryption` = `false` is now in `mobile/ios/App/App/Info.plist`, so uploads no longer land in `MISSING_EXPORT_COMPLIANCE` needing a manual answer per build. The app uses only standard HTTPS (PostHog, Sentry, AdMob, RevenueCat). To answer it on an already-uploaded build without re-uploading: `Spaceship::ConnectAPI::Build` → find by `.version`, then `b.update(attributes: { usesNonExemptEncryption: false })` (see the throwaway `/tmp/flip.rb` pattern used this session).
- **fastlane** (`mobile/ios/App/fastlane/`): lanes `sync_web` (rebuilds web + `cap sync`; resolves the Capacitor root from the Fastfile's `__dir__` since `sh` runs from `fastlane/`, not `ios/App`), `bump` (build number → UTC timestamp, `skip_info_plist: true` so `Info.plist` keeps the `$(CURRENT_PROJECT_VERSION)` reference), `build` (signed App Store `.ipa` → `./build`), `beta` (sync_web → bump → build → TestFlight upload), `auth_check` (verifies ASC API key — confirmed working 2026-08-29). Auth is via App Store Connect API key; setup notes are the comment block at the top of the `Fastfile`. Credentials go in `mobile/ios/App/fastlane/.env` (git-ignored): `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_PATH`. Gems vendored to `vendor/bundle` (git-ignored); run via `bundle exec fastlane <lane>`. `fastlane/README.md` is auto-generated — don't hand-edit.
- **MCP servers** added to `~/.claude.json` (user scope): `sentry` (`https://mcp.sentry.dev/mcp`) and `revenuecat` (`https://mcp.revenuecat.ai/mcp`). Both need a one-time `/mcp` auth after a Claude Code restart (Sentry: browser OAuth; RevenueCat: v2 secret key).

## Capacitor 8 upgrade (2026-09-25, PR #5)

- **Why**: this Mac now has **Xcode 27** (the only Xcode installed). RevenueCat iOS 5.51.1 (from `purchases-capacitor` 11.3.2, the last Capacitor-7 release) fails to compile under it: `PaywallColor` "Invalid redeclaration of synthesized memberwise init(stringRepresentation:)" and "Ambiguous use of 'init'". The fix only ships in `purchases-capacitor` 12+, and those require Capacitor 8.
- **Versions**: `@capacitor/core|ios|cli` 8.5.2 · `@capacitor-community/admob` 8.1.0 (Google Mobile Ads 13.6.0) · `@revenuecat/purchases-capacitor` 13.6.1 (RevenueCat 5.90.2, PurchasesHybridCommon 19.3.1) · **Sentry unchanged** (`@sentry/capacitor` 4.3.0 supports Cap ≥3; keep the `@sentry/react` 10.69.0 pin).
- No app-code changes were needed: the RevenueCat calls the app uses kept the same signatures, and `tsc` passes with AdMob 8.
- **`npx cap sync ios` on Capacitor 8 runs an Xcode clean** that fails if a non-Xcode `mobile/ios/App/build/` folder exists ("Could not delete … because it was not created by the build system"). The old 2026-09-01 `App.ipa` + dSYM that lived there were moved to `~/Projects/Stay_On_build_backups/2026-09-01/`. Keep fastlane's `build` lane output in mind: if it writes `./build` there again, move it before syncing. (On 2026-10-15 a `build/` folder was back and the clean step failed again. It's harmless: the sync still copied `dist` into `ios/App/App/public`. Confirm with `diff dist/index.html ios/App/App/public/index.html`.)

## iOS 27 scene lifecycle (2026-10-13, PR #11)

- **Why**: iOS 27 crashes any app at launch that hasn't adopted the UIScene lifecycle. Apple rejected build `202609231310` for this.
- **What changed**:
  - `ios/App/App/SceneDelegate.swift` forwards scene connect, `openURL` and universal-link events to Capacitor's `SceneDelegateProxy`, so the App plugin still receives deep links.
  - `Info.plist` gained `UIApplicationSceneManifest`. It points at `App.SceneDelegate`, loads `Main.storyboard`, and has `UIApplicationSupportsMultipleScenes = false`.
  - The app-level `UIMainStoryboardFile` was removed because the scene now loads the storyboard.
- **Keep**: the storyboard's view controller is still `MainViewController`, which the build_channel plugin needs. If `cap add ios` or a Capacitor template change ever regenerates `Info.plist`, re-add the scene manifest.

## App Store submission gotchas (learned 2026-09-25)

- **Build numbers** are UTC-ish timestamps (`YYYYMMDDHHMM`), in `CURRENT_PROJECT_VERSION` in `App.xcodeproj/project.pbxproj` (Debug + Release). Last uploaded: `202610151246` (1.0, 2026-10-15, PR #12), which was still the highest build in App Store Connect on 2026-11-06. Then `202611061430` (1.0.1, `release/1.0.1`, PR #19, uploaded 2026-11-07), then **`202611182248`** (1.0.2, `release/1.0.2`, PR #35, **uploaded 2026-11-18**). The next build must be higher than that. **A build number can't be reused once uploaded**, even if that build was never submitted. Before archiving, check that the number in `project.pbxproj` hasn't already been uploaded: `202610131852` had been, and the export failed with "bundle version must be higher than the previously uploaded version".
- **Test launch on the newest iOS before submitting.** Apple reviews on the latest iOS (27.0 as of 2026-10), not the version on the dev phone. The Xcode 27 install has an iOS 27.0 simulator runtime.
- **The first IAP must be in the same review submission as an app version.** The flow that worked:
  1. If the version is stuck in a rejected or unresolved submission, **remove it from review first**. Use the "remove this version" link on the version page, or remove it on the App Review submission page. The version becomes *Developer Rejected*.
  2. Sidebar → **In-App Purchases** → Edit → tick the IAP → **Add for Review**. This creates a *Draft Submission*. Its "add an app version" warning is expected.
  3. Version page → **Add for Review** ▾ → pick the existing **Draft Submission (1)**, *not* "Create New Submission".
  4. Before clicking Submit, confirm the panel lists **both** the version and the IAP. The confirmation must say **2 Items Submitted**.
- The version page **does not show an "In-App Purchases and Subscriptions" section** in this account's current App Store Connect UI (checked 2026-09-25), so use the flow above.
- If you resubmit the version alone by mistake, it goes to *Waiting for Review* with only 1 item. Pull it back with the "remove this version" link and redo the flow.
- **Resubmitting after a rejection, when the IAP is already in the rejected submission (2026-10-23):**
  - **How it looked:** the version page showed **Update Review** instead of **Add for Review**. The IAP's checkbox on the In-App Purchases page was greyed out because the IAP was already attached to the *Unresolved Issues* submission, where it showed *Ready for Review*.
  - **What didn't work:** removing the version from that submission left the IAP behind in it. Then **Add for Review** on the version page made a **new** draft containing only the version.
  - **What worked:** after the version was removed, the old submission went to *Processing* for a while, with no remove buttons. When it settled, the IAP was in the new draft. It's not recorded whether it moved there by itself or was added through In-App Purchases → Edit → Add for Review. Before clicking Submit for Review, the draft showed **Items Ready to Submit (2)**.
  - **Simpler route, untested:** with both items still in the *Unresolved Issues* submission, update the build on the version page, reply to Apple's message, and click **Resubmit to App Review** on the submission page.
  - **Removing the version closes the message thread** for that submission, so put any explanation for Apple in the version's App Review **Notes**.
- The App Store Connect tab formerly called "App Store" is now **Distribution**.
- App Review notes on 1.0 describe how to reach Remove Ads (crash screen; hidden while Quick Feedback is open) and list AdMob (banner + interstitial) and IAP-via-RevenueCat. Keep them accurate if the UI changes.

## Remaining before wide release

- See **Current status** at the top. Older history: 1.0 was first submitted 2026-08-28 (build 8). Build `202609011900` was rejected 2026-09-23 for the unsubmitted IAP. Build `202609231310` (submitted with the IAP 2026-09-25) was then rejected for the iOS 27 launch crash.
- IAP screenshot for App Store review must be an exact native resolution from Apple's accepted list (1260×2736, 1290×2796, or 1320×2868 portrait) — a Simulator screenshot via Cmd+S on a Pro Max/Plus/Air-class device works well; a resized/AirDropped photo from a real device often doesn't match and gets rejected. Capture it on the **crash screen** (where the Remove Ads button lives), and run from **Xcode** (App scheme) so the StoreKit config loads and the button shows the price. The system "Sign in to Apple Account" payment sheet is Apple-generated and is *not* what the review screenshot should show.

## Marketing site

- **Live at https://stayondriving.com** (deployed 2026-08-31). Source in `Marketing/site/`, plus `Marketing/site/README.md`.
- **Host**: Vercel, project `trevorseitz-ais-projects/stayondriving` (`prj_0B4BbL6Xpa8HFBbHFhqnEGwxOAc8`, team `team_6kERxtN8rsN3xEoujV9ck3DA`), linked via `Marketing/site/.vercel/`. Static — no build step.
- **Deploys happen automatically from Git**: every push/merge to `main` deploys to production. The project's **Root Directory is `Marketing/site`** (set 2026-09-25).
  - **Outage 2026-09-23 → 2026-09-25**: Root Directory was `.` (repo root), so every Git deploy built the repo root, which has no `index.html`. Each became production, and the **whole domain (incl. /privacy and /support) returned 404** while 1.0 was in App Review. It was fixed by rolling back, then setting Root Directory and redeploying.
  - Never set Root Directory back to `.`. If the site 404s again, check `x-vercel-error` in the response headers and `vercel project inspect stayondriving`.
  - **Manual CLI deploys**: with Root Directory set, run `vercel deploy --prod` from the **repo root**, not from `Marketing/site`, or Vercel will look for `Marketing/site/Marketing/site`. Prefer just merging to `main`.
- **`app-ads.txt`** (added 2026-09-25, PR #6): `Marketing/site/app-ads.txt` → https://stayondriving.com/app-ads.txt, contents `google.com, pub-4738248194115302, DIRECT, f08c47fec0942fa0`. AdMob crawls it from the developer site on the App Store listing. App Store Connect URLs were confirmed on 2026-09-25 to all use stayondriving.com: Support `/support`, Marketing `/`, Privacy Policy `/privacy`.
- **DNS**: managed at Porkbun (Cloudflare-backed DNS UI). Apex `A → 76.76.21.21`, `www CNAME → cname.vercel-dns.com`. The old Cloudflare parking A records (162.159.143.30, 172.66.3.26) and the `*` wildcard CNAME were removed during cutover. MX/SPF for Porkbun email forwarding left intact.
- **Routes**: `/` landing, `/privacy` (App Store Privacy Policy URL), `/support` (App Store Support URL). `.html` → clean-path 308 redirects. `www` → apex 308 redirect (host-scoped rule in `vercel.json`).
- **Email**: `support@stayondriving.com` forwarding is set up (contact address on /privacy and /support).
- **App Store link** (done 2026-11-05): `index.html` links `apps.apple.com/app/id6801365584`, which resolves to the live "Stay On Driving" listing. The "Coming soon" captions were removed by PR #10 (`b805130`), which also added the launch-day copy and links to Instagram, TikTok, YouTube and X (`@stayondriving`).

## Analytics build_channel tag (added 2026-10-08, ships after 1.0)

Every PostHog event carries `build_channel`, so launch metrics can exclude test installs. The same binary goes from TestFlight to the App Store, which is why the value is decided at runtime.

- **Native side:** `ios/App/App/BuildChannel.swift` adds `BuildChannelPlugin`, which reads `AppTransaction.shared` environment (production→`appstore`, sandbox→`testflight`, xcode→`xcode`; simulator→`simulator`). It's registered by `MainViewController` (a `CAPBridgeViewController` subclass). **`Main.storyboard`'s view controller is now `MainViewController` (module App)**, so if you regenerate the storyboard, keep that.
- **Web side:** `src/main.tsx` registers `build_channel` (`dev` / `web` / `native-pending`, then the native answer, or `unknown`).
- **Verified:** Release simulator build through `App.xcworkspace` succeeded. Not yet run on a device.
- **Now ships in 1.0.** PR #9 merged before the iOS 27 fix, so build `202610151246` includes it. This replaces the earlier plan to hold it for 1.0.1. Events from the 9/23–9/26 review/test installs have no tag, so filter those by date.

## Marketing: AI team pilot (added 2026-10-05)

Stay On is the **first pilot** for the AI marketing team designed by the Claude/Codex/Gemini council.
- **Plan:** `~/Projects/AI_Team/council/CONSENSUS-PLAN.md`.
- **System handover:** `~/Projects/AI_Team/HANDOVER.md`.
- **Owner checklist:** `~/Projects/AI_Team/NEEDS-FROM-TREVOR.md`.

### Status 2026-11-11: first batch approved, first post scheduled in Buffer

**What posts, and when.** B-001 has 3 Instagram Reels for @stayondriving, posted at 7pm Eastern:

| Post | Clip | Goes live | Handed to Buffer between (ET) | Bio link `ct` |
|---|---|---|---|---|
| B-001-1 | `Marketing/Shorts/1_looked_easy_12_seconds.mp4` | Thu 11/12 | Wed 7am – Thu 6:45pm | `b001-1` |
| B-001-2 | `Marketing/Shorts/3_hold_left_release_right.mp4` | Sat 11/14 | Fri 7am – Sat 6:45pm | `b001-2` |
| B-001-3 | `Marketing/Shorts/4_road_changes_300_meters.mp4` | Mon 11/16 | Sun 7am – Mon 6:45pm | `b001-3` |

- **Approval:** Trevor approved B-001 in the Trev-HQ Inbox on 2026-11-10 (approval `333fed5a-7b9f-4cbc-8742-46075f6f3693`).
- **Batch record:** captions, hooks and checks are in `~/Projects/AI_Team/campaigns/stay-on-pilot-1/batches/B-001.md` (AI_Team PR #18).
- **Clips:** hosted in Trev-HQ's Supabase bucket `publish-media` (`stay-on/B-001/<sha256>.mp4`). All 3 public URLs were read back and their sha256 matched.

**How publishing works.** Trev-HQ (trev-hq.vercel.app; PRs #6 and #7, migrations 0010 and 0011, deployed 2026-11-10) runs once a day at **14:00 UTC (9am Eastern)**. **Run now** in the Inbox does the same. Each run:
1. Schedules each due post in Buffer at its exact time, then reads it back.
2. After the post time, records whether it went out, with the public link.

Safety checks:
- A post is sent only if it belongs to a batch approved as written.
- The video's sha256 must still match the approved file.
- The Buffer channel for that network must match the approved handle, or nothing is sent.
- A post is never sent twice.
- **Pause all agents** pulls back any post still waiting in Buffer.

Results appear in **Inbox → Publishing**. A red note there needs attention. Full rules: `~/Projects/Trev-HQ/docs/INSTRUCTIONS.md`.

**Verified on 2026-11-10:**
- Buffer and Instagram are connected, and `BUFFER_API_KEY` is set in Vercel (Production).
- The first **Run now** (19:56 UTC) ended "done" with no notes. Buffer accepted the key and found one organization. All 3 posts were reserved with the windows above, and none were handed to Buffer yet (correct).

**Verified on 2026-11-11 (first real hand-off):** the 14:00 UTC run handed **B-001-1** to Buffer, so Buffer's Instagram channel matches `@stayondriving`.
- `publish_actions` row `B-001/B-001-1/instagram`: `status = succeeded`, 1 attempt, no error.
- Receipt read back from Buffer at 14:00:33 UTC: `status: scheduled`, `due_at` 2026-11-13 00:00 UTC (**Thu 11/12 7pm ET**), Buffer post `6af4750000263add00a5076a`, channel `6af35c1762b70b94b0e5fdd7`.
- `external_url` is still empty and stays that way until after the post time; the first run after Thu 7pm ET (Fri 9am ET) should record the public link. **Check that on Fri 11/13.**
- B-001-2 and B-001-3 are still `reserved` (correct); their hand-off windows open Fri 11/13 and Sun 11/15 at 7am ET.
- If a run ever fails at hand-off, the Inbox shows a red note such as "no Buffer instagram channel for @stayondriving" and nothing is sent.

**Checking from the terminal:** in `~/Projects/Trev-HQ`, run `supabase db query --linked "select action_key,status,error,receipt,external_url from publish_actions order by created_at desc"`. The CLI is linked to project `kcxwnkhrpygnsxbdfmsf`. On 2026-11-11 the `SUPABASE_SERVICE_ROLE_KEY` in Trev-HQ's `.env.local` had stopped working ("Invalid API key", probably rotated); Trevor replaced it with a current `sb_secret_` key, and a REST call returned 200 afterwards. The Vercel copy of the key was never affected. New-style `sb_secret_` keys go in the `apikey` header only, not `Authorization: Bearer`.

**Trevor, by hand:**
- Before each post, switch the Instagram bio link to that post's campaign link.
- Campaign links are in `~/Projects/AI_Team/campaigns/stay-on-pilot-1/campaign-links.md`, format `https://apps.apple.com/app/apple-store/id6801365584?pt=120051450&ct=b001-N&mt=8`.
- The publisher doesn't change the bio.
- **Bio links:** they can only be edited in the Instagram mobile app (Edit profile → Links); instagram.com in a browser can't edit them.
  - On 2026-11-10 Trevor replaced stayondriving.com with the `b001-1` link.
  - Next: switch to `b001-2` on Sat 11/14 around 6:30pm ET, then to `b001-3` on Mon 11/16 around 6:30pm ET.

**Open:**
- **EU end card:** every clip ends on "DOWNLOAD STAY ON", but EU storefronts aren't open yet (trader status in review). The fact sheet only says not to target the EU. Trevor's call.
- **Next (proposed, not started):** an ASO batch: new App Store keyword field and subtitle, drafted by the AI team and approved in the Inbox like the Reels (Trev-HQ already has the `aso_metadata` approval type). Before that, check **App Store Connect → Analytics → Sources** to see how many installs come from App Store Search vs Web Referrer (the Instagram links). For free keyword popularity scores, use a free Apple Ads account's keyword planner (no ads need to run).
- **Telemetry baseline:** `funnel.sql` START is 2026-11-05 08:00 UTC. As of 2026-11-10 there were 4 players, likely all Trevor's devices.

**Other 2026-11-10 changes in AI_Team:**
- PR #17 updated the post-launch fact sheet: "free", "available on the App Store" (outside the EU) and "$2.99 Remove Ads" are now publishable.
- PR #17 also refreshed `readiness.md` and set the funnel START.
- PR #18 recorded the B-001 submission.
- PR #19 fixed the `funnel.sql` comment (`build_channel` shipped in 1.0, not 1.0.1) and brought AI_Team's `HANDOVER.md` up to date.

**Process infographic:** a one-page overview of the pipeline (draft → host → approve → hand off → post → measure, the five pre-send checks, what Pause does, and the B-001 week) is at https://claude.ai/artifact/YYoq5NCXGJ9UGAi9aZEbWE. It's private to Trevor until shared.

**Decided 2026-11-10: no OpenSEO for now** (github.com/every-app/open-seo). It's a self-hosted Semrush/Ahrefs alternative for *website* SEO (Google ranks, backlinks, site audits) that needs a paid DataForSEO key. Stay On's installs come from App Store search and social video, so the gap is ASO, not web SEO. Revisit if the marketing site becomes a real download source.

**`Icon\r` files keep coming back** inside `.git/refs` across all repos under `~/Projects`, even in branch folders created hours earlier. 134 were deleted on 2026-11-10. Something is still creating them, probably a folder-icon tool or a custom icon on `~/Projects`. If git says `bad object refs/Icon?`, run `find .git/refs -name $'Icon\r' -size 0 -delete`.

### Original plan (2026-10-05)

**What the pilot does with this app:**
- **Before Apple approves:** account audit, a dated fact sheet (what may be claimed), a check of the App Store page, and 3 gameplay clips drafted. Clips use real gameplay and the game's own audio only. No platform music, faceless, and no mention of the developer.
- **After approval:**
  - The AdMob steps 1–3 in *Current status*.
  - Then the locked 3-clip batch goes to Trevor for approval.
  - Then publishing through Buffer Free.
- **Measurement:** PostHog `run_started`/`run_ended`, `ad_free_purchase_*` and `purchases_restored` are being ingested.
  - Treat the 9/23–9/26 events (about 10 users) as test/review traffic and exclude them from the baseline.
  - Sandbox purchases don't count as conversions.
  - Ad revenue counts as $0 until a device test passes.

**Social handles:** @stayondriving on Instagram (Business), TikTok, YouTube and X are all Trevor's, owned by `social@stayondriving.com` with 2FA on. The site links to all four (PR #10). The 2026-10-05 public check is in `~/Projects/AI_Team/council/social-audit-public-2026-10-05.md`.

## Backlog / ideas for later

- **Choice of soundtrack**: let the player pick between the available tracks (currently just "Neon Drift Circuit" is wired in as the default; "Midnight Circuit Run" masters already exist in `Music/` but aren't hooked up).
- **Car color choice**.
- **Night mode** (as a toggle/variant — the game's existing look is already synthwave/night-themed, so clarify what this means before implementing: a separate day/light mode, or a darker/higher-contrast night variant).

## Build & verify

```bash
cd Stay_On_iOS/mobile
npm install
npx tsc -b        # type-check
npx vite build     # build web assets into dist/
npx cap sync ios   # copy assets + sync native deps into ios/App
```

## TestFlight

Signing is already set up (Apple Distribution cert for team `78H427V6FY`, Apple ID signed into Xcode on this Mac).

Build `202609231310` was archived and uploaded manually from Xcode 27 (Any iOS Device → Product → Archive → Distribute App → App Store Connect → Upload). Before archiving: quit/reopen `App.xcworkspace` after any `pod install`, then Product → Clean Build Folder.

Build `202610151246` was archived and uploaded **entirely from the CLI** (no Organizer) on 2026-10-15, using the Apple ID already signed into Xcode:

```bash
xcodebuild -workspace App.xcworkspace -scheme App -configuration Release \
  -destination 'generic/platform=iOS' -archivePath <path>/StayOn.xcarchive \
  -allowProvisioningUpdates archive
xcodebuild -exportArchive -archivePath <path>/StayOn.xcarchive \
  -exportOptionsPlist <path>/ExportOptions.plist -exportPath <path>/export \
  -allowProvisioningUpdates
```

`ExportOptions.plist` (not committed) contains: `method` = `app-store-connect`, `destination` = `upload`, `teamID` = `78H427V6FY`, `signingStyle` = `automatic`, `uploadSymbols` = true, `manageAppVersionAndBuildNumber` = false. The upload is done when the log shows `Upload succeeded`.

**Preferred (2026-08-29 onward) — fastlane:**

```bash
cd Stay_On_iOS/mobile/ios/App
bundle exec fastlane beta   # rebuilds web, bumps build number, archives, uploads to TestFlight
```

Requires the ASC API key in `fastlane/.env` (see the Observability & tooling section). `bundle exec fastlane auth_check` confirms the key works without doing a build.

**Manual fallback (the historical flow):**

```bash
cd Stay_On_iOS/mobile
npm run build && npx cap sync ios
cd ios/App
xcodebuild -workspace App.xcworkspace -scheme App -configuration Release -archivePath <path>/StayOn.xcarchive archive
open <path>/StayOn.xcarchive   # opens Xcode Organizer
```

Then in Organizer: **Distribute App → App Store Connect → Upload**, using the already-signed-in Apple ID.

## Repo notes

- No Git LFS — `Music/*.wav` masters (~117MB total) are committed as regular files by choice; be aware of repo size growth if more audio gets added.
- Root `.gitignore` covers `node_modules/`, `dist/`, `build/`; `mobile/ios/.gitignore` covers `Pods/`, `DerivedData/`, etc.; `mobile/ios/App/.gitignore` covers `fastlane/.env`, `*.p8`, `vendor/bundle/`, `build/`, `*.ipa`. Verify any file is ignored with `git check-ignore -v <path>`.
- Secrets live in git-ignored `.env` files, never committed: `mobile/.env` (`VITE_SENTRY_DSN`, `VITE_POSTHOG_*`, `SENTRY_ORG`/`SENTRY_PROJECT`/`SENTRY_AUTH_TOKEN`) and `mobile/ios/App/fastlane/.env` (`ASC_*`). `.env.example` files document the keys.
- Merged branches were deleted locally and on `origin` on 2026-10-27. The only open branch is `site/launch-day` (PR #10).
- Root `.DS_Store` files and the orphaned root `package-lock.json` (no root `package.json`) were removed 2026-08-31. `.DS_Store` is git-ignored; Finder recreates it, ignore it.
- **macOS `Icon\r` files (2026-11-11):** between 9:14 and 9:31am ET on 2026-11-11, every folder under `~/Projects` got the generic "home folder" custom icon. That created **36,320** empty `Icon\r` files, including inside `.git`. Git read `.git/refs/Icon\r` as a bad ref, so `git pull` failed with "fatal: bad object refs/Icon?" / "did not send all necessary objects". All of them (0 bytes of data, same 163,057-byte icon resource) were deleted the same day, and `Icon?` was added to `.gitignore` (PR #30). AI_Team's `.gitignore` already had it.
  - **Cause (very likely): Google Drive for desktop**, which was backing up `~/Projects` (and `~/Documents`). Drive restarted and reloaded those backup folders at 9:10:52am ET, the sweep began at 9:14, and every new folder kept getting an icon within seconds. Drive's logs never mention icons, so this is inferred from the timing.
  - **Fix:** Trevor removed `~/Projects` from Drive's backup on 2026-11-11 (`root_preference_sqlite.db` now lists only `Documents` and a GoPro). The 256 `Icon` files created since the first cleanup were deleted, and a new test folder in `~/Projects` got **no** icon after 30 seconds. Don't add `~/Projects` back to Drive: the code is on GitHub, and syncing `.git` and `node_modules` is a known way to corrupt repos.
  - **If `git pull` fails like that again**, run `find .git -name $'Icon\r' -size 0 -delete` and pull again, then check that Drive isn't backing up `~/Projects`.
