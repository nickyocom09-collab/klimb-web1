# Klimb Changelog
Newest first. Written by Codex after every session for Jarvis.

## 2026-12-24 — TestFlight 228, NFC Operations, and reset-link fix

- Published Klimb Operations at `https://klimb-operations.nickyocom167.chatgpt.site/` with admin-only route photo/profile creation, tag records, and route-to-tag matching. Production migration `0058_nfc_tag_route_mapping.sql` adds tag assignments with atomic reassignment; the `admin-nfc` Edge Function enforces configured admin identity, AAL2 MFA, origin, and rate limits. Live tag links remain disabled for copying because the app does not yet resolve those assignments or save shared-route logs.
- Improved the hidden TestFlight NFC demo: a draggable Change details sheet, editable demo log after saving, and Back to Logbook. These changes are local demo state only.
- Added simple text-message reactions with participant-only database policies, a compact picker, and a custom SVG activity-reaction button. Applied `20261224000000_friend_message_reactions.sql` to production.
- Moved password-reset navigation ahead of session exchange so a first link tap should show the new-password form instead of opening the signed-in app. Device verification is still needed.
- Uploaded **2.11 build 228** and attached it to the existing external **Beta Testers** group. Apple reports **VALID / IN_BETA_TESTING**. The first uploader command reported an Apple transport error after acceptance; a same-build retry returned a duplicate-build response, and App Store Connect API confirmed successful processing.
- TypeScript, web and admin builds, focused demo/deep-link tests, and Edge Function type check passed. The admin route form still needs an authenticated end-to-end browser test. Do not submit build 228 for public App Store review because the hidden NFC demo is included; create a separate public build with that demo omitted first.

## 2026-12-24 — Source line count

- Read-only count: the iPhone app has 36,654 source lines across 237 TypeScript, JavaScript, CSS, and native Swift files, including tests. The admin dashboard has 267 lines and backend functions have 4,429 lines; together these areas total 41,350 lines. Dependencies and generated builds were excluded.
- No app code, schema, release, plugin, or permission changed. TestFlight 2.11 build 225 remains the latest uploaded build; App Store 2.10 remains live.

## 2026-12-24 — TestFlight 225 with arc reactions and NFC demo

### Changed
- Replaced the large reaction bottom sheet with a compact curved emoji picker near the tapped control. Route reaction counts still tap to show friend-only details; holding the viewer's own reaction opens the picker to change or remove it.
- Replaced the gym map pulsing-dot loading state with a restrained globe outline and location point.
- Restored the NFC practice route in Settings for an explicitly enabled **TestFlight** pilot. Fastlane `beta` now builds it only with `NFC_DEMO=1`; the local/default flag is false. The `submit_review` lane refuses a synced binary containing the practice route.
- Uploaded **2.11 build 225** to TestFlight. Apple reports **VALID** and **IN_BETA_TESTING** for the external **Beta Testers** group. Build 224 remains available as an older build.
- Focused reaction and demo tests, TypeScript, production web build, and Fastfile syntax check passed before upload.

### Why / decisions
- Nick wants the arc interaction back and needs the demo route to stay testable while reviewing these UI changes. A separate public build must omit the demo before App Store submission.
- The explicit TestFlight opt-in and review guard reduce the chance of accidentally submitting a practice flow to the App Store.

### Unfinished / release
- **Do not submit build 225 to App Store review.** First create, verify, and upload a separate public build with the NFC practice route removed. The route scan/backend pilot is still unfinished; the demo does not write real logs.
- App Store **2.10** remains live. Version **2.11** has not been submitted for public review. No Supabase schema, plugin, or permission changed.
- App source changes are in the active local checkout and in the signed TestFlight build; they were not committed with this changelog because that checkout has many unrelated uncommitted files.

## 2026-12-24 — Route reaction gesture and gym loading design

### Changed
- On a route profile, tapping a reaction count still opens the friend-only reaction details. Holding the climber's own reaction opens a compact floating picker to switch among existing reactions or remove it. The separate “Change reaction” button is removed after a reaction is chosen; “React” remains for the first reaction.
- Replaced the gym map's pulsing-dot loader with a restrained globe outline and location point.
- Two focused gesture tests, TypeScript, and the production web build passed.

