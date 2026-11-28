CampusFest 2026 Growth Center: Challenge A (Attendee Growth)

Author: Y Nava Teja · City: Mumbai (IIT Bombay) · Role played: E-Cell Manager

Deliverables
Growth_Strategy_3_Slides.pdf: 3-slide strategy.
Growth Center web app (single HTML file, hosted link): dashboard, diagnosis, scenario planner, task tracker, embedded AI copilot.
This README.
Why Challenge A and why Mumbai

The attendee dataset has a full funnel (reach → identified → registered → confirmed → admitted), so the quantitative model can be built from real conversion rates. Mumbai: IIT-B's own brand, very high student density, and many colleges within commuting distance, which makes group registration realistic.

Data handling (sourced facts, from the provided Attendee_Dataset.xlsx)
Removed exact repeats by stable ID (activity_id, person_id, registration_id, history_id, event_id).
People: only person_type = external counted (3,625 external; 40 internal, 10 staff, 10 test excluded).
Registered: unique external people with a registration record = 2,800.
Confirmed: latest registration-history version per registration with status confirmed = 2,500 (2,540 incl. non-external).
Attended: unique external people with a check-in result = admitted AND verification = verified = 2,050; of which 1,925 are campaign-attributed (125 are walk-ins/event-access with no campaign). 1,925 is the baseline.
Identified: external people by first campaign = 3,500 (all engaged).
Spend: sum of daily marketing spend = ₹2,74,000 vs approved budget ₹3,00,000 (revised plan).
Reach: platform-reported and summed across campaigns, so not unique people. It is used only for the top-of-funnel ratio, never as proof of incrementality.
Attribution used: first-touch campaign (first_campaign_id) for people; registration/check-in campaign for later stages. Alternative definitions (last-touch, multi-touch) would shift credit between campaigns.

2025 per-campaign results (spend / attended / CPA / show-up): Ambassadors 42k/390/₹108/81%; Paid Social 93k/340/₹274/59%; Creators 59k/175/₹337/60%; College Partnerships 31k/385/₹81/92%; Referrals 19k/275/₹69/86%; Organic 14k/195/₹72/87%; Community 16k/165/₹97/89%.

Model and calculations
Blended CPA 2025 = 2,74,000 / 1,925 = ₹142. Show-up = attended / confirmed = 1,925 / 2,500 = 77%.
Funnel rates 2025: reach→identified 0.525%; identified→registered 80%; registered→confirmed 89%; confirmed→attended 77%.
Reallocation model: attendees_i(new) = confirmed_i × (new spend_i / 2025 spend_i)^e × show-up_i', with e = 0.7 (diminishing returns, an assumption) and show-up lifted by +5 pts for campaigns under 88% (capped at 88%). With the 2026 split (Ambassadors 60k, Paid 55k, Creators 25k, College 55k, Referrals 30k, Organic 15k, Community 20k) this gives ≈2,254 attendees from existing channels at the same ₹3L cap (with the remaining ₹40k going to reminders and test reserve).
Targets: Base 2,500 = 1,925 + ~660 from five ideas × 0.85 overlap haircut. Stretch 3,000 = 1,925 + ~1,150 × 0.9. Reverse funnel: attended ÷ show-up (82% base, 85% stretch) → confirmed ÷ 0.89 → registered ÷ 0.80 → identified ÷ 0.00525 → reach.
Base: 2,500 → 3,050 → 3,430 → 4,290 → ~817k reach. Stretch: 3,000 → 3,530 → 3,960 → 4,950 → ~943k reach.
Cost per attendee: ₹3.0L / 2,500 = ₹120; ₹3.5L / 3,000 = ₹117. The extra ₹50k is released only if the Day-14 gates are hit.
Capacity: assumed 4,000 unique visitors across two days. 2025 had 3,250 admission records for 2,050 unique people, so we plan 8 scanners and pre-issued QR passes.
Assumptions (NOT from the data)

Mumbai student population (~8 lakh), number of clubs (~1,000), elasticity e = 0.7, +5/+10-pt show-up lift from reminders, idea-level contributions on slide 2, venue capacity, 3% opt-out and 25% reminder click thresholds, and the overlap haircut. These are judgement calls to be tested in the pilots described on slides 2–3.

Prioritization framework

Score = (Impact × Confidence) ÷ (Cost × Effort), each scored 1–5. Confidence comes from how strong the 2025 evidence is for that channel. Ranked: 1 College Squad Pass, 2 Referral flywheel, 3 Show-up engine, 4 Ambassador 2.0, 5 Rebuild Paid Social and trim Creators. Rejected: big-name creators, bulk SMS/hoardings, discount giveaways, extra SEO.

Growth Center (how it works)
Dashboard: KPIs, funnel, per-campaign table (spend, funnel stages, CPA, show-up, scale/fix/cut call), weekly registrations by campaign.
Diagnose: editable campaign numbers; all analytics recalculate. Auto-calls: SCALE if CPA ≤ blended and show-up ≥ 80%; CUT if CPA > 1.5× blended and show-up < 65%; else FIX. One click turns a call into a task.
Scenario: edit the 2026 allocation and the elasticity / show-up assumptions; projected attendees and cap check update instantly.
Tasks: add, update status, delete; overdue detection.
AI Copilot: every figure is computed in code from the app's live data (current edits included). It handles bottlenecks, scale/cut recommendations, comparisons, rankings, trends, budget status, what-ifs ("move 20000 from X to Y"), task lists, and drafting tasks that need a confirmation click before they are saved. It supports follow-ups (remembers the last campaign) and declines questions the data cannot answer (demographics, colleges, revenue, sentiment, causation).
Persistence: browser localStorage (key cf_growth_v1). "Reset to original data" restores the source numbers for testing.
Tools

Python/pandas (data cleaning, one-off), plain HTML/CSS/JS (no frameworks, no paid services), Claude as coding assistant. Everything was verified by recomputing the funnel from the raw sheets and running scripted chatbot queries.

Known limitations
The copilot is rule-and-calculation based, not an LLM: unfamiliar phrasing can fall back to a "try asking…" message. A production version would route the same computed tools through an LLM (e.g. Gemini/Claude function calling).
Persistence is per browser, not a shared database (Supabase would be the next step).
Targets vs actuals use 2025 as history; the 2026 campaign has no actuals yet. Campaign-level 2026 targets are on the slides and in the Scenario tab.
Attribution is first-touch; elasticity and uplift values are assumptions until pilots run.
