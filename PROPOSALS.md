# Hevy — Free Tools as Acquisition Channels
### Proposal deck · June 2026

## Why this works

Free web tools are evergreen acquisition assets: they rank for high-intent search queries, get shared organically, cost nothing per visit after launch, and convert because the visitor is *already mid-fitness-journey* when they land. Fitbod's Strength Tester is the proof: a 30-second interaction, a shareable result, and a single CTA into the app.

Hevy has two unfair advantages no calculator site has:

1. **Data.** Hevy's logged-workout dataset can back every tool with *real* percentiles ("based on millions of real workouts logged in Hevy") instead of textbook formulas. That is both a credibility moat and a PR story.
2. **The natural next step is the product.** Every tool ends with "now track it" — and Hevy *is* the tracker. Tool → app is a one-step conversion, not a leap.

Strategy: one **hub page** (`hevyapp.com/tools`) + individual tools, each with its own SEO-optimized URL, shareable result image (branded, like the strength tester card), and consistent liquid-glass design system so they're cheap to ship after the first one.

---

## Tier 1 — Build next (high search volume, high fit, low effort)

### 1. One-Rep Max Calculator
- **Query intent:** "1RM calculator", "one rep max calculator" — among the highest-volume strength searches globally.
- **What:** Weight × reps → 1RM (Brzycki/Epley toggle), plus a full % table (50–95% for programming) and warm-up set suggestions.
- **Hevy edge:** "Save this to a Hevy routine" deep link. The % table is exactly what people screenshot before a session — make it downloadable and branded.
- **Effort:** Days — it's a subset of the Strength Tester we just built.

### 2. Strength Standards (programmatic SEO)
- **Query intent:** "bench press standards", "how much should I squat", "average deadlift for my weight" — strengthlevel.com built its entire traffic empire on this.
- **What:** One generated page per exercise × sex (later × age bracket): tables of Beginner→Elite at every body weight, with an inline mini strength-tester.
- **Hevy edge:** Real Hevy data percentiles per exercise. "Average bench press of 28-year-old males who log in Hevy" is content nobody can copy.
- **Effort:** Medium — one template, hundreds of indexable pages. The biggest long-term SEO play on this list.

### 3. Weight Loss Timeline Calculator ("How long to lose X kg?")
- **Query intent:** "how long to lose 10kg", "how long does it take to lose weight" — massive volume, broader than lifting (top-of-funnel for casual users).
- **What:** Current weight, goal weight, activity, weekly deficit → projected date with an animated timeline chart, milestones, and a healthy-rate guardrail (flag aggressive deficits).
- **Hevy edge:** "People who strength train 3×/week retain muscle while cutting — here's the plan" → app CTA. Shareable "I'll hit my goal on 14 March" card.
- **Effort:** Days.

### 4. Calorie / TDEE & Macro Calculator
- **Query intent:** "TDEE calculator", "macro calculator", "calorie calculator" — evergreen, enormous volume. Fitbod and MacroFactor both fish here.
- **What:** Mifflin-St Jeor BMR → TDEE → goal-adjusted calories and protein/carb/fat split with cut/maintain/bulk toggle.
- **Effort:** Days. Pairs naturally with #3 (cross-link both ways).

---

## Tier 2 — Strong candidates (differentiated or viral, medium effort)

### 5. "Your Gym Year" — Workout Stats Wrapped *(viral, not SEO)*
- Spotify-Wrapped-style shareable recap: total volume lifted ("you lifted 3 blue whales"), favorite exercise, longest streak, PRs. For non-users, a 5-question quiz version; for users, generated from their Hevy data.
- This is a *retention + referral* engine: every December (and a mid-year edition), users flood Instagram with branded cards. Lowest CAC channel there is.

### 6. Plate Loading Calculator
- "What plates do I put on the bar for 137.5 kg?" Visual barbell that fills with color-coded plates, kg/lb, available-plates settings. Tiny build, very high utility, screenshots itself into gym group chats. Great PWA candidate.

### 7. Protein Intake Calculator
- "How much protein do I need" — huge volume, simple build (body weight × goal × training status). Strong content-marketing companion piece ("protein myths" article). Days of work.

### 8. Body Fat % / FFMI Calculator
- Navy-method body fat estimate + FFMI ("how much muscle can I gain naturally"). FFMI especially resonates with the r/fitness crowd that overlaps Hevy's core audience.

### 9. Progressive Overload Planner
- Input current lift + goal ("bench 100 kg by summer") → week-by-week progression plan, exportable as a Hevy routine. Mid-funnel, extremely high conversion intent: the output literally *is* a workout plan that wants a tracker.

---

## Tier 3 — Opportunistic / brand plays

| Tool | Angle |
|---|---|
| **Workout Time ROI** ("what 3 hrs/week buys you") | Shareable motivational infographic; PR/social play |
| **Gym Split Quiz** ("PPL, Upper/Lower or Full Body?") | Quiz format converts well; output = Hevy routine template |
| **Rest Timer web app** | Utility PWA; "get the full tracker" upsell |
| **Exercise Library pages** (how-to + standards + Hevy stats per exercise) | Long-tail SEO; pairs with #2 |
| **Running pace ↔ lifting "engine" converter** | Hybrid-athlete trend (Hyrox audience) |

---

## Prioritization at a glance

| # | Tool | Search volume | Virality | Effort | Hevy data moat |
|---|---|---|---|---|---|
| ✅ | Strength Tester | High | High | done | ★★★ |
| 1 | 1RM Calculator | Very high | Low | XS | ★★ |
| 2 | Strength Standards pages | Very high | Med | M | ★★★ |
| 3 | Weight Loss Timeline | Very high | Med | S | ★ |
| 4 | TDEE / Macros | Very high | Low | S | ★ |
| 5 | Gym Year Wrapped | — | Very high | M | ★★★ |
| 6 | Plate Calculator | Med | High | XS | — |
| 7 | Protein Calculator | High | Low | XS | ★ |
| 8 | Body Fat / FFMI | High | Med | S | ★ |
| 9 | Overload Planner | Med | Med | M | ★★ |

**Recommended sequence:** 1RM Calculator (quick win, reuses this build) → Strength Standards programmatic pages (compounding SEO) → Weight Loss Timeline + TDEE (broaden the funnel) → Gym Year Wrapped for December.

## Measurement

Instrument every tool with the same funnel in Amplitude: `tool_viewed → tool_completed → result_shared / image_downloaded → store_click`. Tag store links with per-tool UTM + App Store campaign tokens so each tool reports its own installs. Result-share images are the K-factor lever — track share rate as the north-star per tool.
