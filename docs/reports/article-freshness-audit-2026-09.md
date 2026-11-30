# Article Freshness Audit - September 2026

Audit date: 2026-09-22. Scope: all 123 live articles (`src/pages/{blog,gear,guides,tools}`, metadata in `src/data/articles.ts`).

Method: every article was read in full and checked against current products, prices, laws and rules. Findings marked VERIFIED were checked against a web source during the audit (URL given). LIKELY findings come from model knowledge and must be confirmed on the vendor or government page before publishing.

## Summary

| Severity | Meaning | Articles |
|---|---|---|
| CRITICAL | Wrong or risky now: tax, legal, visa or travel rules, dead or discontinued top picks | 23 |
| HIGH | Top picks superseded, prices or plans clearly off | 47 |
| MEDIUM | Minor drift plus stale year labels | 35 |
| LOW | Evergreen, needs a year bump and a light price check | 18 |

Effort estimate: 13 large rewrites, 60 medium refreshes, 50 small touch-ups.

### Biggest problems

- **Tax and money guides use pre-OBBBA figures.** Seven finance articles cite 2024 limits and "through 2025" rules that the One Big Beautiful Bill Act (July 2025) changed or made permanent (100% bonus depreciation, Section 179, employee expense deduction, 2026 IRS contribution limits).
- **Visa and travel rules changed.** Portugal D8 and Spain DNV income thresholds rose, Portugal citizenship now takes 10 years, Thailand cut visa-free stays to 30 days, the EU EES is live, and in-flight power bank rules tightened in 2026.
- **Dead or renamed picks are still recommended.** Juno (shut down), QuickBooks Self-Employed (now Solopreneur), Mint, Fiverr Workspace, Fully desks, Perimeter 81 (now Check Point Harmony SASE), HTTPS Everywhere, Authy desktop, Around, Clockwise, Copy.ai as a writing tool, Teachable and Thinkific free plans, ConvertKit (now Kit), Tutanota (now Tuta), A2 Hosting (now hosting.com).
- **Hardware generations moved on.** MacBook Air M3 to M5, the new MacBook Neo, Sony XM6, AirPods Pro 3, Uplift V3, IKEA MITTZON, Logitech G Yeti, Shure MV7+.
- **Prices drifted up across the board.** 2025-2026 US tariffs and the 2026 RAM/SSD shortage make most hard-coded hardware prices stale (a 1TB Samsung T7 went from about $90 to about $180).

## Site-wide fixes (do once, apply everywhere)

1. **Year labels.** Nearly every title and description in `src/data/articles.ts` says "(2025)" or "in 2025". Change a title to 2026 only when that article is actually refreshed, never as a blind search-and-replace.
2. **`updatedDate`.** Only 2 of 123 articles have one. Set it as part of each real review (the field comment forbids bumping it without one), so the byline, Article `dateModified` and sitemap `lastmod` reflect the refresh.
3. **Relative time phrases.** Body copy uses "last year", "in 2024", "recently", "since March". Rewrite them to absolute dates or neutral wording during each refresh.
4. **Price policy.** Consider "from $X (checked Sep 2026)" or price ranges instead of exact prices, so the next audit has less to fix.
5. **Hygiene found during the audit.** `gear/best-kneeling-chairs-for-better-posture` has 5 em-dashes, `tools/best-time-tracking-software` has star emojis in a table, `guides/internet-speed-remote-work` has a broken Zoom link, and `guides/can-you-write-off-home-office-equipment` has a stray "| FloatJet" in its title.
6. **Unsupported claims.** Remove first-person credential claims (a "Yeah, I'm a CPA" line), a secondhand Herman Miller warranty claim and "health insurance cuts self-employment tax". Articles carry the FloatJet Editorial Team byline, so these are not backed.

## Recommended order of work

1. **Week 1 - CRITICAL, small or medium effort (legal and money risk):** tax, retirement and expense guides, both visa guides, accounting and expense-tracking apps, static site hosting, compact desks, standing desk cost guide. Write the new "2026 tax changes for freelancers" hub first and link the tax articles to it.
2. **Weeks 2-3 - CRITICAL, large rewrites (money pages):** power banks, laptops (best and budget), headphones, earbuds, standing desks, top destinations, crypto banks, AI writing assistants, online course platforms, business VPN.
3. **Weeks 4-6 - HIGH:** start with pages tied to active affiliate programs (VPN, password managers, hosting, Notion/ClickUp, email marketing), then the rest.
4. **Ongoing - MEDIUM and LOW:** batch 5-10 at a time. Most need a year bump, a price check and one or two fact fixes.
5. **In parallel - new articles (below),** starting with the ones that refreshed articles need as link targets.

## Priority queue (all articles)

| # | Article | Severity | Effort | Published |
|---|---|---|---|---|
| 1 | `blog/crypto-friendly-banks` - Crypto-Friendly Banks for Remote Workers (2025) | CRITICAL | L | 2025-06-10 |
| 2 | `blog/top-destinations-digital-nomads` - Top 10 Destinations for Digital Nomads (2025) | CRITICAL | L | 2025-09-05 |
| 3 | `gear/best-budget-laptops-remote-work` - Best Budget Laptops Under $800 for Remote Work (2025) | CRITICAL | L | 2025-05-10 |
| 4 | `gear/best-laptops-remote-work` - Best Laptops for Remote Work & Digital Nomads (2025) | CRITICAL | L | 2025-07-24 |
| 5 | `gear/best-noise-canceling-headphones` - Best Noise-Canceling Headphones for Remote Work (2025) | CRITICAL | L | 2025-08-11 |
| 6 | `gear/best-portable-chargers-power-banks` - Best Portable Chargers & Power Banks for Travel (2025) | CRITICAL | L | 2025-01-19 |
| 7 | `gear/best-standing-desks` - Best Standing Desks for Home Office (2025) | CRITICAL | L | 2025-11-13 |
| 8 | `gear/best-wireless-earbuds-remote-work` - Best Wireless Earbuds for Remote Work Calls (2025) | CRITICAL | L | 2025-07-19 |
| 9 | `tools/best-ai-writing-assistants-for-content-creators` - Best AI Writing Assistants for Content Creators (2025) | CRITICAL | L | 2025-12-08 |
| 10 | `tools/best-business-vpn-remote-teams` - Best Business VPN Solutions for Remote Teams (2025) | CRITICAL | L | 2025-02-15 |
| 11 | `tools/best-online-course-platforms` - Best Online Course Platforms for Creators (2025) | CRITICAL | L | 2025-02-23 |
| 12 | `blog/tax-tips-remote-workers` - Remote Work Taxes: The No-BS Guide (2025) | CRITICAL | M | 2025-02-09 |
| 13 | `gear/best-compact-desks-small-office` - Best Compact Desks for Small Home Offices (2025) | CRITICAL | M | 2025-01-20 |
| 14 | `gear/standing-desk-cost-guide` - How Much Does a Standing Desk Really Cost? (2025 Guide) | CRITICAL | M | 2025-03-24 |
| 15 | `guides/digital-nomad-visa-portugal` - Portugal Digital Nomad Visa 2025: How to Apply | CRITICAL | M | 2025-09-04 |
| 16 | `guides/digital-nomad-visa-spain` - Spain Digital Nomad Visa 2025: How to Apply | CRITICAL | M | 2025-11-24 |
| 17 | `guides/expense-home-office-furniture` - How to Expense Home Office Furniture: Complete Guide (2025) | CRITICAL | M | 2025-08-10 |
| 18 | `guides/freelancer-tax-deductions-guide` - Freelancer Tax Deductions: Complete Guide (2025) | CRITICAL | M | 2025-04-01 |
| 19 | `guides/retirement-savings-freelancer` - How to Set Up Retirement Savings as a Freelancer (2025) | CRITICAL | M | 2025-03-08 |
| 20 | `tools/best-accounting-software-freelancers` - Best Accounting Software for Freelancers (2025) | CRITICAL | M | 2025-07-29 |
| 21 | `tools/best-expense-tracking-apps` - Best Expense Tracking Apps for Digital Nomads in 2025 | CRITICAL | M | 2025-04-02 |
| 22 | `tools/best-static-site-hosting-for-developers` - Best Static Site Hosting for Developers (2025) | CRITICAL | M | 2025-12-07 |
| 23 | `guides/can-you-write-off-home-office-equipment` - Can You Write Off Home Office Equipment? - FloatJet | CRITICAL | S | 2025-11-28 |
| 24 | `blog/vpn-speed-comparison` - VPN Speed Comparison: Real Test Results (2025) | HIGH | L | 2025-01-22 |
| 25 | `tools/best-email-marketing-tools` - Best Email Marketing Tools for Creators (2025) | HIGH | L | 2025-09-29 |
| 26 | `blog/best-banking-digital-nomads` - Best Banking for Digital Nomads (2025) | HIGH | M | 2025-01-18 |
| 27 | `blog/best-travel-insurance-remote-workers` - Best Travel Insurance for Digital Nomads (2025) | HIGH | M | 2025-05-13 |
| 28 | `blog/essential-travel-tech-nomads` - Essential Travel Tech for Digital Nomads (2025) | HIGH | M | 2025-02-14 |
| 29 | `gear/best-desk-converters` - Best Standing Desk Converters (2025) | HIGH | M | 2025-07-25 |
| 30 | `gear/best-ergonomic-chairs` - Best Ergonomic Chairs for Home Office (2025) | HIGH | M | 2025-04-26 |
| 31 | `gear/best-external-ssds-for-remote-workers` - Best External SSDs for Remote Workers (2025) | HIGH | M | 2025-12-08 |
| 32 | `gear/best-laptops-for-video-editing-on-the-go` - Best Laptops for Video Editing on the Go (2025) | HIGH | M | 2025-12-08 |
| 33 | `gear/best-microphones-remote-meetings` - Best Microphones for Remote Meetings (2025) | HIGH | M | 2025-09-12 |
| 34 | `gear/best-monitors-remote-work` - Best Monitors for Remote Work (2025) | HIGH | M | 2025-09-16 |
| 35 | `gear/best-portable-monitors` - Best Portable Monitors for Digital Nomads (2025) | HIGH | M | 2025-01-12 |
| 36 | `gear/best-webcams-video-calls` - Best Webcams for Professional Video Calls (2025) | HIGH | M | 2025-08-16 |
| 37 | `gear/macbook-vs-windows-remote-work` - MacBook vs Windows for Remote Work: Which One? (2025) | HIGH | M | 2025-11-24 |
| 38 | `gear/reduce-background-noise-calls` - How to Reduce Background Noise on Video Calls (2025) | HIGH | M | 2025-05-12 |
| 39 | `gear/usb-vs-xlr-microphones` - USB vs XLR Microphones: Which Is Better for Remote Work? | HIGH | M | 2025-10-04 |
| 40 | `guides/best-coworking-spaces-lisbon` - Best Coworking Spaces in Lisbon: Digital Nomad Guide | HIGH | M | 2025-11-27 |
| 41 | `guides/budget-home-office-setup-500` - Budget Home Office Setup Under $500: Everything You Need | HIGH | M | 2025-06-30 |
| 42 | `guides/can-you-work-remotely-another-country` - Can You Work Remotely from Another Country? A Legal Guide | HIGH | M | 2025-06-05 |
| 43 | `guides/do-i-really-need-password-manager` - Do I Really Need a Password Manager? Honest Answer (2025) | HIGH | M | 2025-02-26 |
| 44 | `guides/multi-currency-banking-nomads` - Multi-Currency Banking for Digital Nomads (2025) | HIGH | M | 2025-07-18 |
| 45 | `guides/phishing-scams-remote-workers` - Phishing Scams: How Remote Workers Can Stay Safe | HIGH | M | 2025-01-17 |
| 46 | `guides/slack-vs-teams-vs-discord` - Slack vs Teams vs Discord: Which for Remote Work? (2025) | HIGH | M | 2025-04-02 |
| 47 | `guides/two-factor-authentication-guide` - Two-Factor Authentication Guide for Remote Workers (2025) | HIGH | M | 2025-11-13 |
| 48 | `guides/what-makes-laptop-good-remote-work` - What Makes a Laptop Good for Remote Work? | HIGH | M | 2025-04-30 |
| 49 | `tools/best-browser-extensions-for-privacy` - Best Browser Extensions for Privacy (2025) | HIGH | M | 2025-12-08 |
| 50 | `tools/best-budgeting-apps-for-remote-workers` - Best Budgeting Apps for Remote Workers (2025) | HIGH | M | 2025-12-07 |
| 51 | `tools/best-cdn-services-for-faster-websites` - Best CDN Services for Faster Websites (2025) | HIGH | M | 2025-12-07 |
| 52 | `tools/best-cloud-storage-remote-work` - Best Cloud Storage for Remote Work (2025) | HIGH | M | 2025-08-03 |
| 53 | `tools/best-ecommerce-hosting` - Best E-commerce Hosting for Remote Entrepreneurs (2025) | HIGH | M | 2025-10-29 |
| 54 | `tools/best-invoicing-tools` - Best Invoicing Tools for Remote Professionals in 2025 | HIGH | M | 2025-06-12 |
| 55 | `tools/best-note-taking-apps` - Best Note-Taking Apps for Remote Professionals (2025) | HIGH | M | 2025-05-16 |
| 56 | `tools/best-password-manager-remote-work` - Best Password Managers for Remote Workers (2025) | HIGH | M | 2025-01-06 |
| 57 | `tools/best-productivity-apps` - Best Productivity Apps for Remote Workers (2025) | HIGH | M | 2025-10-27 |
| 58 | `tools/best-project-management-software` - Best Project Management Software for Remote Teams (2025) | HIGH | M | 2025-11-02 |
| 59 | `tools/best-secure-email-providers` - Best Secure Email Providers for Remote Workers (2025) | HIGH | M | 2025-12-07 |
| 60 | `tools/best-video-conferencing-tools` - Best Video Conferencing Tools for Remote Teams (2025) | HIGH | M | 2025-08-05 |
| 61 | `tools/best-vpn-digital-nomads` - Best VPNs for Digital Nomads & Remote Workers (2025) | HIGH | M | 2025-09-24 |
| 62 | `tools/best-vpn-streaming-travel` - Best VPN for Streaming While Traveling (2025) | HIGH | M | 2025-09-15 |
| 63 | `tools/best-vps-hosting-remote-business` - Best VPS Hosting for Remote Businesses (2025) | HIGH | M | 2025-05-12 |
| 64 | `tools/best-web-hosting-remote-business` - Best Web Hosting for Remote Businesses (2025) | HIGH | M | 2025-05-03 |
| 65 | `tools/is-notion-worth-it` - Is Notion Worth It? Honest Review for Remote Workers (2025) | HIGH | M | 2025-03-10 |
| 66 | `tools/notion-vs-clickup-vs-monday` - Notion vs ClickUp vs Monday.com: Ultimate Comparison (2025) | HIGH | M | 2025-09-10 |
| 67 | `tools/website-speed-optimization-guide` - Website Speed Optimization: Complete Guide (2025) | HIGH | M | 2025-06-20 |
| 68 | `gear/how-much-ram-remote-work` - How Much RAM Do You Really Need for Remote Work? (2025) | HIGH | S | 2025-09-21 |
| 69 | `tools/best-email-hosting-for-small-businesses` - Best Email Hosting for Small Businesses (2025) | HIGH | S | 2025-12-07 |
| 70 | `tools/best-retirement-planning-apps-for-freelancers` - Best Retirement Planning Apps for Freelancers (2025) | HIGH | S | 2025-12-07 |
| 71 | `blog/best-crm-software-small-business` - I Lost a $15K Client Because of a Spreadsheet | MEDIUM | M | 2025-05-30 |
| 72 | `blog/best-team-communication-tools` - Best Team Communication Tools for Remote Work (2025) | MEDIUM | M | 2025-06-03 |
| 73 | `blog/managed-wordpress-hosting-compared` - Managed WordPress Hosting Compared (2025) | MEDIUM | M | 2025-03-18 |
| 74 | `blog/ultimate-home-office-setup` - How to Set Up a Productive Home Office on Any Budget (2025) | MEDIUM | M | 2025-07-02 |
| 75 | `gear/best-laptop-bags-backpacks` - Best Laptop Bags & Backpacks for Digital Nomads (2025) | MEDIUM | M | 2025-11-17 |
| 76 | `gear/best-mechanical-keyboards` - Best Mechanical Keyboards for Remote Work (2025) | MEDIUM | M | 2025-03-19 |
| 77 | `gear/best-travel-adapters` - Best Travel Adapters for International Nomads (2025) | MEDIUM | M | 2025-06-21 |
| 78 | `blog/cloud-vs-traditional-hosting` - Cloud vs Traditional Hosting: What Actually Matters (2025) | MEDIUM | S | 2025-03-30 |
| 79 | `blog/find-reliable-wifi-anywhere` - How to Find Reliable WiFi Anywhere in the World (2025) | MEDIUM | S | 2025-04-21 |
| 80 | `blog/vpn-public-wifi-guide` - VPN for Public WiFi: Complete Guide (2025) | MEDIUM | S | 2025-10-12 |
| 81 | `gear/best-audio-interfaces-for-remote-work` - Best Audio Interfaces for Remote Work (2025) | MEDIUM | S | 2025-12-08 |
| 82 | `gear/best-monitor-arms-and-mounts` - Best Monitor Arms and Mounts for Home Office (2025) | MEDIUM | S | 2025-12-08 |
| 83 | `gear/best-podcast-equipment-starter-kits` - Best Podcast Equipment Starter Kits Under $300 (2025) | MEDIUM | S | 2025-12-08 |
| 84 | `gear/best-speakers-home-office` - Best Speakers for Home Office (2025) | MEDIUM | S | 2025-08-12 |
| 85 | `guides/are-standing-desks-actually-worth-it` - Are Standing Desks Actually Worth It? Honest Answer (2025) | MEDIUM | S | 2025-02-04 |
| 86 | `guides/do-i-need-vpn-cafes` - Do I Need a VPN When Working from Cafes? | MEDIUM | S | 2025-07-02 |
| 87 | `guides/how-many-monitors-do-you-actually-need` - How Many Monitors Do You Actually Need? Honest Answer (2025) | MEDIUM | S | 2025-06-12 |
| 88 | `guides/how-to-run-effective-remote-meetings` - How to Run Effective Remote Meetings (2025) | MEDIUM | S | 2025-03-24 |
| 89 | `guides/internet-speed-remote-work` - What Internet Speed Do You Need for Remote Work? | MEDIUM | S | 2025-08-06 |
| 90 | `guides/personal-laptop-remote-work` - Can You Use Your Personal Laptop for Remote Work? | MEDIUM | S | 2025-01-13 |
| 91 | `guides/remote-team-collaboration-best-practices` - Remote Team Collaboration: What Actually Works (2025) | MEDIUM | S | 2025-07-13 |
| 92 | `guides/secure-home-wifi-network` - How to Secure Your Home WiFi Network for Remote Work (2025) | MEDIUM | S | 2025-10-28 |
| 93 | `guides/time-blocking-vs-time-tracking` - Time Blocking vs Time Tracking: Which Works? (2025) | MEDIUM | S | 2025-11-19 |
| 94 | `guides/vpn-vs-proxy-remote-work` - VPN vs Proxy: Which is Better for Remote Work? | MEDIUM | S | 2025-10-04 |
| 95 | `guides/work-remotely-different-time-zones` - How to Work Across Time Zones: Complete Guide (2025) | MEDIUM | S | 2025-05-23 |
| 96 | `tools/accept-international-payments-freelancer` - Accept International Payments Without Losing 5% | MEDIUM | S | 2025-01-09 |
| 97 | `tools/best-crm-software-for-freelancers` - Best CRM Software for Freelancers (2025) | MEDIUM | S | 2025-12-08 |
| 98 | `tools/best-dns-services-for-privacy-and-speed` - Best DNS Services for Privacy and Speed (2025) | MEDIUM | S | 2025-12-08 |
| 99 | `tools/best-encrypted-messaging-apps-for-remote-teams` - Best Encrypted Messaging Apps for Remote Teams (2025) | MEDIUM | S | 2025-12-08 |
| 100 | `tools/best-scheduling-tools-for-remote-teams` - Best Scheduling Tools for Remote Teams (2025) | MEDIUM | S | 2025-12-08 |
| 101 | `tools/best-time-tracking-software` - Best Time Tracking Software for Freelancers (2025) | MEDIUM | S | 2025-09-25 |
| 102 | `tools/best-time-tracking-software-for-billing-clients` - Best Time Tracking Software for Billing Clients (2025) | MEDIUM | S | 2025-12-07 |
| 103 | `tools/free-vpn-vs-paid-vpn` - Free VPN vs Paid VPN: What You Need to Know (2025) | MEDIUM | S | 2025-06-30 |
| 104 | `tools/how-to-setup-vpn-all-devices` - How to Set Up a VPN on All Your Devices (2025 Guide) | MEDIUM | S | 2025-05-31 |
| 105 | `tools/wise-vs-paypal-vs-payoneer` - Wise vs PayPal vs Payoneer: Best for Remote Workers? | MEDIUM | S | 2025-07-06 |
| 106 | `blog/async-communication-remote-teams` - Async Communication for Remote Teams: The Guide (2025) | LOW | S | 2025-03-31 |
| 107 | `blog/managing-time-zones-remote-teams` - Managing Time Zones in Remote Teams (2025) | LOW | S | 2025-03-24 |
| 108 | `gear/best-footrests-for-desk-workers` - Best Footrests for Desk Workers (2025) | LOW | S | 2025-12-13 |
| 109 | `gear/best-kneeling-chairs-for-better-posture` - Best Kneeling Chairs for Better Posture (2025) | LOW | S | 2025-12-13 |
| 110 | `gear/best-soundproofing-solutions-home-office` - Best Soundproofing Solutions for Home Office (2025) | LOW | S | 2025-12-08 |
| 111 | `gear/ergonomic-desk-setup-guide` - Ergonomic Desk Setup: Complete Guide (2025) | LOW | S | 2025-11-18 |
| 112 | `guides/avoid-miscommunication-remote-teams` - How to Avoid Miscommunication in Remote Teams (2025) | LOW | S | 2025-03-24 |
| 113 | `guides/cable-management-guide` - Home Office Cable Management: Tame the Wire Chaos | LOW | S | 2025-11-12 |
| 114 | `guides/complete-home-office-checklist` - Complete Home Office Checklist: Everything You Need | LOW | S | 2025-06-08 |
| 115 | `guides/email-etiquette-remote-teams` - Email Etiquette for Remote Teams: Write Better (2025) | LOW | S | 2025-10-20 |
| 116 | `guides/how-to-stay-focused-working-from-home` - How to Stay Focused Working from Home (2025) | LOW | S | 2025-11-26 |
| 117 | `guides/invoice-payment-terms-guide` - Invoice Payment Terms: Net 30 vs Net 15 (2025) | LOW | S | 2025-07-24 |
| 118 | `guides/minimalist-home-office-setup` - Minimalist Home Office Setup: Less Stuff, More Focus | LOW | S | 2025-06-16 |
| 119 | `guides/morning-routine-remote-work` - Morning Routine for Remote Work: What Works (2025) | LOW | S | 2025-08-17 |
| 120 | `guides/pomodoro-technique-remote-workers` - Pomodoro Technique for Remote Workers: Complete Guide (2025) | LOW | S | 2025-06-03 |
| 121 | `tools/migrate-website-without-downtime` - How to Migrate Your Website Without Downtime (2025) | LOW | S | 2025-07-04 |
| 122 | `tools/shared-vs-vps-vs-dedicated-hosting` - Shared vs VPS vs Dedicated Hosting: Which One? | LOW | S | 2025-03-18 |
| 123 | `tools/vpn-kill-switch-explained` - VPN Kill Switch Explained: Why Remote Workers Need It (2025) | LOW | S | 2025-08-08 |

## New articles to create

Deduplicated across the whole review and checked against `src/data/articles.ts` and `docs/backlog.md`. Ordered by how many existing articles need them as a link target and by affiliate potential.

| # | Proposed article | Section | Target keyword | Why now |
|---|---|---|---|---|
| 1 | 2026 Tax Changes for Freelancers (OBBBA explained) | guides | self-employed tax changes 2026 | Hub for 7 finance articles with OBBBA errors: bonus depreciation, Section 179, QBI, 1099-K and 1099-NEC thresholds |
| 2 | Best AI Meeting Notetakers for Remote Teams | tools | best ai meeting notetaker | Found independently in two areas; biggest gap in the communication cluster; affiliate programs exist (Otter, Fireflies, Granola) |
| 3 | Passkeys Explained: How to Switch (and Do You Still Need a Password Manager?) | guides | what are passkeys / passkeys vs password manager | Missing from the password manager, 2FA and phishing articles; feeds the password manager money page |
| 4 | Power Bank Rules on Planes in 2026: Airline by Airline | gear | power bank rules on planes 2026 | ICAO two-bank limit and in-flight charging bans (March 2026); links from power bank and travel tech articles |
| 5 | ChatGPT vs Claude vs Gemini: Which Paid Plan for Remote Work | tools | chatgpt plus vs claude pro vs gemini | Replaces the dead "AI writer" niche; hub for the refreshed AI writing article |
| 6 | Best eSIMs for Digital Nomads | tools | best esim for digital nomads | High commercial intent; Airalo is recommended in two articles with no roundup |
| 7 | Monarch vs YNAB vs Copilot: Best Mint Replacement | tools | monarch money vs ynab | Budgeting roundup lacks Monarch; affiliate programs available |
| 8 | Buy a Laptop Now or Wait? RAM Shortage and Windows 10 End of Support | gear | laptop prices 2026 / windows 10 end of support what to do | Windows 10 consumer ESU ends 2026-10-13, so publish first |
| 9 | MacBook Neo vs MacBook Air M5 for Remote Work | gear | macbook neo vs macbook air | Biggest new laptop of 2026; two price points for affiliate links |
| 10 | EES and ETIAS for Digital Nomads | guides | ees etias digital nomads | EES live since April 2026; links from both visa guides and the work-abroad guide |
| 11 | Thailand DTV Visa: How to Apply | guides | thailand dtv visa | Thailand cut visa-free stays to 30 days on 2026-09-15; matches the Portugal and Spain visa guides |
| 12 | Is Starlink (Mini) Good for Remote Work? | gear | starlink for remote work / starlink mini for travel | Backup-internet angle missing from the WiFi and internet speed articles |
| 13 | Best Ad Blockers for Chrome After Manifest V3 | tools | ublock origin alternative chrome | Chrome MV2 removal; cross-links the DNS and browser extension articles |
| 14 | QuickBooks Solopreneur Review | tools | quickbooks solopreneur review | Link target when fixing the two articles that still recommend QuickBooks Self-Employed |
| 15 | Netlify vs Vercel vs Cloudflare Pricing in 2026 | tools | netlify vs vercel pricing | Netlify credit plans confused users; FloatJet runs on Netlify so it can show real numbers |
| 16 | AI Deepfake and Voice-Clone Scams: Defense Guide | guides | deepfake scam remote work | The phishing article predates the AI scam wave |
| 17 | Best Walking Pads for Standing Desks | gear | best walking pad for standing desk | Mentioned in standing desk articles with no page; Amazon affiliate fit |
| 18 | Best Anti-Fatigue Mats for Standing Desks | gear | best anti fatigue mat for standing desk | Recommended in 4 articles with no internal target; cheap, high conversion |
| 19 | Best AR Glasses as a Portable Monitor (XREAL, VITURE) | gear | best ar glasses for productivity | Gap in the portable monitor coverage |
| 20 | How to Get Paid in USDC as a Freelancer | blog | get paid in usdc freelancer | Growing after the GENIUS Act and Stripe/Payoneer stablecoin features; complements the crypto banks refresh |

