# Nivesify — Daily Viral Content Generator

Daily short-form video (Reel/Short/TikTok) production pipeline for [nivesify.com](https://nivesify.com).

## Daily Workflow

Each day, ask the AI to generate a new video by referencing this README. Example prompt:

> Generate Day X video for Nivesify using the README workflow.

### What Gets Generated

A folder named with the date (e.g. `2026-05-05/`) containing:

| File | Purpose |
|------|---------|
| `script.txt` | Hinglish TTS script in Devanagari — only words to be spoken, nothing else |
| `index.html` | Click-advanced interactive UI for screen recording (9:16, dark mode) |
| `logo.png` | Brand logo (copied from root, already present) |

### Daily Topic Rotation

Cycle through these themes so content stays fresh:

1. **Feature Deep-Dive** — One tool explained in detail (Health Check, MF World, FIRE Calc, etc.)
2. **Problem → Solution** — Common Indian investor pain point → how Nivesify solves it
3. **Myth Buster** — Financial misconception → Nivesify truth (FD vs MF, NAV myth, timing myth)
4. **Number Shock** — Visual data story (SIP compounding, inflation impact, real XIRR vs published)
5. **Comparison** — Nivesify vs typical apps, Direct vs Regular plans, Active vs Index
6. **Walkthrough** — Step-by-step of one flow (upload CAS → get signals, set a goal → see plan)
7. **Social Proof Angle** — "25+ free tools, 0 ads" positioning, India-first messaging

---

## Script Rules

1. **Language**: Hinglish (Indian millennial/Gen Z tone) written entirely in Devanagari script
2. **TTS-optimized**: Only include words that will be spoken — no beat labels, no stage directions, no brackets
3. **Phonetic correctness**:
   - Use nuqta (़) where it changes the sound: फ़ (not फ for English F sounds), ज़ (not ज for Z), ज़्या (not ज्या)
   - Write acronyms as single units: `एमएफ़` not `एम. एफ़.`, `एसआईपी` not `एस. आई. पी.`
   - Use spoken forms: `कैस` for CAS (rhymes with "case"), `एक्सआईआरआर` for XIRR
   - Use em-dash (—) for pauses, not ellipses (...) which cause TTS to over-pause
   - Use commas for natural breath breaks, full stops for beat endings
4. **Beat-synced**: 8-9 beats per video, each beat = one click on the UI
5. **Duration**: ~60 seconds when spoken at natural pace

---

## UI Rules

### Format
- **Single HTML file** with inline CSS/JS, no external dependencies except Google Fonts
- **9:16 aspect ratio**: max-width 420px, full viewport height
- **Dark theme**: Background `#0a0e1a`, cards `#1a2236`, accent `#38bdf8`
- **Cursor hidden**: `cursor: none` on the container — no hand cursor during screen recording

### Logo Usage
- Logo is `logo.png` (white background, contains the name "Nivesify" already)
- Display in a **rounded white pill** container (border-radius: 8-14px on the image, white bg padding)
- Do NOT write "Nivesify" text next to the logo — it's already in the logo
- Use sparingly: intro beat + CTA beat only. Don't over-burden.
- Logo image itself has square corners — always add `border-radius: 8px` on the `<img>`

### Interaction
- **Click-to-advance**: Entire screen is a click trigger. Each click = next beat.
- **No on-screen labels**: No "Click to advance", "Next", "Tap", no navigation UI
- **All on-screen text in English** — clean, minimal, not flashy
- **Subtle click ripple** on tap for visual feedback (since cursor is hidden)

### Animation — CRITICAL IMPROVEMENT AREA

This is the #1 area that needs significant upgrade from current state:

**What's wrong with the current UI:**
- Elements appear but feel static — they pop in and then sit there
- Not enough happening per beat — a card slides in and nothing else moves
- No relationship between the voice and the visuals — they feel disconnected
- Too much dead space and stillness between beats

**What the UI MUST do going forward:**

1. **Every spoken word should have a visual reaction**
   - If the script says "47.3 lakh" → the number must count up from 0 at that exact moment
   - If the script says "HOLD, REVIEW, EXIT" → each badge must fly in one at a time with a delay between them
   - If the script says "14 saal" → the 14 must animate in with emphasis (scale bounce + glow flash)

2. **Multi-layered animation per beat** — never just one thing moving
   - A card slides in from the left WHILE its icon bounces in from above WHILE the background pulses
   - Numbers count up WHILE a progress bar fills WHILE a label fades in
   - At minimum 3-4 simultaneous animated elements per beat

3. **Continuous motion** — nothing should ever feel frozen
   - Floating particles in background (already present, keep)
   - Subtle breathing/pulsing on key elements (glow oscillation, scale micro-breathe)
   - Shimmer effects on data cards (a light streak that sweeps across)
   - Em-dash or highlight flash when key words are spoken

4. **Kinetic typography for emphasis words**
   - Key phrases should scale up momentarily then settle (e.g., "FREE" grows 1.3x then back)
   - Strikethrough text should animate the line drawing across
   - Gradient text should have a slow color shift animation

5. **Micro-animations on data elements**
   - Progress bars: ease-out bounce at the end (slight overshoot then settle)
   - Numbers: count-up with a brief overshoot (e.g., 47.3 → 48 → settle at 47.3)
   - Badges: pop in with a shake/wobble after landing
   - Charts: segments fill sequentially, not all at once

6. **Beat transitions** — not just fade-in
   - Current beat should slide/fade OUT before new beat enters
   - Use different entrance directions per beat (left, right, bottom, scale-up, blur-reveal)
   - Add a brief flash/pulse on the background color during transition

7. **Sound-sync visual cues** (even without actual audio)
   - A subtle screen-edge glow that flashes on each click (like a camera flash)
   - The active section label should have a typing/reveal effect
   - Key data points should have a "highlight scan" — a bright line that sweeps across them

### CSS Animation Reference

Use these cubic-bezier curves for bouncy/pop effects:
```css
/* Standard bounce */
animation: fadeIn 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) both;

/* Heavy overshoot (for emphasis elements) */
animation: popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) both;

/* Smooth reveal (for cards) */
animation: scaleReveal 0.7s cubic-bezier(0.34, 1.56, 0.64, 1) both;

/* Settle with wobble (for badges, numbers) */
animation: wobbleSettle 0.8s cubic-bezier(0.34, 1.56, 0.64, 1) both;
```

### Key Animations to Implement

```css
@keyframes popIn {
  0% { opacity: 0; transform: scale(0.3); }
  70% { transform: scale(1.1); }
  85% { transform: scale(0.95); }
  100% { opacity: 1; transform: scale(1); }
}

@keyframes slideInBounce {
  0% { opacity: 0; transform: translateX(-80px) scale(0.9); }
  70% { opacity: 1; transform: translateX(8px) scale(1.02); }
  100% { transform: translateX(0) scale(1); }
}

@keyframes countFlash {
  0% { text-shadow: 0 0 0 transparent; }
  50% { text-shadow: 0 0 30px currentColor; }
  100% { text-shadow: 0 0 8px currentColor; }
}

@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

@keyframes breatheGlow {
  0%, 100% { box-shadow: 0 0 10px var(--accent-g); }
  50% { box-shadow: 0 0 30px var(--accent-g), 0 0 60px var(--accent-g); }
}

@keyframes edgeFlash {
  0% { box-shadow: inset 0 0 0 0 rgba(56,189,248,0); }
  30% { box-shadow: inset 0 0 80px 0 rgba(56,189,248,0.08); }
  100% { box-shadow: inset 0 0 0 0 rgba(56,189,248,0); }
}
```

---

## Nivesify Feature Reference

For script/UI content, draw from these features:

| Feature | URL Path | What It Does |
|---------|----------|-------------|
| Money Dashboard | `/dashboard` | Net worth tracker — all assets in one view |
| Health Check | `/mutual-fund-health-check/dashboard` | Upload CAS → true XIRR + Hold/Review/Exit signals |
| My Portfolio | `/mutual-fund-health-check/portfolio` | All your fund holdings in one place |
| Transactions | `/mutual-fund-health-check/transactions` | Transaction history from CAS |
| Smart Fund Finder | `/mutual-fund-match` | Goal-based fund matching |
| Active Funds | `/active-funds` | Alpha-screened active fund explorer |
| Index Funds | `/index-funds` | Low-cost index fund comparator |
| Quick Picks | `/find-my-fund-quick-picks` | Curated fund recommendations |
| Lifetime Plan | `/find-my-fund-lifetime-plan` | Multi-goal lifetime fund plan |
| MF Industry Analysis | `/mutual-fund-analysis` | Industry-wide MF data |
| Calculators | `/dashboard/calculators` | SIP, lumpsum, FIRE, retirement, SWP, goal planners |
| Why MF | `/why-mutual-fund` | Complete guide to mutual funds |

**Key brand points**: Free forever, no ads, no commission, India-specific, SEBI-aware, "Thoughtful Money, Better Life"

---

## Quality Checklist

Before accepting a daily output, verify:

- [ ] Script has only TTS words, no labels or stage directions
- [ ] Script uses correct nuqtas (फ़, ज़, ज़्या) and spoken acronym forms (एमएफ़, कैस, एसआईपी)
- [ ] Script pauses use em-dash (—) not ellipses (...)
- [ ] Logo appears only in intro + CTA beats, no duplicate "Nivesify" text next to it
- [ ] Logo image has border-radius applied
- [ ] Cursor is hidden (`cursor: none`)
- [ ] No on-screen navigation labels
- [ ] At least 3-4 simultaneous animations per beat
- [ ] Numbers animate with count-up effect
- [ ] Progress bars fill with bounce easing
- [ ] Badges pop in with wobble/settle
- [ ] Background has continuous subtle motion (particles, glow)
- [ ] Beat transitions have exit animation, not just appear/disappear
- [ ] Edge flash or glow pulse on each click
- [ ] All on-screen text is English
- [ ] 9:16 format (max-width 420px)
