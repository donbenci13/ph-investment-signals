# PH Investment Signals — Cursor IDE Context

> Copy this whole file into Cursor IDE's context or docs folder so the AI has full project context.

## Project Overview

A curated intelligence platform for Philippine LGU (Local Government Unit) announcements. Built for foreign investors, site selection consultants, and real estate buyers who need to know what's happening in Philippine provinces.

**Site-first, email as notification.** The website is the product. Email drives traffic to it.

## Target Audience

1. **Foreign Investors** — Japanese, Korean, US, European companies scouting manufacturing and BPO locations
2. **Site Selection Consultants** — IBEX, Colliers, JLL, Leechiu advising companies on where to set up
3. **Foreign Real Estate Buyers** — Due diligence for property investments in the Philippines
4. **NGOs & Development Orgs** — USAID, ADB, World Bank tracking LGU priorities

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14+ (App Router) |
| Styling | Tailwind CSS |
| Animations | Framer Motion (timeline) |
| Database | PostgreSQL (Supabase or RDS) |
| ORM | Prisma |
| Auth | NextAuth.js |
| Hosting | AWS Amplify |
| Email | Amazon SES |
| Scheduler | AWS EventBridge |
| Scraper | AWS Lambda (Python or Node) |

## Route Structure

### Public Routes

| Route | Description |
|-------|-------------|
| `/` | Homepage — latest announcements, featured signals, CTA |
| `/lgu/[slug]` | LGU page — all announcements for that LGU |
| `/region/[slug]` | Region page — all LGUs + announcements in that region |
| `/category/[slug]` | Category page — infrastructure, investment, etc. |
| `/archive` | All past announcements, paginated + filterable |
| `/announcement/[id]` | Single announcement detail page |
| `/about` | About the project |
| `/signup` | Email signup for free weekly digest |

### Member Routes (Auth Required)

| Route | Description |
|-------|-------------|
| `/dashboard` | Main dashboard — timeline, saved LGUs, recent activity |
| `/dashboard/timeline` | Full timeline view with connected stories |
| `/dashboard/lgus` | Manage saved LGUs |
| `/dashboard/alerts` | Saved searches and alert settings |
| `/dashboard/export` | Export reports |

## Design System

**Tone:** Professional, trustworthy, factual — no fluff, no superlatives, no salesy language.

### Colors

```
Primary:   #1B2A4A  (deep navy — trust, stability)
Accent:    #C8963E  (warm gold — premium, not flashy)
BG:        #FFFFFF
Surface:   #F8F9FA
Text:      #1A1A2E  (near-black)
Muted:     #6C757D  (secondary text)
Success:   #2D8B4E  (subscribe/CTA)
```

### Typography

- **Font:** Inter (Google Fonts)
- **Body:** 15-16px, line-height 1.6
- **Headings:** 700 weight, tight letter-spacing

### Layout