Backlog items in `docs/backlog.md` that are now more timely: "Retirement Planning for Self-Employed: SEP IRA vs Solo 401k vs Simple IRA", "Understanding Quarterly Tax Payments", "Best Countries for Remote Work: Tax-Friendly Destinations" (retitle to 2026) and "Best USB Hubs & Docking Stations".

## Article details

Grouped by severity, then effort. Each entry lists what is outdated and a concrete update plan.

### CRITICAL

#### `blog/crypto-friendly-banks` - Crypto-Friendly Banks for Remote Workers (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-06-10
- Outdated:
  - Juno is one of five picks in the comparison table and has its own section, but it shut down all services on Sept 30, 2025 after the Synapse/Evolve collapse. Readers are being sent to a dead service. VERIFIED: https://www.thewaystowealth.com/juno-review/ and https://help.juno.finance/en/articles/10617756-juno-treasury-account-closure
  - Revolut "Buy and sell 100+ cryptos": availability differs by country. US crypto came back in 49 states (not Tennessee), and a US bank is planned for 2027. Add country caveats. VERIFIED: https://www.pymnts.com/news/banking/2026/revolut-wants-to-give-us-banking-customers-stablecoin-access/
  - "Why Banks Hate Crypto" and the list of blocking banks (Chase and others) is now dated. In 2025 US regulators withdrew anti-crypto guidance, and a fair-banking executive order was issued. The GENIUS Act (July 2025) created a stablecoin framework, and big banks (JPMorgan and others) now offer crypto access. The whole "banks hate crypto" framing needs rebalancing. LIKELY
  - Tax FAQ: leaves out Form 1099-DA. Brokers report gross proceeds for 2025 sales, with cost basis added from 2026. LIKELY
  - Mercury "crypto business friendly": check Mercury's current prohibited-business list before keeping this as a pick. LIKELY
  - Crypto-native list (Nexo, Crypto.com, Coinbase Card): Nexo came back to the US in 2025. Check the Coinbase Card's current status. LIKELY
- Update plan: 1) Remove Juno right away and replace it with a live option. 2) Rewrite the intro and "Why Banks Hate Crypto" for the 2025-2026 regulatory reset. 3) Add a 1099-DA note to the tax FAQ.

#### `blog/top-destinations-digital-nomads` - Top 10 Destinations for Digital Nomads (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-09-05
- Outdated:
  - Bangkok and Chiang Mai "60 days tourist" -> Thailand cut visa-exempt stays to 30 days from Sept 15, 2026 (Royal Gazette, Aug 31, 2026). Readers could overstay. VERIFIED: https://www.envoyglobal.com/news-alert/thailand-reduces-visa-exempt-stay-periods-starting-september-2026/
  - Bali "60 days on arrival. Can extend or get B211 for six months" -> the visa on arrival is 30 days, extendable once by 30. B211A is legacy and does not authorize remote work. The E33G remote worker visa (1 year) is the correct route. VERIFIED: https://www.taxesforexpats.com/country-guides/indonesia/bali-digital-nomad-visa.html
  - Barcelona "Nomad visa needs about 2,300 EUR/month" -> 2,849 EUR/month for 2026 (200% of the 1,221 EUR SMI). VERIFIED: https://movingtospain.com/spain-digital-nomad-visa/
  - Tbilisi "365 days. Visa-free. Just show up" -> since Jan 1, 2026 all visitors need health insurance (min 30,000 GEL). The "Remotely from Georgia" program is also no longer active. VERIFIED: https://ge.usembassy.gov/georgia-to-require-insurance-for-all-tourists-starting-1-1-2026/
  - Mexico City "180 days. Just handed to you. No questions" -> since 2022-2023 officers grant days at their discretion and often give fewer than 180. LIKELY
  - Lisbon "nomad visa gets you two years": the D8 now needs about 4x the Portuguese minimum wage (about 3,680 EUR/month in 2026). Add the income figure. LIKELY
  - Buenos Aires "insanely cheap right now": after the 2025 lifting of currency controls the peso gap closed and USD costs rose sharply. LIKELY
  - Honorable mentions: "Taipei ... Visa situation complicated" -> Taiwan launched a digital nomad visa in 2025. "Cape Town rolling blackouts" -> largely resolved. LIKELY
  - Missing: EU Entry/Exit System (live since Oct 2025) and ETIAS (expected late 2026) for Lisbon, Barcelona and Split. LIKELY
- Update plan: 1) Fix the Thailand, Bali, Spain, Georgia and Mexico visa facts today (legal risk). 2) Re-check the cost and WiFi numbers per city and the Buenos Aires economics. 3) Add an EES/ETIAS note and update the honorable mentions (Taiwan).

