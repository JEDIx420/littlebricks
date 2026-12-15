# Google Play Store Declarations & Compliance Guide (LB-030)

> **Draft store material — not verified policy/compliance evidence.** Current release acceptance is open in [STATUS](STATUS.md). Before using this listing, LB-067 must reconcile the actual intended audience, implemented online data/storage behavior, native artifacts and then-current platform requirements. Claims below such as strictly local data or policy compliance cannot be accepted from this template alone.

These are working notes for a future store review. No rating, filing or certification is implied.

---

## 1. Store Listing Metadata

- **App Title**: LittleBricks: Cooperative Brick Building
- **Short Description** (<= 80 chars):
  Cozy cooperative brick building with friends, exploration, and replay films!
- **Category**: Games > Casual / Puzzle / Simulation
- **Default Language**: English (United States) (en-US)

### Full Description
```
Welcome to LittleBricks, the cozy, open-source cooperative brick building game!

Whether playing solo or taking turns with family and friends, LittleBricks brings the joyful tactile magic of interlocking bricks to your screen.

FEATURES:
• ONE-BRICK TURNS: Take turns placing one brick at a time on a shared 32×32 tabletop.
• COOPERATIVE PACING: Balanced themed bags guarantee you always have structural bricks when you need them.
• COZY THEMES: Build coastal wharves with the "Cozy Coastal Harbour" theme, or woodland lodges with the "Rustic Forest Cabin" theme.
• EXPLORE YOUR CREATIONS: When your masterpiece is finished, shrink down to miniature toy scale! Walk through doors, peek through windows, and explore your build in 1st or 3rd person POV.
• CONSTRUCTION FILMS: Relive your building journey! Watch animated stop-motion replays that skip human pauses, bounce bricks into place, and finish with a cinematic 360° reveal. Export and share your builds with friends.
• LOCAL & ONLINE MODES: Play offline in Solo Creative mode, pass the device around in Pass-and-Play mode, or host private 2–4 player online rooms with simple room codes.
• ACCESSIBLE & FAMILY-FRIENDLY: Full support for high-contrast visual cues, reduced-motion options, and relaxed timer-free play. Local modes work without an online room.
```

---

## 2. Graphic Asset Requirements

| Asset | Dimensions | Format | Notes |
| --- | --- | --- | --- |
| **App Icon** | 512 × 512 px | PNG (32-bit) | Clean logo on vibrant background (`game/icon.svg`). |
| **Feature Graphic** | 1024 × 500 px | JPEG or PNG (24-bit) | Warm isometric render of harbour and cabin builds with toy explorer. |
| **Phone Screenshots** | Min 1080 × 1920 px (16:9) | PNG / JPEG | At least 4 screenshots: Tabletop Building, Ghost Placement, Toy Explorer POV, Replay Film Reveal. |
| **Tablet Screenshots** | 7" & 10" Aspect Ratios | PNG / JPEG | Showing tablet-optimized layout and camera views. |

---

## 3. Google Play Data Safety Declaration

Review the final native build, SDK inventory, online host and actual distribution settings before submitting anything.

| Area | Current behavior and release checks |
| --- | --- |
| Device | Settings, local nicknames, builds and optional films can remain on the device. Users may copy or share films. Confirm deletion steps on each target. |
| Online rooms | A chosen server receives IP and connection information, generated aliases, room and session identifiers, gameplay and possibly moderation information. Other players can save the build. The reference private room is cleared once all players disconnect. Review every host’s retention and deletion process separately. |
| Transport | Public online clients require WSS. Plain WebSockets are for loopback development only. Validate the actual endpoint and native release configuration. |
| Families | No public room directory. An adult prompt is guidance and does not verify parental authority. Review age suitability, online safeguards, the external donation link and any required parental authorization before distribution. |
| External services | Check the final native app’s SDKs, hosting, email and voluntary links. The web build’s [family notice](../game/web/privacy/index.html) covers browser saves and Cloudflare Pages. |

---

## 4. Content Rating & Audience (IARC Questionnaire)

- **IARC rating** remains unverified.
- **Violence**: None (no combat, no blood, no depictions of violence).
- **Fear / Horror**: None.
- **Sexuality / Nudity**: None.
- **Simulated Gambling**: None.
- **Language**: Clean (no profanity).
- **Controlled Substances**: None.
- **User Interactions**: "Users Interact" marked due to optional online private multiplayer rooms.

---

## 5. User-Generated Content (UGC) Policy & Moderation Flow

The game uses invite codes and generated server-visible builder names. Anyone with a valid code can try to join the waiting room. Players can create and export builds. Check the final app for content safety and user-facing reporting controls. The reference server contains room-level report and blocking logic. Its presence alone does not prove end-to-end reporting, moderation or appeals.

---

## 6. Permissions Declarations

In `game/export_presets.cfg`, two standard permissions are declared:

- `android.permission.INTERNET`: Required for WebSocket connections to user-hosted or dedicated online multiplayer rooms.
- `android.permission.VIBRATE`: Required for optional tactile haptic pulses on accepted brick placement.
- **Excluded Permissions**:
  - `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE`: Not requested; uses standard scoped internal storage (`user://`).
  - `CAMERA`, `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`: Not requested.
