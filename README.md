# Inshorts — Product Teardown
**Team:** Inshorts – News in 60 Words

A product teardown identifying why Inshorts struggles with user stickiness, and a proposed solution set (personalization engine, localized news, habit streaks) prioritized via RICE.

---

## 1. Problem Statement

> Inshorts does its job, but is not sticky. Users consume but don't connect. Inshorts notifies but doesn't recall users back. It lacks a cohesive, user-first engagement approach.

### What is going on?

| Signal | Detail |
|---|---|
| **Flat growth, negative revenue** | FY24 operating revenue nearly flat at ₹181.4 Cr vs ₹180.9 Cr (FY23) — just 0.28% growth. FY23 losses were ₹309 Cr. |
| **User churn** | Monthly downloads dropped 35% (Sep–Nov 2023), recovered +18% in Feb 2024, but averaged only ~310K downloads/month in early 2024 — 4x behind Dailyhunt's 1.3M/month. |
| **Complaints & reviews** | Persistent complaints about content relevance/filtering — users get unwanted entertainment/celebrity news; categorization and relevancy filters aren't working for most users. |

### What might have gone wrong?

| Root cause | Symptom | Downstream effect |
|---|---|---|
| Weak Personalisation Engine | Unadaptive content | Poor content & user connect |
| UI/UX Disjoints | Intrusive advertisements | Broken scrolling flow |
| No Habit Mechanisms | Notification dump | Low interest & repeated usage |

---

## 2. Competitive Landscape

| | **Inshorts** | **Dailyhunt** | **Google News** |
|---|---|---|---|
| **Use Cases** | 60-word summaries, curated breaking news, personalized notifications | Aggregated news in 14+ Indian languages, short videos (Josh), regional updates | Aggregated news from 20,000+ publishers, personalized feeds, Discover & Search integration |
| **Target Audience** | Young professionals, college students, urban mobile users | Tier 2 & 3 Indian users wanting regional-language news | Global users, info-seekers, Android/Chrome/Search power users |
| **Pricing** | Free; native ads + brand content | Free; ads + partnerships; premium publisher content | Free; monetization mainly benefits publishers via Google Ads |
| **USP** | Crisp 60-word summaries, saves time, minimalistic speed-focused design | Deep regional content, multilingual, video + listen features | Powerful AI personalization, source control, cross-product integration |
| **Cons** | No depth/context, no social layer, not hyper-personalized, no ecosystem play | Variable content quality, ad-heavy, thin engagement, trust/moderation issues | Reduces publisher traffic (AI Overviews), lower deep-content engagement, limited control for small publishers |

---

## 3. User Research & Insights

### Core Audience Profile
- **Age:** 18–35 years (60% of users under 35)
- **Gender:** Male 73.26% : Female 26.74%
- **Geography:** Majority urban/semi-urban; 90% India-based
- **Tech profile:** Tech-savvy, new readers, prefer digital over traditional media
- **Platform:** 85% Android vs iOS
- **Segment split:** Working Professionals 41% · Students/Aspirants 34% · Retired/Elder 8% · Others 7%
- **Usage:** ~80 stories consumed/day, ~10 minutes/day in-app

### Personas

**Rahul Sharma, 28M — Software Engineer, Bangalore**
- *Needs:* Stay current; quick access to business/tech news relevant to career
- *Pain points:* Time crunch, complex/formal newspaper language, 1–2 hrs/day stuck in traffic
- *JTBD:* "When I'm commuting in heavy traffic, I want to quickly catch up on important news so I can stay informed and make better professional decisions without wasting time."

**Priya Gupta, 22F — UPSC Aspirant, Lucknow**
- *Needs:* Affordable current-affairs resources for exams; consistent daily news habit
- *Pain points:* Information overload; balancing exam prep with staying updated
- *JTBD:* "When I'm preparing for competitive exams, I want current affairs in a structured, digestible format so I can score well in GK sections and clear the exam."

### TAM Estimation

| Step | Calculation | Result |
|---|---|---|
| Population with smartphones | 1,450M × 70% | 1,015M |
| Internet users (18–35) | 1,015M × 90% | 913M |
| Urban & semi-urban target group | 913M × 60% | 548M |
| Prefer digital news apps | 548M × 75% | **411M** |
| Target % market capture | 411M × 40% | 165M |

---

## 4. KPI Tree — What Metrics to Target?

```
Revenue (Inshorts)
├── Number of Ad Impressions
│   ├── No. of Stories Played
│   │   ├── Avg Stories per Session ✅
│   │   ├── No. of Sessions per Viewer
│   │   └── No. of Viewers
│   │       ├── No. of Visitors
│   │       ├── (1 − Bounce Rate)
│   │       └── CTR (notif/story) ✅
│   └── Ads per Story (typically 1 ad per 5 stories)
└── Cost per Impression
```

- **The real problem:** Lack of user engagement; churn remains high due to poor personalization, relevance, and lack of habit-building or meaningful connection.
- **Why solve it:**
  - *Users* → more relevant, less intrusive ads, better UX
  - *Advertisers* → access to targeted users
  - *Media partners* → higher revenue per article via view-based payouts
  - *Business* → improved profitability, unit economics, lower acquisition/retention spend
  - Value chain: *richer content & UX → higher engagement → increased ad spend → advertiser spend → better creator payouts*
- **Why solve it now:**
  - Digital ad market hitting ₹50,000+ Cr
  - Meta/Google already capture 85–90% of the market
  - User engagement already peaks at 80 stories/day, 5+ min sessions — a base to build on
  - $12–19B category opportunity by 2030

---

## 5. Proposed Solutions

### A. New Personalization Engine
A system that shows users news based on what they actually like and dislike.
- User selects up to 5 "Interested" and up to 5 "Not Interested" categories.

