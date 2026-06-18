# VirtualCity.pl — Project Documentation

> Salon gier VR + Sim Racing + Symulator PRO. Wrocław, Polska. Domena: `virtualcity.pl`.

**Audience.** AI agents (OpenClaw, Codex, Claude) working on this project. NOT a marketing document.

---

## 1. Brief

### 1.1 What it is
Physical gaming salon offering:
- **VR experiences** (multiplayer, escape rooms)
- **Sim Racing** (motion rigs, professional wheels/pedals)
- **Symulator PRO** (6-DOF motion platform, flight/race/space cockpits)
- **Birthday parties** (groups, custom scenarios)
- **Vouchery** (gift cards)

### 1.2 Goals (priority order)
1. **Maximize bookings** — every page section drives toward reservation
2. Premium tech product vibe (Apple Vision Pro / Tesla / Stripe / Linear), NOT VR arcade
3. Scroll Cinematic story as the core hero (not a banner)
4. 5-step Booking Wizard replaces the "REZERWUJ" button
5. Centralized pricing — one source of truth (`data/pricing.ts`)

### 1.3 Style
- Dark premium, neon accents (cyan #00d4ff + magenta #ff2d92 from logo)
- Glassmorphism (subtle: background blur, 5% border)
- Strong typography, lots of whitespace
- Smooth animations, cinematic
- Mobile-first responsive

---

## 2. Existing assets (in workspace)

### 2.1 Landing page (`virtualcity-site/`)
- Vanilla HTML/CSS/JS (no build step)
- Lenis smooth scroll + canvas frame-sequence scrub
- **Status:** 8/8 keyframes generated, logo refined, but **NOT YET DEPLOYED**

```
virtualcity-site/
├── index.html             (24KB — full page)
├── css/styles.css         (23KB — premium dark theme)
├── js/
│   ├── main.js            (10KB — booking wizard 5-step + Lenis + confetti)
│   └── scroll-cinematic.js (6KB — 8-scene frame scrub engine)
├── data/
│   ├── pricing.ts         (7 experiences × 3 durations × 5 group sizes)
│   ├── reviews.ts         (6 mock reviews, 4.9/247 Google rating)
│   ├── faq.ts             (14 questions, 5 categories)
│   └── providers.ts       (booking + payment mocks)
├── images/
│   ├── logo-refined.png   (Nano Banana Pro output)
│   └── keyframes/         (8 scenes, 16:9, 2K)
├── scripts/
│   ├── gen-keyframes.sh   (working)
│   └── gen-videos.sh      (HAS JSON BUG — see §4.2)
└── frames/                (extracted video frames go here)
```

### 2.2 Brief source
`/data/.openclaw/workspace/virtualcity/BRIEF.md` — original full spec from 2026-06-15.

### 2.3 Logo
`/data/.openclaw/workspace/virtualcity_keyframe_1920x1080.png` — Telegram upload, refined via Nano Banana Pro.

### 2.4 Other variants in workspace
- `virtualcity-fusion/` — Fusion Router experiment
- `virtualcity-fusion-v2/` — second iteration
- `virtualcity_tokemoji_video/` — cross-promo experiment
- `virtualcity_easter_video/` + `easter_jingle.wav` — Easter 2026 campaign
- 4 keyframe versions: `_1920x1080`, `_1080x1920`, `_1080x1920_v2`, `_1080x1920_v3`

### 2.5 Viral social media clips (TikTok/Reels)
- `virtualcity/babcia_cs.mp4` — first viral hook (Polish babcia vs CS2, Kling 3.0, 3s, 9:16, 1080×1920)
- Plan: ongoing series, AI slop hooks
  - Babcia rage-quit i dzwoni do "Józek z IT"
  - Dziadek wchodzi z laską
  - Babcia vs Józek co kradnie parówki
  - Babcia z wnuczkiem przez Discord

---

## 3. Pricing engine spec

```ts
// data/pricing.ts shape
interface PricingInput {
  experience: 'vr' | 'simracing' | 'symulator-pro' | 'birthday' | 'voucher';
  duration: 30 | 60 | 120; // minutes
  groupSize: 1 | 2 | 4 | 6 | 8;
}

interface PricingResult {
  basePrice: number;     // PLN
  groupDiscount: number; // %
  durationDiscount: number; // %
  finalPrice: number;    // PLN
  perPerson: number;     // PLN
}
```

Discount rules:
- Group: 2 ppl = 5%, 4 = 10%, 6 = 15%, 8 = 20%
- Duration: 30min = 0%, 60min = 5%, 120min = 12%

Full table in `data/pricing.ts` (7 experiences × 3 durations × 5 group sizes).

---

## 4. Scroll-cinematic pipeline

### 4.1 Status
- ✅ 8 keyframes generated (`images/keyframes/scene_N.png`)
- ✅ HTML/CSS/JS scaffold done
- ❌ Video generation for 7 scenes (only logo animated, scene 1 static fallback works)
- ❌ Frame extraction from videos
- ❌ Final ffmpeg assembly
- ❌ Vercel deploy

### 4.2 Known issues
- **Seedance 2.0 NSFW overcautious** — even "young man and woman in living room" gets flagged. 15+ min per clip, false positives common.
- **Seedance 2.0 slow** — 720p takes 10-20 min per clip (not 3-5 as expected).
- **`scripts/gen-videos.sh` has JSON parse bug** — only `s2` went through, rest killed.
- **fuser not on PATH** — install: `apt-get install -y fuse` (not yet done in container).

### 4.3 Recommended recovery plan
1. Use Kling 3.0 (already proven for babcia_cs.mp4) instead of Seedance 2.0
2. Fix `gen-videos.sh` JSON parsing (track each job's UUID, not raw stdout)
3. Run videos in detached background with `--wait-timeout 30m`
4. Have a **static keyframe + CSS animation fallback** for each scene in case video fails
5. Extract frames: `extract-frames.sh <video.mp4> <out_dir> 180`
6. Compress: `compress-frames.sh <out_dir> 1600 88`
7. Deploy to Vercel via `tokemoji` GitHub account (project not yet created)

### 4.4 Higgsfield CLI commands
```bash
# Logo video
higgsfield generate create seedance_2_0 \
  --prompt "..." --start-image logo-refined.png \
  --duration 5 --aspect_ratio 16:9 --wait

# Scene video (after fixing NSFW prompts)
higgsfield generate create kling3_0 \
  --mode pro --duration 3 --aspect_ratio 16:9 \
  --sound off --prompt "..." --wait
```

---

## 5. Booking Wizard (5 steps)

1. **Experience** — radio buttons for VR / Sim Racing / Symulator PRO / Birthday / Voucher
2. **Duration + Group size** — sliders with live pricing preview
3. **Date + Time slot** — calendar + available slots (mock provider)
4. **Personal info** — name, email, phone, special requests
5. **Payment** — mock intent, confirmation screen with confetti 🎉

Located in `js/main.js` (~10KB).

---

## 6. Deployment

**Target:** Vercel, account `tokemoji`, project `virtualcity-site` (not yet created).

```bash
# Steps
1. Create Vercel project via API:
   POST https://api.vercel.com/v10/projects
   {"name": "virtualcity-site", "gitRepository": {"type": "github", "repo": "tokemoji/virtualcity-site"}}
2. Push `virtualcity-site/` to GitHub `tokemoji/virtualcity-site`
3. Vercel auto-deploys on push
4. Configure custom domain `virtualcity.pl` via Vercel dashboard
```

**Auth note:** Vercel token is in `auth-profiles.json` as `vercel:default`. GitHub token (new) is in same file as `github:default` and in `tokemoji/.secrets/github_pat.txt`. Both need `repo` (GitHub) and full project access (Vercel).

---

## 7. Open items

| Item | Status | Action |
|---|---|---|
| 7/8 scene videos | blocked (Seedance NSFW) | Switch to Kling 3.0 |
| Vercel deploy | not started | After video pipeline works |
| Custom domain `virtualcity.pl` | DNS not pointed | Configure in Hostinger + Vercel |
| Pricing: confirm with owner | TBD | Verify with Piotrek |
| Reviews: 6 mock → real | TBD | Google Places API or manual import |
| Booking provider: real integration | mock only | Decide (Calendly? Custom? BaseLinker already used for Allegro) |

---

## 8. Related

- `nano-banana-workflows` — image generation rules (VirtualCity section §2.4)
- `PROJECTS_AUDIT.md` (workspace) — wider project overview
- Memory: `memory/2026-06-16.md` — full session log of the build

## 9. Brand spec at-a-glance

| | |
|---|---|
| **Domain** | virtualcity.pl |
| **Location** | Wrocław, Poland |
| **Audience** | Polish, ages 14-40, premium |
| **Tone** | Premium tech, NOT arcade |
| **Colors** | bg #0a0a0a · cyan #00d4ff · magenta #ff2d92 |
| **Typography** | Inter / SF Pro Display vibe |
| **Hero format** | Scroll Cinematic (8 scenes) |
| **CTA** | 5-step Booking Wizard |
| **Social** | TikTok / Reels (9:16 viral hooks) |