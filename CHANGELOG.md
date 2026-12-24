# Klimb Changelog
Newest first. Written by Codex after every session for Jarvis.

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