#### `gear/best-budget-laptops-remote-work` - Best Budget Laptops Under $800 for Remote Work (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-05-10
- Outdated:
  - Every pick runs 2021-2022 silicon (i5-1235U, Ryzen 5 5500U, i5-1240P, i3-1215U) with 8GB DDR4. That is three to four generations old. Current budget chips are Intel Core Ultra 5 200U/200V, AMD Ryzen AI 5 300 and Snapdragon X. LIKELY (knowledge)
  - "Acer Swift 3" -> the line was renamed Swift Go and Swift 14/16. "HP Pavilion 15" -> HP retired the Pavilion brand in 2024 (now "HP OmniBook"). "Lenovo IdeaPad 5" -> now IdeaPad Slim 5. "ThinkPad E14" with i5-1235U -> E14 Gen 6/7. LIKELY (knowledge)
  - Prices ($400-$750) predate the 2026 RAM/NAND shortage. OEMs flagged 15-20% increases. VERIFIED (https://www.consumerreports.org/electronics-computers/laptops-chromebooks/ai-data-centers-buying-up-ram-and-raising-laptop-prices-a3637558313/)
  - Missing: the MacBook Neo, the headline sub-$800 laptop of 2026 (launched at $599, now +$100). The article says "Everyone kept telling him to just save more for a MacBook", which is now wrong in spirit. VERIFIED (https://en.wikipedia.org/wiki/MacBook_Neo)
  - "No spinning hard drives in 2025" -> year reference.
  - FAQ "Eight gig RAM enough? ... Plenty" -> conflicts with Copilot+ PC's 16GB minimum and Apple's 16GB base (except Neo). Also conflicts with our own RAM article. LIKELY
  - No mention of Windows 10 end of support or Copilot+ PCs. A budget buyer could pick up a used or refurb Win10 machine. LIKELY
  - Chromebook section: no mention of the "Chromebook Plus" tier. LIKELY
  - "Prime Day (July)" -> Prime Day 2025 ran 4 days (July 8-11). This is minor. LIKELY
- Update plan:
  1. Rebuild the pick list around current SKUs (Core Ultra/Ryzen AI/Snapdragon X, 16GB minimum) at real 2026 prices, and add the MacBook Neo as a pick.
  2. Add a short "2026 buying context" box covering the RAM shortage price rises, the Windows 10 ESU end date and 16GB as the new floor.
  3. Update the comparison table, FAQ and bottom line, and bump the year.

#### `gear/best-laptops-remote-work` - Best Laptops for Remote Work & Digital Nomads (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-07-24
- Outdated:
  - Top pick "MacBook Air M3 $1,099" (quick picks, table, FAQ, bottom line, affiliate `/go/amazon/macbook-air-m3`) -> two generations behind. The M4 Air launched in March 2025 at $999 with 16GB base. The M5 Air launched 2026-03-11 at $1,099 with 16GB/512GB. Text like "Base eight gig RAM is tight" and "Fifteen for sixteen gig RAM" is now wrong. VERIFIED (https://www.macworld.com/article/2655094/m5-macbook-air-design-display-specs-release-price.html)
  - Dell XPS 13 ($999) -> Dell dropped XPS for "Dell Premium" in 2025, then revived XPS at CES 2026 with the XPS 14/16 (Panther Lake, from about $1,600-$2,049). The new XPS 13 was only teased. The "$999 FHD" configuration no longer exists. VERIFIED (https://www.tweaktown.com/news/109570/dells-new-xps-16-and-xps-14-laptops-announced-at-ces-2026-with-intel-panther-lake-cpus/index.html)
  - Surface Laptop 5 (12th-gen Intel, 720p webcam) -> superseded twice. Surface Laptop 7 (Snapdragon X, 2024) and the 13" Surface Laptop (2025) replaced it. LIKELY (knowledge)
  - ThinkPad X1 Carbon "Intel thirteenth gen" -> Gen 12 (Core Ultra, 2024) and Gen 13 Aura Edition (Lunar Lake, 2025) exist, and a newer gen is likely. LIKELY
  - Acer Swift 3 -> renamed Swift Go / Swift 14. LIKELY
  - Framework 13 "$849 DIY" -> Framework raised US prices because of tariffs and RAM costs. It now ships Ryzen AI 300 boards. LIKELY
  - "Best value twenty-twenty-five" text and the "(2025)" title.
  - Missing: Copilot+ PCs (Snapdragon X battery life now rivals the Air), the MacBook Neo as a budget Mac, Windows 10 EOL, and the 2026 price increases. VERIFIED for Neo and prices (see cross-cutting)
  - FAQ "external Logitech C920 for seventy bucks" is still roughly valid.
- Update plan:
  1. Replace the MacBook Air M3 with the M5 Air across every block (table, FAQ, affiliate slug), and add the MacBook Neo as the budget Mac.
  2. Replace Surface Laptop 5 with the current Surface Laptop, XPS 13 with XPS 14 (or the new XPS 13 if shipping), and Swift 3 with Swift Go. Update the X1 Carbon generation.
  3. Add a Copilot+/Snapdragon pick, re-price everything for 2026 and bump the year.

#### `gear/best-noise-canceling-headphones` - Best Noise-Canceling Headphones for Remote Work (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-08-11
- Outdated:
  - Top pick Sony WH-1000XM5 ($348) -> superseded by the WH-1000XM6 (May 2025, $449.99, often about $398). The article was published in August 2025, after the XM6 launched, so it was stale on day one. VERIFIED (https://www.soundguys.com/sony-wh1000xm6-105246/)
  - Bose QC Ultra ($429) -> the QC Ultra Headphones (2nd Gen) at $449 are current. VERIFIED (https://www.rollingstone.com/product-recommendations/tech/bose-quietcomfort-ultra-headphones-2-review-1235440341/)
  - Bose 700 (recommended for video calls, with affiliate button) -> discontinued in October 2024. VERIFIED (https://www.soundguys.com/bose-quietcomfort-ultra-headphones-vs-bose-noise-cancelling-headphones-700-104231/)
  - AirPods Max at "$449" with "H1 chip" and "no power button" -> the list price was always $549 (the USB-C model came in 2024). AirPods Max 2 (H2, 1.5x better ANC, lossless) launched March 2026 at $549. The price was wrong even at publication. VERIFIED (https://www.apple.com/newsroom/2026/03/apple-introduces-airpods-max-2-powered-by-h2/)
  - Sony XM4 as "best value $248" -> now two generations old, and the article itself says "Software updates stopped". The XM5 now fills the value slot. FAQ "XM3 around one-eighty" is stale. LIKELY
  - "Supposedly takes 23 minutes to get back into deep work" -> this is an old (Gloria Mark) stat. Cite it or soften it.
- Update plan:
  1. Rebuild the picks: XM6 (top), QC Ultra 2nd Gen, AirPods Max 2 at $549, and XM5 as the value pick. Remove Bose 700 and pick a replacement call-focused headset.
  2. Update the comparison table (battery, weight, prices) and all affiliate slugs.
  3. Fix the FAQ price references and bump the year.

#### `gear/best-portable-chargers-power-banks` - Best Portable Chargers & Power Banks for Travel (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-01-19
- Outdated:
  - Flying rules section is now wrong and could get readers' gear confiscated or cause in-flight violations. Since 2026-03-27, ICAO rules for international flights limit passengers to two power banks in the cabin and ban charging them in flight. The IATA DGR 67th ed. (2026-01-01) bans charging power banks from seat power. Many airlines ban any in-flight use or overhead-bin storage (Singapore, Cathay, Thai, EVA, Emirates, Korean Air, Qantas, the Lufthansa Group since 2026-01-15, all Korean carriers). United has banned overhead-bin storage since 2026-03-01, and Japan banned in-flight use from April 2026. The FAQ "Carry-on is fine. Never had issues" and "Most airlines allow 2 per passenger" need rewriting. VERIFIED (https://www.airlineratings.com/articles/new-airline-power-bank-rules-what-passengers-need-to-know-, https://yourmileagemayvary.com/2026/02/25/power-bank-rules-flights-2026-ban/)
  - China CAAC requires 3C-certified power banks on domestic flights (since June 2025). This matters for nomads flying in China. LIKELY (knowledge)
  - Anker safety recalls: about 1.16M PowerCore 10000 (A1263) units were recalled in June 2025, and about 481K more (A1647/A1652/A1257/A1681/A1689) in September 2025. The article should tell readers to check serials. The Anker 737 is not on the list. VERIFIED (https://www.cpsc.gov/Recalls/2025/Anker-Power-Banks-Recalled-Due-to-Fire-and-Burn-Hazards-Manufactured-by-Anker-Innovations-1)
  - Anker 622 MagGo (7.5W) and Belkin BoostCharge Pro (15W) -> Qi2 and Qi2.2 (15W/25W) magnetic banks are now standard. Current options include the Anker MagGo Qi2 line and Belkin Qi2 banks. "iPhone 12/13/14/15/16" should add the 17. "MagSafe 15W max" -> MagSafe charges at up to 25W on iPhone 16/17. LIKELY (knowledge)
  - Anker 737 -> Anker's current flagship is the Anker Prime line (for example the 26,250mAh 300W model). LIKELY
  - Zendure SuperTank Pro and Goal Zero Sherpa 100PD -> likely discontinued or hard to find. Zendure pivoted to home energy. LIKELY (unverified)
  - Mophie Powerstation XXL (18W) is weak by 2026 standards. "MacBook Air M3: 30W" reference is outdated.
- Update plan:
  1. Rewrite the "Don't Get Your Power Bank Confiscated" section and FAQ around 2026 ICAO/IATA/airline rules: two-bank limit, no in-flight charging or use on many carriers, no overhead bins, 3C in China. Add a "last checked" date.
  2. Add a recall-check callout, then replace the MagGo/Belkin picks with Qi2/Qi2.2 models and verify the Zendure/Goal Zero availability.
  3. Consider the Anker Prime as the laptop pick, re-price everything and bump the year.

#### `gear/best-standing-desks` - Best Standing Desks for Home Office (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-11-13
- Outdated:
  - The #1 pick, Uplift V2, has been replaced. The UPLIFT V3 launched mid-2025, replacing both the V2 and V2 Commercial. It starts at $699, has a 22.6-48.7 in. range, 2 in./sec speed and about 30% less wobble. VERIFIED: https://www.upliftdesk.com/blog/next-chapter-uplift-standing-desk/, https://standingdeskreference.com/desks/uplift-v3/
  - Fully Jarvis: Fully.com shut down in April 2025. The Jarvis is now sold only via Herman Miller/DWR in limited configs (laminate listed at $1,245, on sale $933). The /go/fully link and the $559 price are dead or wrong. Warranty support for older Fully units is gone. VERIFIED: https://standingdeskreference.com/posts/jarvis-discontinued-replacement/, https://store.hermanmiller.com/standing-desks/jarvis-laminate-standing-desk/2548841.html
  - IKEA BEKANT sit/stand is discontinued and replaced by the MITTZON series. VERIFIED: https://www.plaen.co/posts/ikea-bids-farewell-to-bekant-welcomes-mittzon-office-series, https://www.btod.com/blog/ikea-bekant-review/
  - Autonomous SmartDesk Pro, the "budget pick" at $399-499, now runs $649-999, and the Core is $499. VERIFIED: https://standingdeskreference.com/desks/autonomous-smartdesk-pro/
  - FlexiSpot E7 pricing and lineup changed: the E7 frame lists at $339, and the E7 Pro ($399-499, 440 lb, 50.6 in. max) and E7 Plus are now the relevant comparisons. VERIFIED: https://www.remoteofficeguy.com/flexispot-e5-vs-e6-vs-e7/
  - Secretlab Magnus Pro is listed at $749. It now starts at $799 (XL $949), and Secretlab also added the MAGNUS Evo sit-stand. VERIFIED: https://secretlab.co/products/magnus-pro, https://tech.yahoo.com/computing/articles/secretlab-magnus-evo-sit-stand-170000416.html
  - The Branch Standing Desk at $999 needs rechecking, since Branch now leads with the Duo at $499-599 and a Four Leg desk. VERIFIED (lineup): https://standdesklab.com/best/best-branch-standing-desk/
  - The FAQ still says "Fully" has minimal wobble.
- Update plan:
  1. Rebuild the top 3: UPLIFT V3 as best overall, FlexiSpot E7 Pro as value, and a new sub-$400 budget pick (FlexiSpot E5 or SmartDesk Core). Remove or replace the Jarvis and BEKANT, or swap in IKEA MITTZON.
  2. Reprice and re-spec the full comparison table and fix the /go/ links (uplift, fully, ikea).
  3. Update the FAQ and "What I'd actually buy", and add a line on tariff-era pricing and sales cadence. Bump the title.

#### `gear/best-wireless-earbuds-remote-work` - Best Wireless Earbuds for Remote Work Calls (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-07-19
- Outdated:
  - Top pick AirPods Pro 2 -> AirPods Pro 3 (2025-09-19, $249, heart-rate sensing, 2x ANC versus Pro 2). VERIFIED (https://www.macrumors.com/2025/09/09/apple-announces-airpods-pro-3/)
  - Android pick Sony WF-1000XM5 ($299) -> WF-1000XM6 (launched 2026-02-23, $329.99). VERIFIED (https://www.headphonesty.com/2026/01/sony-wf-1000xm6-release/)
  - "Best for calls" Jabra Elite 85t -> Jabra exited consumer earbuds in 2024, and the Elite line is discontinued. The 85t itself is a 2020 product. VERIFIED (https://www.androidauthority.com/jabra-elite-discontinued-3450815/)
  - Galaxy Buds2 Pro -> Buds3 Pro (2024) and newer. Bose QC Earbuds II -> QC Ultra Earbuds (2023) and 2nd Gen (2025). AirPods 3 -> AirPods 4 (2024, with an ANC variant at $179). Soundcore Liberty 4 -> Liberty 4 Pro/Liberty 5. Sony LinkBuds S -> LinkBuds Fit/Open (2024). LIKELY (knowledge, high confidence)
  - Nearly every product in the 8-row table is superseded or discontinued.
- Update plan:
  1. Rebuild all 8 picks with current models (AirPods Pro 3, WF-1000XM6, Buds3 Pro or newer, QC Ultra Earbuds 2nd Gen, AirPods 4 ANC, a Soundcore Liberty 5-class budget pick, and a new calls pick such as Jabra enterprise or Poly Voyager Free 60).
  2. Rewrite the comparison table and FAQ (the FAQ names the Jabra 85t and AirPods Pro 2).
  3. Bump the year.

#### `tools/best-ai-writing-assistants-for-content-creators` - Best AI Writing Assistants for Content Creators (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-12-08
- Outdated:
  - The Copy.ai pick ("simple option, $49/mo Pro, great for freelancers") is out of date. In 2025 Copy.ai repositioned as a GTM (go-to-market) AI platform and dropped the old $36 Starter / $49 Pro plans. Fullcast acquired it in Oct 2025. It is no longer a writing tool for bloggers or freelancers. VERIFIED: https://www.eesel.ai/blog/copy-ai-pricing , https://www.allable.ai/blog/copy-ai-pricing/
  - Writesonic "$16/mo Individual, Article Writer 6.0, free tier 10k words" -> Writesonic pivoted to GEO (tracking brand visibility in AI search). Plans are now Lite $39/mo annual ($49 monthly), Standard $79, and Professional and up (GEO requires Professional or higher). The "$16 best value" claim, which the article's main recommendation rests on, is gone. VERIFIED: https://writesonic.com/pricing , https://www.eesel.ai/blog/writesonic-pricing
  - Jasper "$49/mo Creator tier, GPT-4 Turbo" -> the Creator tier is gone. Pro lists at about $69/seat/mo. "GPT-4 Turbo" is several model generations old. VERIFIED (price): https://contentpen.ai/blog/jasper-ai-pricing . LIKELY (model naming).
  - The "My setup: Writesonic $16 + Copy.ai free + ChatGPT Plus $20 = $36/mo" math is invalid.
  - ChatGPT and Claude are dismissed as "no templates, no workflow structure". In 2026 both have projects, custom instructions, memory, canvas/artifacts and style or brand-voice features, and they are the default tools for most creators. Gemini (bundled into Google Workspace since Jan 2025) is not mentioned. LIKELY.
  - The pricing table (Jasper $588/yr, Writesonic $192/yr, Copy.ai $588/yr, Frase $15) is all stale. Frase and Rytr pricing: LIKELY changed, so re-check.
  - Missing: Google AI Overviews / AI Mode changing SEO content strategy, Google's position on scaled AI content (spam policies), and AI-detector unreliability. The article starts with "Used ChatGPT ... last month".
- Update plan:
  1. Rebuild the shortlist around what creators actually use in 2026: ChatGPT / Claude / Gemini (general assistants), Jasper (brand voice for teams), plus 1-2 SEO writing tools that still sell to individuals (for example Surfer, Frase, or Writesonic Lite if it still fits). Drop Copy.ai as a pick, or move it to a "pivoted to sales/GTM" note.
  2. Redo the quick picks, the full table, the "Real Numbers" section and the FAQ prices from vendor pages.
  3. Add a section on AI search (AI Overviews, GEO) and update the detection section.

#### `tools/best-business-vpn-remote-teams` - Best Business VPN Solutions for Remote Teams (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-02-15
- Outdated:
  - The #2 pick "Perimeter 81, $8/user/mo, min 5 users" is out of date. Check Point acquired Perimeter 81 in 2023, and it is now Check Point Harmony SASE with custom, enterprise-oriented pricing. The self-serve $8 plan and the brand no longer exist, which also breaks the quick picks, the feature table, the pricing table, the compliance notes and the bottom line. VERIFIED: https://www.peerspot.com/products/check-point-harmony-sase-formerly-perimeter-81-reviews , https://en.wikipedia.org/wiki/Perimeter_81
  - "Cisco AnyConnect" was renamed Cisco Secure Client (2022). LIKELY (well known).
  - Twingate "$5/user/mo" -> Teams is listed at around $10/user (some sources still show $5). Business is $10. The Starter free tier (5 users) still exists. VERIFIED (range): https://www.saasworthy.com/product/twingate/pricing
  - NordLayer "$8/user/mo" -> tiered plans (Lite / Core / Premium) at different price points. LIKELY, verify.
  - OpenVPN Access Server "$15/connection one-time" -> it uses annual subscriptions per connection. LIKELY.
  - Missing: the 2024-2026 shift from traditional VPN to ZTNA/SASE, driven by the Ivanti, Fortinet and Cisco VPN appliance exploits. "Zero trust" is only a column here. The backlog already has a zero-trust explainer idea to link to.
- Update plan:
  1. Replace Perimeter 81 with a current mid-market option. Candidates: Check Point Harmony SASE (noted as enterprise), Tailscale, Netbird, or Cloudflare One. Rename Cisco.
  2. Rebuild the pricing-by-team-size table from current vendor pricing, and reframe the article as "business VPN vs ZTNA in 2026".
  3. Recheck the compliance claims (SOC 2, HIPAA BAAs) per vendor.

#### `tools/best-online-course-platforms` - Best Online Course Platforms for Creators (2025)

- Severity: CRITICAL | Effort: L | pubDate 2025-02-23
- Outdated:
  - The top pick Teachable is recommended mainly for its "solid free tier" and the advice "Teachable's free tier is where I'd begin". Teachable no longer has a free plan (7-day trial only). The lineup is Starter $39/mo ($29 annual, 7.5% fee), Builder $89 ($69), Growth $189 ($139) and Custom. The article's "Basic $59 5% / Pro $159 / Pro Plus $249" plans are gone. VERIFIED: https://www.teachable.com/pricing , https://www.ruzuku.com/compare/teachable-pricing
  - Thinkific "free plan for one course" is gone (30-day trial only). After the Aug 2026 increase, Basic is $54/mo ($40 annual), Start $109 ($82) and Grow $219 ($164). Thinkific now charges 1-5% on third-party processors. So the "zero transaction fees on all plans" claim is no longer fully true. VERIFIED: https://www.ruzuku.com/compare/thinkific-pricing
  - Kajabi "Basic $149 / Growth $199 / Pro $399" -> Basic $179/mo ($143 annual), Growth $249 ($199) and Pro $499 ($399), restructured in Jan 2026. Kickstarter was removed from public pricing, and platform fees now apply on third-party processors. VERIFIED: https://www.ruzuku.com/compare/kajabi-pricing
  - Gumroad "10%" -> 10% + $0.50 per sale, and 30% for sales through Discover. VERIFIED: https://gumroad.com/help/article/66-gumroads-fees
  - The "How to choose > Free to start? Gumroad, Thinkific Free or Teachable Free" advice is wrong for 2 of 3 items.
  - Udemy "57 million students" is an old figure (now 80M+). Podia pricing and plan names have changed. LIKELY.
- Update plan:
  1. Rework the picks. Teachable's free-tier rationale no longer holds, so re-evaluate the #1 pick (the options with real free plans in 2026 need checking: Podia, Payhip, Gumroad, Kit Commerce).
  2. Rebuild every price and fee in the quick picks, the full table, the reviews, "How to choose by budget" and the FAQ.
  3. Add a 2026 "platform fees on third-party processors" note, which is a trend across Thinkific and Kajabi.

#### `blog/tax-tips-remote-workers` - Remote Work Taxes: The No-BS Guide (2025)

- Severity: CRITICAL | Effort: M | pubDate 2025-02-09
- Outdated:
  - "Foreign Earned Income Exclusion lets you exclude up to $126,500 (2024)" -> $132,900 for 2026 ($130,000 for 2025). VERIFIED: https://www.irs.gov/newsroom/irs-releases-tax-inflation-adjustments-for-tax-year-2026-including-amendments-from-the-one-big-beautiful-bill
  - FBAR non-willful penalty "up to $12,909 per account" -> $16,536 (inflation-adjusted Jan 2025). After Bittner v. US (2023) it applies per form (per year), not per account. The article's "per account" is legally wrong. VERIFIED: https://www.greenbacktaxservices.com/knowledge-center/fbar-penalties/
  - "W-2 employees lost most deductions in 2018" -> OBBBA made this permanent. Say so. VERIFIED: https://tax.thomsonreuters.com/news/what-obbb-means-for-your-clients-itemized-deductions-2/
  - "Section 179 lets you deduct the full cost immediately": still true, but OBBBA also restored permanent 100% bonus depreciation. VERIFIED (BDO link in header)
  - Missing OBBBA items a 2026 freelancer expects: QBI 20% deduction made permanent; 1099-K threshold back to $20,000/200 transactions; 1099-NEC/MISC threshold rising to $2,000 for 2026 payments; SALT cap raised to $40,000. LIKELY
  - Byline issue: "Yeah, I'm a CPA" claims a professional credential. This conflicts with the FloatJet Editorial Team byline policy and is a YMYL trust risk. Remove it. VERIFIED (project memory: personas are fictional)
- Update plan: 1) Update the FEIE and FBAR figures and the per-form rule. 2) Add a "What changed for 2026 (OBBBA)" box. 3) Remove the CPA claim.

#### `gear/best-compact-desks-small-office` - Best Compact Desks for Small Home Offices (2025)

- Severity: CRITICAL | Effort: M | pubDate 2025-01-20
- Outdated:
  - The top pick "Branch Duo Desk" is described as a fixed-height "Standard" desk at $349 with a 7-year warranty. The Branch Duo is actually a dual-motor standing desk: $499 (36x24) or $599 (48x24), 28-47.8 in. range, 10-year warranty. This is factually wrong. VERIFIED: https://www.branchfurniture.com/products/duo-standing-desk, https://standdesklab.com/best/best-branch-standing-desk/
  - "Autonomous SmallDesk" at $349 with a 2-year warranty does not exist under that name. The 43x24 size is the SmartDesk Core small top at $499. VERIFIED: https://www.autonomous.ai/small-standing-desk, https://www.workwhilewalking.com/autonomous-smartdesk-core-standing-desk-workstation-reviews-2
  - "FlexiSpot E7 Small" at $479: the E7 frame lists at $339 ($299 on promo), and the E7 Pro ($399-499) is now the lineup's value sweet spot. VERIFIED: https://www.remoteofficeguy.com/flexispot-e5-vs-e6-vs-e7/
  - "ApexDesk Elite Compact": ApexDesk is barely available or defunct as a US brand. LIKELY
  - Budget desk prices (IKEA MICKE $89, Zinus $99, Walker Edison $189) are probably 10-25% higher after tariffs. LIKELY
- Update plan:
  1. Reclassify the Branch Duo as a compact standing desk with correct price and specs. Pick a real fixed-height design pick for the "Minimal design" slot.
  2. Replace "Autonomous SmallDesk" with SmartDesk Core 43x24 ($499), and replace or drop ApexDesk. Add FlexiSpot E7 Pro/E5 compact options.
  3. Reprice every row, update the recommendation block, and bump the title to 2026.

#### `gear/standing-desk-cost-guide` - How Much Does a Standing Desk Really Cost? (2025 Guide)

- Severity: CRITICAL | Effort: M | pubDate 2025-03-24
- Outdated:
  - The article is built around price tiers that are now wrong:
    - Autonomous SmartDesk Core "at two ninety-nine" as the best under $300 is now $499. VERIFIED: https://standingdeskreference.com/desks/autonomous-smartdesk-pro/
    - Uplift V2 has been replaced by the V3 at $699+. VERIFIED: https://www.upliftdesk.com/blog/next-chapter-uplift-standing-desk/
    - Fully Jarvis: the brand shut down in April 2025. "Fully Jarvis Bamboo" as the "Nine hundred plus" pick is only available via Herman Miller. VERIFIED: https://standingdeskreference.com/posts/jarvis-discontinued-replacement/
    - IKEA BEKANT "cheapest motorized at $399-549" is discontinued (MITTZON replaced it). VERIFIED: https://www.plaen.co/posts/ikea-bids-farewell-to-bekant-welcomes-mittzon-office-series
    - FlexiSpot E7 "at $479-599" now has a frame list of $339 (about $299 promo), which makes it budget-tier. VERIFIED: https://www.remoteofficeguy.com/flexispot-e5-vs-e6-vs-e7/
  - The premium tier table example "Jarvis, Fully, Branch" is wrong on two counts (Jarvis and Fully are the same product, and the brand is dead).
  - Herman Miller Motia at $1,295 needs checking, since HM's lineup and prices changed. LIKELY
  - The "Real Total" worked example ($709) needs recalculating.
  - No mention of tariffs, which is the main 2025-2026 price story. A 2026 reader will expect it.
- Update plan:
  1. Rebuild all three tiers with 2026 prices (budget: FlexiSpot E5/E7, SmartDesk Core; mid: E7 Pro, UPLIFT V3; premium: Branch, Herman Miller, Secretlab).
  2. Add a short "Why prices moved in 2025-2026" section (tariffs, sales cadence) and redo the cost-per-year math.
  3. Change the title to "(2026 Guide)" and sync with best-standing-desks.

#### `guides/digital-nomad-visa-portugal` - Portugal Digital Nomad Visa 2025: How to Apply

- Severity: CRITICAL | Effort: M | pubDate 2025-09-04
- Outdated:
  - Income requirement "three thousand forty euros" (4x the old EUR 760 minimum wage, the 2023 figure) -> 2026 minimum wage is EUR 920, so the D8 threshold is EUR 3,680/month gross. Each extra adult adds EUR 460 and each child adds EUR 276. VERIFIED (https://globallawexperts.com/portugal-d8-visa-requirements-2026-income-e3680-documents-aima-process-timelines/, https://www.jobbatical.com/blog/portugal-digital-nomad-visa-d8-guide)
  - Savings requirement not mentioned -> 2026 guides list proof of savings of about 12x minimum wage (EUR 11,040 for a single applicant). VERIFIED (same jobbatical/imin sources)
  - D7 income "around seven sixty monthly" -> EUR 920/month in 2026 (100% of minimum wage). VERIFIED (https://www.msplawyer.io/portugal-d7-d8-visa-requirements-2026/)
  - "Citizenship possible after five years" (body and FAQ) -> Lei Organica 1/2026 took effect on 19 May 2026. Naturalization now takes 10 years of residence (7 for EU/CPLP nationals), counted from issue of the first residence card. Applications filed before 19 May 2026 keep the old rules. This is now the most harmful error on the page. VERIFIED (https://www.sovereigngroup.com/news/portugal-nationality-law-update/, https://immigrantinvest.com/insider/portugal-citizenship-law/)
  - "Initial permit is one year, renews for two year periods" -> The D8 temporary-stay option (up to 1 year) and the residence option (a 2-year permit, then 3-year renewals) should be explained as two separate options. LIKELY (knowledge; confirm on vistos.mne.gov.pt)
  - The source link is on imigrante.sef.pt. SEF was dissolved in October 2023 (AIMA + PSP/GNR) -> link to vistos.mne.gov.pt and aima.gov.pt instead. LIKELY
  - AIMA process "two to four weeks after the appointment" -> AIMA had large backlogs through 2024-2026 and many applicants waited months for appointments or cards. Timelines should be softened. LIKELY
  - NHR "closed in 2024, check for any successor programs" -> The successor, IFICI ("NHR 2.0", 20% flat rate for qualifying tech, research and innovation roles), exists and should be named with its eligibility limits. LIKELY
  - Lisbon cost-of-living figures (1-bed EUR 800-1,400) look low for 2026 central Lisbon rents. LIKELY
  - Title and body say "2025" -> 2026.
- Update plan:
  1. Rewrite the income and savings sections with the 2026 minimum-wage math (EUR 920 x 4) and a note that the figure resets every January.
  2. Replace every "citizenship after five years" claim with the 10-year rule under the new nationality law, plus the transitional note. Keep permanent residency at 5 years.
  3. Fix the SEF link, add IFICI, soften AIMA timelines, refresh the cost table, and retitle to 2026.

#### `guides/digital-nomad-visa-spain` - Spain Digital Nomad Visa 2025: How to Apply

- Severity: CRITICAL | Effort: M | pubDate 2025-11-24
- Outdated:
  - Income "two thousand three hundred thirty four euros" (200% of the 2023 SMI) -> Royal Decree 126/2026 (17 Feb 2026) raised the SMI to EUR 1,221 x 14 payments. The DNV threshold is now about EUR 2,849/month for a single applicant. VERIFIED (https://www.jobbatical.com/blog/spain-digital-nomad-visa-income-smi-increase, https://startupvisa.barcelona/blog/digital-nomad-family-income-2026)
  - Family add-ons "eight seventy five" per spouse and "two ninety two" per child -> 75% of SMI (about EUR 1,068) for the first dependent and 25% (about EUR 356) for each extra one, using the 12-month equivalent. Sources round these differently, so show the formula as well as the numbers. VERIFIED (formula) / LIKELY (exact euros)
  - The "Who Can Apply" and FAQ numbers conflict with each other as well as being stale. Both need one source of truth.
  - Spain's new Immigration Regulation (RD 1155/2024) took effect on 20 May 2025 and changed some residence procedures and renewals. The article predates any mention of it. LIKELY
  - "Visa fee around eighty euros, TIE about sixteen" -> the fee depends on nationality and consulate, and the TIE fee has risen a little. Frame it as "check your consulate". LIKELY
  - Beckham Law "flat twenty four percent up to 600k, previous five years" -> this is still broadly right. Since the 2023 Startups Law the look-back is 5 years (it used to be 10). No change needed beyond a "verify" note. LIKELY
  - Title and body say "2025" -> 2026.
- Update plan:
  1. Rebuild the income section around "200% of SMI" with a 2026 table (single, +1, +2 dependents). Note that the SMI is set yearly by royal decree.
  2. Add a short "what changed in 2025-2026" box: the new SMI, the new immigration regulation, and EES border registration.
  3. Retitle to 2026 and reconcile the FAQ with the body.

#### `guides/expense-home-office-furniture` - How to Expense Home Office Furniture: Complete Guide (2025)

- Severity: CRITICAL | Effort: M | pubDate 2025-08-10
- Outdated:
  - "Bonus depreciation ... sixty percent for 2024, forty percent for 2025, twenty percent for 2026, then it phases out" -> wrong. OBBBA restored permanent 100% bonus depreciation for property acquired after Jan 19, 2025. VERIFIED: https://www.bdo.com/insights/tax/one-big-beautiful-bill-act-expands-100-depreciation-expensing-opportunities
  - "The 2024 limit is over a million bucks" and "deduct thirteen hundred on your 2024 taxes" -> Section 179 is $2.5M (2025, indexed for 2026). Use current tax years. VERIFIED (same source)
  - "Not at the federal level through 2025" (FAQ and body, twice) -> permanent under OBBBA. VERIFIED: https://tax.thomsonreuters.com/news/what-obbb-means-for-your-clients-itemized-deductions-2/
  - The state list (California, New York, Pennsylvania) still allows employee deductions. Re-check it for 2026 conformity. LIKELY
- Update plan: 1) Rewrite the Bonus Depreciation and Section 179 sections. 2) Replace every "2024" and "through 2025" reference. 3) Add a one-line "de minimis $2,500 safe harbor" explanation.

#### `guides/freelancer-tax-deductions-guide` - Freelancer Tax Deductions: Complete Guide (2025)

- Severity: CRITICAL | Effort: M | pubDate 2025-04-01
- Outdated:
  - Mileage "67 cents per mile currently" / "sixty-seven cents each for 2024" -> 72.5 cents (Jan-Jun 2026), then 76 cents from July 1, 2026. VERIFIED: https://www.irs.gov/newsroom/irs-sets-2026-business-standard-mileage-rate-at-725-cents-per-mile-up-25-cents
  - "Section 179 ceiling sits around 1.16 million for 2024" -> $2.5M (OBBBA, indexed). Also add permanent 100% bonus depreciation. VERIFIED (BDO)
  - Solo 401(k) "twenty-three thousand" / "sixty-nine grand for 2024", SEP "$69,000", IRA "$7,000 + $1,000" -> 2026: $24,500 / $72,000 / IRA $7,500 + $1,100 catch-up. VERIFIED: https://www.irs.gov/newsroom/401k-limit-increases-to-24500-for-2026-ira-limit-increases-to-7500
  - Health insurance section: "chops down self-employment taxes too" -> wrong. The self-employed health insurance deduction lowers income tax (AGI), not SE tax. LIKELY (well-established rule)
  - Missing: the QBI 20% deduction (made permanent by OBBBA), which is the biggest deduction most freelancers get. Also missing: 1099-K back to $20k/200, 1099-NEC threshold $2,000 from 2026. LIKELY
- Update plan: 1) Replace every 2024 figure with 2026 values. 2) Fix the SE-tax error. 3) Add QBI and a short "OBBBA changes" box.

#### `guides/retirement-savings-freelancer` - How to Set Up Retirement Savings as a Freelancer (2025)

- Severity: CRITICAL | Effort: M | pubDate 2025-03-08
- Outdated:
  - Every limit is from 2024: Solo 401(k) $23,000 / $69,000 / $76,500; IRA $7,000 + $1,000; SIMPLE $16,000 + $3,500. For 2026: $24,500 employee, $72,000 total, catch-up 50+ $8,000, age 60-63 super catch-up $11,250, IRA $7,500 + $1,100, SIMPLE $17,000. VERIFIED: https://www.irs.gov/newsroom/401k-limit-increases-to-24500-for-2026-ira-limit-increases-to-7500 and https://www.irs.gov/pub/irs-drop/n-25-67.pdf
  - Roth IRA phase-out "around $146k single, $230k married" -> $153k-$168k single for 2026 (MFJ about $242k-$252k). VERIFIED (single): https://investor.vanguard.com/investor-resources-education/iras/roth-ira-income-limits
  - "Plan must exist by December 31" and "Employee contributions must be done by December 31" -> SECURE 2.0 lets sole proprietors and single-member LLCs set up a new Solo 401(k) after year-end and make first-year employee deferrals up to the unextended tax deadline. The article tells readers they have missed an option they still have. VERIFIED: https://thelink.ascensus.com/articles/2023/3/15/retroactive-first-year-elective-deferrals-for-sole-proprietors
  - SEP "Traditional only. No Roth flavor" and SIMPLE "No Roth" -> SECURE 2.0 allows Roth SEP and SIMPLE contributions where the provider supports them. LIKELY
  - Comparison table shows SIMPLE "$19,500" (16,000 + 3,500 mixed together), which is inconsistent. VERIFIED (file content)
  - SEP vs Solo example ($18,587 vs $41,587) uses 2024 limits. Recompute with $24,500. LIKELY
- Update plan: 1) Replace every limit with 2026 values and add the 60-63 super catch-up. 2) Rewrite the deadline guidance for the SECURE 2.0 retroactive first-year rule. 3) Fix the Roth SEP/SIMPLE statements and the table.

#### `tools/best-accounting-software-freelancers` - Best Accounting Software for Freelancers (2025)

- Severity: CRITICAL | Effort: M | pubDate 2025-07-29
- Outdated:
  - "QuickBooks Self-Employed" is the #1 pick and "My Picks" winner -> discontinued for new sign-ups in 2024, replaced by QuickBooks Solopreneur at $20/mo (not $15 / $25 TurboTax bundle). VERIFIED (https://quickbooks.intuit.com/r/product-update/quickbooks-self-employed-vs-quickbooks-solopreneur/, https://fitsmallbusiness.com/quickbooks-solopreneur-review/)
  - "Fiverr Workspace" listed as a tool ($24/mo, free for Fiverr sellers) -> AND.CO / Fiverr Workspace shut down on March 1, 2026. VERIFIED (https://www.plutio.com/blog/and-co-shutting-down-migration-guide, https://nvoyce.ai/blog/fiverr-workspace-alternatives-2026)
  - Wave "Completely free... Bank connections... Receipt scanning" -> automatic bank imports now require Wave Pro (about $16-19/mo); receipt scanning is Pro or an $8/mo add-on. Free Starter needs manual CSV import. VERIFIED (https://www.nerdwallet.com/business/software/reviews/wave-accounting, https://www.waveapps.com/pro)
  - FreshBooks "$17 / $30 / $55" -> now about $23 Lite / $43 Plus / $70 Premium monthly (roughly $21 / $38 / $65 on annual). VERIFIED (https://costbench.com/software/accounting/freshbooks/)
  - Xero "$42-78/mo" and "entry tier 20 invoices" -> US plans $25 Early / $55 Growing / $90 Established, rising Oct 1, 2026 to $27 / $59 / $97; multicurrency only on Established. VERIFIED (https://www.numerawisesolutions.com/xero-price-increase/, https://costbench.com/software/accounting/xero/)
  - HoneyBook "$16/mo" -> HoneyBook repriced in 2024-2025 (Starter roughly $29-36/mo). LIKELY
  - Bonsai "$21 / $32" -> Bonsai repriced (Basic about $25 monthly, Essentials about $39). LIKELY
  - "AI categorizes most stuff" is now table stakes; missing AI bookkeeping features (Intuit Assist, Xero JAX / Just Ask Xero, FreshBooks AI). LIKELY
- Update plan:
  1. Replace QBSE with QuickBooks Solopreneur throughout (new price, features, Schedule C / TurboTax flow) and re-evaluate whether it still deserves "most freelancers" pick.
  2. Remove Fiverr Workspace (add a one-line "shut down March 2026" note) and swap in a live alternative (e.g., Plutio, Moxie, or Zoho Books).
  3. Rewrite Wave section (free tier now manual-import only), update all prices, bump title/description to 2026.

#### `tools/best-expense-tracking-apps` - Best Expense Tracking Apps for Digital Nomads in 2025

- Severity: CRITICAL | Effort: M | pubDate 2025-04-02
- Outdated:
  - Mint is listed as one of the "Eight Worth Checking" with features described in present tense ("Completely free") -> Mint shut down March 2024; users moved to Credit Karma. LIKELY (well documented; the site's own budgeting article already says "RIP")
  - QuickBooks Self-Employed is "Best for tax", in table and FAQ ("Best tracker for nomads: Expensify or QuickBooks Self-Employed") -> discontinued, replaced by QuickBooks Solopreneur ($20/mo). VERIFIED (https://quickbooks.intuit.com/r/product-update/quickbooks-self-employed-vs-quickbooks-solopreneur/)
  - Wave "Best free option... Bank and credit card connections. Receipt scanning" -> bank sync and receipt scanning are paid now. VERIFIED (https://www.nerdwallet.com/business/software/reviews/wave-accounting)
  - YNAB "ninety nine yearly" -> $109/yr ($14.99/mo). VERIFIED (https://www.ynab.com/pricing)
  - Expensify "Free ten SmartScans / Collect $5 / Control $9" -> Expensify reworked plans in 2024-2025 (New Expensify, Collect and Control with card-usage discounts; free tier changed). LIKELY
  - Shoeboxed ($18/$36/$66) and Rydoo ($10) prices likely moved. LIKELY
  - Missing: AI receipt capture now standard (e.g., Ramp/Brex free cards with receipt matching for solo businesses, Dext), QuickBooks Solopreneur mileage. LIKELY
- Update plan:
  1. Delete the Mint section and remove QBSE; add a real 8th pick (e.g., Dext, Ramp, or Monarch for personal+business).
  2. Correct Wave, YNAB, Expensify pricing and the comparison table.
  3. Retitle to 2026 and update the FAQ "best for nomads" answer.

#### `tools/best-static-site-hosting-for-developers` - Best Static Site Hosting for Developers (2025)

- Severity: CRITICAL | Effort: M | pubDate 2025-12-07
- Outdated:
  - Netlify free tier "100GB bandwidth, 300 build minutes", Pro "$19/month per member, 400GB" -> since Sept 4, 2025 all new accounts are on credit-based plans: Free (300 credits), Personal $9 (1,000 credits), Pro $20 (3,000 credits, no per-seat charge since April 2026). Bandwidth costs 10 credits/GB, deploys 15 credits each. Old numbers are "Legacy" plans only. VERIFIED (https://www.netlify.com/changelog/netlify-pricing-update-introducing-credit-based-plans/, https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/)
  - The FAQ "Netlify and Vercel charge by the GB after 100GB" is wrong for Netlify new accounts (credits). VERIFIED (same source)
  - Cloudflare Pages presented as the Cloudflare option -> Cloudflare now says new projects should start on Workers with static assets; Pages is supported but all new investment goes to Workers. VERIFIED (https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)
  - Missing: Cloudflare acquired the Astro team (Jan 2026). Very relevant for an article that benchmarks an Astro site and whose own site runs Astro. VERIFIED (https://www.cloudflare.com/press/press-releases/2026/cloudflare-acquires-astro-to-accelerate-the-future-of-high-performance-web-development/)
  - Vercel "6000 build minutes free", Pro "$20/member" -> Vercel moved to usage credits on Pro (Pro includes $20 monthly usage credit) and Fluid compute; Hobby limits restated. LIKELY
  - Netlify "Identity/auth" listed as a plus -> Netlify Identity deprecated (2025) in favor of third-party auth. LIKELY
  - Gatsby in framework table rated "Excellent" -> Gatsby effectively in maintenance mode since Netlify acquisition (2023). LIKELY
  - Render "Free PostgreSQL databases" -> free Postgres instances expire after 30 days. LIKELY
  - Description: "what actually matters for static site hosting in 2025"; build times "measured December 2024". VERIFIED (in file)
- Update plan:
  1. Rewrite the Netlify section and pricing breakdown for credit-based plans (with a worked example: how many GB / deploys fit in 300 credits).
  2. Reframe the Cloudflare pick as "Cloudflare Workers (static assets) / Pages", mention the Astro acquisition.
  3. Refresh Vercel pricing, drop Gatsby row or mark as legacy, re-run the build-time test with a 2026 date.

#### `guides/can-you-write-off-home-office-equipment` - Can You Write Off Home Office Equipment? | FloatJet

- Severity: CRITICAL | Effort: S | pubDate 2025-11-28
- Outdated:
  - "Tax law changes from 2017 killed employee home office deductions through 2025" -> OBBBA made the suspension permanent. "Through 2025" suggests W-2 workers get it back in 2026, which is wrong. VERIFIED: https://tax.thomsonreuters.com/news/what-obbb-means-for-your-clients-itemized-deductions-2/
  - "Items under $2,500 usually get deducted in full ... through Section 179" -> this mixes up the $2,500 de minimis safe harbor with Section 179 (limit now $2.5M under OBBBA). "Bigger purchases get spread across several years" is also wrong now: 100% bonus depreciation and Section 179 allow a full first-year write-off. VERIFIED: https://www.bdo.com/insights/tax/one-big-beautiful-bill-act-expands-100-depreciation-expensing-opportunities
  - "April 2023" anecdote and a title with "| FloatJet" in the data field: fix the title (the layout probably appends the brand already). VERIFIED (articles.ts)
- Update plan: 1) Rewrite the Section 179 / de minimis / bonus paragraphs for OBBBA. 2) Replace "through 2025" with "permanently" (note the educator exception). 3) Clean up the title.

### HIGH

#### `blog/vpn-speed-comparison` - VPN Speed Comparison: Real Test Results (2025)

- Severity: HIGH | Effort: L | pubDate 2025-01-22
- Outdated:
  - All speed data is from late 2024/early 2025 tests. A "real test results" page needs dated, re-run results. The intro also says "twelve VPNs" but the table shows 6. VERIFIED (file content)
  - CTA claims "NordVPN (68% off)" and "Surfshark (81% off)", and "Surfshark under $3/month": promo percentages change often and are likely stale. They are an FTC accuracy risk on affiliate links. LIKELY
  - ExpressVPN "costs more, noticeably": ExpressVPN moved to new Basic/Advanced/Pro tiers in 2025 with lower entry pricing. LIKELY
  - Missing protocol developments: NordVPN's NordWhisper (2025) and post-quantum encryption rollouts (NordVPN, ExpressVPN Lightway PQ). LIKELY
- Update plan: 1) Re-run the tests (or relabel the date clearly) and match the "twelve" claim to the table. 2) Remove hard-coded discount percentages from CTA text. 3) Add a short post-quantum/protocol note.

#### `tools/best-email-marketing-tools` - Best Email Marketing Tools for Creators (2025)

- Severity: HIGH | Effort: L | pubDate 2025-09-29
- Outdated:
  - "ConvertKit" appears throughout (headings, TOC slug, tables). The brand became Kit in Oct 2024. LIKELY (widely known).
  - Kit Creator "$29/mo" -> $39/mo monthly ($33 annual) after a roughly 35% increase in Sept 2025. Pro is $79/mo ($66 annual). The article's "Creator Pro $59" is outdated. The free Newsletter plan still covers up to 10,000 subscribers. VERIFIED: https://www.emailtooltester.com/en/reviews/convertkit/pricing/ , https://www.passivekit.com/kit-pricing/
  - MailerLite "Best free option, 1,000 subs, 12,000 emails" -> it was cut to 500 subscribers on Sept 23, 2025, and then to 250 subscribers and 2,500 emails/mo in 2026. Paid plans rose 10-30%. The quick-pick label "Best free option" is now wrong. VERIFIED: https://www.mailerlite.com/help/free-plan-update-faq , https://www.audienceful.com/blog/mailerlite-price-increase
  - Mailchimp free "500 subs / 1,000 sends" -> 250 contacts and 500 sends/mo since Jan 2026. Automation was removed from the free tier by mid-2025. Essentials still starts at $13. VERIFIED: https://www.emailtooltester.com/en/reviews/mailchimp/pricing/
  - Beehiiv "Launch $39 / Scale $99 / Max $399" -> Launch is free to 2,500 subscribers, Scale is from $43/mo and Max from $96/mo, both annual. The plan names in the text are off (the paid plan is Scale, not Launch). VERIFIED: https://www.beehiiv.com/pricing
  - ActiveCampaign "Lite $29 / Plus $49 / Professional $149" -> the plans were restructured into Starter / Plus / Pro / Enterprise with different prices. LIKELY.
  - Flodesk "$38 flat, unlimited subscribers": Flodesk moved to subscriber-based tiers, so the "flat rate unlimited" USP is likely gone. LIKELY, verify.
  - "Twitter changes the algorithm" should say X. The ROI stat "$36-42 per $1" is an old Litmus figure, so cite a source and year.
- Update plan:
  1. Rename ConvertKit to Kit everywhere, including the TOC slug. Keep `/go/` links in mind.
  2. Rebuild the pricing tables, free-tier numbers, "Your budget" and "Your list size" guidance from vendor pages. MailerLite loses "best free option", and the fair candidates now are Kit (10k free) and Beehiiv (2,500 free).
  3. Re-verify the Flodesk and ActiveCampaign models, and add a one-line note on 2025-2026 price hikes as a trend.

#### `blog/best-banking-digital-nomads` - Best Banking for Digital Nomads (2025)

- Severity: HIGH | Effort: M | pubDate 2025-01-18
- Outdated:
  - Wise "$100-200/mo free ATM": Wise changed its ATM fee structure from May 1, 2026. The free allowance and fees now differ by region (for example, the EUR allowance went up to 250 and the fixed fee was dropped, but the percentage above the limit went up). Rewrite the table cell and body text. VERIFIED: https://fintechobserve.com/wise-atm-withdrawal-fees-change-2026/ and https://wise.com/help/articles/3GuSCwDgRqiYrsUc2eo7MN/atm-withdrawal-structure-and-fees
  - Wise "40+ currencies" and "local details in 10+ countries" -> re-check against the current Wise pricing page (the related guide says 50+, so the two articles contradict each other). LIKELY
  - Revolut "Premium $13/month": US Premium is about $9.99 and UK Premium about 7.99 GBP. The free plan's weekday exchange also has a fair-usage limit with a markup above it, not just a weekend markup. LIKELY
  - Revolut is moving toward a US bank. It has already restored crypto in 49 US states and plans a US bank in 2027. US readers need this context. VERIFIED: https://www.pymnts.com/news/banking/2026/revolut-wants-to-give-us-banking-customers-stablecoin-access/
  - Mercury "US only" understates it: from 2024 Mercury closed accounts for founders in many unsupported countries. Nomads should check eligibility. LIKELY
  - Charles Schwab "unlimited ATM refunds" is still true, but it effectively needs a US address. Schwab restricts accounts for people living in some countries. Add a caveat. LIKELY
  - Payoneer row "4 currencies" conflicts with the multi-currency guide ("7"). Reconcile the two. LIKELY
- Update plan: 1) Re-price every table row (Wise ATM 2026 structure, Revolut plan prices, Payoneer fees). 2) Add a "US readers" note on Revolut's US status and Schwab residency limits. 3) Reconcile the numbers with guides/multi-currency-banking-nomads.

#### `blog/best-travel-insurance-remote-workers` - Best Travel Insurance for Digital Nomads (2025)

- Severity: HIGH | Effort: M | pubDate 2025-05-13
- Outdated:
  - SafetyWing "Around $45/month" and "$45-70" -> Nomad Insurance Essential is $56.28 per 4 weeks for ages 10-39, with a $250 deductible. SafetyWing now sells Essential and Complete tiers, and the article shows neither. VERIFIED: https://safetywing.com/nomad-insurance
  - SafetyWing home-country rule "30 days every 90 days" -> confirm (the US limit is shorter). LIKELY
  - World Nomads "Up to $1M" medical and "$100-200/month" pricing: World Nomads prices per trip with plan-based limits. Check the numbers. LIKELY
  - Genki: now sells separate Explorer and Resident plans. Prices and names in the table are stale. LIKELY
  - Insured Nomads "Works with ACA requirements" is an unverified compliance claim. Remove it or source it. LIKELY
  - New rule to mention: Georgia has required health insurance for all visitors since Jan 1, 2026. It is a common nomad base and is linked from the destinations article. VERIFIED: https://ge.usembassy.gov/georgia-to-require-insurance-for-all-tourists-starting-1-1-2026/
- Update plan: 1) Re-quote every provider (table and "The numbers" lists). Split SafetyWing into Essential vs Complete. 2) Remove or source the ACA claim. 3) Add a "countries that now require insurance at entry" callout (Georgia, Schengen visas, Thailand DTV).

#### `blog/essential-travel-tech-nomads` - Essential Travel Tech for Digital Nomads (2025)

- Severity: HIGH | Effort: M | pubDate 2025-02-14
- Outdated:
  - "Laptop: MacBook Air M3" -> superseded twice: M4 (March 2025), then M5 (March 3, 2026, from $1,099, 16GB/512GB base). "Three years, zero issues" also clashes with the M3's 2024 launch date. VERIFIED: https://www.apple.com/newsroom/2026/03/apple-introduces-the-new-macbook-air-with-m5/
  - "Sony WH-1000XM5" -> the WH-1000XM6 launched in 2025. LIKELY
  - "AirPods Pro" plus "One Lightning for the AirPods" -> AirPods Pro 2 moved to USB-C in 2023, and AirPods Pro 3 launched Sept 2025. The Lightning cable advice is obsolete. LIKELY
  - "Logitech MX Anywhere 3" -> MX Anywhere 3S. LIKELY
  - "Anker 735 (65W)" -> newer Anker Nano/Prime GaN chargers. LIKELY
  - Power bank section: in 2025-2026 many airlines (Southwest, Emirates, Singapore Airlines, Korean carriers and others) banned using or charging power banks in flight, and China requires 3C marking. Anker also recalled over 1M power banks in June 2025. The "just under the limit" advice is incomplete. LIKELY
  - FAQ "8GB minimum" RAM -> 16GB is now the base on MacBook Air and most laptops. VERIFIED (Apple link above)
- Update plan: 1) Update the laptop, headphones, mouse and charger picks to current models. 2) Rewrite the cables list for USB-C only. 3) Add an airline power bank rules box (in-flight use bans, 100Wh, recall check).