### Why / decisions
- Tap and hold now have distinct purposes, matching Nick's requested interaction. The small picker keeps the change action near the reaction instead of opening the full sheet.
- The globe gives the gym search a recognizable loading state without adding a large card or bright animation.

### Unfinished / release
- These code changes are in the active local checkout only; **no TestFlight or App Store build was uploaded** in this session. TestFlight **2.11 build 224** remains the newest uploaded build and still shows the NFC practice route. The next build from the current local code will hide that route.
- App Store **2.10** remains live; **2.11** has not been submitted for public review. No Supabase schema, plugin, or permission changed.
- App source files were not committed with this changelog because the active checkout contains many unrelated uncommitted changes.

## 2026-12-24 — Hide NFC practice route from next build

### Changed
- Removed the NFC practice route from app routing and the Settings link. The standalone demo source remains in the local checkout for development reference.
- Set the local demo flag to false. TypeScript and the production web build passed; a bundle check confirmed the practice route, its link, and its code are absent from the new production bundle.

### Why / decisions
- Nick wants route profiles to open through physical tag taps in the real product, with no practice route visible to ordinary users. Removing routing and navigation avoids relying on a build flag alone.

### Unfinished / release
- Already uploaded TestFlight **2.11 build 224** still contains the practice route for Nick and Nate. The hiding change will reach TestFlight only with the next uploaded build; no new build was uploaded in this session.
- Real NFC scan routing and route assignment remain unfinished. No backend/schema, plugin, or permission changed.

## 2026-12-24 — NFC route demo and TestFlight 224

### Changed
- Added a route-profile demo with a one-page Log sheet for Flash, Send, or Project, personal gym/color/grade edits, optional local photo/video, a note, and a reset action. It is accessible under Settings → Explore when `VITE_NFC_DEMO_ENABLED=true`.
- TypeScript, the web build, and six focused tests passed. The demo was visually checked at phone width.
- Uploaded **2.11 build 224** to TestFlight. Apple reports it **VALID** and **IN_BETA_TESTING** for the external **Beta Testers** group.
- Texted Nate the Beta Testers public join link and asked for his TestFlight email so he can also be added directly. The message was delivered; he had not replied at session end.

### Why / decisions
- The demo lets Nick and Nate review the proposed route profile and compact logging interaction before physical tag provisioning. Demo saves stay local to the screen, so testing cannot create a real Klimb or alter a shared route.
- The feature flag keeps the practice flow out of a public App Store build unless explicitly enabled.

### Unfinished / release
- Nate can join through the public TestFlight link now. A direct account invitation awaits the email he uses for TestFlight.
- The demo does **not** test NFC scanning, backend route assignments, or production log writes; those remain for the physical pilot and server implementation.
- App Store **2.10** remains live. Version **2.11** has not been submitted for public review. No Supabase schema, plugin, or permission changed.
- App source changes were packaged from the active local checkout for build 224. This changelog commit excludes those source files because the checkout has unrelated uncommitted work.

## 2026-12-23 — TestFlight 223 and NFC handoff for Muse/Jarvis

### Changed
- TestFlight **2.11 build 223** is **VALID** and **IN_BETA_TESTING** for the external **Beta Testers** group. The local TypeScript check and web build passed before upload.
- Message threads now have a centered jump control after scrolling well above the latest message; if a new message arrives while reading older messages, it says **New message**. Tapping it scrolls to the bottom. Edge swipes now leave conversations, route details, project details, and public profiles; partial swipes follow the finger and spring back.
- A route with no posted gym grade now says **Not graded** prominently in the “Gym says” field. On a climber's own Klimb, the React action is unavailable, while existing reaction totals remain visible. Tapping a reaction count names only reactors who are already friends with the viewer; other reactions stay anonymous in the total.
- Sending a Klimb directly to a friend from **Share this Klimb** now opens that conversation after a successful send.

### Why / decisions
- Centered placement gives the jump control a clear relationship to the conversation. Showing it only after a longer scroll or a new incoming message avoids clutter while reading near the bottom.
- Friend-only names protect other reactors' identities while still making reactions from friends meaningful. Tapping a count is more discoverable than requiring a long press.
- Direct shares open the thread so the sender can confirm the Klimb arrived and continue talking.