**Rendering logic:**
1. **Selection** — user picks ≤5 interested / ≤5 not-interested categories
2. **Activation** — content pool created from all available news articles
3. **Filtering** — remove "not interested" → prioritize "interested" (70–80%) → add "neutral" categories (20–30%)
4. **Ranking** — by content freshness, popularity, reading history, engagement score
5. **Rendering & Feedback Loop** — thumbs up/down feed real-time adjustments back into the model

### B. Localised News & Adverts
A "Local" feed tab curating verified, short updates on community events, politics, culture, and local developments via partnerships with local newspapers/publishers.
- **Hyper-local relevance:** news from the user's own city/region
- **Community engagement:** deeper ties with local publishers
- **New revenue stream:** geo-targeted local ads for small businesses
- **Win-win model:** users get relevant updates, publishers get visibility, local businesses reach a trusted audience

### C. Habit Streaks
- Daily app engagement tracked automatically via a streak counter
- Visual streak indicator (flame icon) always visible
- Gentle nudge notifications when a streak is about to break
- Interactive quizzes based on news read, to reinforce engagement (e.g., "Who is the current CM of Karnataka?")

---

## 6. Prioritization — The RICE Way

**Formula:** `RICE Score = (Reach × Impact × Confidence) ÷ Effort`

| Idea | Reach | Impact | Confidence | Effort | RICE Score |
|---|---|---|---|---|---|
| **New Personalisation Engine** | 8 (affects 100% of active users) | 8 (major boost to engagement/retention/relevance) | 7 (proven across other apps) | 9 (needs ML models + content tagging) | **49.77** |
| **Localised News & Adverts** | 6 (niche, mostly Tier 2/3) | 6 (local ad revenue, better relevance) | 5 (depends on local publisher partnerships) | 4 (reuses national news infra) | **45** |
| **Habit Streaks** | 7 (subset adopts, but reaches all users) | 6 (improves retention & habit formation) | 8 (proven in Duolingo, Snapchat) | 5 (frontend counters, widgets, notifications) | **67.2** ⭐ |

**→ Habit Streaks scores highest** (cheapest to build, proven mechanic, decent reach/impact) — a strong candidate for a fast first win, while the Personalization Engine is the highest-impact but highest-effort long-term bet.

---

## 7. Metrics & GTM Framework

### Metrics

| Tier | Metric |
|---|---|
| **North Star** | Avg Stories per Session per User |
| **Primary** | User Stickiness (DAU/MAU) · Acquisition (bounce rate, notification CTR) · Activation (avg home page time, scrolls/story) · Retention (% using personalization after 3 months, NPS, avg daily streak, D7/D30 retention) · Referral (shares/user/month) · Revenue (ad revenue/month, CPA, CTR) |
| **Secondary** | Churn Rate (% uninstalling within 30 days) · Ad Engagement Rate · Crash Rate |

### GTM — Segment-Channel Fit

| Segment | Acquisition Channels | Engagement & Retention |
|---|---|---|
| **Young Professionals** | LinkedIn ads, news podcasts, push campaigns | Personalized feed, time-saving daily wrap |
| **Students & Aspirants** | Instagram Reels, YouTube EDU collabs, campus ambassador programs, Telegram/WhatsApp study groups | Habit streaks, peer leaderboards, article-based quizzes |
| **Tier 2 & 3 City Users** | WhatsApp forwards, local publisher partnerships, regional-language ads | Localised news & adverts, local-language push alerts |
| **News Enthusiasts / General Readers** | SEO, cross-app promotions | Personalized feed, habit streak, leaderboards |

---

## 8. Additional Roadmap Notes (from team call)

**Major product-level changes**
1. **Personalisation Engine Revamp (short-term):** top-5 interested + top-5 not-interested; neutral categories rendered in lower quantity than "interested."
2. **Localised News Rendering (short-term)**
3. **Habit/streaks** — open item for further scoping
4. **Creator Shorts (potential Pro feature):** founders/journalists/professors post 60-word "wisdom" posts; users can like, subscribe, share, and rate.

**Cosmetic changes (UI/UX)**
- iOS search results already show top-3 Play Store/iOS results — keep as is.
- No welcome screen on iOS currently — proposed: tagline welcome screen → language selection → app populates news accordingly.
- "What's New" screen: reword "Continue reading" to just "Continue" — avoids implying an interrupted session while still nudging continued use.

**Other UX fixes flagged**
- "Insights by Inshort" feels disruptive when disconnected from surrounding news topics — should render contextually with related stories, not abruptly.
- **Ad placement:** high redirection rates hurt stickiness — avoid full-page ads between two consecutive Inshorts; embed ad links in bottom banners instead of duplicating navigation.
- **Packet behaviour:** clusters of Inshorts only allow right-to-left swipe, not the reverse — needs a fix so backward navigation isn't an "irrelevant" bottom swipe.
- **Video embedding:** inconsistent — some shorts embed YouTube natively, others redirect to third-party sites (e.g., X), hurting UX. Standardize to in-app embedding.
- Thumbs up/down should be available depending on the Inshort being rendered.
- Move "Topics" up to the search screen (highly relevant to search intent).
- Remove profile section bio; fix poorly designed Bookmarks section.
- Rename "Good News" (too subjective) to **"Positive Vibes."**
- Group notifications into "packets" to pull users back into the app more effectively.

---

## Summary

Inshorts' core issue is **engagement depth, not reach** — users consume snippets but don't form a habit loop or feel personally connected to the content. The proposed fix set attacks this from three angles: **smarter content (personalization engine)**, **local relevance (localized news/ads)**, and **behavioral hooks (habit streaks)** — sequenced by RICE score, with Habit Streaks as the fastest, highest-ROI first move and the Personalization Engine as the larger, foundational long-term investment.