#### `gear/best-desk-converters` - Best Standing Desk Converters (2025)

- Severity: HIGH | Effort: M | pubDate 2025-07-25
- Outdated:
  - "UPLIFT E7 Converter" is listed as Manual, $299, 35 lbs. It is actually the E7 Electric Standing Desk Converter: $619, 110 lb capacity, 21 in. lift, 15-year warranty. Factually wrong. VERIFIED: https://www.upliftdesk.com/e7-electric-standing-desk-converter/
  - Ergotron WorkFit-T (2014 design) is superseded by the WorkFit-TX (20 in. lift, independent keyboard tray). VERIFIED: https://www.workwhilewalking.com/ergotron-workfit-tx-convertible-standing-desk-review
  - Varidesk Pro Plus 36 is $429, not $395. Vari also sells a Pro Plus 36 Electric that belongs in the "best electric" slot. VERIFIED: https://www.remoteofficeguy.com/varidesk-pro-plus-36-review/, https://www.vari.com/varidesk-electric-sit-stand-converter/DC-PP36E.html
  - The intro says it "tested eight" converters but reviews seven. The coworker anecdote says "last year". Minor.
  - Other prices (FlexiSpot M2B $300, VIVO $140, FEZIBO $180) likely drifted. LIKELY
- Update plan:
  1. Fix the UPLIFT E7 row and review, moving it to "Best electric" or "Best premium electric". Swap the WorkFit-T for the WorkFit-TX.
  2. Reprice every row. Add a sentence noting that full frames like the FlexiSpot E5/E7 at $250-340 now undercut many converters, which changes the "converters are 30-50% cheaper" claim.
  3. Bump the title year.

#### `gear/best-ergonomic-chairs` - Best Ergonomic Chairs for Home Office (2025)

- Severity: HIGH | Effort: M | pubDate 2025-04-26
- Outdated:
  - HON Ignition 2.0 is listed at "$350+", "under four hundred". It now sells for about $450-500 (plus the 4.5% HON surcharge from May 2026). VERIFIED: https://seatedlab.com/hon-ignition-2-0-review/
  - "Secretlab Titan": the current model is the Titan Evo (the name has been in use since 2022), priced about $549+. LIKELY
  - Herman Miller Aeron "$1,395+" and Steelcase Leap "$1,199+": both brands raised list prices in 2025-2026 (the Aeron is now about $1,500+ and the Leap about $1,300+). LIKELY
  - The Branch Ergonomic Chair is now around $499 (the article says $449 and "under five hundred"). LIKELY
  - The Sihoo M18 is an older model. Sihoo's current popular budget picks are the Doro C300 and M57. LIKELY
  - "Some study said ergonomic seating cuts discomfort by half" has no citation. Either add a source or drop it.
- Update plan:
  1. Reprice all 10 chairs and fix the HON tier ("best under $400" no longer holds).
  2. Rename the Titan to Titan Evo and refresh the budget picks (Sihoo). Consider adding a 2025-2026 release such as the Steelcase Karman or Branch Ergonomic Chair Pro, after verifying.
  3. Add a source for the discomfort stat and bump the title.

