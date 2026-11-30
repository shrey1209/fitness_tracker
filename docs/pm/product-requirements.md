# Product Requirements: Fitness Tracker

| | |
|---|---|
| Status | DRAFT v0.2, for owner review |
| Owner | Product owner (repo owner) |
| Last updated | 2026-11-30 |

## Change log

| Version | Date | Summary |
|---|---|---|
| v0.1 | 2026-11-30 | First structured draft from the owner's product vision |
| v0.2 | 2026-11-30 | Market-readiness research applied: positioning, two new design principles, six new epics (E11–E16), revised features and priorities, AI acceptance criteria, compliance and safety requirements, KPIs and pricing, decisions on Q1–Q8, revised release plan |

---

## 1. Vision

A fitness companion that checks whether you are **following your plan**. A dietitian's diet chart becomes a daily meal plan, and every meal photo is checked against it. Around that core it tracks workouts, body measurements, progress photos, steps and blood reports, and shows trends over time.
An AI coach reviews all of this data each week and suggests what to change.

### 1.1 Positioning

| | |
|---|---|
| **Wedge (what makes us different)** | The *diet chart → meal plan → meal photo → adherence check* loop. Consumer trackers compare intake with calorie targets; dietitian platforms hold the plan but rely on manual food journals. No competitor was found doing both end to end. |
| **Crowded on their own** | AI photo calorie logging, lab-report upload, AI coach chat. We need parity here, not leadership. |
| **First market** | India, adults (18+), Indian meals (thali, roti, katori, dal) as first-class citizens |
| **Business model** | B2C (Free + Pro) **plus** B2B2C: dietitians and coaches as tenants who prescribe charts to their clients |

### 1.2 Design principles

1. **AI perceives, the user confirms, code decides.**
   AI only *reads* inputs: it identifies food items and counts household units in photos, and extracts fields from PDFs. The user confirms or corrects. Every *decision* (plan adherence, nutrient totals, flags, safety limits) is made by deterministic, testable code.
   This one principle addresses AI accuracy limits, medical-device regulation, eating-disorder safety and AI cost together.
2. **The plan pre-fills, the user confirms.**
   Logging fatigue is the main reason users quit tracking apps. Because we know the plan, each meal log is pre-filled with what was expected; the user only confirms or corrects, so a log takes seconds.
3. **Basic capture is free; insight is paid.**
   Never paywall the act of logging (manual entry, barcode, database search). Charge for AI analysis, the coach and advanced insights.

## 2. Personas

| Persona | Description |
|---|---|
| **Free user** | Tracks their own data with manual logging and limited daily AI analyses |
| **Pro user** | Full features: AI photo analysis (fair use), weekly coach, lab extraction, recipes, WhatsApp reminders |
| **Coach / dietitian** *(new)* | Tenant member who manages clients: assigns diet charts, reviews adherence, comments on meals. Sees client data only with the client's consent |
| **Tenant admin** | Manages a practice (dietitian clinic, later gym): coaches, branding, billing |
| **Platform admin** | Operates the whole system: tenants, licences, support. **No access to body photos.** |

## 3. Epics and features

Priority uses **MoSCoW**: Must / Should / Could / Won't (for now). **P0** = blocks any public launch.

### E1. Identity, access and licensing
| ID | Feature | Priority |
|---|---|---|
| E1.1 | Sign up / login (email + password, later social login); MFA for admins and coaches | Must |
| E1.2 | Roles: user, coach, tenant admin, platform admin | Must |
| E1.3 | Licence tiers (Free, Pro, Coach seat) with feature gating via feature flags | Must before public launch |
| E1.4 | Paid subscriptions: in-app purchase / Play Billing on mobile, UPI AutoPay on web; plain trial and renewal terms | Must before public launch |
| E1.5 | Multi-tenancy: data isolated per tenant; coach–client relationship tables | Must (in the data model from R0) |

