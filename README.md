<div align="center">

# FragMance

**Scan any bottle. Discover its DNA. Build your wardrobe. Log your scent every day.**

The mobile-native fragrance companion for people who take their scent seriously.

[**Download on the App Store**](https://apps.apple.com/app/id6775969323) · [fragmance.app](https://fragmance.app)

![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue?style=flat-square&logo=typescript)
![Expo](https://img.shields.io/badge/Expo-React%20Native-black?style=flat-square&logo=expo)
![Node.js](https://img.shields.io/badge/Node.js-20-green?style=flat-square&logo=nodedotjs)
![Prisma](https://img.shields.io/badge/Prisma-PostgreSQL-2D3748?style=flat-square&logo=prisma)
![Tests](https://img.shields.io/badge/tests-468%20passing-brightgreen?style=flat-square)

</div>

---

<div align="center">
<table>
  <tr>
    <td><img src="assets/01_login.png" alt="Login" width="160"/></td>
    <td><img src="assets/02_feed.png" alt="Social feed" width="160"/></td>
    <td><img src="assets/03_explore.png" alt="Explore" width="160"/></td>
    <td><img src="assets/04_fragrance_detail.png" alt="Fragrance detail with notes pyramid" width="160"/></td>
    <td><img src="assets/05_wardrobe.png" alt="Digital wardrobe" width="160"/></td>
  </tr>
</table>
</div>

## What is FragMance?

Most fragrance tools are slow, cluttered, and desktop-first. FragMance is built around a single habit loop: pick up a bottle, scan it, and know everything about it in seconds — then log it as your **Scent of the Day** and watch your fragrance personality take shape.

- 🔍 **Barcode-first scanner** — point the camera at any bottle; a multi-stage matching pipeline (direct barcode → external product APIs → typo-tolerant fuzzy search) means you never hit a dead end
- 🧴 **Digital wardrobe** — ~70,000 fragrances with full note pyramids (top · heart · base), organized as Have, Want, Had, or Sample
- 📅 **Scent of the Day** — 3-tap daily logging with streaks, occasion tags, and weather context
- 🤝 **Social layer** — follow friends, hype and comment on their SOTDs, climb the leaderboard
- ✨ **Smart suggestions** — recommendations weighted by the notes you actually wear, aware of brand tiers so niche lovers see niche picks (and budget alternatives stay in their own clearly labeled rail)
- 📊 **Personal stats** — streaks, weekly activity, most-worn fragrances, and a shareable weekly **"Your Scent Week"** recap
- ⏱️ **Performance journal** — track longevity and projection per fragrance, privately

## How it's built

```mermaid
graph TB
    subgraph Mobile["Mobile App — React Native · Expo · Expo Router"]
        Screens["Feed · Wardrobe · SOTD · Scanner · Explore · Stats"]
    end

    subgraph Backend["API — Node.js 20 · Express · TypeScript strict"]
        Routes["REST modules · JWT auth · rate limiting"]
        Prisma["Prisma ORM"]
        Cron["Timezone-aware push scheduler"]
    end

    subgraph Infra["Infrastructure"]
        DB[("PostgreSQL (Supabase)\n~70k fragrances · pg_trgm fuzzy search")]
        Auth["Supabase Auth"]
        Push["Expo Push"]
        PH["PostHog analytics"]
    end

    Mobile -->|"REST · Bearer JWT"| Backend
    Backend --> DB
    Backend --> Auth
    Cron --> Push
    Backend --> PH
```

| Layer | Technology |
|---|---|
| Mobile | React Native · Expo · Expo Router (file-based) · EAS Build |
| Backend | Node.js 20 · Express · TypeScript (strict mode) |
| Data | PostgreSQL (Supabase) · Prisma ORM · Redis caching |
| Search | pg_trgm trigram matching · accent- and typo-tolerant |
| Notifications | Expo Push · per-user local-time scheduling (IANA timezones) |
| Analytics | PostHog (server-side relay) · Sentry |
| Testing | Jest · Supertest · React Native Testing Library — 468 tests |

### Engineering highlights

- **Timezone-aware engagement** — daily reminders arrive at 8 PM in *each user's* local time, not one global UTC batch; weekly recaps land Sunday evening local time
- **Multi-stage scan pipeline** with community correction voting: user-voted overrides → direct barcode → external API fallback → trigram fuzzy match, with confidence surfaced to the UI
- **Brand-tier-aware recommendations** — IDF-weighted note overlap crossed with a curated niche/designer/mass tier affinity matrix, so suggestions respect taste and budget context
- **Quality gates in CI** — strict TypeScript, 468 tests across backend and mobile, and a schema-drift check that keeps Prisma migrations and the database init script provably in sync
- **Privacy-first** — wardrobe privacy controls, full data export, cascade deletion (GDPR), and moderation tooling (reporting, blocking) built in from v1

## Status

Live on the [App Store](https://apps.apple.com/app/id6775969323). Actively developed — recent releases added accessibility polish, smarter suggestions, social push notifications, and the shareable weekly recap.

The application source is private. This repository is the public showcase.

## Contact

Built by **Kemal Baran Dursun** · [fragmance.app](https://fragmance.app) · [support](https://fragmance.app/support)

<sub>© 2026 Kemal Baran Dursun. All rights reserved. Screenshots and branding may not be reused without permission.</sub>