#### `gear/best-external-ssds-for-remote-workers` - Best External SSDs for Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-12-08
- Outdated:
  - Prices are badly off because of the NAND shortage. T7 Shield 1TB "$90" / 2TB "$140-180" / 4TB "$300" -> reports show the 1TB T7 at about $180-190 and the Samsung.com 2TB T7 Shield listing at $574.99. The whole "cents per gig" section is invalid. VERIFIED (https://www.marksachetphotography.com/post/ssd-prices-just-went-insane-here-s-what-s-actually-going-on, https://tech-insider.org/ssd-prices-nand-shortage-2026/)
  - SanDisk is now an independent company (spun off from Western Digital in February 2025). The "WD" and "SanDisk" framing should reflect that. LIKELY (knowledge)
  - Missing: USB4/Thunderbolt 5 portable SSDs (3,000-4,000 MB/s class, for example SanDisk Extreme PRO USB4 and Crucial X10) and the Samsung T9 (2,000 MB/s). The FAQ says "Most laptops don't have [Gen 2x2]", but many 2025-2026 laptops and all M-series Macs now have USB4/Thunderbolt, which makes a USB4 pick highly relevant. LIKELY
  - FAQ "iPhones have limited external storage support" -> iPhone 15 Pro and later record ProRes directly to USB-C SSDs, and the iPhone 17 line supports external drives in Files. LIKELY
  - "Bangkok cafe last year" anecdote is fine.
- Update plan:
  1. Replace every price with live 2026 prices and add a note on the shortage. Consider stating ranges and not exact figures.
  2. Add a USB4/Thunderbolt pick and the Samsung T9, and rewrite the Gen 2x2 FAQ around USB4.
  3. Update the iPhone FAQ and bump the year.

#### `gear/best-laptops-for-video-editing-on-the-go` - Best Laptops for Video Editing on the Go (2025)

- Severity: HIGH | Effort: M | pubDate 2025-12-08
- Outdated:
  - Top pick MacBook Pro 14 M4 Pro ($1,999) -> superseded by the M5 Pro (launched 2026-03-11, from $2,199) and M5 Max (from $3,599). The affiliate slug is `macbook-pro-14-m4-pro`. VERIFIED (https://www.macworld.com/article/2942089/macbook-pro-m5-pro-max-release-specs-price.html)
  - ASUS ProArt P16 with RTX 4070 -> the 2025 refresh ships RTX 50-series (5070/5080/5090 laptop GPUs). LIKELY (knowledge)
  - Razer Blade 16 with i9-14900HX + RTX 4080 at 5.4 lbs -> the 2025 Blade 16 was redesigned (Ryzen AI 9 HX 370, RTX 5070 Ti/5080/5090, much thinner at about 4.6 lbs). The weight and battery complaints are now partly wrong. LIKELY (knowledge)
  - FAQ "eGPU ... Thunderbolt 4" -> Thunderbolt 5 is now on MacBook Pro M4 Pro/M5 Pro and on high-end Windows machines. LIKELY
  - Prices will be higher than listed because of 2026 memory costs (48GB/64GB configs especially). VERIFIED (cross-cutting)
- Update plan:
  1. Swap to MacBook Pro 14 M5 Pro (new price and specs, new affiliate slug).
  2. Update the ProArt P16 and Blade 16 to their current RTX 50-series configurations, weights and prices.
  3. Refresh the FAQ (RAM configs, Thunderbolt 5) and bump the year.

#### `gear/best-microphones-remote-meetings` - Best Microphones for Remote Meetings (2025)

- Severity: HIGH | Effort: M | pubDate 2025-09-12
- Outdated:
  - Top pick Shure MV7 ($249) -> superseded by the Shure MV7+ (2024, about $279, with USB-C, a touch panel and Real-time Denoiser). LIKELY (knowledge, high confidence)
  - "Blue Yeti" (best value, used in intro, table and bottom line, links `/go/blue-yeti`) -> Logitech retired the Blue brand in 2023. It now sells as the "Logitech G Yeti". VERIFIED (https://www.engadget.com/logitech-retires-the-blue-microphone-brand-083111975.html)
  - Audio-Technica AT2020USB+ -> replaced by the AT2020USB-X (2023). LIKELY
  - HyperX QuadCast S -> newer QuadCast 2 / QuadCast 2 S (2025). LIKELY
  - Rode NT-USB Mini -> still sold, but Rode's current lineup also includes the NT-USB+ and PodMic USB. Check availability. LIKELY
  - "Last year a client..." anecdote and the vague "Studies have actually shown this" claim (no citation) should be cited or softened.
- Update plan:
  1. Replace the MV7 with the MV7+ and rename Blue Yeti to Logitech G Yeti everywhere (check the affiliate slugs).
  2. Update the AT2020USB+ to the AT2020USB-X and the QuadCast S to the QuadCast 2 S, and re-price.
  3. Add a citation for the audio-trust study and bump the year.

#### `gear/best-monitors-remote-work` - Best Monitors for Remote Work (2025)

- Severity: HIGH | Effort: M | pubDate 2025-09-16
- Outdated:
  - Top pick Dell U2723QE ($620) -> replaced by the U2725QE (120Hz, 3000:1 enhanced IPS Black, Thunderbolt 4, about $580). VERIFIED (https://www.bhphotovideo.com/c/replacement_for/1696165-REG/dell_u2723qe_27_4k_uhd_lcd.html, https://www.cdw.com/product/dell-ultrasharp-u2725qe-led-monitor-4k-27/8298287)
  - Dell U3423WE ultrawide -> replaced by the U3425WE (120Hz, 2025). LIKELY (knowledge)
  - Several picks are 2018-2020 models that are likely end-of-life or hard to find: LG 27UK850-W (2018, successor 27UP850/27UQ850), LG 34WN80C-B (2019), BenQ PD2700U (2018, successor PD2706U), Philips 276E8VJSB (2018), ViewSonic VP2785-4K (2019), HP Z27k G3 (2020), and Samsung Odyssey G7 32" (2020). LIKELY
  - FAQ "60Hz is perfectly fine... Do not pay extra" -> in 2025-2026, 120Hz became standard on productivity monitors (Dell's new UltraSharps, for example). The advice is dated. LIKELY
  - Missing: affordable QD-OLED/WOLED productivity monitors, 5K 27" options for Mac users (for example the ASUS ProArt 5K and Samsung ViewFinity S9), and Thunderbolt hub monitors. LIKELY
- Update plan:
  1. Replace the U2723QE with the U2725QE and the U3423WE with the U3425WE.
  2. Audit the 2018-2020 models and replace any EOL pick with its current successor. Add a 5K Mac pick and an OLED mention.
  3. Rewrite the refresh-rate FAQ, re-price the dual-monitor combos and bump the year.

#### `gear/best-portable-monitors` - Best Portable Monitors for Digital Nomads (2025)

- Severity: HIGH | Effort: M | pubDate 2025-01-12
- Outdated:
  - Top pick ASUS ZenScreen MB16AC -> a 2018 model. The current ZenScreen lineup is the MB16ACV, MB16QHG and others. LIKELY (knowledge)
  - ZenScreen Touch MB16AMT (2019), Lepow Z1, Lenovo ThinkVision M14 (now M14d/M14t Gen 2), and Mobile Pixels DUEX Plus (now DUEX Max/Lite) -> older generations. Check availability and specs. LIKELY
  - Espresso Display -> the current line is the Espresso 15 Pro/17 Pro. Pricing changed. LIKELY
  - Missing the major 2025-2026 nomad trend: AR/XR glasses as virtual monitors (XREAL One/One Pro, VITURE). A reader searching this topic expects them. LIKELY
  - Missing: base M-series MacBooks (M1/M2 Air) support only one external display. Worth a note in "Work with my laptop?" LIKELY
  - "Lisbon last year" anecdote and "Windows from 2018ish" are fine.
- Update plan:
  1. Replace the MB16AC and other 2018-2020 models with their current successors and re-price.
  2. Add an "AR glasses alternative" section (or link to a new article; see ideas) and the MacBook display-limit note.
  3. Bump the year.

#### `gear/best-webcams-video-calls` - Best Webcams for Professional Video Calls (2025)

- Severity: HIGH | Effort: M | pubDate 2025-08-16
- Outdated:
  - Premium pick "Logitech Brio 4K" ($199, 2017 hardware) -> Logitech's current flagship is the MX Brio (2024, about $200). VERIFIED (https://www.bhphotovideo.com/c/compare/Insta360_LINK+2_vs_Logitech_MX+Brio+4K/BHitems/1846367-REG_1835811-REG)
  - Insta360 Link ($299) -> replaced by the Link 2 ($199) and Link 2C ($149, no gimbal). VERIFIED (https://9to5mac.com/2024/09/24/hands-on-insta360-link-2-4k-webcam/)
  - Razer Kiyo Pro -> the Kiyo Pro Ultra (2023) is the current flagship. Elgato Facecam -> Facecam MK.2 and Facecam 4K. Dell UltraSharp Webcam -> Dell renamed its peripherals "Dell Pro" in 2025. LIKELY (knowledge)
  - "Even in 2025" and "many still do in 2025" text, plus FAQ "Air M3 and XPS 13 improved" -> the MacBook Air M4 and M5 have a 12MP Center Stage camera. The laptop-webcam argument needs updating. LIKELY
  - Missing: OBSBOT Tiny 2/Tiny 2 Lite and Meet 2, and phone-as-webcam (Continuity Camera; Windows "Connected Camera" via Phone Link). LIKELY
- Update plan:
  1. Replace the Brio 4K with the MX Brio and the Link with the Link 2/2C. Update the Kiyo, Facecam and Dell names and specs.
  2. Remove the 2025 references, update the laptop-camera FAQ, and add an OBSBOT and phone-as-webcam mention.
  3. Re-price and bump the year.

#### `gear/macbook-vs-windows-remote-work` - MacBook vs Windows for Remote Work: Which One? (2025)

- Severity: HIGH | Effort: M | pubDate 2025-11-24
- Outdated:
  - "Cheapest MacBook Air M2 starts at nine ninety-nine", "MacBooks start at nine ninety-nine", and the table's "$999-$3,499" price range -> the cheapest Mac laptop is now the MacBook Neo (launched at $599, raised $100 in June 2026). The M2 Air was discontinued in 2025. VERIFIED (https://en.wikipedia.org/wiki/MacBook_Neo)
  - "MacBook Air M3 starting at ten ninety-nine" and "MacBook Pro 14 with M3 Pro at nineteen ninety-nine" -> MacBook Air M5 from $1,099 (16GB/512GB) and MBP 14 M5 Pro from $2,199. The FAQ says "Air M2 or M3". The 5-year cost section uses an "M2 eleven hundred" example. VERIFIED (cross-cutting sources)
  - Windows battery "6-15 hours" and "No Windows laptop matches this efficiency" -> Snapdragon X and Lunar Lake/Panther Lake Copilot+ laptops now reach MacBook-class battery life. The claim is outdated. LIKELY (knowledge)
  - Missing: Windows 10 end of support (consumer ESU ends 2026-10-13) as a factor for anyone keeping an old PC. Also Windows on Arm app compatibility (Prism). LIKELY
  - Windows picks "Dell XPS 13 at nine ninety-nine" and "Acer Aspire 5 at five-fifty" -> XPS rebranded, then revived as the XPS 14/16 at much higher prices. The Aspire price predates the RAM shortage. VERIFIED (https://www.tweaktown.com/news/109570/dells-new-xps-16-and-xps-14-laptops-announced-at-ces-2026-with-intel-panther-lake-cpus/index.html)
  - "Macs support limited gaming. Mostly mobile ports" -> somewhat outdated. More AAA native ports exist (Cyberpunk 2077 Mac, 2025) along with Game Porting Toolkit. LIKELY
- Update plan:
  1. Update all Apple models and prices to the Neo, Air M5 and MBP M5 Pro, and redo the 5-year cost math with 2026 prices.
  2. Rewrite the battery/performance-per-watt rows to acknowledge Copilot+ Arm/Lunar Lake laptops, and add a Windows 10 ESU note.
  3. Update the Windows picks (XPS 14, current Aspire) and bump the year.

#### `gear/reduce-background-noise-calls` - How to Reduce Background Noise on Video Calls (2025)

- Severity: HIGH | Effort: M | pubDate 2025-05-12
- Outdated:
  - "RTX Voice" is listed as a separate tool. It is legacy and deprecated, replaced by NVIDIA Broadcast. Drop it from the comparison table. LIKELY
  - The Zoom path "Settings > Audio > Suppress background noise > High" has changed. Zoom now uses an "Audio profile" setting with "Zoom background noise removal" (plus the original sound / musician modes). VERIFIED: https://vibe.how/en/articles/9520017-how-to-enable-zoom-background-noise-removal
  - Headphone picks: the Bose 700 was discontinued in October 2024 (replaced by the QuietComfort Ultra). The Sony XM5 was superseded by the WH-1000XM6 (May 2025, $449.99). VERIFIED: https://www.soundguys.com/bose-quietcomfort-ultra-headphones-vs-bose-noise-cancelling-headphones-700-104231/, https://www.soundguys.com/sony-wh1000xm6-105246/
  - Shure MV7 has been replaced by the MV7+ ($279, USB-C + XLR). VERIFIED: https://www.bhphotovideo.com/c/replacement_for/1593379-REG/shure_mv7_k_mv7_mic.html
  - Focusrite Scarlett Solo "$110-ish": the 4th Gen is about $130-160. VERIFIED: https://www.sweetwater.com/store/detail/ScarSoG4--focusrite-scarlett-solo-4th-gen-usb-audio-interface
  - Krisp: $8/mo Pro still holds, but the free tier is 60 min per DAY (the article says 60 min weekly), and Krisp now bundles AI meeting notes. VERIFIED: https://tekpon.com/software/krisp/pricing/
  - Missing: OS-level voice isolation (macOS Mic Mode Voice Isolation, Windows 11 Studio Effects Voice Focus on Copilot+ PCs), Teams "Voice isolation", and Google Meet noise cancellation now on by default. LIKELY
- Update plan:
  1. Rewrite the software table: drop RTX Voice and add macOS Voice Isolation, Windows Studio Effects and Teams Voice Isolation. Fix the Krisp free-tier wording and the Zoom menu path.
  2. Swap hardware picks: Shure MV7+, Sony XM6, Bose QC Ultra, and the Scarlett Solo 4th Gen price.
  3. Bump the title year.

#### `gear/usb-vs-xlr-microphones` - USB vs XLR Microphones: Which Is Better for Remote Work?

- Severity: HIGH | Effort: M | pubDate 2025-10-04
- Outdated:
  - The top pick throughout is the "Shure MV7 $249". It has been replaced by the MV7+ ($279, USB-C). VERIFIED: https://petapixel.com/2024/05/02/shure-mv7-review-the-best-studio-mic-for-most-people/
  - "Blue Yeti": the Blue brand is retired and the mic is now the Logitech G Yeti (plus the Yeti GX/Orb). VERIFIED: https://www.pcworld.com/article/1947945/logitech-kills-off-blue-microphones-but-yeti-stays-alive.html
  - Hybrid picks are missing the Rode PodMic USB (USB-C + XLR dynamic), which is the obvious 2026 answer to "both USB and XLR". VERIFIED: https://rode.com/en-us/products/podmic-usb
  - The Shure SM7B + Cloudlifter advice ignores the SM7dB (built-in preamp, 2023). LIKELY
  - Audio-Technica AT2020USB+ has been replaced by the AT2020USB-X. Rode NT-USB Mini is largely replaced by the NT-USB+. LIKELY
  - Scarlett Solo "$110" is now about $130-160 (4th Gen). VERIFIED: https://www.sweetwater.com/store/detail/ScarSoG4--focusrite-scarlett-solo-4th-gen-usb-audio-interface
- Update plan:
  1. Replace MV7 with MV7+ everywhere (tables, verdict, FAQ) and rename Blue Yeti to Logitech G Yeti.
  2. Add the PodMic USB to the hybrid section and mention the SM7dB. Update the AT2020USB-X, NT-USB+ and interface prices.
  3. Add a 2026 year to the title (the title currently has no year) and refresh pubDate/updatedDate.

#### `guides/best-coworking-spaces-lisbon` - Best Coworking Spaces in Lisbon: Digital Nomad Guide

- Severity: HIGH | Effort: M | pubDate 2025-11-27
- Outdated:
  - Cowork Lisboa is placed "in Baixa and Chiado", EUR 100-150/month with a EUR 15 day pass -> it is in LX Factory (Alcantara, Rua Rodrigues Faria 103). Prices start around EUR 12/day and EUR 100/month. The location, the "Central" grouping and the "Budget" description are all wrong. VERIFIED (https://www.beportugal.com/cowork-in-lisbon/)
  - Heden is placed "In Santos", EUR 175/month with a EUR 20 day pass -> Heden's own site lists Rossio, Santa Apolonia, Alvalade, Trindade and Chiado. Day passes start at EUR 10 and memberships at EUR 99. The "Santos" neighborhood section also cites Heden. VERIFIED (https://heden.co/)
  - Selina Secret Garden -> rebranded "Secret Patio Lisbon" (IKIGAI) in December 2025 after Selina's collapse. Reviews mention closed rooftop and pool areas, and the coworking offer is uncertain. VERIFIED (https://www.tripadvisor.com/Hotel_Review-g189158-d17464255-Reviews-Secret_Patio_Lisbon-Lisbon_Lisbon_District_Central_Portugal.html)
  - Idea Hub, Sitio, LACS, Avila Spaces, Village Underground and Impact Hub prices and locations are unverified. LACS locations have changed in recent years. LIKELY (each needs a quick site check)
  - The price comparison table ("Budget: Cowork Lisboa", "Premium: Village Underground" at EUR 175 while also listed as mid-range) is internally inconsistent.
  - Cafe list (Hello Kristof, Copenhagen Coffee Lab and so on) is unverified for 2026. LIKELY
- Update plan:
  1. Re-verify each of the 10 spaces on its own site (location, hot desk price, day pass). Fix Cowork Lisboa and Heden, and replace Selina.
  2. Add 2-3 current spaces (for example Second Home's status, newer hubs in Marvila/Beato) and rebuild the comparison tables from the verified data.
  3. Add a "prices checked on <date>" line and a 2026 title.

#### `guides/budget-home-office-setup-500` - Budget Home Office Setup Under $500: Everything You Need

- Severity: HIGH | Effort: M | pubDate 2025-06-30
- Outdated:
  - "HON Ignition 2.0 for around a hundred fifty": it is about $450-500, which breaks the whole budget math for the "Balanced build". VERIFIED: https://seatedlab.com/hon-ignition-2-0-review/
  - Monitor models are old: Dell SE2422HX / SE2722HX, LG 24ML44B, LG 27MQ400 and Samsung M5 have been superseded (Dell SE2425H/S2425H, LG 27MR400 and similar 100Hz models from 2024). LIKELY
  - Logitech K380 has been replaced by the Pebble Keys 2 K380s. VERIFIED: https://www.logitech.com/en-us/shop/p/pebble-keys-2
  - Mpow HC6: the Mpow brand has largely vanished from US retail. LIKELY
  - The "27 inch 1440p on sale for $180" build is still plausible. 1440p at 100Hz+ now sits around $150-200. LIKELY
  - Tariffs pushed IKEA/Walmart/Amazon furniture prices up, so every sample build total needs recalculating. LIKELY
- Update plan:
  1. Replace the HON Ignition with a real sub-$150 chair (or lean into used chairs) and recalculate all three sample builds.
  2. Swap in current monitor models and the K380s, replace the Mpow headset, and reprice everything.
  3. Add a 2026 title year to target "budget home office setup 2026".

#### `guides/can-you-work-remotely-another-country` - Can You Work Remotely from Another Country? A Legal Guide

- Severity: HIGH | Effort: M | pubDate 2025-06-05
- Outdated:
  - No mention of the EU Entry/Exit System -> EES has been fully running at all Schengen external borders since 10 April 2026. It records biometrics and counts the 90/180 days automatically, which ends "border-hopping" gray areas. VERIFIED (https://www.diplomatie.gouv.fr/en/services-to-foreigners/visiting-france/ees-the-new-european-border-entryexit-system-goes-live-on-10-april-2026)
  - No mention of ETIAS -> officially set for Q4 2026, but a slip to 2027 is widely expected. The fee is EUR 20, valid 3 years. VERIFIED (https://www.fragomen.com/insights/european-union-european-travel-information-and-authorisation-system-etias-launch-delayed.html, https://etiasanswers.com/etias-launch-date/)
  - The UK is listed only as "visitor visa doesn't cover remote work" -> the UK ETA (GBP 16, required for US/EU and most visa-free nationals since 2025) is missing, and UK visitor rules were relaxed in 2024 to allow some remote work incidental to the visit. LIKELY
  - Thailand: "Look into Thailand's LTR" -> the Destination Thailand Visa (DTV, launched July 2024, 5 years, built for remote workers) is the obvious fit and is missing. LIKELY
  - Japan is listed under "Countries to Watch Out For" -> Japan launched a digital nomad visa (6 months) in March 2024. Italy (April 2024) and South Korea (workation visa, 2024) are also missing. LIKELY
  - "Bali has Second Home" -> Indonesia's E33G remote worker KITAS (2024) is the relevant nomad option. The Second Home visa is a wealth visa. LIKELY
  - "Costa Rica has their Rentista" -> Costa Rica has a dedicated Digital Nomad visa (since 2022). Rentista is a different category. LIKELY
  - Portugal and Spain cross-links should reflect their 2026 thresholds (see above).
- Update plan:
  1. Add a "2026 border changes" section covering EES live, ETIAS timing and the UK ETA, and explain how automated day-counting affects nomads.
  2. Refresh the "Countries That Want You" list (Thailand DTV, Japan, Italy, Indonesia E33G, Costa Rica DNV) and move Japan out of the "watch out" group.
  3. Add a last-reviewed date. The title has no year, but add "(2026)" if it matches site convention.

#### `guides/do-i-really-need-password-manager` - Do I Really Need a Password Manager? Honest Answer (2025)

- Severity: HIGH | Effort: M | pubDate 2025-02-26
- Outdated:
  - LastPass is recommended as "been around forever, feature-rich" with no breach context -> after the 2022 vault breach, crypto thefts linked to cracked vaults kept being reported into 2025. A 2026 security article that recommends LastPass without a caveat hurts trust. LIKELY (well documented)
  - Dashlane "VPN included, five to seven monthly" and the implied free option -> Dashlane ended its Free plan on 16 Sept 2025 and free vaults became read-only. VERIFIED (https://www.dashlane.com/blog/dashlane-free-ending)
  - "Browser's built-in storage, unencrypted on your device" and "encryption isn't as strong" -> wrong now. Google Password Manager encrypts on the device, and Apple has had a standalone Passwords app since iOS 18 (2024) with end-to-end encryption. Both are legitimate free options. LIKELY
  - Passkeys are not mentioned at all -> passkeys are mainstream (Google, Apple, Microsoft default to them, and password managers store them). NIST SP 800-63-4 (final July/August 2025) recognizes synced passkeys at AAL2. VERIFIED (https://www.enzoic.com/blog/nist-sp-800-63b-rev4/)
  - Master-password advice cites "NIST password guidelines" without the new specifics -> SP 800-63B-4 requires at least 15 characters when a password is the only factor, bans composition rules and bans forced periodic resets. VERIFIED (same)
  - The "zero-knowledge, hackers get useless blobs" FAQ is too absolute given the LastPass case, where weak master passwords and low iteration counts were cracked offline. LIKELY
  - Prices: 1Password, Bitwarden Premium and Proton Pass pricing have shifted since early 2025. LIKELY (spot-check)
  - Title "(2025)".
- Update plan:
  1. Add a passkeys section and update master-password guidance to NIST 800-63B-4.
  2. Rework the picks: remove LastPass or add a breach caveat, and note that Dashlane has no free plan. Add Apple Passwords and Google Password Manager as a real free tier. Re-verify prices.
  3. Soften the "breach is harmless" FAQ and retitle to 2026.

#### `guides/multi-currency-banking-nomads` - Multi-Currency Banking for Digital Nomads (2025)

- Severity: HIGH | Effort: M | pubDate 2025-07-18
- Outdated:
  - Wise ATM: "free up to around two hundred pounds monthly, then 1.75%" and FAQ "two hundred to four hundred free" -> the structure changed May 1, 2026 and now varies by region (fixed fee dropped in some regions, percentage raised). VERIFIED: https://fintechobserve.com/wise-atm-withdrawal-fees-change-2026/
  - Wise "fifty-plus currencies" and fixed conversion percentages ("0.41%", "0.35%", "0.46%") -> Wise says 40+ holdable currencies, and fees vary. Re-check. LIKELY
  - Revolut "Americans get access to basic accounts only" -> crypto restored in 49 states, US bank planned for 2027, 30+ currency US offer planned. VERIFIED: https://www.pymnts.com/news/banking/2026/revolut-wants-to-give-us-banking-customers-stablecoin-access/
  - Revolut FAQ "Wise and Payoneer don't touch crypto": still broadly true, but check Payoneer's stablecoin moves after the GENIUS Act. LIKELY
  - N26 "1.7%" exchange fee: N26 card payments use the Mastercard rate with no markup on most plans. The 1.7% applies to foreign-currency ATM withdrawals. Check this. LIKELY
  - Payoneer "7 currencies / 5 countries" vs "4" in the banking article: reconcile. LIKELY
- Update plan: 1) Rewrite the Wise ATM and fee numbers from the 2026 pricing page. 2) Update the Revolut US status. 3) Reconcile the Payoneer and Wise numbers with blog/best-banking-digital-nomads.

#### `guides/phishing-scams-remote-workers` - Phishing Scams: How Remote Workers Can Stay Safe

- Severity: HIGH | Effort: M | pubDate 2025-01-17
- Outdated:
  - The "Bad Writing" tell (spelling mistakes, awkward sentences) is now misleading -> generative AI produces fluent, personalized phishing, so this should be demoted and replaced with context and verification cues. LIKELY
  - No coverage of deepfake voice or video CEO fraud (the Arup case in Hong Kong in 2024, about $25M), AI voice-cloned vishing, QR-code phishing, MFA-fatigue push bombing, adversary-in-the-middle kits that steal session cookies past OTP 2FA, fake IT help-desk calls over Teams, or "ClickFix" fake CAPTCHA lures. These are the defining 2025-2026 threats for remote workers. LIKELY
  - "Around ninety percent of data breaches" and "jumped over six hundred percent" (a 2020 pandemic stat) both link to the 2023 IC3 report, which does not support either figure -> replace with the 2025 IC3 report: $20.9B total losses and about $3.05B BEC losses. VERIFIED (https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf, https://spycloud.com/blog/fbi-internet-crime-report-2025/)
  - "Authenticator apps beat text messages" -> the stronger 2026 advice is phishing-resistant MFA (passkeys and security keys), because OTP codes can be relayed by AiTM kits. LIKELY
  - The password-manager autofill tip is still valid. Passkeys (which cannot be phished) should be added. LIKELY
- Update plan:
  1. Add an "AI-era phishing" section on deepfakes, voice cloning, QR codes, MFA fatigue, AiTM and fake IT support, with a callback-verification rule.
  2. Replace the stats with IC3 2025 figures, sourced properly.
  3. Rewrite the "spotting fakes" list to downplay grammar tells and add passkeys as the best defense.

#### `guides/slack-vs-teams-vs-discord` - Slack vs Teams vs Discord: Which for Remote Work? (2025)

- Severity: HIGH | Effort: M | pubDate 2025-04-02
- Outdated:
  - Slack Business+ "fifteen per user per month" -> $15 annual / $18 monthly since the August 2025 repricing (previously $12.50/$15). The standalone Slack AI add-on was dropped. Business+ and Enterprise+ include advanced AI, and Pro includes AI summaries and huddle notes. VERIFIED (https://www.rock.so/blog/slack-pricing, https://www.usecarly.com/blog/slack-pricing/)
  - The Slack plan list is missing Enterprise+ and has no AI. The article never mentions AI summaries, huddle notes or the Slackbot agent. VERIFIED (same)
  - Microsoft 365 Business Basic "six" / Business Standard "twelve fifty" -> $7 and $14 from 1 July 2026. VERIFIED (https://redriver.com/collaboration/microsoft-365-price-increase-2026)
  - "Teams Business Basic three hundred monthly for fifty people" -> $350. The article also ignores the 2023-2024 Teams unbundling (M365 "no Teams" SKUs plus standalone Teams Enterprise) and Teams Essentials ($4). LIKELY
  - Teams "Enterprise twelve to fifty-seven" -> E3/E5 prices and the no-Teams variants have changed. Copilot is not mentioned at all. LIKELY
  - Discord "Free: one hundred meg uploads" (and in the table) -> the free limit is 10 MB (cut from 25 MB in September 2024). Nitro Basic is 50 MB and Nitro is 500 MB. VERIFIED (https://hardware.slashdot.org/story/24/09/05/0149255/discord-lowers-free-upload-limit-to-10mb, https://support.discord.com/hc/en-us/articles/25444343291031-File-Attachments-FAQ)
  - The Discord Nitro Basic line says "Fifty meg uploads" while the free tier is said to get 100 MB, which is contradictory.
  - Discord's 2026 global age-assurance / teen-by-default rollout is relevant for work servers and not mentioned. LIKELY
  - User counts ("750,000 organizations", "320 million monthly users", "200 million") are 2023-era figures. LIKELY
  - The Teams free tier should state the 60-minute group meeting cap. LIKELY
  - No mention that Skype shut down in May 2025 and moved users to Teams Free, which is a natural hook for this comparison. LIKELY
- Update plan:
  1. Refresh every price and limit (Slack Aug 2025, M365 July 2026, Discord 10 MB) and redo the 50-person cost math.
  2. Add an "AI in each platform" section (Slack AI, Copilot in Teams, Discord has none), mention Skype's retirement, and update the verdicts.
  3. Replace the stale user-count stats and retitle to 2026.

#### `guides/two-factor-authentication-guide` - Two-Factor Authentication Guide for Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-11-13
- Outdated:
  - Authy is the "Best overall" with multi-device sync -> Twilio ended the Authy desktop apps (EOL March 2024, shut down August 2024, users forcibly logged out). In 2024, 33M Authy-linked phone numbers were scraped through an unauthenticated API. Authy is phone-number-bound and exports poorly. It should not be the top pick in 2026. VERIFIED (https://www.bleepingcomputer.com/news/security/twilio-kills-off-authy-for-desktop-forcibly-logs-out-all-users/, https://help.twilio.com/articles/22771146070299)
  - The FAQ says "Google Authenticator: no cloud backup" while the body says it "finally added cloud backup" -> it has had cloud sync since 2023, and the FAQ contradicts the body. LIKELY
  - Passkeys are missing entirely -> they are now the default sign-in for Google, Microsoft, Apple, GitHub and many others. NIST SP 800-63-4 recognizes synced passkeys at AAL2. VERIFIED (https://www.enzoic.com/blog/nist-sp-800-63b-rev4/)
  - "Microsoft 365 uses Azure AD" -> renamed Microsoft Entra ID in 2023. LIKELY
  - "Twitter" -> X, where SMS 2FA has been limited to paid accounts since 2023. LIKELY
  - The NIST link points to SP 800-63B "upd2" (the Rev 3 line) -> SP 800-63B-4 is final. VERIFIED (same)
  - YubiKey 5 "forty-five to seventy", Security Key "around twenty-five" -> current list prices are about $50-$85 for the YubiKey 5 series and about $29 for the Security Key. LIKELY
  - The story says "Got an email last month", which is fine as an anecdote.
- Update plan:
  1. Re-rank the apps: 2FAS or Ente Auth, Google Authenticator (synced), Microsoft Authenticator, and 1Password/Bitwarden built-ins. Drop Authy to "legacy, how to migrate off".
  2. Add a "passkeys first" section with a clear order of preference (passkey or security key > app > push with number matching > SMS).
  3. Fix the Entra, X and NIST references and the prices, and retitle to 2026.

#### `guides/what-makes-laptop-good-remote-work` - What Makes a Laptop Good for Remote Work?

- Severity: HIGH | Effort: M | pubDate 2025-04-30
- Outdated:
  - The FAQ recommends the "MacBook Air... with the M2 chip". The current model is the M5 MacBook Air (March 11, 2026), from $1,099 with 16GB/512GB. VERIFIED: https://www.macworld.com/article/2655094/m5-macbook-air-design-display-specs-release-price.html
  - "8GB is technically the bare minimum" and "256GB minimum": 16GB has been the floor on all Macs since October 2024, and Copilot+ PCs require 16GB. The advice should be 16GB minimum, 32GB for heavy users. VERIFIED (Mac base 16GB): same Macworld source
  - The 2026 DRAM shortage raised laptop prices 15-20%. The price bands ($500-800 budget, $800-1,500 mid) need revisiting, along with advice on buying timing. VERIFIED: https://www.tomshardware.com/tech-industry/idc-expects-average-pc-prices-to-jump-by-up-to-8-percent-in-2026-due-to-crushing-memory-shortages-some-vendors-already-selling-pre-builts-without-ram
  - "Intel i5 / i7 / i9": Intel moved to Core Ultra 5/7/9 naming. Missing: Snapdragon X, NPUs and Copilot+ AI features, and Wi-Fi 7. LIKELY
  - Missing: Windows 10 reached end of support on October 14, 2025. Buyers of used or old Windows laptops need Windows 11-compatible hardware. LIKELY (well known)
  - "Most laptops still ship with 720p cameras": most 2025-2026 mid-range laptops now ship with 1080p or better (MacBook Air M5 has a 12MP Center Stage camera). VERIFIED (Mac): https://www.amazon.com/Apple-2026-MacBook-13-inch-Laptop/dp/B0GR1493ZV
  - The Chromebook FAQ does not mention Chromebook Plus.
- Update plan:
  1. Rewrite the specs section: 16GB floor, 512GB recommended, Core Ultra/Ryzen AI/Snapdragon X/Apple M5 naming, a short NPU note, and a Windows 10 end-of-support callout.
  2. Update the FAQ (M5 Air vs M5 Pro) and adjust the price bands for 2026 RAM-driven pricing.
  3. Add a 2026 year to the title and trim padding if time allows.

#### `tools/best-browser-extensions-for-privacy` - Best Browser Extensions for Privacy (2025)

- Severity: HIGH | Effort: M | pubDate 2025-12-08
- Outdated:
  - HTTPS Everywhere is listed in the comparison table as supported on Firefox and Chrome ("Full"). The EFF deprecated it in 2022 and retired it in Jan 2023, and browsers have HTTPS-only modes built in. LIKELY (well known, EFF announcement).
  - "Runs on: Firefox, Edge, Brave, Opera" for full uBlock Origin -> Edge started phasing out MV2 for consumers in Aug 2026, finishing by end of 2026. Chrome finished MV2 removal in 2025. VERIFIED: https://gigazine.net/gsc_news/en/20260810-microsoft-edge-manifest-v3/ , https://winaero.com/microsoft-edge-drops-manifest-v2-support-effectively-killing-ublock-origin-in-the-browser/
  - "Google introduced Manifest V3 ... last year" is relative-date text.
  - Bitwarden "Premium ten bucks a year" / "Free/$10/yr" -> $19.80/yr since Jan 2026. VERIFIED: https://bitwarden.com/pricing/
  - Proton Pass "Paid version runs around $48 yearly but bundles in their VPN and encrypted email" is wrong. Pass Plus is about $1.99/mo annual and does not bundle VPN or Mail (Proton Unlimited does, at about $9.99/mo). VERIFIED: https://proton.me/pass/pricing
  - 1Password "around $36 per year" -> $47.88/yr since Mar 2026. VERIFIED (fact sheet).
  - "Mozilla is a nonprofit that doesn't make money selling your data" -> in Feb 2025 Mozilla removed its "never sell your data" promise from the Firefox FAQ and terms. Firefox is made by the for-profit Mozilla Corporation. Needs nuance. VERIFIED: https://techcrunch.com/2025/03/03/mozilla-rewrites-firefoxs-terms-of-use-after-user-backlash/
  - Decentraleyes is effectively unmaintained (LocalCDN is the maintained fork). LIKELY.
- Update plan:
  1. Remove HTTPS Everywhere from the table (keep a one-line "built into browsers now" note) and swap Decentraleyes for LocalCDN or drop it.
  2. Update the MV3 section for Chrome (done) and Edge (in progress). List where full uBO still runs (Firefox; Brave and Opera with caveats) and when uBO Lite is enough.
  3. Fix the password manager prices and the Proton Pass description, and soften the Mozilla claim.

#### `tools/best-budgeting-apps-for-remote-workers` - Best Budgeting Apps for Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-12-07
- Outdated:
  - YNAB "15 monthly or 99 yearly" -> $14.99/mo or $109/yr (covers up to 6 people). VERIFIED (https://www.ynab.com/pricing)
  - Only 3 apps (YNAB, Rocket Money, Credit Karma) -> missing Monarch Money, the leading Mint replacement, and Copilot Money (now on web/Android). A 2026 "best budgeting apps" list without Monarch looks stale. LIKELY
  - Rocket Money premium "4 to 12 monthly" -> now roughly $6-12/mo sliding scale. LIKELY
  - Mint "RIP" section is fine but can be shortened; Mint shut down over two years ago. LIKELY
  - Missing: AI budgeting assistants (Monarch AI, Copilot intelligence), multi-currency via Wise sync. LIKELY
- Update plan:
  1. Add Monarch Money (and optionally Copilot Money) as full sections and to the comparison table.
  2. Fix YNAB and Rocket Money prices; trim the Mint section to a short note.
  3. Retitle to 2026.

#### `tools/best-cdn-services-for-faster-websites` - Best CDN Services for Faster Websites (2025)

- Severity: HIGH | Effort: M | pubDate 2025-12-07
- Outdated:
  - CloudFront "1TB/month for 12mo", "No standalone free tier after 12 months", and pricing scenarios ($42 for 500GB) -> CloudFront free usage (1TB + 10M requests/month) has been always-free since 2021, and since Nov 2025 CloudFront offers flat-rate plans: Free $0, Pro $15 (bundles WAF, DDoS, DNS, 50TB transfer), Business $200, Premium $1,000. VERIFIED (https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-flat-rate-pricing-plans-with-no-overages, https://aws.amazon.com/cloudfront/pricing/)
  - Cloudflare "310+ cities" and "Page Rules for fine control" -> network is 330+ cities; Page Rules deprecated in favor of Cache/Configuration/Redirect Rules. LIKELY
  - "Cloudflare blocked a 26 million rps DDoS attack in 2022" -> far larger records since (201M rps HTTP/2 Rapid Reset in 2023; multi-Tbps attacks up to ~20-30 Tbps reported in 2025). LIKELY
  - Fastly "Compute@Edge", "$50 minimum" -> renamed Fastly Compute (2023); Fastly now has a free developer tier. LIKELY
  - "BunnyCDN" branding, "114 POPs", "no monthly minimum" -> brand is bunny.net, 119+ PoPs, $1/mo minimum; $0.01/GB applies only to EU/NA (Asia and LatAm cost more). LIKELY
  - KeyCDN "HTTP/2 push support" as a plus -> Chrome removed HTTP/2 Server Push in 2022; it is no longer a benefit. LIKELY
  - Test results "measured December 2024". VERIFIED (in file)
- Update plan:
  1. Rewrite the CloudFront section and pricing scenarios around the flat-rate plans (the $15 Pro plan changes the value ranking).
  2. Update Cloudflare, Fastly, bunny.net facts; remove HTTP/2 push.
  3. Re-date the speed test or label it clearly as a 2024 snapshot; retitle 2026.

#### `tools/best-cloud-storage-remote-work` - Best Cloud Storage for Remote Work (2025)

- Severity: HIGH | Effort: M | pubDate 2025-08-03
- Outdated:
  - "Google Workspace at $6/user/month" (FAQ, body, "six to twelve per user") -> $7 Starter / $14 Standard since March 2025 (Gemini bundled). VERIFIED (https://www.emailvendorselection.com/google-workspace-pricing/)
  - OneDrive: "Microsoft 365 Personal seven monthly", "Family ten monthly" -> $9.99 and $12.99 since Jan 2025 (Copilot included; "Classic" plans without Copilot at old price for existing subscribers). VERIFIED (https://www.microsoft.com/en-us/copilot/blog/2025/01/16/copilot-is-now-included-in-microsoft-365-personal-and-family/)
  - "OneDrive for Business ($5-12.50/user/mo)" -> Business Basic $7 / Standard $14 from July 2026. VERIFIED (https://www.gravoc.com/2026/06/04/microsoft-365-pricing-is-going-up-july-2026-what-businesses-should-know/)
  - Dropbox "Unlimited (Advanced plan)" max storage -> unlimited ended Nov 2023; now 15TB pooled for 3 licenses + 5TB per extra license. VERIFIED (https://blog.dropbox.com/topics/product/updates-to-our-storage-policy-on-dropbox-advanced)
  - Dropbox Paper described as the doc editor; "Professional $20 for 3TB" -> Paper was folded into core Dropbox; Professional replaced by Essentials. LIKELY
  - Sync.com "Teams six per user with unlimited storage" -> Teams Standard is 1TB per user; unlimited is a higher tier. LIKELY
  - Proton Drive plan names/prices and "3TB max" likely changed (Proton restructured plans 2025). LIKELY
  - Missing: Google AI Pro bundles 2TB (consumer AI bundling), Box AI, Dropbox Dash. LIKELY
- Update plan:
  1. Fix Google Workspace and Microsoft 365 prices across tables, body, FAQ, "Who Should Use What".
  2. Correct Dropbox max storage and plan names, Sync Teams.
  3. Add a short "AI bundles" note; retitle 2026.

#### `tools/best-ecommerce-hosting` - Best E-commerce Hosting for Remote Entrepreneurs (2025)

- Severity: HIGH | Effort: M | pubDate 2025-10-29
- Outdated:
  - BigCommerce: parent company renamed Commerce.com, Inc. (July 31, 2025; ticker CMRC); BigCommerce is now one product alongside Feedonomics and Makeswift, repositioned around agentic commerce. VERIFIED (https://investors.bigcommerce.com/news-releases/news-release-details/introducing-commerce-new-parent-brand-bigcommerce-feedonomics)
  - BigCommerce "$29/mo" -> $29 is the annual-billing rate; monthly is $39. LIKELY
  - Shopify "external gateway 0.5-2%" -> 2% Basic / 1% Grow / 0.6% Advanced; "6,000+ apps" -> 8,000+ (well over 10,000 listings). LIKELY
  - Squarespace "$27/mo" and "No transaction fees on commerce plans" -> plans restructured in 2024 (Basic/Core/Plus/Advanced; lowest tier charges a transaction fee); Squarespace went private under Permira (Oct 2024). LIKELY
  - Wix "$27/mo" -> Wix Core (cheapest plan that can sell) is about $29. LIKELY
  - Nexcess "Free StoreBuilder plugin", Kinsta "$35, 50GB" -> Nexcess plans reorganized under Liquid Web; Kinsta plans restated (visits or bandwidth billing). LIKELY
  - PCI section -> PCI DSS 4.0.1 became fully mandatory March 31, 2025; SAQ A now has an eligibility note about protecting payment-page scripts. LIKELY
  - Missing: agentic commerce (ChatGPT Instant Checkout via Stripe/Shopify since Sept 2025, Shopify agentic storefronts), Shopify Sidekick/Magic AI. LIKELY
- Update plan:
  1. Update BigCommerce (Commerce.com parent), Shopify fees/app count, Squarespace and Wix plans.
  2. Add an "AI shopping agents" section explaining why feed quality and platform support for agentic checkout matter now.
  3. Refresh PCI paragraph; retitle 2026.

#### `tools/best-invoicing-tools` - Best Invoicing Tools for Remote Professionals in 2025

- Severity: HIGH | Effort: M | pubDate 2025-06-12
- Outdated:
  - FreshBooks (top pick) "$17 / $30 / $55" -> about $23 / $43 / $70 monthly. VERIFIED (https://costbench.com/software/accounting/freshbooks/)
  - PayPal Invoicing "2.99% + 49 cents" (twice) -> PayPal invoice payments are 3.49% + $0.49 (2.99% is the standard non-invoice rate); +1.5% for international. VERIFIED (https://www.paypal.com/us/business/paypal-business-fees, https://checkoutpage.com/blog/paypal-fees)
  - HoneyBook "$16/mo" and Bonsai "$21 / $32" -> both repriced upward. LIKELY
  - Invoice Ninja "$10 Pro / $14 Enterprise" -> hosted plan prices changed. LIKELY
  - Harvest "Twelve bucks per seat" -> Harvest Pro is about $11 annual / higher monthly. LIKELY
  - Missing: Fiverr Workspace closure context (people migrating), AI invoice drafting, stablecoin payment options (Stripe stablecoin accounts). LIKELY
- Update plan:
  1. Fix FreshBooks, PayPal, HoneyBook, Bonsai pricing in body and "Getting Paid Faster" section.
  2. Add one sentence on international card surcharges (Stripe +1.5%, PayPal +1.5%).
  3. Retitle 2026.

#### `tools/best-note-taking-apps` - Best Note-Taking Apps for Remote Professionals (2025)

- Severity: HIGH | Effort: M | pubDate 2025-05-16
- Outdated:
  - Notion "Business fifteen" -> $20/user annual with AI included. Notion "Offline mode is limited" -> offline mode shipped Aug 2025. VERIFIED (fact sheet).
  - Evernote "Free: 60MB upload, two devices; Personal $10.83; Professional $14.17" -> free is 50 notes and 1 notebook. Plans are now Starter $99/yr and Advanced $249.99/yr. The FAQ "What happened to Evernote?" needs these facts too. VERIFIED: https://www.eesel.ai/blog/evernote-pricing
  - Obsidian "Sync ten monthly; Commercial fifty per user yearly" -> Sync is $4-5/mo and the commercial license is optional (free for work since Feb 2025). The FAQ also says Sync is "$10/mo". VERIFIED: https://obsidian.md/pricing
  - Mem "Fifteen monthly, no free tier, no offline" -> Mem 2.0 relaunched Oct 2025 with a limited free plan (25 notes/mo), Pro at $12/mo and offline support. VERIFIED: https://alternativeto.net/news/2025/10/mem-2-0-relaunches-with-smarter-note-taking-tools-offline-support-and-a-new-agentic-chat , https://www.saner.ai/blogs/mem-ai-reviews
  - Bear Pro "$1.49/mo, $14.99/yr" -> raised to about $2.99/mo ($29.99/yr). LIKELY.
  - Apple Notes "No Markdown export" -> iOS/macOS 26 (Sept 2025) added Markdown export. LIKELY.
  - Logseq is moving to a database version (beta). Craft pricing has changed. LIKELY.
  - Missing: AI features (Notion AI and Agents, Apple Intelligence in Notes) and AI meeting-notes apps (Granola, Otter).
- Update plan:
  1. Update the Notion, Evernote, Obsidian, Mem and Bear pricing and feature rows (quick picks, feature matrix, pricing breakdown, FAQ).
  2. Rewrite the Notion offline downside, the Evernote FAQ and the Obsidian sync and commercial text.
  3. Add a short "AI in note apps" section or a pointer to a new AI meeting-notes article (see ideas).

#### `tools/best-password-manager-remote-work` - Best Password Managers for Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-01-06
- Outdated:
  - Dashlane "Free tier twenty-five passwords one device" -> the free plan was discontinued Sept 16, 2025 (14-day trial now). The VPN is still bundled (Hotspot Shield) on paid plans. VERIFIED: https://www.dashlane.com/blog/dashlane-free-ending
  - 1Password "$2.99/mo individual, $4.99 families" -> $3.99 individual and $6.99 families since Mar 27, 2026. VERIFIED: https://www.macrumors.com/2026/02/24/1password-march-price-increase/
  - Bitwarden "Premium ten bucks yearly / $1/mo / eighty-three cents; Families forty yearly" -> $19.80/yr ($1.65/mo) and Families $47.88/yr since Jan 2026. VERIFIED: https://bitwarden.com/pricing/
  - Proton Pass "No secure file storage yet ... If you need team admin features, look elsewhere" -> file attachments shipped in 2025 (paid, up to 100MB each), and Proton Pass for Business exists with admin features. Pass Plus is $1.99/mo annual. VERIFIED: https://alternativeto.net/news/2025/4/proton-pass-introduces-file-attachment-feature , https://proton.me/blog/business-password-manager
  - Proton "Swiss jurisdiction" framing: Proton is moving infrastructure out of Switzerland (fact sheet). VERIFIED.
  - LastPass "users with strong master passwords remained protected": crypto thefts linked to the 2022 vault theft continued through 2023-2025. The framing understates the risk. LIKELY.
  - Missing: passkeys (now broadly supported and a key buying factor), and Apple's Passwords app (iOS 18+) as a free option for Apple-only users. The FAQ "Browser built-in password manager?" is outdated for Apple Passwords and Google Password Manager (both cross-device, with passkeys). LIKELY.
- Update plan:
  1. Update all prices and the "How to choose > Budget" line (Bitwarden is no longer "eighty-three cents").
  2. Rewrite the Dashlane free tier, the Proton Pass limits and the LastPass risk framing.
  3. Add a passkeys section and an Apple Passwords / Google Password Manager note.

#### `tools/best-productivity-apps` - Best Productivity Apps for Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-10-27
- Outdated:
  - Notion "Eighteen monthly for Business" -> $20 annual ($24 monthly) with AI. "Offline support limited" -> offline mode shipped Aug 2025. VERIFIED (fact sheet).
  - Obsidian "Sync $10/mo" (table and text) -> $4-5/mo. VERIFIED: https://obsidian.md/pricing
  - Evernote "Personal $14.99, Professional $17.99" -> Starter $99/yr and Advanced $249.99/yr. The FAQ "Is Evernote still worth using in 2025?" needs to become 2026. VERIFIED: https://www.eesel.ai/blog/evernote-pricing
  - Todoist "Business eight monthly": Todoist renamed Business to Team (about $6-8/user). LIKELY.
  - Missing: AI features now standard (Todoist Assist, Notion Agents), and time-blocking and AI planners (Motion, Sunsama, Akiflow).
- Update plan:
  1. Fix the Notion, Obsidian and Evernote rows and text, plus the FAQ year.
  2. Verify the Todoist and TickTick plan names and prices.
  3. Add a short AI planning paragraph or honorable mention.

#### `tools/best-project-management-software` - Best Project Management Software for Remote Teams (2025)

- Severity: HIGH | Effort: M | pubDate 2025-11-02
- Outdated:
  - Notion "$8/user/mo Plus" (quick picks, table, "Under $10" budget line) -> $10 annual ($12 monthly). Business "$15" -> $20 with AI. VERIFIED: https://costbench.com/software/project-management/notion/
  - Asana "Free for up to 15 users" (table, FAQ x3, "5-15 people: Asana Free") -> the free Personal plan was cut to 10 users in 2024, and some sources report 2 users since Nov 2025. Confirm on asana.com. VERIFIED (change from 15): https://tinycommand.com/blogs/asana-pricing-2026 , https://aivario.com/tools/asana
  - ClickUp "$7 Unlimited / $12 Business": these are annual prices ($10 / $19 monthly). ClickUp Brain is a paid add-on ($9/user, or $28 for "Everything AI"), billed on every seat. That is a large hidden cost the article does not mention. VERIFIED: https://get-alfred.ai/blog/clickup-pricing
  - Linear "Free 250 issues, $8 Standard, $14 Plus" -> plans are now Free / Basic / Business at higher prices. LIKELY.
  - Trello free now limits workspaces to 10 collaborators (2024). Jira prices have drifted. LIKELY.
  - Missing: AI agents in PM tools (Notion Agents, Asana AI Studio, monday AI, Atlassian Rovo). The intro says "Watched a startup fall apart last year".
- Update plan:
  1. Refresh all price and free-tier numbers across the quick picks, table, reviews, "By Budget" and FAQ.
  2. Add an "AI costs" column or note (included, add-on, or credits).
  3. Re-verify the Linear, Jira and Trello tiers.

#### `tools/best-secure-email-providers` - Best Secure Email Providers for Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-12-07
- Outdated:
  - "Tutanota" appears throughout, including an H3 and a TOC slug. It was renamed Tuta in Nov 2023. Tuta also added post-quantum encryption (TutaCrypt, 2024). LIKELY (well known).
  - Fastmail "$30 Basic / $50 Standard / $90 Professional per year" -> 2024 plans are Individual $5/mo annual ($6 monthly), Duo $8, Family $11. VERIFIED: https://www.fastmail.help/hc/en-us/articles/8033939068815-2024-pricing-and-plan-updates , https://dupple.com/pricing/fastmail
  - Proton "Swiss jurisdiction, outside surveillance... Swiss courts have your back": Proton is relocating most infrastructure to Germany and Norway because of the proposed Swiss surveillance revision. Proton has also complied with Swiss orders for metadata (the 2021 IP logging case and the 2024 recovery-email case), so the "we can't hand anything over" framing overstates the protection. VERIFIED (relocation): https://cyberinsider.com/proton-confirms-gradual-exit-from-switzerland-over-surveillance-law-fears/ . LIKELY (court cases).
  - "Interface feels like 2019 Gmail": Proton redesigned its apps in 2025. "Free tier ... 500MB": check current Proton free storage. LIKELY.
- Update plan:
  1. Rename Tutanota to Tuta (heading, slug, tables) and refresh its features and pricing.
  2. Replace the Fastmail pricing.
  3. Rewrite the Proton jurisdiction paragraphs with the 2025-2026 facts and a balanced note on metadata disclosure.

#### `tools/best-video-conferencing-tools` - Best Video Conferencing Tools for Remote Teams (2025)

- Severity: HIGH | Effort: M | pubDate 2025-08-05
- Outdated:
  - Zoom "Pro sixteen per host, Business twenty" -> Workplace Pro is $14.16/user annual (about $15.99 monthly) and Business $18.33 annual (10-user minimum). Pro now includes AI Companion. VERIFIED: https://costbench.com/software/communication/zoom/
  - Google Meet "Workspace Business twelve per user" -> since Jan 2025 Gemini is bundled and prices rose. Business Starter is about $7-8.40 and Business Standard about $14-16.80. VERIFIED: https://www.getmailbird.com/google-workspace-pricing-small-business-guide/ . The "Workspace Individual eight monthly" plan: LIKELY changed or renamed, so verify.
  - Loom "Business twelve-fifty per creator" -> Business is $15 annual ($18 monthly) and Business + AI $20 ($24). VERIFIED: https://www.loom.com/pricing
  - Microsoft Teams free: the claim "recording and breakout rooms free" is doubtful. The free Teams tier is not known to include cloud recording or breakout rooms. LIKELY wrong, verify. Skype was retired May 5, 2025, with users pushed to Teams Free, which is worth a mention. LIKELY.
  - Around "Pro $10, no free plan": Around now runs as "Around by Miro Labs" and markets a free plan with no time limits. LIKELY, verify: https://miro.com/marketplace/around-by-miro-labs/
  - GoToMeeting is now branded "GoTo Meeting". The Webex and Riverside prices have probably drifted. LIKELY.
  - Missing: AI meeting summaries (Zoom AI Companion, Gemini "Take notes for me", Teams Copilot), which are now a key buying factor. The intro references "November" calls.
- Update plan:
  1. Update the Zoom, Meet, Teams, Loom and Around pricing and free-tier facts.
  2. Add an "AI notes and summaries" comparison row and section.
  3. Add a Skype retirement note.

#### `tools/best-vpn-digital-nomads` - Best VPNs for Digital Nomads & Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-09-24
- Outdated:
  - ExpressVPN "$6.67/mo (1yr), 8 devices, $9.99 6-month" -> tiered Basic / Advanced / Pro. Basic is from about $3.49/mo with 10 devices (Advanced 12). The "The catch: 8 devices max" downside and the premium-price framing are wrong. VERIFIED: https://www.expressvpn.com/blog/introducing-expressvpn-tiered-pricing/
  - NordVPN "$3.39/mo, 6,000+ servers in 111 countries" -> Basic from $3.49/mo (2-yr), Plus $3.89. The network is in about 137 countries. VERIFIED: https://www.security.org/vpn/nordvpn/
  - ProtonVPN "4,600+ servers in 91 countries" is outdated. Proton has expanded to 120+ countries, and pricing has changed. LIKELY.
  - Proton free tier: now 10 countries (auto-selected), which the FAQ and the comparison should reflect. VERIFIED: https://protonvpn.com/free-vpn/server
  - PIA "35,000+ servers": PIA no longer publishes that count (it markets servers in 91 countries and all 50 US states). LIKELY.
  - "Swiss privacy laws" for Proton: see the fact sheet on the infrastructure move.
- Update plan:
  1. Rebuild the quick picks and comparison table from current vendor pages (prices, device limits, server counts).
  2. Rewrite the ExpressVPN review for the tier model and re-rank if the price gap no longer justifies "premium only".
  3. Update the Proton notes (free countries, jurisdiction).

#### `tools/best-vpn-streaming-travel` - Best VPN for Streaming While Traveling (2025)

- Severity: HIGH | Effort: M | pubDate 2025-09-15
- Outdated:
  - The table column "Max (HBO)" and the "HBO Max" / "HBO" mentions are inconsistent. The service rebranded back to HBO Max in July 2025. LIKELY (well known).
  - ExpressVPN "$6.67/month annual, 8 device limit" -> tiered, from about $3.49/mo, 10+ devices. VERIFIED (fact sheet).
  - NordVPN "$3.39/month" -> from $3.49. VERIFIED.
  - Proton "$4.99 monthly" and IPVanish "$2.99" prices have probably drifted. LIKELY.
  - The streaming compatibility matrix and speed tests are undated. Unblocking results change often, so they need a "tested in <month year>" stamp. "Landed in Tokyo last fall" is relative-date text.
- Update plan:
  1. Rename the Max column to HBO Max and update the ExpressVPN and NordVPN pricing and devices.
  2. Re-test or re-source the unblock matrix and add a dated "last tested" line.

#### `tools/best-vps-hosting-remote-business` - Best VPS Hosting for Remote Businesses (2025)

- Severity: HIGH | Effort: M | pubDate 2025-05-12
- Outdated:
  - A2 Hosting listed as a provider -> acquired by World Host Group and rebranded to hosting.com (April 2025); now 13 data centers, not 4. VERIFIED (https://www.prnewswire.com/news-releases/a2-hosting-becomes-hostingcom-with-aim-to-be-the-most-trusted-brand-in-hosting-302448950.html)
  - Linode "Akamai bought them recently... In 2024... Only 11 locations" -> acquired 2022, now branded Akamai Cloud (Linode) with 25+ core compute regions. LIKELY
  - Hostinger VPS "$3.99, 1GB RAM, 20GB" -> current entry plan KVM 1 is about $4.99 intro with 4GB RAM, 50GB NVMe, 4TB bandwidth. LIKELY
  - Vultr "$2.50" and Lightsail "$3.50" -> both are IPv6-only plans; with a public IPv4 the entry price is $3.50 (Vultr) and $5 (Lightsail, after AWS IPv4 charges in 2024). LIKELY
  - cPanel "$15-45/month" -> cPanel raised prices again (roughly $26-65+ per month by account tier). LIKELY
  - CyberPanel recommended as free panel -> mass exploitation of CyberPanel (PSAUX ransomware, Oct 2024) should be mentioned. LIKELY
  - Missing Hetzner (top price/performance provider, US locations). LIKELY
  - Benchmarks "November 2024". VERIFIED (in file)
- Update plan:
  1. Replace A2 Hosting with hosting.com (or drop it), fix Linode naming/regions, Hostinger specs, IPv4 pricing notes.
  2. Add Hetzner; add a CyberPanel security caveat; update cPanel pricing.
  3. Re-run or re-date benchmarks; retitle 2026.

#### `tools/best-web-hosting-remote-business` - Best Web Hosting for Remote Businesses (2025)

- Severity: HIGH | Effort: M | pubDate 2025-05-03
- Outdated:
  - A2 Hosting section and budget recommendations -> now hosting.com. VERIFIED (https://www.techradar.com/pro/a2-hosting-rebrands-as-hosting-com)
  - Bluehost "Owned by EIG" -> EIG became Newfold Digital (2021). LIKELY
  - WP Engine is the #1 pick with no mention of the WP Engine vs Automattic dispute (Sept 2024 onward: WordPress.org access block, ACF forked to SCF, ongoing litigation). Readers expect this context. LIKELY
  - Flywheel "Tiny $15..." and "Local by Flywheel" -> Flywheel folded into WP Engine; Local is now "Local by WP Engine"; plan lineup changed. LIKELY
  - Kinsta "Starter $35 / Pro $70 / Business 1 $115" -> Kinsta renamed plans (Single 35k and multi-site tiers, bandwidth-based option). LIKELY
  - SiteGround "Free CDN via Cloudflare" -> SiteGround uses its own SiteGround CDN since 2021. LIKELY
  - Stats "Amazon 100ms = 1%" (2006) and "53% leave after 3s" (2016) are very old. LIKELY
  - Cloudways DO 1GB "$14", AWS "$36.51", GCP "$33.63" likely moved. LIKELY
  - Overlap with `managed-wordpress-hosting-compared` and `cloud-vs-traditional-hosting`. LIKELY
- Update plan:
  1. Replace A2 with hosting.com, fix Bluehost ownership, add a short WP Engine/Automattic note under the WP Engine pick.
  2. Refresh Kinsta, Flywheel, Cloudways pricing; fix SiteGround CDN.
  3. Swap old stats for current ones (e.g., CrUX / Deloitte "Milliseconds Make Millions"); retitle 2026.

#### `tools/is-notion-worth-it` - Is Notion Worth It? Honest Review for Remote Workers (2025)

- Severity: HIGH | Effort: M | pubDate 2025-03-10
- Outdated:
  - "No Automations ... Notion doesn't. You need Zapier or Make" -> Notion has native database automations and buttons (since late 2023), and AI Agents since Notion 3.0 (Sept 2025). This is factually wrong now. VERIFIED (Agents): https://www.alternativeto.net/software/notion/news/ . LIKELY (automations date).
  - "Offline mode ... can't create new content" -> native offline mode (Aug 2025) lets all users view, edit and create offline, with automatic downloads on paid plans. The "Offline-first workers should skip" and FAQ answers need rewriting. VERIFIED: https://www.notion.com/releases/2025-08-19
  - "Business - Fifteen per user monthly" and "thirty-six hundred yearly" for 20 users -> $20/user annual ($4,800/yr for 20), including full Notion AI. The Plus "ten" is correct for annual but $12 monthly. VERIFIED: https://costbench.com/software/project-management/notion/
  - The "Compared to Others" figures are stale: Evernote Personal $10.83 is gone (see fact sheet), and ClickUp Unlimited "ten" is the monthly price ($7 annual).
  - "speed remains a complaint in twenty twenty-five" (x2) is dated text. Notion Mail and Notion Calendar are not mentioned.
- Update plan:
  1. Rewrite the "What's Annoying" section (automations, offline) and the "Who should skip" section.
  2. Update the pricing tiers (AI moved into Business) and the cost breakdown.
  3. Add a Notion AI and Agents section and change the year references.

#### `tools/notion-vs-clickup-vs-monday` - Notion vs ClickUp vs Monday.com: Ultimate Comparison (2025)

- Severity: HIGH | Effort: M | pubDate 2025-09-10
- Outdated:
  - The feature table has "Automation: Notion ✗ No" and the text says "Notion has zero native automation". That is wrong: Notion has database automations and AI Agents. LIKELY / VERIFIED (Agents, see above).
  - Notion Business "$15/user/mo" -> $20 with AI. VERIFIED.
  - ClickUp "Unlimited $10 / Business $19" are monthly prices. The annual prices are $7 / $12. ClickUp Brain is a $9/user add-on on every seat, which matters for the "cheapest" FAQ. VERIFIED: https://get-alfred.ai/blog/clickup-pricing
  - Notion "Mobile app lags / offline" claims need a refresh after the 2025 offline mode and performance work. VERIFIED (offline).
  - Missing: an AI comparison (Notion AI in Business, ClickUp Brain add-on, monday AI credits). This is now a core differentiator.
- Update plan:
  1. Fix the automation row, the text and the FAQ ("Can Notion replace ClickUp?" still says no native automations).
  2. Normalize prices to annual/monthly and add an AI pricing row.
  3. Retest and refresh the performance section wording.

#### `tools/website-speed-optimization-guide` - Website Speed Optimization: Complete Guide (2025)

- Severity: HIGH | Effort: M | pubDate 2025-06-20
- Outdated:
  - "The numbers you should care about" lists FID (First Input Delay, under 100ms) -> INP replaced FID as a Core Web Vital on March 12, 2024. The article later lists INP correctly, so it contradicts itself. LIKELY (well documented)
  - "AVIF ... browser support is still catching up" -> AVIF is supported in all major browsers (Edge added it in 2024). LIKELY
  - "PHP version 8.0 or newer" checklist -> PHP 8.0 and 8.1 are end-of-life; recommend 8.3/8.4+. LIKELY
  - WP Rocket "$49/year" -> WP Rocket raised to $59/yr single site. LIKELY
  - "Google starts considering you slow once you cross 3 seconds" -> Google's thresholds are CWV-based (LCP 2.5s etc.), not total load time. LIKELY
  - Old stats (Amazon 100ms 2006, 53% mobile 3s 2016, "80% of shoppers" undated). LIKELY
  - Missing modern techniques: Speculation Rules API (prerender), fetchpriority="high" for LCP image, bfcache, 103 Early Hints, font-display, third-party script auditing. LIKELY
  - KeyCDN/Bunny CDN notes share the CDN article's stale facts. LIKELY
- Update plan:
  1. Remove FID from the metrics list and add INP there; align both CWV sections.
  2. Update AVIF, PHP, WP Rocket facts; replace dated stats.
  3. Add a short "2026 techniques" block (Speculation Rules, fetchpriority, bfcache); retitle 2026.

#### `gear/how-much-ram-remote-work` - How Much RAM Do You Really Need for Remote Work? (2025)

- Severity: HIGH | Effort: S | pubDate 2025-09-21
- Outdated:
  - "Eight gig: Basic stuff" framing and "Runs fine on eight" -> Apple made 16GB the base on all M-series Macs in October 2024, and Copilot+ PCs require 16GB. The exception is the 8GB MacBook Neo, which is itself a good talking point. VERIFIED for the Neo (https://en.wikipedia.org/wiki/MacBook_Neo); LIKELY for the rest
  - "+$50-150" for 16GB and "+$150-300" for 32GB -> invalid after the 2026 DRAM surge (about 170% cumulative contract price rise). Upgrades and higher-RAM configs cost much more, and some OEMs are cutting RAM to hold price points. VERIFIED (https://en.wikipedia.org/wiki/2025%E2%80%93present_global_memory_supply_shortage)
  - Laptop picks "MacBook Air M3" and "MacBook Pro 14 with M3 Pro" -> MacBook Air M5 and MacBook Pro 14 M5 Pro. VERIFIED (cross-cutting sources)
  - "Acer Aspire 5 ... supports up to thirty-two" -> old model. Current Aspire models vary, and many now solder RAM. LIKELY
  - Missing: on-device AI features (Apple Intelligence, Copilot+) raise RAM needs, and LPCAMM2 upgradeable memory is appearing. LIKELY
- Update plan:
  1. Reframe to "16GB is the floor in 2026". Explain the Neo's 8GB trade-off and the AI feature RAM needs.
  2. Replace the price-impact column with 2026 figures and a shortage note, and update the laptop picks to the M5 generation.
  3. Bump the year.

#### `tools/best-email-hosting-for-small-businesses` - Best Email Hosting for Small Businesses (2025)

- Severity: HIGH | Effort: S | pubDate 2025-12-07
- Outdated:
  - Microsoft 365 "Six bucks Business Basic, Twelve fifty Standard, Twenty-two Premium" -> since July 1, 2026: Basic $7, Standard $14, Premium $22 (unchanged); plans add Copilot Chat. VERIFIED (https://www.gravoc.com/2026/06/04/microsoft-365-pricing-is-going-up-july-2026-what-businesses-should-know/)
  - "Microsoft is six to start" in Quick Numbers -> $7. VERIFIED (same)
  - Google Workspace $7 / $14 / $22 is correct (post-March 2025 prices) but the article never mentions Gemini is bundled (the reason for the hike). VERIFIED (https://www.emailvendorselection.com/google-workspace-pricing/)
  - Zoho FAQ "You can't use custom domains on free" -> Zoho Mail Forever Free plan does host one custom domain (up to 5 users, 5GB each; web/app access only, availability varies by region). LIKELY
  - Missing: Gmail/Yahoo bulk sender rules (Feb 2024) and Microsoft Outlook.com rules (May 2025) requiring SPF, DKIM, DMARC; the "Deliverability Matters" section should mention setting these up. LIKELY
  - Teams unbundling (M365 plans sold with and without Teams in some regions). LIKELY
- Update plan:
  1. Update Microsoft prices everywhere (body, Quick Numbers) and mention Copilot Chat / Gemini bundling.
  2. Fix the Zoho free-plan FAQ.
  3. Add a short SPF/DKIM/DMARC checklist to the migration section; retitle 2026.

#### `tools/best-retirement-planning-apps-for-freelancers` - Best Retirement Planning Apps for Freelancers (2025)

- Severity: HIGH | Effort: S | pubDate 2025-12-07
- Outdated:
  - "SEP IRA ... up to 69,000 for 2024" (body and FAQ) and "23,000 limit on a regular 401(k)" -> 2026 limits: SEP $72,000, 401(k) employee $24,500, IRA $7,500. VERIFIED (https://www.irs.gov/newsroom/401k-limit-increases-to-24500-for-2026-ira-limit-increases-to-7500, https://www.fidelity.com/learning-center/smart-money/sep-ira-contribution-limits)
  - Betterment "$4/mo or 0.25% if 20k or 250 monthly deposits" (table, body, FAQ) -> from Jan 2026: $5/mo unless balance >= $24,000 or $200/mo recurring deposits. VERIFIED (https://www.betterment.com/help/fees)
  - Betterment Premium "0.65% plus 299 yearly" -> Premium is 0.65% with a $100k minimum; the $299 is per-call advice packages, not an annual add-on. LIKELY
  - Acorns "$3-5/mo, Personal tier" -> Acorns tiers are Bronze $3 / Silver $6 / Gold $12. LIKELY
  - Missing: SECURE 2.0 allows Roth SEP contributions; Wealthfront went public (Dec 2025). LIKELY
  - Overlap: `blog/retirement-savings-freelancer` covers similar ground; check both for the same stale limits. LIKELY
- Update plan:
  1. Replace all 2024 limits with 2026 figures (and note they index yearly).
  2. Update Betterment and Acorns fee structures in table, body, FAQ.
  3. Add a short Roth SEP / Solo 401(k) note; retitle 2026.

### MEDIUM

#### `blog/best-crm-software-small-business` - I Lost a $15K Client Because of a Spreadsheet

- Severity: MEDIUM | Effort: M | pubDate 2025-05-30
- Outdated:
  - HubSpot "Free -> $20/month -> suddenly $500/month": Starter Customer Platform is still $20/seat (often discounted), but Sales Hub Professional is now $90/seat/mo annual plus a $1,500 onboarding fee. Re-describe the jump as per seat. VERIFIED: https://www.hubspot.com/products/crm/starter and https://www.hubspot.com/pricing/sales
  - Freshsales "Free plan: Yes (basic)": sources report the free plan was dropped in 2026 in favor of a 21-day trial and a Growth plan from about $9/user. VERIFIED (conflicting sources, confirm on the vendor page): https://www.emailtooltester.com/en/crm/freshsales-review/pricing/ and https://www.freshworks.com/crm/pricing/
  - Pipedrive "$14/mo": plans were renamed Lite/Growth/Premium/Ultimate in 2024. Confirm the entry price. LIKELY
  - monday sales CRM "$12/mo" is per seat with a 3-seat minimum, so the real entry cost is about $36/mo. LIKELY
  - Zoho "interface feels like 2015" is outdated after the Zoho CRM UI redesign. LIKELY
  - Missing: the AI agent features every CRM now markets (HubSpot Breeze agents, Salesforce Agentforce, Pipedrive AI). A 2026 reader expects them. LIKELY
- Update plan: 1) Re-price the comparison table and fix the Freshsales free-plan cell. 2) Add a short "AI features that actually help small teams" paragraph. 3) Add a year to the title for freshness (optional).

#### `blog/best-team-communication-tools` - Best Team Communication Tools for Remote Work (2025)

- Severity: MEDIUM | Effort: M | pubDate 2025-06-03
- Outdated:
  - Slack: the June 2025 repackaging put AI into Pro and raised Business+ from $12.50 to $15. Pro is $7.25 annual / $8.75 monthly. The free plan is still 90 days of history and 10 integrations. Add the free-plan integration cap and the AI note. VERIFIED: https://slack.com/blog/news/june-2025-pricing-and-packaging-announcement
  - "Teams (included with 365)": Microsoft unbundled Teams worldwide in April 2024, and new business suites are sold with or without Teams. "Already included" is no longer automatic. LIKELY
  - Microsoft Teams free: "100 users" row. Check the current free limits (60-minute meetings). LIKELY
  - Zoom Pro "$13.33/host" and Loom "$12.50/user": confirm current prices. Loom is now an Atlassian product with AI features. LIKELY
  - "2,400+ integrations" for Slack: Slack now says 2,600+. LIKELY
- Update plan: 1) Refresh the prices in the Standard Setup stack. 2) Fix the Teams "included" claim. 3) Add an AI line per tool (Slack AI, Zoom AI Companion, Gemini in Meet).

#### `blog/managed-wordpress-hosting-compared` - Managed WordPress Hosting Compared (2025)

- Severity: MEDIUM | Effort: M | pubDate 2025-03-18
- Outdated:
  - Missing the WP Engine vs Automattic/WordPress.org dispute (Sept 2024: WP Engine was blocked from WordPress.org resources; a preliminary injunction followed in Dec 2024). Anyone choosing WP Engine in 2026 will look for this. LIKELY
  - Cloudways "$14/mo" -> entry about $11/mo (DO Standard 1GB). VERIFIED: https://www.cloudways.com/en/pricing.php
  - SiteGround "$3/month intro price becomes $15" -> renewal on the entry plan is about $17.99+. LIKELY
  - Kinsta "$35/mo, most expensive" and WP Engine "$20/mo, 10GB": confirm current entry plans. LIKELY
  - Flywheel: check its status and plan limits (WP Engine has been folding Flywheel features into its own platform). LIKELY
- Update plan: 1) Re-price the table. 2) Add a neutral "WP Engine vs WordPress.org dispute: what it means for you" note. 3) Recheck Flywheel before keeping it as a pick.

#### `blog/ultimate-home-office-setup` - How to Set Up a Productive Home Office on Any Budget (2025)

- Severity: MEDIUM | Effort: M | pubDate 2025-07-02
- Outdated:
  - "IKEA MARKUS ... around $120" -> the US price is about $229-249. The $450 budget build no longer adds up. LIKELY
  - "LINNMON table top with ADILS legs" -> LINNMON was discontinued (replaced by LAGKAPTEN). LIKELY
  - "Autonomous ErgoChair Pro around $350" -> now about $449+. LIKELY
  - "Herman Miller Aeron... That 12-year warranty still applies even secondhand" -> wrong. The warranty covers the original purchaser from an authorized dealer only. This is a factual error that affects buying decisions. LIKELY
  - Uplift V2, Jabra Evolve2 40, Dell monitor prices: check current models and 2025-2026 tariff-driven price increases. LIKELY
- Update plan: 1) Rebuild the three budget tiers with current prices and models. 2) Fix the secondhand warranty claim. 3) Check the IKEA product names.

#### `gear/best-laptop-bags-backpacks` - Best Laptop Bags & Backpacks for Digital Nomads (2025)

- Severity: MEDIUM | Effort: M | pubDate 2025-11-17
- Outdated:
  - Tortuga Outbreaker (reviewed, with affiliate button) -> discontinued. It was renamed the Tortuga Travel Backpack Pro in 2023, and the Travel Backpack 30L/40L line replaced it. VERIFIED (https://www.tortugabackpacks.com/blogs/tortuga/outbreaker-backpack-travel-backpack-pro)
  - Peak Design Everyday Backpack -> now on V2 or newer with changed pricing. "$299" and "3.3 lbs" need re-checking. LIKELY
  - Aer Travel Pack 3 ($249) -> Aer has refreshed the Travel Pack line since. Confirm whether Travel Pack 3 is still sold and at what price. LIKELY (unverified)
  - WANDRD PRVKE ($264) -> the current version is PRVKE V3 with different pricing. LIKELY
  - Tariffs in 2025-2026 raised prices for many imported bags. All prices need a live check. LIKELY
  - "The TSA Thing" section -> TSA ended the shoes-off requirement in July 2025, and CT scanners at more checkpoints let laptops stay in bags. The section should reflect that. LIKELY (knowledge)
- Update plan:
  1. Replace Tortuga Outbreaker with Tortuga Travel Backpack Pro or 40L (new specs and affiliate link).
  2. Re-verify every bag's current version and price (Nomatic, Peak Design, Aer, WANDRD, Bellroy).
  3. Refresh the TSA section and bump the year.

#### `gear/best-mechanical-keyboards` - Best Mechanical Keyboards for Remote Work (2025)

- Severity: MEDIUM | Effort: M | pubDate 2025-03-19
- Outdated:
  - Keychron K2 ($89, top pick) -> Keychron's current line is the K2 V2 and the K2 Max (QMK/VIA, 2.4GHz, hot-swap) and K2 HE (magnetic). Confirm which K2 SKUs are still sold and at what price. LIKELY (knowledge)
  - Keychron Q1 "Wired only, no Bluetooth" ($179) -> factually outdated. The Q1 Pro (2023) and Q1 Max (2024) are wireless. Update the table's "Wired" connection value and the FAQ list. LIKELY (knowledge)
  - NuPhy Air75 ($109) -> now on Air75 V2 and V3. The price and specs changed. LIKELY
  - Missing trend: Hall-effect/magnetic switches and cheaper gasket boards (for example the Keychron V/K Max series and Aula/Epomaker). LIKELY
  - The Das Keyboard 4, Logitech MX Mechanical, Ducky One 3, Leopold FC660M and RK84 entries mostly hold up. Re-check prices for tariff drift. LIKELY
- Update plan:
  1. Update the Keychron K2 and Q1 to their current variants and fix the "wired only" claims.
  2. Update the NuPhy Air75 version and re-price all 8 boards.
  3. Bump the year and optionally add a line on Hall-effect switches.

#### `gear/best-travel-adapters` - Best Travel Adapters for International Nomads (2025)

- Severity: MEDIUM | Effort: M | pubDate 2025-06-21
- Outdated:
  - "Anker PowerPort Atom" universal adapter -> PowerPort Atom was a 2019-2020 GaN charger line. It is not a current Anker universal adapter. Anker's current travel adapters are the Nano Travel Adapter line. Verify the product and affiliate target. LIKELY (knowledge)
  - Zendure Passport III and the Satechi 75W Travel Charger -> check availability. Newer GaN universal adapters now do 65-140W with multiple USB-C PD ports (for example Ugreen and Anker Nano). LIKELY
  - Epicka and TESSAN top picks have USB-C without PD (18W or less). A 2026 reader with a USB-C laptop and phone expects at least 30-65W PD on the top pick. LIKELY
  - Plug type facts are evergreen. The "China uses Type I" claim in the plug list is reasonable.
- Update plan:
  1. Replace the Anker PowerPort Atom with a current Anker Nano travel adapter, and verify the Zendure/Satechi.
  2. Consider promoting a GaN PD universal adapter to the top pick, then re-price and bump the year.

#### `blog/cloud-vs-traditional-hosting` - Cloud vs Traditional Hosting: What Actually Matters (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-03-30
- Outdated:
  - "A2 Hosting" -> renamed hosting.com in April 2025 after World Host Group bought it. VERIFIED: https://www.techradar.com/pro/a2-hosting-rebrands-as-hosting-com
  - Cloudways "From $14/month" -> entry DigitalOcean Standard 1GB is about $11/mo ($14 is the Premium tier). VERIFIED: https://www.cloudways.com/en/pricing.php
  - Kinsta "$35/month" and WP Engine "$20/month": confirm current entry plans. LIKELY
  - "Bluehost - WordPress recommends them": check that it is still on the WordPress.org hosting page. LIKELY
  - Missing: edge and serverless hosting (Netlify, Vercel, Cloudflare) as a third option for static and Jamstack sites. LIKELY
- Update plan: 1) Rename A2 to hosting.com and re-price the provider list. 2) Add one short paragraph on edge/static hosting with a link to tools/best-static-site-hosting-for-developers.

#### `blog/find-reliable-wifi-anywhere` - How to Find Reliable WiFi Anywhere in the World (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-04-21
- Outdated:
  - "Workfrom - ... speed tests from actual users" -> Workfrom has pivoted to virtual coworking and coffee meetups. Its crowd-sourced place finder is no longer its main product. VERIFIED (partial): https://workfrom.co/
  - "South Africa is fine until the power goes out (which happens a lot lately)" -> load-shedding has been largely suspended since 2024. The honorable-mention text in the destinations article repeats the claim. LIKELY
  - "Most US airports still make you watch ads" -> most major US airports have free WiFi without ads now, and several US airlines offer free onboard WiFi (Delta, United Starlink rollout). LIKELY
  - Missing: Starlink Mini and Starlink roaming plans as the 2025-2026 backup option for nomads, plus 5G home and travel routers. LIKELY
- Update plan: 1) Swap Workfrom for current tools (for example, Google Maps "good for working" and coworking apps). 2) Fix the South Africa and airport lines. 3) Add a Starlink Mini backup paragraph.

#### `blog/vpn-public-wifi-guide` - VPN for Public WiFi: Complete Guide (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-10-12
- Outdated:
  - "Authenticator apps (Authy, Google Authenticator)": Authy desktop apps were shut down in 2024 after a phone-number data leak. Recommend other apps (for example, 2FAS, Ente Auth, or the password manager's own). LIKELY
  - Missing: passkeys. They are now the default on Google, Apple, Microsoft and most banks, and are the headline 2025-2026 security advice. They should sit above "hardware keys" in the 2FA ranking. LIKELY
  - The "Lisbon Incident" session-hijack framing overstates public WiFi risk in an HTTPS-by-default world (the FTC softened its public WiFi guidance in 2024). Reframe around evil-twin hotspots and phishing so the article stays credible. LIKELY
- Update plan: 1) Replace Authy. 2) Add a passkeys section. 3) Tone the threat model down to current reality.

#### `gear/best-audio-interfaces-for-remote-work` - Best Audio Interfaces for Remote Work (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-08
- Outdated:
  - PreSonus AudioBox USB 96 and "Studio One Artist included" -> on 2026-01-13 PreSonus AudioBox became "Fender AudioBox" and Studio One became "Fender Studio Pro" (v8). The H2 heading, quick-picks row, full table ("Studio One Artist"), FAQ and budget guide all use the old names. VERIFIED (https://www.soundonsound.com/news/studio-one-becomes-fender-studio-pro, https://musictech.com/news/gear/presonus-studio-one-pro-becomes-fender-studio-pro/)
  - Scarlett Solo 4th Gen at "~$130" -> list price is $139.99. 2i2 4th Gen at "~$180" -> $199.99. 4th Gen is still the current generation, with no 5th Gen yet. VERIFIED (https://focusrite.com/scarlett)
  - SSL2 (~$250) -> the current model is SSL2 MKII (2024), and SSL2+ MKII sits above it. LIKELY (knowledge)
  - Internal contradiction: the "Expensive Stuff" section says "three hundred bucks minimum" but then lists $200-250 prices. This is not strictly outdated, but fix it in the same pass.
  - Tariff-era price drift on Behringer UMC22 (~$50), MOTU M2 and UA Volt. Re-check the live prices. LIKELY
  - A 2026 buyer would expect more hybrid options such as RODECaster Duo/Pro II and Shure MV7+ (USB/XLR mics that skip the interface). LIKELY
- Update plan:
  1. Rename PreSonus/Studio One to Fender AudioBox/Fender Studio Pro and check which DAW tier is now bundled.
  2. Update the Scarlett prices and change SSL2 to SSL2 MKII. Fix the "$300 minimum" line.
  3. Bump the year and refresh all price cells in both tables.

#### `gear/best-monitor-arms-and-mounts` - Best Monitor Arms and Mounts for Home Office (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-08
- Outdated:
  - Ergotron LX at $179 and dual LX at $399: Ergotron raised prices in 2025, and the LX is typically about $200-230 now. LIKELY
  - AmazonBasics arm at $109 has drifted. LIKELY
  - Internal inconsistency: the VIVO Premium is "like thirty bucks" in the intro but $50 everywhere else.
  - Missing: the growth of heavy OLED/ultrawide monitors and arms rated for them, and newer budget brands (Ergear, HUANUO). LIKELY
- Update plan:
  1. Reprice all 6 arms, fix the VIVO price inconsistency, and bump the title year.
  2. Add one sentence about checking weight for 2025-2026 34-49 in. OLED ultrawides.

#### `gear/best-podcast-equipment-starter-kits` - Best Podcast Equipment Starter Kits Under $300 (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-08
- Outdated:
  - Scarlett Solo "around $130" -> $139.99, which pushes the "Under $250" total higher. VERIFIED (https://focusrite.com/scarlett)
  - "Fourth gen version dropped recently" -> it launched in 2023. That wording is stale.
  - FAQ and summary "Blue Yeti" -> now Logitech G Yeti. VERIFIED (https://www.engadget.com/logitech-retires-the-blue-microphone-brand-083111975.html)
  - MOVO PodPak-2 ($299) -> confirm it still exists and at what price. LIKELY (unverified)
  - Missing 2026 options: Rode PodMic USB (USB+XLR), Shure MV7+, RODECaster Duo, and remote recording (Riverside) as part of a starter setup. LIKELY
- Update plan:
  1. Update the Scarlett price and kit totals, rename Blue Yeti, and verify the MOVO kit.
  2. Add the PodMic USB as a hybrid option and bump the year.

#### `gear/best-speakers-home-office` - Best Speakers for Home Office (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-08-12
- Outdated:
  - Bose Companion 2 Series III -> likely discontinued. Verify, and replace it if so. LIKELY (unverified)
  - Razer Nommo (original) -> replaced by the Nommo V2 line (2023). LIKELY
  - Klipsch ProMedia 2.1 -> the current SKU is the ProMedia 2.1 Bluetooth. The price may differ. LIKELY
  - Audioengine A2+, Edifier R1280DB/R1280T, Creative Pebble V3 and Logitech Z407 are all still current. Just re-check prices for tariff drift. LIKELY
- Update plan:
  1. Verify the Bose Companion 2 and Razer Nommo, and replace them if EOL (for example the Edifier MR4 or Creative Pebble Pro).
  2. Re-price and bump the year.

#### `guides/are-standing-desks-actually-worth-it` - Are Standing Desks Actually Worth It? Honest Answer (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-02-04
- Outdated:
  - "Brands you'll see recommended... include Uplift and Fully and Autonomous": Fully shut down in April 2025. VERIFIED: https://standingdeskreference.com/posts/jarvis-discontinued-replacement/
  - The price bands ("electric start around $400", "$400-800") are now low. Dual-motor frames start around $300, but mid-range desks (UPLIFT V3 $699) went up. VERIFIED: https://www.remoteofficeguy.com/flexispot-e5-vs-e6-vs-e7/
  - The Mayo Clinic Proceedings 2015 calorie study is still valid but old. Newer evidence exists (for example the 2024 Univ. of Sydney UK Biobank study finding more standing time does not lower cardiovascular risk). LIKELY
  - Missing: walking pads, which have become a mainstream alternative. They are only mentioned in passing as "desk treadmills".
  - The body text is very padded (long run-on sentences). This affects readability, not dates.
- Update plan:
  1. Remove "Fully", refresh the price bands, and add one 2024-2025 study to the research section.
  2. Expand walking pads into a short alternative paragraph and link a future walking pad article. Bump the title.

#### `guides/do-i-need-vpn-cafes` - Do I Need a VPN When Working from Cafes?

- Severity: MEDIUM | Effort: S | pubDate 2025-07-02
- Outdated:
  - The core claim ("Yeah, you need a VPN. No debate", "passwords floating through the air", "most cafe networks don't encrypt anything") ignores HTTPS everywhere. The FTC's current consumer guidance says public Wi-Fi is "usually safe" because most sites encrypt. Keep the VPN recommendation, but make the threat model accurate: DNS, evil twins, non-HTTPS apps, privacy from the network owner. VERIFIED (https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know)
  - The anecdote about a friend sniffing a Dropbox session cookie over cafe Wi-Fi in 2019 is not credible, because Dropbox was fully HTTPS with secure cookies by then. It is a credibility risk.
  - The "Fake Flash Player needs updating" popup -> Flash reached end of life in 2020. Use "fake browser update" or "ClickFix fake CAPTCHA" lures instead. LIKELY
  - "ExpressVPN genuinely the fastest" and "about four bucks a month" -> ExpressVPN moved to tiered plans (Basic/Advanced/Pro) in 2025. Re-verify pricing claims. LIKELY
- Update plan:
  1. Reframe the "why" around the real 2026 risks while still recommending a VPN, and cite the FTC honestly.
  2. Replace the Flash and Dropbox examples and refresh the provider blurbs and prices.

#### `guides/how-many-monitors-do-you-actually-need` - How Many Monitors Do You Actually Need? Honest Answer (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-06-12
- Outdated:
  - "$250-400 per monitor" for a 27 in. 1440p: good 27 in. 1440p panels now cost about $150-250, and 27 in. 4K about $250-300. The FAQ's "$500-800 total for two" is high. LIKELY
  - The "4K not needed" FAQ is dated for Mac users (macOS scaling favors about 218 ppi, so 27 in. 4K/5K is the common Mac recommendation). LIKELY
  - Missing: 2025-2026 trends like affordable OLED and 5K monitors, 32 in. 4K as a two-monitor replacement, and virtual displays (Apple Vision Pro Mac Virtual Display, XREAL glasses). LIKELY
  - The PMC2864034 citation should be checked to confirm it is actually a multi-monitor productivity study. It is undated in the text and the "10-20%" figure comes from old (2008-era) research. LIKELY
- Update plan:
  1. Update the price bands and add a Mac-specific resolution note.
  2. Verify or replace the research citation and add a short "newer options" paragraph. Bump the title.

#### `guides/how-to-run-effective-remote-meetings` - How to Run Effective Remote Meetings (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-03-24
- Outdated:
  - "Around is designed for small floating-head style calls" -> Miro deprecated Around, and the apps were available only until 31 March 2025. VERIFIED (https://new.around.co, https://miro.com/marketplace/around-by-miro-labs/)
  - The "AI Meeting Tools" section lists only Otter, Grain and Fireflies -> built-in AI is now standard: Zoom AI Companion, Gemini "take notes for me" in Meet, Copilot recap in Teams, plus Granola, tl;dv and Fathom. It should also cover consent and recording-law etiquette for bots. LIKELY
  - The "Should I record everything?" FAQ doesn't address AI bots joining calls automatically. LIKELY
- Update plan:
  1. Remove Around and expand the AI section into a proper "AI notetakers" subsection with etiquette (announce bots, consent, data retention).
  2. Title to 2026.

#### `guides/internet-speed-remote-work` - What Internet Speed Do You Need for Remote Work?

- Severity: MEDIUM | Effort: S | pubDate 2025-08-06
- Outdated:
  - Broken link: the Zoom FAQ href is "https://support. Zoom.com/hc/..." (it contains a space and a capital Z), so it does not resolve. Verified in the source file (line 30).
  - Missing: the FCC broadband benchmark is 100 Mbps down / 20 up (raised from 25/3 in March 2024). The article's "minimum 25/5, recommended 50/10" should reference it. VERIFIED: https://docs.fcc.gov/public/attachments/DOC-401205A1.pdf
  - "WiFi six handles multiple devices better": Wi-Fi 7 routers are now mainstream and affordable, and new laptops (including the MacBook Air M5) ship with Wi-Fi 7. VERIFIED (Mac Wi-Fi 7): https://www.macworld.com/article/2655094/m5-macbook-air-design-display-specs-release-price.html
  - Missing: Starlink as a primary or backup connection for rural remote workers (latency now about 25-40 ms). Only 5G home internet is covered. LIKELY
- Update plan:
  1. Fix the Zoom URL and add the FCC 100/20 reference.
  2. Update the router advice to Wi-Fi 7 and add a Starlink paragraph in the backup section. Refresh the date.

#### `guides/personal-laptop-remote-work` - Can You Use Your Personal Laptop for Remote Work?

- Severity: MEDIUM | Effort: S | pubDate 2025-01-13
- Outdated:
  - Missing: Windows 10 end of support (October 14, 2025). A personal Windows 10 laptop without ESU is now unpatched, which directly contradicts "Keep your system updated". LIKELY (well known)
  - Missing: passkeys (now mainstream for work accounts), and BYOD-friendly enrollment modes (Apple User Enrollment, Intune app protection without full MDM), which address the article's "invasive MDM" concern. LIKELY
  - "Antivirus on Windows at minimum": Microsoft Defender is built in, so worth saying no third-party AV is needed.
- Update plan:
  1. Add a Windows 10 end-of-support callout to the security section and a passkeys line to the authentication advice.
  2. Mention app-level management as a middle ground to MDM, and refresh the date.

#### `guides/remote-team-collaboration-best-practices` - Remote Team Collaboration: What Actually Works (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-07-13
- Outdated:
  - The tool stack has no AI layer (Notion AI, Copilot, Gemini in Workspace, Slack AI summaries, AI notetakers). A 2026 reader expects guidance on AI summaries for async catch-up and on AI-use norms. LIKELY
  - The "Async Standups" bots are not named. Tools like Geekbot are still fine. Low risk.
  - Otherwise evergreen.
- Update plan:
  1. Add a short "AI in the collaboration stack" section (summaries, meeting notes, team norms for AI-drafted content).
  2. Title to 2026.

#### `guides/secure-home-wifi-network` - How to Secure Your Home WiFi Network for Remote Work (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-10-28
- Outdated:
  - "WPA3 out since 2018 but lots of routers still don't have it" -> WPA3 has been mandatory for Wi-Fi 6 certification since 2020, and 6 GHz / Wi-Fi 7 requires WPA3. Most routers sold since then support it. LIKELY
  - The router picks (ASUS RT-AX86U from 2020, generic "Nighthawk" and "Archer") -> should be current Wi-Fi 7 or 6E models (for example ASUS RT-BE series, TP-Link Archer BE series, eero Pro 7, Nest WiFi Pro). LIKELY
  - US regulatory scrutiny of TP-Link (Commerce/FCC reviews reported 2024-2025) is worth a neutral note for US readers. The status in 2026 is unverified. LIKELY
  - The US Cyber Trust Mark (FCC IoT security label, launched 2025) is relevant to the IoT section and missing. LIKELY
  - "US-CERT warned" -> US-CERT has been folded into CISA. LIKELY
  - "Setting up my home office last year" is relative, which is fine.
- Update plan:
  1. Update the WPA3 framing and router recommendations, and add the Cyber Trust Mark to the IoT advice.
  2. Change US-CERT to CISA and retitle to 2026.

#### `guides/time-blocking-vs-time-tracking` - Time Blocking vs Time Tracking: Which Works? (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-11-19
- Outdated:
  - No AI auto-scheduling tools (Reclaim.ai, Motion, Akiflow, Sunsama's AI planning). This category is central to time blocking in 2026. Clockwise, the best-known focus-time tool, was acquihired by Salesforce and shut down on 27 March 2026, which is worth a note if AI schedulers are added. VERIFIED for Clockwise (https://doodle.com/en/clockwise-is-shutting-down-what-to-do-next-in-2026/)
  - Sunsama "about twenty bucks monthly", Harvest "around eleven per person" and RescueTime "twelve monthly premium" -> re-verify. Harvest and Sunsama have repriced since 2024. LIKELY
  - "Twitter time" -> X.
  - Broken " . " punctuation throughout (copy defect).
- Update plan:
  1. Add an "AI schedulers" subsection (Reclaim, Motion) and re-verify prices.
  2. Fix the " . " artifacts and retitle to 2026.

#### `guides/vpn-vs-proxy-remote-work` - VPN vs Proxy: Which is Better for Remote Work?

- Severity: MEDIUM | Effort: S | pubDate 2025-10-04
- Outdated:
  - "Proxy... anyone monitoring sees your passwords, your work emails" -> overstated, because HTTPS protects content through a proxy. The real gaps are DNS, metadata, non-browser apps and trust in the proxy operator. Same FTC context as above. VERIFIED (https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know)
  - Missing middle options that 2026 readers meet: iCloud Private Relay, Chrome IP Protection, and encrypted DNS (DoH). Business readers should also meet ZTNA/SASE replacing corporate VPNs. LIKELY
  - "Netflix UK via proxy" -> streaming services block most datacenter proxies. Weak example. LIKELY
- Update plan:
  1. Correct the encryption framing and add a "private relay / encrypted DNS / ZTNA" comparison row.
  2. Refresh the prices mentioned ("three to twelve bucks").

#### `guides/work-remotely-different-time-zones` - How to Work Across Time Zones: Complete Guide (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-05-23
- Outdated:
  - "Clockwise does calendar management" -> Clockwise shut down on 27 March 2026 and all accounts and data were deleted. VERIFIED (https://www.usecarly.com/blog/is-clockwise-shutting-down/)
  - Timezone.io is listed as a team tool -> the project has been largely unmaintained. Confirm it still works or replace it with Slack's built-in local time or tools like Spacetime/Figured. LIKELY
  - No AI async tools (meeting recaps, Slack AI catch-up summaries), which are a key helper across time zones in 2026. LIKELY
  - The destination advice doesn't mention EES and Schengen day-counting for nomads choosing Europe (see the can-you-work article). LIKELY
- Update plan:
  1. Replace Clockwise (Reclaim.ai) and verify Timezone.io, then add AI recap tools to the async section.
  2. Title to 2026 and cross-link to the updated visa and legal articles.

#### `tools/accept-international-payments-freelancer` - Accept International Payments Without Losing 5%

- Severity: MEDIUM | Effort: S | pubDate 2025-01-09
- Outdated:
  - Title has no year (good), but pubDate is Jan 2025 and fee table uses rough figures. PayPal "4%+" still fair: international commercial receipts are the domestic rate + 1.5% plus a 3-4% conversion spread. VERIFIED (https://checkoutpage.com/blog/paypal-fees)
  - Wise "around 0.5%" -> conversion fees now start around 0.33% and vary by pair; USD ACH receipt free, USD wire $6.11. VERIFIED (https://wise.com/help/articles/2978013/what-are-the-fees-and-limits-for-receiving-money)
  - Payoneer "about 2%" -> up to 2% above mid-market on withdrawal conversion, 1% for non-local receiving accounts, plus $29.95 annual fee for low-volume accounts (not mentioned). VERIFIED (https://vaultleap.com/blog/payoneer-annual-fee-2026)
  - Stripe "2.9% + 30c plus 1% conversion" -> omits the +1.5% international card fee. LIKELY
  - Exchange-rate example "1 USD = 0.92 EUR" -> EUR strengthened in 2025 (about 0.85-0.87). LIKELY
  - Crypto section -> stablecoin payouts are now mainstream-ish (US GENIUS Act July 2025, Stripe stablecoin accounts, Payoneer/Wise stablecoin features). LIKELY
- Update plan:
  1. Refresh fee figures and add Payoneer annual fee and Stripe international surcharge.
  2. Update the FX example and expand the stablecoin paragraph.
  3. Set an updatedDate (no year in title needed).

#### `tools/best-crm-software-for-freelancers` - Best CRM Software for Freelancers (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-08
- Outdated:
  - Pipedrive "$14.90/user/month minimum" (tables, body) -> Lite $14 annual / $24 monthly; plans renamed Lite/Growth/Premium/Ultimate. VERIFIED (https://support.pipedrive.com/en/article/new-pipedrive-plans)
  - HubSpot "Paid tiers start at $15/month per seat" -> $15 annual, $20 monthly for Starter seats. LIKELY
  - Freshsales "Free / $15" -> Freshsales free plan was retired. LIKELY
  - Notion "$10/month per user" -> Plus is $10 annual / $12 monthly; Notion AI moved into Business plan ($20) in 2025; Notion Mail launched 2025, making Notion-as-CRM easier. LIKELY
  - AI FAQ ("used them maybe twice") -> HubSpot Breeze agents and Pipedrive AI are now core selling points. LIKELY
- Update plan:
  1. Update Pipedrive, HubSpot, Notion pricing; remove Freshsales free tier.
  2. Rewrite the AI FAQ to reflect 2026 features.
  3. Retitle 2026.

#### `tools/best-dns-services-for-privacy-and-speed` - Best DNS Services for Privacy and Speed (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-08
- Outdated:
  - Mac setup "Network preferences under Advanced, then the DNS tab" -> since macOS Ventura it is System Settings > Network > (interface) > Details > DNS. Windows 11 has a Settings path with native DoH, which the Control Panel steps skip. LIKELY.
  - Cloudflare "consistently beats everything else": 1.1.1.1 had a global outage on July 14, 2025, which supports the "keep a fallback resolver" advice. LIKELY.
  - AdGuard DNS "Premium about $3/month" and the Quad9 funding line ("Funded by IBM") are probably stale. Quad9 has been donor and sponsor funded for years. LIKELY.
  - "Noticed something weird in Bali last year" is relative-date text. The DNSPerf "14.52ms" figure needs a date.
- Update plan:
  1. Update the macOS and Windows 11 setup steps and mention browser-level secure DNS.
  2. Re-check the AdGuard and NextDNS prices, add a dated speed figure, and add a line on resolver outages and fallback.

#### `tools/best-encrypted-messaging-apps-for-remote-teams` - Best Encrypted Messaging Apps for Remote Teams (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-08
- Outdated:
  - Telegram: the article has no mention of the Sept 2024 policy change. Telegram now hands over IP addresses and phone numbers on valid legal requests. "Half a billion users" -> nearly 1 billion. VERIFIED: https://thehackernews.com/2024/09/telegram-agrees-to-share-user-data-with.html
  - "WhatsApp, Facebook Messenger, and Skype all borrowed [Signal Protocol]": Skype was shut down in May 2025. LIKELY (well known).
  - Signal "You need a phone number ... Signal has that on file": since Feb 2024, usernames let you hide your number from contacts. LIKELY.
  - WhatsApp began showing ads (Updates tab) in 2025, which supports the Meta argument. LIKELY.
  - Wire "Teams $5.83/user" and Threema "$5 one-time" are probably stale (Threema is about $5.99). LIKELY, verify.
  - Missing: the 2025 "Signalgate" lesson (the protocol is fine, but device and usage discipline matter), and Element X / Matrix 2.0.
- Update plan:
  1. Add the Telegram 2024 policy change and update its user count. Remove the Skype reference.
  2. Update the Signal username note, the WhatsApp ads note, and the Wire and Threema prices.

#### `tools/best-scheduling-tools-for-remote-teams` - Best Scheduling Tools for Remote Teams (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-08
- Outdated:
  - Calendly Standard "$12" and Teams "$20" per user are now $10 and $16 on annual billing ($12 and $20 on monthly). The article mixes monthly and annual prices and also calls the plan "Calendly Professional at $12". There is no Professional plan any more. VERIFIED: https://axisconsulting.io/calendly-pricing-guide/
  - Cal.com Teams "$15/user" is listed at $12-15/user depending on source. Confirm on cal.com. VERIFIED (range): https://zeeg.me/en/blog/post/cal-com-pricing
  - The FAQ says Google Calendar scheduling has "no buffer times ... weak". Google appointment schedules have had buffers, booking limits and Stripe payments (on paid Workspace tiers) since 2023-2024. LIKELY.
  - Acuity tier names and prices ($20/$34/$61) are probably monthly-billing figures with changed plan names. LIKELY.
  - Missing: AI schedulers and calendar assistants (Reclaim, Motion, Calendly's AI features, Gemini in Calendar).
- Update plan:
  1. Refresh the Calendly and Cal.com prices and label annual versus monthly consistently.
  2. Fix the Google Calendar FAQ and add a short "AI scheduling assistants" paragraph.

#### `tools/best-time-tracking-software` - Best Time Tracking Software for Freelancers (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-09-25
- Outdated:
  - Clockify "Five bucks Basic, Seven Standard, Twelve Pro" -> about $3.99 / $5.49 / $7.99 / $11.99 annual. LIKELY
  - Toggl "Built-in invoicing needs separate Toggl Invoice subscription" -> no longer accurate; Toggl Track has invoicing on paid tiers. LIKELY
  - Timely "$11 / $20 / $28" -> Timely repriced higher (roughly $11-28+ per user) and is now AI-first. LIKELY
  - Hours (Apple) -> check product status; Hours by Tapity has had long periods without updates. LIKELY (verify before keeping as a pick)
  - Mobile ratings use star emoji characters in table data -> violates the no-emoji rule for user-facing text (not outdated, but worth fixing in the refresh).
  - "Ran the numbers last year", planning-fallacy citation fine. VERIFIED (in file)
- Update plan:
  1. Refresh prices for all 7 tools; verify Hours is still maintained, swap if not (e.g., Early/Timeular).
  2. Replace star emojis with a text rating.
  3. Retitle 2026.

#### `tools/best-time-tracking-software-for-billing-clients` - Best Time Tracking Software for Billing Clients (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-12-07
- Outdated:
  - Toggl "nine bucks Starter, eighteen Premium" -> $9/$18 annual, $10/$20 monthly (inconsistent with sister article which says $10/$20). LIKELY
  - Clockify "Seven bucks Pro, Twelve Enterprise" -> tiers are Basic ~$3.99, Standard ~$5.49, Pro ~$7.99, Enterprise ~$11.99 (annual). LIKELY
  - Harvest "Twelve bucks per seat" -> Pro about $11 annual / $13.75 monthly. LIKELY
  - Time Doctor "$7 / $14" and Timing "$7 / $14" -> both repriced. LIKELY
  - "One hundred million time entries" on Toggl free plan reads like an error. LIKELY
  - Missing AI features (AI timesheet suggestions in Timely, Toggl, Clockify). LIKELY
  - Cannibalization with `best-time-tracking-software` (same three tools, same angle). LIKELY
- Update plan:
  1. Sync prices with the main time-tracking article and fix the Toggl free-plan line.
  2. Add a short AI timesheets note.
  3. Consider differentiating this piece (billing workflows, rounding, disputes) and linking to the main roundup.

#### `tools/free-vpn-vs-paid-vpn` - Free VPN vs Paid VPN: What You Need to Know (2025)

- Severity: MEDIUM | Effort: S | pubDate 2025-06-30
- Outdated:
  - ProtonVPN free "3 countries" -> 10 countries (Canada, Japan, Mexico, Netherlands, Norway, Poland, Romania, Singapore, Switzerland, US), auto-selected with a cooldown when you change server. VERIFIED: https://protonvpn.com/free-vpn/server , https://protonvpn.com/support/change-server-free-plan
  - Stats "A 2022 study found 75%..." and "CSIRO study: 38% ... malware" (the CSIRO paper is from 2016) are old. Cite sources and years, or replace them with newer research (for example the 2025 reports on free VPN apps with hidden Chinese ownership). LIKELY.
  - "Tweet about them and you get 5GB more": Twitter is now X, so check whether Windscribe still offers this. Windscribe, hide.me and TunnelBear free limits: LIKELY unchanged, verify.
  - Budget table: NordVPN "$3.39" -> $3.49. VERIFIED.
- Update plan:
  1. Update the Proton free row and FAQ, and the NordVPN price.
  2. Replace or date the statistics.

#### `tools/how-to-setup-vpn-all-devices` - How to Set Up a VPN on All Your Devices (2025 Guide)

- Severity: MEDIUM | Effort: S | pubDate 2025-05-31
- Outdated:
  - "Apple TV: No VPN app support" is wrong. tvOS 17 (2023) added native VPN apps, and NordVPN, Surfshark, ExpressVPN, PIA and others ship Apple TV apps. VERIFIED: https://9to5mac.com/best-vpn-apps-for-apple-tv/ , https://www.techradar.com/computing/cyber-security/nordvpn-releases-new-apple-tv-vpn-app
  - Mac "System Preferences" -> System Settings (macOS Ventura and later). LIKELY.
  - iOS "Kill switch . iOS calls it 'On Demand'": most major VPN apps now offer a real kill switch on iOS. On Demand is auto-connect, not a kill switch. LIKELY.
  - Fire TV: newer Fire TV devices run Amazon's Vega OS (from late 2025), which has a different app catalog. Check VPN app availability. LIKELY.
- Update plan:
  1. Rewrite the Apple TV section for native apps.
  2. Fix the macOS naming and the iOS kill switch wording, and add a Vega OS caveat for Fire TV.

#### `tools/wise-vs-paypal-vs-payoneer` - Wise vs PayPal vs Payoneer: Best for Remote Workers?

- Severity: MEDIUM | Effort: S | pubDate 2025-07-06
- Outdated:
  - Wise "0.35-1% fee" in FAQ -> about 0.33% and up. VERIFIED (https://vaultleap.com/blog/wise-fees-explained-2026)
  - Payoneer "Receiving fee $0", total cost ~$22 -> $0 only via local receiving accounts; 1% via non-local accounts; $29.95 annual fee if under threshold. VERIFIED (https://www.payoneer.com/pricing/)
  - PayPal "Receiving fee 4.4%" -> for US accounts, invoice/checkout receipts are 3.49% + $0.49 + 1.5% international (about 5%). VERIFIED (https://www.paypal.com/us/business/paypal-business-fees)
  - Currency table: Payoneer "Multi-currency Balance Yes (8)", "Local Bank Details 4+ countries" -> Payoneer now offers receiving accounts in roughly 10 currencies. LIKELY
  - Missing: Wise interest on balances, stablecoin options, PayPal USD (PYUSD). LIKELY
- Update plan:
  1. Rework the fee table with current tiers and add the Payoneer annual fee row.
  2. Update currency-support table.
  3. Add updatedDate.

### LOW

#### `blog/async-communication-remote-teams` - Async Communication for Remote Teams: The Guide (2025)

- Severity: LOW | Effort: S | pubDate 2025-03-31
- Outdated:
  - "(2025)" in title -> 2026. VERIFIED (articles.ts)
  - Tools list leaves out 2025-2026 AI features that async teams now rely on: Slack AI recaps and huddle notes (in paid plans since the June 2025 repackaging), Loom AI auto-titles and summaries (Atlassian owns Loom), Notion AI meeting notes, Zoom AI Companion. LIKELY / Slack VERIFIED: https://slack.com/blog/news/june-2025-pricing-and-packaging-announcement
  - The 2008 UC Irvine "23 minutes" study is the only statistic. It still holds but is old. Pair it with a newer source (for example, Microsoft Work Trend Index 2025). LIKELY
  - Twist (Doist) is still listed as async-native. Check it is still maintained before recommending it. LIKELY
- Update plan: 1) Bump the year and add a short "AI summaries for async" subsection under Tools. 2) Add one fresh statistic next to the 2008 study.

#### `blog/managing-time-zones-remote-teams` - Managing Time Zones in Remote Teams (2025)

- Severity: LOW | Effort: S | pubDate 2025-03-24
- Outdated:
  - "Timezone.io (shows your whole team)": the service looks unmaintained or defunct. Replace it (for example, with Slack's built-in local time, or Spacetime). LIKELY
  - Missing: AI schedulers (Reclaim, Motion, Clockwise) and Google Calendar's working-location features. LIKELY
- Update plan: 1) Replace Timezone.io. 2) Add one line on AI scheduling tools and link tools/best-scheduling-tools-for-remote-teams.

#### `gear/best-footrests-for-desk-workers` - Best Footrests for Desk Workers (2025)

- Severity: LOW | Effort: S | pubDate 2025-12-13
- Outdated:
  - The picks are evergreen commodity products. Prices ($45 ErgoFoam, $55 StrongTek, $30 HUANUO, $12 CasaZenith) may have moved slightly with tariffs. LIKELY
  - Only the "(2025)" title needs changing. "Last March" and "back in 2019" are persona anecdotes and still fine.
- Update plan:
  1. Bump the title year and spot-check the 3 quick-pick prices and /go/amazon links.

#### `gear/best-kneeling-chairs-for-better-posture` - Best Kneeling Chairs for Better Posture (2025)

- Severity: LOW | Effort: S | pubDate 2025-12-13
- Outdated:
  - The picks (Varier, Sleekform, DRAGONN, Flash, Cinius) are evergreen. Varier prices likely rose (the Variable Balans is now about $600-700). LIKELY
  - Style violation: the file contains 5 em-dashes in body copy (for example "exactly-more like", "Scandinavia mostly-kneeling chairs"), which breaks the no-dash rule.
  - The H2 says "Seven Chairs, Four Years" but only 6 chairs are reviewed. Minor inconsistency.
- Update plan:
  1. Replace the em-dashes, fix the chair count, bump the title year, and spot-check the Varier prices.

#### `gear/best-soundproofing-solutions-home-office` - Best Soundproofing Solutions for Home Office (2025)

- Severity: LOW | Effort: S | pubDate 2025-12-08
- Outdated:
  - Content is evergreen (physics of absorption versus blocking). Product categories and price ranges are still reasonable. LIKELY
  - ATS panel ($40-50 each) and BUBOS pricing may have drifted. Spot-check them. LIKELY
  - "Got a new neighbor last year" anecdote is fine.
- Update plan:
  1. Bump the year and spot-check the ATS/BUBOS prices.

#### `gear/ergonomic-desk-setup-guide` - Ergonomic Desk Setup: Complete Guide (2025)

- Severity: LOW | Effort: S | pubDate 2025-11-18
- Outdated:
  - The ergonomics guidance is evergreen.
  - The CDC/NIOSH URL (cdc.gov/niosh/topics/ergonomics/default.html) is from before the 2024-2025 CDC site restructure and may redirect or 404. The OSHA eTool and AOA links should also be checked. LIKELY
  - "Night Shift" is fine. Windows Night light and macOS are still valid.
- Update plan:
  1. Bump the title year and check or replace the 3 external citation URLs.

#### `guides/avoid-miscommunication-remote-teams` - How to Avoid Miscommunication in Remote Teams (2025)

- Severity: LOW | Effort: S | pubDate 2025-03-24
- Outdated:
  - Evergreen. The only tool named is Loom, which Atlassian acquired in 2023 and is still active.
  - Optional: a tip on AI-drafted or AI-rewritten messages (tone checkers, and the risk of AI summaries losing nuance). LIKELY
- Update plan:
  1. Title to 2026, and optionally add one short AI tone and summary paragraph.

#### `guides/cable-management-guide` - Home Office Cable Management: Tame the Wire Chaos

- Severity: LOW | Effort: S | pubDate 2025-11-12
- Outdated:
  - Evergreen content.
  - The monitor arm routing paragraph links "monitor arm" to /gear/best-monitors-remote-work/ instead of /gear/best-monitor-arms-and-mounts/ (a missed internal link now that the arms article exists).
  - Minor additions: Qi2 magnetic charging stands, USB-C monitors with built-in hub and power delivery (single-cable setups), and Thunderbolt 5 docks. LIKELY
- Update plan:
  1. Fix the monitor arm internal link and add one line on USB-C/Thunderbolt monitors and docks. Optionally refresh the date.

#### `guides/complete-home-office-checklist` - Complete Home Office Checklist: Everything You Need

- Severity: LOW | Effort: S | pubDate 2025-06-08
- Outdated:
  - Evergreen checklist. Cost tiers drifted: a "27 inch 4K monitor $300-400" now often costs $220-300, while chairs and desks went up with tariffs. LIKELY
  - Could add: walking pad (optional), monitor light bar, and a surge protector or UPS note.
- Update plan:
  1. Refresh the cost tier numbers and add 2-3 current items. Update the date.

#### `guides/email-etiquette-remote-teams` - Email Etiquette for Remote Teams: Write Better (2025)

- Severity: LOW | Effort: S | pubDate 2025-10-20
- Outdated:
  - Evergreen. Missing AI drafting and summarizing in Gmail (Gemini) and Outlook (Copilot), and etiquette around disclosing or reviewing AI-written emails. LIKELY
  - The example signature uses "PST (UTC-8)", which is correct only half the year. "Pacific Time" is better. Minor.
- Update plan:
  1. Add a short "AI-assisted email" etiquette section and retitle to 2026.

#### `guides/how-to-stay-focused-working-from-home` - How to Stay Focused Working from Home (2025)

- Severity: LOW | Effort: S | pubDate 2025-11-26
- Outdated:
  - "Knowledge worker loses over two hours per day to distractions according to UC Irvine research" -> the linked paper supports the ~23-minute resumption figure, not "two hours a day". Weak citation. LIKELY
  - App prices (Freedom, Brain.fm, Endel, RescueTime) likely drifted. Brain.fm is no longer $7/month. LIKELY
  - "Phone checks ninety-six times daily" is an old 2019 Asurion stat. LIKELY
- Update plan:
  1. Fix the UC Irvine citation, re-verify app prices, and retitle to 2026.

#### `guides/invoice-payment-terms-guide` - Invoice Payment Terms: Net 30 vs Net 15 (2025)

- Severity: LOW | Effort: S | pubDate 2025-07-24
- Outdated:
  - "(2025)" in title -> 2026. VERIFIED (articles.ts)
  - Missing legal protections: New York State's Freelance Isn't Free Act (statewide from Aug 28, 2024: written contracts required, payment due within 30 days by default), and the EU late-payment rules (proposed regulation with a hard payment-term cap). LIKELY
  - "2/10 Net 30 ... about 36.5%" -> the standard formula (2/98 x 365/20) gives about 37.2%. Minor. LIKELY
  - Many sentences still have broken spacing from an earlier conversion ("days.net fifteen", "billings.net fifteen"). This is a quality issue, not staleness, but fix it in the same pass. VERIFIED (file content)
- Update plan: 1) Add a "Laws that protect freelancer payment terms" section (NY, EU). 2) Fix the ".net" sentence joins. 3) Bump the year.

#### `guides/minimalist-home-office-setup` - Minimalist Home Office Setup: Less Stuff, More Focus

- Severity: LOW | Effort: S | pubDate 2025-06-16
- Outdated:
  - Fully evergreen. "Realized last year" is a harmless relative date. No products or prices.
- Update plan:
  1. Optional date refresh. Could add a USB-C single-cable monitor line to the cables section.

#### `guides/morning-routine-remote-work` - Morning Routine for Remote Work: What Works (2025)

- Severity: LOW | Effort: S | pubDate 2025-08-17
- Outdated:
  - Evergreen. Calm "fifteen monthly or seventy yearly" -> Calm is about $16.99/month and $79.99/year. Headspace is $12.99/$69.99. LIKELY
- Update plan:
  1. Re-verify app prices and retitle to 2026.

#### `guides/pomodoro-technique-remote-workers` - Pomodoro Technique for Remote Workers: Complete Guide (2025)

- Severity: LOW | Effort: S | pubDate 2025-06-03
- Outdated:
  - Evergreen. App prices (Be Focused Pro, Forest, Focus Keeper) are minor. "Tomato Timer" (tomato-timer.com) should be checked to confirm it is still live. LIKELY
- Update plan:
  1. Spot-check the app list and retitle to 2026.

#### `tools/migrate-website-without-downtime` - How to Migrate Your Website Without Downtime (2025)

- Severity: LOW | Effort: S | pubDate 2025-07-04
- Outdated:
  - Mostly evergreen process content. VERIFIED (in file)
  - All-in-One WP Migration free version has an import size limit; worth a note. LIKELY
  - Could add: Cloudflare proxied DNS (instant switch without TTL wait), SPF/DKIM/DMARC when email moves, checking PHP 8.3+. LIKELY
  - Minor inconsistency: "moved maybe forty or fifty sites" vs "Migrated maybe thirty sites". VERIFIED (in file)
- Update plan:
  1. Bump title year, fix the site-count inconsistency.
  2. Add a short email-auth DNS note and plugin size-limit caveat.

#### `tools/shared-vs-vps-vs-dedicated-hosting` - Shared vs VPS vs Dedicated Hosting: Which One?

- Severity: LOW | Effort: S | pubDate 2025-03-18
- Outdated:
  - VPS "$20-100/mo" conflicts with the VPS article ($4-100) and current market (unmanaged VPS from ~$4-5). LIKELY
  - No year in title; content evergreen. VERIFIED (in file)
  - Could mention managed cloud / serverless and static hosting as a fourth option. LIKELY
- Update plan:
  1. Align price ranges with the VPS article.
  2. Add updatedDate; optional short "cloud/static" note.

#### `tools/vpn-kill-switch-explained` - VPN Kill Switch Explained: Why Remote Workers Need It (2025)

- Severity: LOW | Effort: S | pubDate 2025-08-08
- Outdated:
  - FAQ "iOS: limited. Uses quick reconnect instead of true blocking" -> NordVPN, ExpressVPN, Proton VPN and others offer kill switch options on iOS through Apple's includeAllNetworks API (with known caveats). LIKELY.
  - Test instruction "ping google.com -t" only works on Windows. macOS and Linux need plain `ping` (continuous by default).
  - "Had a scare at a coworking space in Lisbon last year" is relative-date text. The comparison table is otherwise evergreen.
- Update plan:
  1. Year bump, a corrected iOS FAQ, and cross-platform ping instructions.

## Appendix: verified reference facts

Cross-cutting facts collected during the review; reuse them during refreshes.

### Blog + finance guides

Key 2026 reference figures (verified, reused below):
- 401(k) employee deferral $24,500; 415(c) total $72,000; catch-up 50+ $8,000; age 60-63 super catch-up $11,250; IRA $7,500 (+$1,100 catch-up); SIMPLE $17,000; Roth IRA phase-out single $153k-$168k. VERIFIED: https://www.irs.gov/newsroom/401k-limit-increases-to-24500-for-2026-ira-limit-increases-to-7500 and https://www.irs.gov/pub/irs-drop/n-25-67.pdf
- OBBBA (signed July 4, 2025): permanent 100% bonus depreciation for property acquired after Jan 19, 2025; Section 179 limit $2.5M / $4M phase-out (indexed for 2026). VERIFIED: https://www.bdo.com/insights/tax/one-big-beautiful-bill-act-expands-100-depreciation-expensing-opportunities
- OBBBA permanently eliminates unreimbursed employee business expenses (no longer "through 2025"). VERIFIED: https://tax.thomsonreuters.com/news/what-obbb-means-for-your-clients-itemized-deductions-2/
- Business mileage 2026: 72.5 cents (Jan-Jun), raised mid-year to 76 cents from July 1, 2026. VERIFIED: https://www.irs.gov/newsroom/irs-sets-2026-business-standard-mileage-rate-at-725-cents-per-mile-up-25-cents and https://www.shrm.org/topics-tools/news/benefits-compensation/irs-increases-standard-mileage-rate-for-second-half-of-2026-
- FEIE 2026: $132,900 (2025: $130,000). VERIFIED: https://www.irs.gov/newsroom/irs-releases-tax-inflation-adjustments-for-tax-year-2026-including-amendments-from-the-one-big-beautiful-bill

---

### Gear: tech, audio, computers

- Every title in `src/data/articles.ts` ends in "(2025)". Bump to "(2026)" and set an updated date when each article is refreshed.
- Memory and storage shortage: DRAM contract prices rose roughly 90-95% QoQ in Q1 2026 and about 170% cumulatively by mid-2026. OEMs (Lenovo, Dell, HP, Acer, ASUS) warned of 15-20% PC price increases, and some $600 laptops are shipping with 8GB again. Every laptop, RAM and SSD price in this batch is suspect. VERIFIED (https://en.wikipedia.org/wiki/2025%E2%80%93present_global_memory_supply_shortage, https://www.pcworld.com/article/3021660/computer-prices-could-go-up-by-20-due-to-ram-shortage-pc-makers-warn.html)
- Windows 10 reached end of support on 2025-10-14. Consumer Extended Security Updates (ESU) end 2026-10-13, three weeks from today. None of the laptop articles mention it. LIKELY (knowledge)
- Apple lineup as of today: MacBook Neo (A18 Pro, 8GB, launched March 2026 at $599 and raised by $100 on 2026-06-25), MacBook Air M5 (from $1,099 for 13", 16GB/512GB, launched 2026-03-11), MacBook Pro 14 M5 Pro (from $2,199) and M5 Max (from $3,599). The M2, M3 and M4 Airs are no longer current. VERIFIED (https://www.macrumors.com/2026/03/04/apple-announces-low-cost-macbook-neo-with-a18-pro-chip/, https://en.wikipedia.org/wiki/MacBook_Neo, https://www.macworld.com/article/2655094/m5-macbook-air-design-display-specs-release-price.html, https://www.macworld.com/article/2942089/macbook-pro-m5-pro-max-release-specs-price.html)
- Several articles use first-person "last year" or "since March" anecdotes that tie them to 2024-2025. They are harmless, but check any that name a year.

---

### Gear: furniture + setup guides

Cross-cutting items (apply to every article in this batch):
- All "(2025)" titles in src/data/articles.ts need a 2026 bump (or drop the year where the title has none in the body). No pubDate/updatedDate is newer than 2025-12-13.
- 2025-2026 US tariffs plus the 2026 DRAM shortage pushed furniture and electronics prices up. Treat every hard-coded price as stale. PC makers warned of 15-20% price rises for 2026 (VERIFIED: https://www.tomshardware.com/tech-industry/idc-expects-average-pc-prices-to-jump-by-up-to-8-percent-in-2026-due-to-crushing-memory-shortages-some-vendors-already-selling-pre-builts-without-ram, https://www.consumerreports.org/electronics-computers/laptops-chromebooks/ai-data-centers-buying-up-ram-and-raising-laptop-prices-a3637558313/). HON added a 4.5% surcharge from May 1, 2026 (VERIFIED: https://seatedlab.com/hon-ignition-2-0-review/).
- Internal price inconsistencies between articles (for example HON Ignition 2.0 is $150 in one article and $350+ in another; the real price is about $450-500).

---

### Guides: communication, productivity, security, travel

Cross-cutting notes:
- 13 of 20 titles end in "(2025)"; the two visa titles have "2025" inline ("Portugal Digital Nomad Visa 2025: How to Apply"). The other 5 titles have no year and need no change.
- AI is almost missing from the whole batch. A 2026 reader expects AI meeting notetakers (Zoom AI Companion, Gemini in Meet, Copilot in Teams, Otter, Fireflies, Granola), AI in Slack and Teams, AI drafting in email clients, and AI-driven phishing and deepfakes.
- time-blocking-vs-time-tracking has broken punctuation: " . " appears where a dash was stripped (for example "isn't failure . blocks guide"). Fix it while refreshing. It is not outdated content.

---

### Tools: finance + hosting

Global issue for every article in this batch: title and/or description contains "(2025)" / "in 2025", and body copy contains relative time references ("last year", "recently", "In 2024", "three years ago") anchored to 2025.

Suggested order: fix the 3 CRITICAL first (discontinued products recommended as picks), then the HIGH ones with the most traffic potential (static hosting is also the site's own host, so credibility matters).

---

### Tools: SaaS, AI, privacy, VPN

Every article in this batch has "(2025)" in its title in `src/data/articles.ts`, so that fix is not repeated per article below. how-to-setup-vpn-all-devices says "(2025 Guide)".

Shared fact sheet (reuse across the refreshes, since several articles repeat the same numbers):
- Notion: Plus $10/user/mo annual ($12 monthly), Business $20 annual ($24 monthly). Full Notion AI moved into Business in May 2025. Offline mode shipped Aug 2025 (2.53). Notion 3.0 AI Agents shipped Sept 2025. VERIFIED: https://www.notion.com/releases/2025-08-19 , https://costbench.com/software/project-management/notion/
- Evernote: free = 50 notes / 1 notebook (since Dec 2023). Personal and Professional were retired in late 2025 and replaced by Starter ($99/yr) and Advanced ($249.99/yr). VERIFIED: https://www.eesel.ai/blog/evernote-pricing
- Obsidian: free for work since Feb 20, 2025 (the commercial license is now optional). Sync is $4/mo annual or $5 monthly, as one plan. VERIFIED: https://obsidian.md/pricing , https://www.eesel.ai/blog/obsidian-pricing
- Bitwarden Premium went from $10/yr to $19.80/yr in Jan 2026. Families is $47.88/yr. VERIFIED: https://bitwarden.com/pricing/ , https://www.thurrott.com/cloud/332249/bitwarden-enhances-premium-plan-doubles-price
- 1Password Individual went to $3.99/mo ($47.88/yr) and Families to $6.99/mo on Mar 27, 2026. VERIFIED: https://www.macrumors.com/2026/02/24/1password-march-price-increase/
- ExpressVPN moved to tiers (Basic / Advanced / Pro) in 2025. Basic starts at about $3.49/mo on long terms and allows 10 devices (Advanced allows 12). VERIFIED: https://www.expressvpn.com/blog/introducing-expressvpn-tiered-pricing/ , https://www.security.org/vpn/expressvpn/
- NordVPN 2026: Basic from $3.49/mo (2-yr), Plus $3.89/mo, network in about 137 countries (was "111"). VERIFIED: https://nordvpn.com/blog/how-much-does-nordvpn-cost/ , https://www.security.org/vpn/nordvpn/
- Proton is moving most physical infrastructure out of Switzerland (Germany, Norway) because of the proposed OSCPT surveillance revision. That revision was paused for a second consultation in Feb 2026. VERIFIED: https://www.techradar.com/vpn/vpn-privacy-security/is-proton-leaving-switzerland-legal-uncertainty-of-proposed-surveillance-laws-is-pushing-them-to-make-several-changes , https://cyberinsider.com/proton-confirms-gradual-exit-from-switzerland-over-surveillance-law-fears/

---