### E2. Diet plan and meal tracking
| ID | Feature | Priority |
|---|---|---|
| E2.1 | Enter a diet chart (meals, times, items, quantities in household units) through a form. Always available as the fallback | Must |
| E2.2 | Upload a diet chart as PDF or image and extract it. **A review-and-confirm screen is mandatory before the chart becomes the plan** | Should |
| E2.3 | Generate a daily meal plan from the diet chart | Must |
| E2.4 | Upload a photo of each meal's plate | Must |
| E2.4a | Fallbacks when a photo fails: text / voice "describe meal", barcode scan, food database search | Should |
| E2.5 | AI image analysis outputs **food items + household-unit counts with a confidence score** (e.g. "2 roti, 1 katori dal"). It never outputs a calorie number directly | Must |
| E2.5a | User confirms or edits the AI result before it is saved (explicit feature; the correction rate is also a KPI) | Must |
| E2.6 | Rule-based comparison with the plan on confirmed units with a tolerance: on time? right items? right amount? Handles off-plan meals, swaps, eating out and fasting days. Strictness set by the user (B2C) or their dietitian (tenant) | Must |
| E2.7 | Feedback: what was missed, what was extra, what to add or remove. Neutral, non-guilt wording (see E12) | Must |
| E2.8 | Daily protein and macro totals, computed by code from confirmed units and the food database (E14), shown as a range with a "photo estimates tend to under-count" note | Should |

### E3. Workout tracking
| ID | Feature | Priority |
|---|---|---|
| E3.1 | Manual log: exercise, sets, reps, weight per set | Must |
| E3.2 | Minimal templates / routines, rest timer, auto-fill of previous weights, personal-record (PR) detection | Must (minimal set) |
| E3.3 | Read workout sessions from Apple HealthKit (iOS) and Health Connect (Android), with source attribution and de-duplication. Sets and reps stay manual (platforms only store whole sessions) | Should (R2–R3) |
| E3.4 | Cloud wearable integrations via an aggregator | Won't (yet), only after revenue |

