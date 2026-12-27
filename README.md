# Z3 Digital Agency — Agency OS (Demo)

Complete digital marketing agency demo: dashboard (revenue / expenses / profit separately), clients, leads/CRM pipeline, campaigns (Meta / Google / WhatsApp / Instagram) with ad spend + ROAS, content calendar + scheduling demo, WhatsApp/Instagram enquiry automation demo, GST invoices (PDF / WhatsApp text / 80mm thermal), team & tasks, reports + CSV, owner permission checkbox control board, guided tour.

- Login: tap Owner / Manager / Staff — no password.
- All data is fictional sample data, saved in browser localStorage. No backend; WhatsApp/Instagram/social publishing are simulated demo only.
- Adaptive UI 320–1440px, grouped icon menu, mobile bottom nav.

## R&D summary (Indian digital agencies)
Competitor tools checked Dec 2026: Grovia / AgencFlow / ClientJoy (India agency all-in-one: campaign tracking, Meta lead capture, budget pacing, GST billing, client portal), AgencyAnalytics (white-label reporting only, USD pricing), Hootsuite (social scheduling only, no GST/WhatsApp), Zoho One/CRM + Zoho Books (CRM + GST accounting, per-employee licence), HubSpot (marketing-native CRM, billing needs add-on), ClickUp/Productive (projects/time-profit, not agency ads).
Gap found: global tools lack INR-native reporting, WhatsApp client communication, GST invoicing and Indian festival workflows; India tools split across CRM, ads, content and billing.
Built accordingly: one INR-first agency OS — lead pipeline with WhatsApp/Instagram sources, channel-wise spend/ROAS/CPL, content calendar, GST invoice + WhatsApp bill, profit vs expenses separate, role permissions per user.

Sources: groviaos.com, adssarthi.com, graphytte.com, agencflow.com, neersoft.com (agency software comparisons, Dec 2026).

## Update — minimal UI + missing features (27 Dec 2026)
UI simplified to previous-demo style: flat white/light, one green accent, no heavy gradients/glow, one-screen no-password login kept.
R&D (how agency software works): GoHighLevel (CRM, funnels, automations, reputation, client sub-accounts), AgencyAnalytics (white-label client reporting), HubSpot/Zoho (CRM + proposals), ClickUp/Productive (workload, timesheets, profitability), Hootsuite/Buffer (social inbox + approvals), plus India tools (GST billing, WhatsApp). Missing vs that set and now added: proposals/quotations, client onboarding checklist, ad-budget + creative approvals, social inbox & Google reviews, SEO/website tasks, lead forms, WhatsApp broadcast (demo), client portal/report sharing, retainer renewals, team workload/timesheet.
All simulated/sample data; live versions need Meta/Google/WhatsApp Business/SEO APIs and client access.

## Update — dashboard images (27 Dec 2026)
Minimal flat SVG image cards on dashboard (Campaigns / Content / Leads), ~1KB each, lazy-loaded, clickable to modules, adaptive mobile.

## Update — professional real-time interactive (27 Dec 2026)
Premium minimal UI (sticky glass top bar, subtle shadows, live pill). Real-time demo layer: live campaign simulation (pause/resume, updates dashboard/campaigns/reports), global search, notification bell + drawer, live activity feed, channel revenue chart + pipeline funnel, drag-and-drop CRM pipeline, campaign budget sliders with instant projected revenue/conversions/ROAS, content approve/schedule, WhatsApp/Instagram reply threads with simulated customer reply, approvals that sync campaign budgets/content, invoice-paid sync to revenue/profit/reports, task timers that log into timesheet, search/filter in leads/campaigns/content/enquiries/tasks. Cross-module sync via shared state + activity/notifications. Still front-end demo/sample data; live ads/messaging need client API access.

## Update — guided tour fix + varied colours (27 Dec 2026)
Guided tour rebuilt: spotlight ring on the real module content, dim backdrop, single card clamped inside the viewport (above mobile bottom nav, foldable-aware), Skip/Back/Next/Finish + close + Escape/arrow keys, resize repositioning, permission-filtered steps covering all 19 modules (Owner). Professional varied palette: each module has its own accent/soft/dark colour applied to nav icons, active states, tiles, page title bar, buttons, hero tint, tags, funnel/pipeline stages and channel charts — minimal premium look retained.

Update 27 Dec 2026: mature muted professional colours (no shining/childish palette), responsive polish.

## Update — revenue/profit, client packages, pending payments (27 Dec 2026)
New modules: Revenue & Profit (collected/pending/expenses/profit+margin, monthly revenue vs expenses, expense breakdown, client-wise revenue with package + status, CSV export) and Pending Payments (unpaid list with due date/overdue days, WhatsApp payment-reminder automation demo: editable template with {client}/{invoice}/{package}/{amount}/{due}, schedule + send time, on/off, run-now, per-invoice preview/send/schedule, reminder log; mark-paid syncs revenue/profit/dashboard). Clients view rebuilt: status filter + status change (Active/Onboarding/Paused/At risk), package details per client (package name, retainer, inclusions, cycle, renewal, payment state) with edit-package form. Dashboard pending-payments strip. Guided tour extended to 21 steps (revenue + payments). Minimal logo (thin ring + Z mark + bronze dot, transparent, logo.svg) and premium mature ivory/charcoal/bronze theme. WhatsApp reminders are simulated demo only — live needs WhatsApp Business API + approved template.
