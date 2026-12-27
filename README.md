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