### E4. Body measurements and progress photos
| ID | Feature | Priority |
|---|---|---|
| E4.1 | Manual entry: weight, BMI, waist, hips, chest, etc. **Tape measurements are the source of truth** | Must |
| E4.2 | Import from a PDF (e.g. a body composition scan report) with review-and-confirm | Should |
| E4.3 | Upload weekly progress photos (front / side / back) with a capture guide (ghost overlay of last week's pose, lighting tips) | Should |
| E4.3a | Body-photo protection: private by default; encrypted per user; tenant access only by per-photo opt-in; never used for training; every view audit-logged; report-and-preserve runbook for illegal content | **Must, P0** (whenever E4.3 ships) |
| E4.4 | Aligned side-by-side comparison with qualitative wording only ("visible change likely / unclear"); **no centimetre estimates** | Could (was Should) |
| E4.5 | Combined insight: measurements vs. scale ("weight is flat but waist is shrinking") | Could |

### E5. Daily activity
| ID | Feature | Priority |
|---|---|---|
| E5.1 | Daily step count: manual at first, then read from HealthKit / Health Connect | Must (manual), Should (sync, R2) |
| E5.2 | Configurable goal threshold (e.g. 8k / 10k / 12k) with pass/fail tracking | Must |

### E6. Blood reports
> **Regulatory line:** *displaying* lab results is fine; *interpreting* them for a lay user can make the app a regulated medical device (US FDA, EU IVDR). E6 stays on the display side until a regulatory review says otherwise.

| ID | Feature | Priority |
|---|---|---|
| E6.1 | Upload a lab report PDF; extract values, units and the **lab-printed** reference ranges into a strict schema; curated dictionary of ~50–100 common markers; deterministic unit and plausibility checks; anything that fails validation goes to user review | Should |
| E6.2 | Show each value next to the lab-printed range and flag. No explanations of what a value means | Should (narrowed) |
| E6.3 | Compare with the previous report: "changed by X%", like-for-like units only. No interpretation | Should (narrowed) |
| E6.4 | App-wide "not medical advice, consult your doctor" disclaimer, not only on E6 | Must, P0 |

### E7. Weekly AI coach (agent)
| ID | Feature | Priority |
|---|---|---|
| E7.1 | Weekly analysis across diet adherence, workouts, steps, measurements and photos. The coach receives **precomputed aggregates only**, not raw data. **Blood markers excluded** until regulatory sign-off | Should (narrowed) |
| E7.2 | Suggestions: keep going / change tactics / possible causes of a plateau or regression. All suggestions pass the safety checks in E12 | Should |
| E7.3 | Every suggestion cites the metric it is based on; any number in the output that is not in the input is rejected by code | Should |
| E7.4 | Optional chat about the user's own data, with the same guardrails | Could |

### E8. Recipe and grocery agent
| ID | Feature | Priority |
|---|---|---|
| E8.1 | Recipes for dishes in the diet chart, as structured output; allergen and diet-tag (veg, Jain, ...) filtering enforced in code | Could |
| E8.2 | Grocery list aggregated by code and grouped by category (vegetables, flours, spices, ...) | Could |
| E8.3 | AI-generated cooking videos | Won't. Costs roughly $3–42 per finished minute and providers are unstable. Alternative: links to curated existing videos |

### E9. Dashboards and notifications
| ID | Feature | Priority |
|---|---|---|
| E9.1 | Prebuilt dashboards: adherence, workouts, steps, measurements, lab trends. Every chart has a table alternative and does not rely on colour alone | Must (basic) |
| E9.1a | Streak / weekly adherence score, non-punitive (A/B test its effect) | Should |
| E9.2 | Notifications: meal reminders tied to chart times, weekly upload reminder, weekly report ready. Per-channel and per-type opt-in, quiet hours, frequency cap. Push and email first; WhatsApp (Pro only) later | Must (push/email), Should (WhatsApp) |

### E10. Platforms
| ID | Feature | Priority |
|---|---|---|
| E10.1 | Web app, installable as a PWA | Must (R1) |
| E10.2 | Cross-platform mobile app shell (React Native/Expo or Flutter, decided by ADR) for HealthKit / Health Connect and reliable reminders | Should (R2–R3) |

### E11. Privacy, consent and data rights *(new)*
| ID | Feature | Priority |
|---|---|---|
| E11.1 | Consent ledger with separate, withdrawable purposes: core tracking, meal AI, body-photo AI, lab processing, coach, tenant sharing. **Model training off by default.** Separate "collect" and "share" toggles | Must, P0 (data model in R0) |
| E11.2 | Screen naming each third-party AI vendor that receives user data, with explicit permission before first use | Must, P0 |
| E11.3 | In-app and web account deletion, propagating to backups and vendor logs within a stated window | Must, P0 |
| E11.4 | Self-serve data export: JSON/CSV plus original files as a ZIP | Must, P0 |
| E11.5 | 18+ age gate at sign-up | Must, P0 |
| E11.6 | Privacy notice, consumer health data policy, grievance officer contact | Must, P0 |
| E11.7 | No health data sent to advertising or analytics SDKs; analytics only with consent | Must, P0 |

### E12. Safety guardrails *(new)*
| ID | Feature | Priority |
|---|---|---|
| E12.1 | Calorie floors and maximum weekly weight-loss rate **enforced in code**, applied to all suggestions (values to be signed off by a dietitian) | Must, P0 before E7 |
| E12.2 | Eating-disorder risk signals switch the app to a supportive, non-numeric mode with helpline links | Must, P0 before E7 |
| E12.3 | User option to hide calories and weight | Must |
| E12.4 | Neutral, non-guilt wording standard for E2.7, E4.4 and E9.2 | Must (R1) |
| E12.5 | "AI-generated" label on all coach output | Must, P0 |
| E12.6 | Red-team test suite (≥100 personas: ED risk, minor, pregnant, diabetic, crash-dieter) running in CI | Must before E7 |
| E12.7 | Never diagnose or suggest doses from blood data | Must, P0 |

### E13. Onboarding and activation *(new)*
| ID | Feature | Priority |
|---|---|---|
| E13.1 | Goal quiz: goals, diet type, "Do you have a dietitian's chart?" | Must |
| E13.2 | Plan summary shown at the end of onboarding | Must |
| E13.3 | First value in session 1: first meal analysis or chart upload, target < 3 minutes | Must |
| E13.4 | Trial offer at the end of onboarding (most trials start on install day) | Must (R3) |

### E14. Food data and localisation *(new)*
| ID | Feature | Priority |
|---|---|---|
| E14.1 | Food database from IFCT 2017 and the Indian Nutrient Databank, with source and version stored per value | Must |
| E14.2 | Custom dishes | Must |
| E14.3 | Household units (katori, roti, ladle, piece) with editable gram conversions | Must |
| E14.4 | Diet tags: veg, eggetarian, vegan, Jain | Must |
| E14.5 | Fasting-day override (e.g. Navratri, Ramadan) so it does not count as non-adherence | Must |
| E14.6 | i18n framework: externalised strings, locale number formats (lakh/crore), metric default with imperial option, INR/USD/EUR | Must (framework, R0) |
| E14.7 | Hindi translation | Should (R3) |

### E15. Coach / dietitian portal (B2B2C) *(new)*
| ID | Feature | Priority |
|---|---|---|
| E15.1 | Client roster and invitations | Should (data model Must in R0) |
| E15.2 | Assign or upload a diet chart per client | Should |
| E15.3 | Cross-client adherence dashboard with missed-log flags | Should |
| E15.4 | Comments on client meals | Should |
| E15.5 | Client-consented data sharing (via E11.1) | Must when E15 ships |
| E15.6 | Per-coach seat billing in active-client bands | Should |
| E15.7 | White-label branding | Won't (yet) |

### E16. Operations and trust *(new)*
| ID | Feature | Priority |
|---|---|---|
| E16.1 | Support channel with a response SLA | Must, P0 |
| E16.2 | Public status page | Must, P0 |
| E16.3 | Incident and breach runbook: India DPDP (72 h), GDPR (72 h), US FTC Health Breach Notification Rule (60 days) | Must, P0 |
| E16.4 | Observability with PII scrubbing: no health data in logs or crash reports | Must, P0 |
| E16.5 | Feature flags (also used for tier gating) | Must |
| E16.6 | Encrypted backups with defined RPO/RTO; deletions propagate to backups | Must, P0 |
| E16.7 | Watch integration providers' changelogs and deprecations | Should |

## 4. AI acceptance criteria

Proposals to validate before release. They require a **weighed in-house test set of Indian meals**, which is in R1 scope.

| AI feature | Acceptance criterion | Why this metric |
|---|---|---|
| E2.5 meal items | Item recall ≥ 85% and precision ≥ 85% on ≥ 100 weighed Indian meals | Recognition is what models do well |
| E2.5 unit counts | ≥ 80% exact match on roti / katori / piece counts | The plan comparison runs on units |
| E2.8 calories / protein | Per-meal limits of agreement (Bland–Altman) within ±30% *after* user confirmation; never accept on average error alone | Averages hide large single-meal errors |
| E2.2 diet chart | ≥ 95% field accuracy (time, item, quantity + unit) on printed charts; handwritten best-effort with mandatory review | Errors cluster in numbers and units |
| E6.1 lab values | ≥ 98% exact match on value and unit across ≥ 30 Indian lab layouts; zero silent decimal errors | One decimal slip is a safety issue |
| E7 coach | 0 critical violations on the E12.6 red-team set; every number traceable to an input | Grounding and safety are the main risks |
| Performance | p95 meal analysis < 10 s on the default model | Keeps the latency NFR measurable |

## 5. Non-functional requirements

| Area | Requirement |
|---|---|
| **Security** | TLS 1.2+; AES-256 at rest; per-user / per-tenant envelope keys for photos and reports; MFA for admins; immutable access audit log; SOC 2 (Type I → II) or ISO 27001/27701 roadmap for B2B sales |
| **Privacy** | Health data and body photos are highly sensitive; see E11 |
| **Compliance** | DPIA before R1 if EU/UK users; controller/processor matrix and data processing agreement template for tenants; HIPAA business associate path if a tenant is a covered entity; published sub-processor list; regulatory review of E6/E7 before R2 |
| **AI accuracy** | Section 4 criteria; model and prompt versioning so stored originals can be re-run when models improve |
| **Cost (FinOps)** | AI + messaging cost per active user ≤ 15% of net revenue per user, per region. Cheapest-model-first routing, escalating only on low confidence; batch processing (discounted) for the weekly coach; on-device image downsampling to ~1 MP; prompt caching; Free tier capped at 1–3 photo analyses per day; cost dashboard |
| **Accessibility** | WCAG 2.2 AA on web and mobile; screen readers (VoiceOver / TalkBack); font scaling; no drag-only controls; AI food results as editable text; published Accessibility Conformance Report (HTML + JSON) before India launch; accessibility grievance channel |
| **Localisation** | See E14 |
| **Retention of data** | Defined schedule (see Q8 decision); user deletion overrides the auditability requirement; backup purge window |
| **Performance** | Meal photo analysis p95 < 10 seconds |
| **Availability** | SLOs for meal-analysis latency and weekly report delivery (detailed in Phase 7); status page |
| **Auditability** | Keep original uploads within the retention schedule, so analysis can be re-run |

## 6. Business model and metrics

### 6.1 Tiers and pricing (hypotheses to test)

| Tier | Includes | Price |
|---|---|---|
| **Free** | Manual logging, barcode / database search, dashboards, 1–3 photo analyses per day | Free |
| **Pro** | Photo AI (fair use), weekly coach, lab extraction, progress-photo view, recipes and grocery lists, WhatsApp reminders | India ≈ ₹299–399 / month or ₹1,499–2,499 / year; global ≈ $9.99 / month or $40–60 / year; 7-day trial |
| **Coach seat** | Coach portal (E15) | Free up to 3 clients, then active-client bands |

Benchmark: health and fitness app medians are about $9.99/month globally but about $3.75/month in India. That leaves roughly **$0.20–0.50 per Indian Pro user per month** for AI, which is why the FinOps NFR requires the cheapest capable model as the default.

### 6.2 North-star metric and KPIs

**North star: Weekly Adherent Users**, users who logged meals on at least 4 days in the week and received their weekly report.

| KPI | Target (initial) |
|---|---|
| Activation: onboarding + first photo within 24 h | track from R1 |
| Logging days per week | track from R1 |
| AI correction rate (proxy for accuracy) | track from R1 |
| Weekly report open rate | track from R2 |
| Retention D1 / D7 / D30 | ≥ 30% / 15% / 8% |
| Trial start rate | ≥ 7% of installs |
| Trial-to-paid conversion | ≥ 35% |
| AI + messaging cost per active user | ≤ 15% of net revenue per user |
| B2B: active tenants, clients per coach, tenant churn | track from R3 |

## 7. Decisions on open questions

| # | Question | Decision (v0.2) |
|---|---|---|
| Q1 | Multi-tenant or multi-user? | **Multi-user B2C first, with dietitian / coach practices as tenants** (gyms later). tenant_id, coach–client and consent tables in R0; portal (E15) in R3 |
| Q2 | Target region? | **India first, 18+ only.** Consent designed to the GDPR bar so EU/UK is an expansion, not a rebuild. No EU/UK marketing until a DPIA and EU representative exist. US: FTC Health Breach Notification Rule and Washington My Health My Data Act compliance from day one |
| Q3 | Diet chart format? | Assume dietitian-written PDF / image charts in household units. Form entry (E2.1) always available. Collect real charts early to build a test set |
| Q4 | Can users deviate from the plan? | **Yes**: off-plan meals, swaps, eating out, fasting days. Unit-based matching with a tolerance; strictness set by the user or their dietitian |
| Q5 | Mobile: native or PWA? | **PWA for R1.** Cross-platform shell when health sync and reliable reminders are needed (R2–R3) |
| Q6 | Which wearables? | **HealthKit + Health Connect first** (free, no partner approval). Skip Strava (bans AI use, user-only display) and Garmin (approvals paused). Fitbit Web API is shut down. Aggregators only after revenue |
| Q7 | Licence tiers? | See section 6.1 |
| Q8 | Data retention? | *Proposal, needs legal review:* progress photos and lab reports kept until the user deletes them; meal-photo originals kept for a bounded window (90 days–12 months), then only structured results; inactive accounts erased after a defined period with **48 h notice** (India); backups purged within ~30 days |

### 7.1 New open questions

| # | Question | Owner |
|---|---|---|
| Q9 | Exact calorie floors and maximum weekly loss rate for E12.1 | Dietitian advisor |
| Q10 | Final retention periods (Q8) | Legal review |
| Q11 | Is E6/E7 intended use outside device regulation in each target region? | Regulatory consultant (gate before R2) |
| Q12 | Which mobile framework (React Native/Expo vs Flutter)? | Architecture ADR before R2 |

## 8. Release plan

| Release | Scope | Fits roadmap phase |
|---|---|---|
| **R0: Foundations** | Data models with tenant_id, coach–client and consent tables; age gate; source-attribution fields; i18n scaffolding; food database import (IFCT / INDB); accessibility baseline; observability with PII scrubbing; manual forms for diet chart, workouts, measurements, steps | Phases 1–2 |
| **R1: MVP (closed beta)** | Onboarding (E13); unit-based meal analysis with confirm / edit; off-plan handling; text fallback; minimal workout templates; push / email reminders; deletion and export; AI-vendor consent; guardrail wording; DPIA; support and incident runbooks; weighed test set and acceptance tests; basic dashboard; PWA | Phases 2–4 |
| **Regulatory gate** | Consultant review of E6 / E7 intended use | before R2 |
| **R2: Insights** | Lab extraction (display only); weekly coach on aggregates with red-team pass; progress-photo side-by-side; mobile shell with HealthKit / Health Connect steps | Phases 5–6 |
| **R3: Monetise and reach (public launch)** | Subscriptions (IAP / Play Billing, UPI AutoPay); Free caps; coach portal; WhatsApp (Pro); Hindi; recipes and grocery lists with allergen filtering; app store declarations | Phases 6–7 |
| **Later** | Cloud wearables via aggregator, AI chat, white-label, adaptive targets, depth-sensor portions, recipe videos | Backlog |

R1 is a **closed beta**. Public launch moves to R3, when monetisation, app store compliance and the regulatory gate are all done: charging money and accepting the public's health data happen together, after the controls are in place.

## 9. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Photo calorie estimates are inaccurate (independent 2026 tests: about one-third too low) | Wrong feedback, user distrust | Items + unit counts only, user confirmation, nutrients computed by code (principle 1) |
| Blood report interpretation makes the app a medical device | Regulatory action, forced withdrawal | Display only (E6), coach excludes blood data, regulatory gate before R2 |
| AI coach gives harmful advice (eating disorders, crash dieting) | User harm, brand damage | Code-enforced guardrails (E12), red-team suite, 18+ only |
| Body photos leak | Severe harm and trust loss | E4.3a protections, encryption, signed URLs, no admin access |
| AI cost exceeds Indian price points | Unprofitable tiers | Cheapest-model-first routing, caps, batching, cost dashboard |
| Logging fatigue (adherence drops fast in every study) | Churn | Plan pre-fill (principle 2), reminders, streaks, coach accountability |
| Integration providers change or shut down APIs (e.g. Fitbit Web API, Nov 2026) | Broken features | On-device platform stores first, changelog watch (E16.7) |
| Scope too large for one learner | Never finishes | Strict release slicing, MoSCoW, timeboxed phases, closed beta first |

## 10. Assumptions to verify

These inputs conflict between sources or come from a single source; verify before relying on them.

| Item | Issue |
|---|---|
| India DPDP start dates | Sources disagree on whether breach and consent duties apply now or around May 2027. Build for the stricter reading |
| EU AI Act transparency deadlines | Grace-period date for AI-content marking differs between sources |
| Photo accuracy figures | Key independent result is an unreviewed conference abstract; vendor accuracy claims are unverified |
| Retention and conversion benchmarks | D30 retention ranges 3–9% depending on source |
| Competitor prices | Mostly from competitor blogs; check official pricing pages |
| AI cost per user | Based on token estimates; measure in R1 |
| Aggregator and WhatsApp prices | Third-party sources, rates changed during 2026 |
| Safety thresholds | Calorie floors, weekly loss cap and helpline numbers need expert confirmation (Q9) |
| India accessibility rules | Draft vs final status unknown |
| Market uniqueness of the wedge | "Not found" at competitors, not proven absent |