- Centered container, max-width 720px for content
- Full-width for dashboard/timeline views
- Clean white space, subtle borders (#E8E8EE)

## Database Schema (Postgres + Prisma)

```prisma
enum Category {
  INVESTMENT
  INFRASTRUCTURE
  BUSINESS_CLIMATE
  REAL_ESTATE
  GOVERNANCE
  TOURISM
  AGRICULTURE
  HEALTH
  EDUCATION
  DISASTER
  GENERAL
}

model LGU {
  id        String   @id @default(cuid())
  slug      String   @unique
  name      String
  url       String
  region    String
  rssUrl    String?
  rssActive Boolean  @default(true)
  createdAt DateTime @default(now())

  announcements Announcement[]
  savedBy       UserSavedLGU[]
}

model Announcement {
  id          String     @id @default(cuid())
  title       String
  url         String     @unique
  summary     String     @db.Text
  context     String?    @db.Text   // "Why this matters" — curator added
  category    Category   @default(GENERAL)
  publishedAt DateTime
  fetchedAt   DateTime   @default(now())
  lguId       String
  lgu         LGU        @relation(fields: [lguId], references: [id])

  connectionsFrom Connection[] @relation("ConnectionFrom")
  connectionsTo   Connection[] @relation("ConnectionTo")

  @@index([lguId])
  @@index([category])
  @@index([publishedAt])
}

model Connection {
  id             String       @id @default(cuid())
  fromId         String
  toId           String
  relationship   String       // "follow_up", "related", "prerequisite"
  description    String?      @db.Text  // e.g. "This road project was funded by the budget approved in Oct 2026"
  createdAt      DateTime     @default(now())

  fromAnnouncement Announcement @relation("ConnectionFrom", fields: [fromId], references: [id])
  toAnnouncement   Announcement @relation("ConnectionTo", fields: [toId], references: [id])
}

model User {
  id             String   @id @default(cuid())
  email          String   @unique
  name           String?
  passwordHash   String?
  image          String?
  emailVerified  DateTime?
  role           String   @default("free")  // "free", "member"

  savedLGUs      UserSavedLGU[]
  savedSearches  SavedSearch[]
}

model UserSavedLGU {
  userId String
  lguId  String
  user   User @relation(fields: [userId], references: [id])
  lgu    LGU  @relation(fields: [lguId], references: [id])

  @@id([userId, lguId])
}

model SavedSearch {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  query     String   @db.Text
  category  Category?
  region    String?
  active    Boolean  @default(true)
  createdAt DateTime @default(now())
}

model Issue {
  id        String   @id @default(cuid())
  weekStart DateTime
  weekEnd   DateTime
  sentAt    DateTime?
  createdAt DateTime @default(now())

  items IssueItem[]
}

model IssueItem {
  id          String
  issueId     String
  announcementId String

  @@id([issueId, announcementId])
}

model Subscriber {
  id        String   @id @default(cuid())
  email     String   @unique
  token     String   @unique  // for unsubscribe
  active    Boolean  @default(true)
  createdAt DateTime @default(now())
}
```

## API Routes

### RSS Scraper (Lambda)

Triggered weekly by EventBridge. Not part of the Next.js app — runs as a standalone Lambda.

```python
# Pseudocode for the Lambda
# 1. Fetch all LGU RSS feeds where rssActive = true
# 2. Parse each feed
# 3. For new announcements (by URL), insert into Announcement table
# 4. Flag duplicates (same URL already exists)
# 5. Return count of new items
```

### Next.js API Routes

| Route | Method | Auth | Description |
|-------|--------|------|-------------|
| `/api/announcements` | GET | No | List announcements (paginated, filtered by LGU/region/category) |
| `/api/announcements/[id]` | GET | No | Single announcement with connections |
| `/api/lgus` | GET | No | List all LGUs |
| `/api/lgus/[slug]` | GET | No | LGU detail with announcements |
| `/api/regions` | GET | No | List all regions |
| `/api/dashboard/timeline` | GET | Yes | Timeline view for member |
| `/api/dashboard/saved-lgus` | GET/POST/DELETE | Yes | Manage saved LGUs |
| `/api/subscribers` | POST | No | Subscribe to free digest |
| `/api/subscribers/unsubscribe` | GET | No | Unsubscribe (token-based) |

## Data Sources — RSS Feeds

28 verified RSS feeds from 50+ LGUs. These are the ones confirmed working:

| LGU | RSS URL | Region |
|-----|---------|--------|
| Quezon City | https://quezoncity.gov.ph/rss | NCR |
| Manila | https://manila.ph/rss | NCR |
| San Juan | https://sanjuan.ph/rss.xml | NCR |
| Mandaluyong | https://mandaluyong.gov.ph/rss | NCR |
| Pasay | https://pasay.gov.ph/rss | NCR |
| Cavite | https://cavite.gov.ph/rss | CALABARZON |
| Bacoor | https://bacoor.gov.ph/rss | CALABARZON |
| Bulacan | https://bulacan.gov.ph/rss | Central Luzon |
| Aurora | https://aurora.ph/rss | CALABARZON |
| Bataan | https://bataan.gov.ph/rss | Central Luzon |
| Pangasinan | https://pangasinan.gov.ph/rss | Central Luzon |
| Nueva Vizcaya | https://nuevavizcaya.gov.ph/rss | Cagayan Valley |
| Bacolod | https://bacolodcity.gov.ph/rss | Western Visayas |
| Iloilo City | https://iloilocity.gov.ph/rss | Western Visayas |
| Iloilo | https://iloilo.gov.ph/rss.xml | Western Visayas |
| Guimaras | https://guimaras.gov.ph/rss | Western Visayas |
| Sorsogon | https://sorsogon.gov.ph/rss | Western Visayas |
| Bohol | https://bohol.gov.ph/rss | Central Visayas |
| Tacloban | https://tacloban.gov.ph/rss | Eastern Visayas |
| Biliran | https://biliran.gov.ph/rss | Eastern Visayas |
| Davao City | https://davaocity.gov.ph/rss | Davao |
| Davao del Sur | https://davaodelsur.gov.ph/rss | Davao |
| South Cotabato | https://southcotabato.gov.ph/rss | SOCCSKSARGEN |
| Midsayap | https://midsayap.gov.ph/rss | SOCCSKSARGEN |
| Aleosan | https://aleosan.gov.ph/rss | SOCCSKSARGEN |
| Benguet | https://benguet.gov.ph/rss | CAR |
| Palawan | https://palawan.gov.ph/rss | MIMAROPA |
| Legazpi | https://legazpi.gov.ph/rss | Bicol |

## Design Notes

1. Every announcement page MUST link back to the source LGU website (attribution)
2. Public content shows title, summary, source, date, and LGU — curated "why this matters" context is for members only (or shown as a teaser)
3. Member dashboard should emphasize the timeline view — connecting announcements over time is the core value
4. The homepage should show latest announcements in a clean card layout with region/LGU badges
5. No bloat, no animations for the sake of it — clean, fast, professional

## Writing Style Guide

- No superlatives ("best", "amazing", "incredible")
- No comparisons to competitors
- No salesy language
- Lead with facts and outcomes
- "Why this matters" should be substantive, not promotional

## GitHub

- Repo: https://github.com/donbenci13/ph-investment-signals
- Mockup: https://donbenci13.github.io/ph-investment-signals/
- Cursor should clone from this repo