### NFC handoff for Muse
- **Product flow:** A tag contains a stable, random HTTPS URL (`https://theklimbapp.com/t/<tag-id>`), not the route's grade or media. A server-side assignment maps that tag to the current route. On scan, open the route profile first. One **Log** sheet should show gym, photo, color, and grade together, let the climber choose Flash/Send/Project, attach video or a photo when needed, and make optional corrections **for their own log only**.
- **Resets:** Retire the old assignment and create a new route assignment for the same physical tag. Historical sends must keep pointing to the old route. The tag URL does not need rewriting. A QR backup can use that same URL.
- **Current status:** `docs/nfc-route-tags-plan.md`, `src/lib/nfcRouteTags.ts`, `migrations/0058_nfc_tag_route_mapping.sql`, and `admin-site/src/NfcTagsView.tsx` are present in the local app checkout. The admin view is a **placeholder with create/copy actions disabled**; it is not an operational tag management tool. The planned owner-only write endpoint, role checks, tag provisioning, scan/deep-link path, assignment revalidation, and physical pilot still require implementation and testing. Do not describe NFC logging as live.
- **Safety boundary:** A scan is not proof of gym presence. Revalidate assignment and existing gym eligibility when logging; climber edits must never rewrite shared route data. Gym staff should get only their gym's authorized data, never private climber logs, messages, or media by default.

### Unfinished / release
- Build 223 needs hands-on testing for the swipe gesture and reaction detail sheet. These code changes were packaged from the active local checkout; this changelog commit does not include the app source files because that checkout contains many unrelated, uncommitted edits.
- App Store **2.10** remains live; **2.11** has not been submitted for public review. No Supabase schema change, plugin, or permission was applied in this session.

## 2026-12-23 — Standing handoff and current release snapshot

### Changed
- Added this changelog and the standing handoff rule in `AGENTS.md` so Jarvis can see release status and unfinished work without reconstructing it from Git history.
- Recent app work includes a cleaner reaction picker, smoother message scrolling after photo sends, a jump-to-latest arrow in message threads, simpler map loading, and a profile recap labeled “Last week on the wall.” Tapping a photo there now opens that Klimb's route details. The local TypeScript check and web build passed before TestFlight upload.
- The iOS bundle display name and App Store Connect app name are set to **Klimb: Share Stats & Sends**.

### Why / decisions
- A persistent, newest-first record makes work across sessions visible to Jarvis. This commit includes only the two handoff files because this checkout contains many unrelated uncommitted edits.
- Recap photos link to their own Klimbs; the surrounding recap summary still opens the recap in Stats. Message threads preserve reading position, with an explicit down arrow to return to the latest message.

### In progress / next update
- **NFC route tags:** A pilot plan, `src/lib/nfcRouteTags.ts`, migration `migrations/0058_nfc_tag_route_mapping.sql`, and an admin-site NFC view exist in this checkout. The planned tag holds a stable HTTPS URL, while the current route assignment lives on the server. Scanning should open the route profile; Log should show one compact sheet for Flash/Send/Project, personal corrections, and optional media. Personal edits must not change the shared tag or route. The physical tag linking and end-to-end scan/reset pilot still need verification before rollout. A gym-facing data dashboard is future work. See `docs/nfc-route-tags-plan.md`.
- **Strava-style share redesign:** Requested for a later update. The app has Klimb sharing today, but this specific redesign is not verified as built or released. Decide the exact share presentation before implementation.
- **Referral system:** Referral UI/helpers and pilot documentation exist, but do not treat rewards as live. `docs/REFERRAL-PILOT.md` records staging, Apple offer-code, abuse-control, and rollout work still required. Verify current backend state before enabling any campaign.
- **Weekly recap overhaul:** The profile preview and photo links have improved. A broader overhaul is still open; define and verify the intended recap screens, history, and notification behavior before calling it complete.
- **AI route-photo analysis:** Idea only. Do not add steps to logging until accuracy and speed are proven in a small pilot; Nick specifically asked to hold off on the route-circling concept for now.

### Release / backend status
- TestFlight **2.11 build 222** is valid and **IN_BETA_TESTING** for the external **Beta Testers** group. This is the latest build uploaded in this session.
- App Store **2.10** remains live; **2.11** is **PREPARE_FOR_SUBMISSION**, so the new public name and app changes are not live on the App Store yet. Submit and release 2.11 after testing and review.
- No Supabase schema change, new plugin, or new permission was applied in this changelog session. NFC and referral files in the checkout do not by themselves prove production deployment.
