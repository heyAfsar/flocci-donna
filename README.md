# Flocci Donna

**You take the meeting. Donna takes the room.**

Donna joins your Google Meet calls automatically, records audio and video cleanly, and delivers two-pass reports through six analytical lenses with cross-meeting memory of open commitments.

- **Live App:** [https://donna.flocci.in](https://donna.flocci.in)
- **Documentation Site:** [https://heyafsar.github.io/flocci-donna/](https://heyafsar.github.io/flocci-donna/)
- **Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **Plans & Free Credits:** [https://account.flocci.in/plans](https://account.flocci.in/plans) (Free to start: 1,000 Founders Gift credits + 500 monthly credits)

![Cover](cover.png)

---

## A Day Inside Flocci Donna

**Before:** You finish four back-to-back Google Meet calls: a Monday leadership sync, a technical architecture review, a sprint standup, and a customer pitch. Your AI note-taker sends four identical walls of generic bullet points. It treats every call like it happened in a vacuum, forgets the database migration your team promised two weeks ago, and summarizes a high-stakes sales objection the exact same way it summarizes a code review.

**After, inside Flocci Donna:**

1. **8:45 AM - Control your Agenda before the day starts.** You open your Agenda in [donna.flocci.in](https://donna.flocci.in). Your Google Calendar is already synced. You toggle `skip` on a casual 1-on-1 coffee chat, keep `attend` on your architecture review and customer demo, and click **Send Donna now** on an ad-hoc call that started early. Even if your scheduled auto-join fires too, Donna's occurrence-scoped deduplication ensures you are never charged twice for the same meeting.
2. **10:00 AM - Architecture Review, read by an Architect.** Donna joins the Google Meet call, records A/V, and attributes speakers from live captions. After the call, **Pass 1** extracts structured facts, decisions, commitments, and open questions. **Pass 2** pulls up to 30 open commitments and open questions from your last 5 meetings, then writes the debrief through the **Architect** lens: opening with **Donna's Take** and closing with **Follow-Up (Donna's Orders)**.
3. **2:00 PM - Customer Pitch, read by a Dealmaker.** For your afternoon demo, Donna switches to the **Dealmaker** lens, surfacing buyer objections, hesitation signals, and concrete next steps rather than generic meeting chatter.
4. **4:30 PM - Re-analyze and share with one click.** Your engineering lead asks what that same customer call meant for Q3 delivery. Instead of re-listening to a 45-minute recording, you click **Re-analyze** on the archived meeting and run Pass 2 through the **Delivery Desk** lens in seconds. You mint a **revocable branded share link** for the team, export a clean PDF, and promote two accepted commitments straight into **Flocci Projects** with source receipts attached.

---

## Exhaustive Customer-Facing Functional Guide

### 1. Calendar Sync, Agenda & Per-Occurrence Attendance Control
- **Google Calendar & ICS Feeds:** Connect your Google Calendar through your Flocci Account or attach an ICS calendar feed.
- **Per-Occurrence `attend` / `skip` Overrides:** Override your global auto-join default for any individual calendar occurrence without turning off auto-join for the rest of your week.
- **Send Donna Now:** Manually dispatch Donna to any upcoming or live Google Meet occurrence from your Agenda.
- **Occurrence-Scoped Billing Protection:** Manual dispatches and scheduled joins share the exact same occurrence key, preventing double charges for the same meeting.

### 2. Clean Meeting Capture & Timestamped Transcripts
- **Automated Google Meet Attendance:** Donna joins Google Meet calls, captures audio and video cleanly into a single compressed recording, and removes raw temporary streams automatically.
- **Speaker-Attributed Transcripts:** View full transcripts with toggleable timestamps, one-click copy, and `.txt` file download.

### 3. Two-Pass Intelligence & Cross-Meeting Memory
- **Pass 1 (Fact Extraction):** Separates raw fact, commitment, decision, and open-question extraction from report writing, and classifies the meeting type automatically.
- **Cross-Meeting Memory:** Automatically injects up to 30 open commitments and unresolved questions from your last 5 meetings into Pass 2, so broken promises and lingering blockers surface immediately.
- **Pass 2 (Donna's Take & Donna's Orders):** Every report opens with a citation-first room read (**Donna's Take**) and closes with accountable action items (**Follow-Up: Donna's Orders**).

### 4. Six Analytical Lenses & On-Demand Re-Analysis
Choose auto-selection by meeting type, pin a default lens in Settings, or re-analyze any past meeting on demand through any of six lenses:
1. **Boardroom:** Executive power-read for leadership, strategy, and stakeholder alignment calls.
2. **Architect:** Technical depth, trade-offs, and system boundaries for engineering reviews.
3. **Facilitator:** Group dynamics, participation, and consensus outcomes for workshops.
4. **Delivery Desk:** Blockers, owners, dependencies, and timelines for sprint ceremonies.
5. **Mentor:** Core concepts, mental models, and takeaways for knowledge transfers and onboarding.
6. **Dealmaker:** Objections, buying signals, urgency, and next steps for pitches and sales demos.

### 5. Branded Sharing, Exports & Confirmed Project Follow-Ups
- **Revocable Live Share Links:** Create an unguessable, revocable public link per meeting and lens that always displays the latest ready report for that lens.
- **PDF & Markdown Export:** Download cleanly formatted PDF reports or Markdown files with full provenance headers.
- **Direct Email Delivery:** Receive automatic post-meeting email reports, or email any debrief with Donna's Take as a teaser to teammates.
- **Confirmed Follow-Ups to Flocci Projects:** Review extracted meeting undertakings, explicitly accept the ones you own, and send sourced, editable tasks directly into **Flocci Projects** (`projects.flocci.in`).

---

## Showcase

![Showcase](hero.png)

---

## Flocci Donna's Perspective on the Flocci Ecosystem

Donna is designed as the meeting memory layer for your entire Flocci workspace.

### Sibling Products
- **Flocci Projects ([projects.flocci.in](https://projects.flocci.in)):** Accepted meeting commitments flow directly from Donna into Projects as sourced, editable task descriptions with reference receipts.
- **Flocci Calendar ([calendar.flocci.in](https://calendar.flocci.in)):** Aligns with your daily schedule so you always know which calls Donna is covering.
- **Flocci Notes ([notes.flocci.in](https://notes.flocci.in)) & Flocci Library ([library.flocci.in](https://library.flocci.in)):** Turn recurring meeting decisions and Architect debriefs into permanent team documentation.
- **Flocci Chat ([chat.flocci.in](https://chat.flocci.in)):** Ask cross-app questions about your meeting coverage alongside your broader Flocci activity.

### Flocci Graph & Flocci Graph Search
- **Privacy-Disciplined Graph Events:** Donna emits `donna.meeting.joined` (meeting ID, Meet code, source type) and `donna.meeting.reported` (meeting ID, duration, commitment count, decision count) to the Flocci Graph, plus `commitment@1` continuations when you approve follow-ups for Projects. Raw transcripts, participant names, and report prose never enter the Graph.
- **Flocci Graph Search ([search.flocci.in](https://search.flocci.in)):** Query your meeting activity across the Flocci ecosystem (such as how many meetings Donna covered for you) while keeping sensitive transcript content isolated in your private meeting archive.

### Flocci Intelligence
- **Two-Pass Analytical Engine:** Flocci Intelligence powers Donna's structured fact extraction, cross-meeting commitment tracking, and six distinct analytical lenses.

### Unified Flocci Account & Plans
- **Single Sign-On & Two-Tier Logout:** Sign in with your Flocci Account (`account.flocci.in`) with support for per-app sign-out or global sign-out everywhere.
- **Free to Start:** Includes **1,000 Founders Gift credits + 500 free monthly credits** to test Donna on real calls. Explore plans and shared credits at [https://account.flocci.in/plans](https://account.flocci.in/plans).

---

## Competitor Comparison

| Capability | Flocci Donna | Fireflies.ai | Otter.ai | Grain |
| :--- | :--- | :--- | :--- | :--- |
| **Synthesis Architecture** | Two-pass pipeline (facts first, then lens synthesis) | Single-pass summary | Single-pass summary | Highlight/clip-based summary |
| **Cross-Meeting Memory** | Pulls up to 30 open commitments & questions from last 5 calls | Topic search across archive | Keyword chat across archive | Workspace search |
| **Analytical Lenses** | 6 distinct lenses + on-demand re-analysis of past calls | Generic templates | Fixed summary format | Fixed templates |
| **Per-Occurrence Control** | Granular `attend` / `skip` overrides + Send Donna Now | Calendar rules | Calendar rules | Calendar rules |
| **Action Continuity** | Explicit acceptance into Flocci Projects with source receipts | Generic task export | Basic action items | CRM field sync |
| **Double-Charge Guard** | Occurrence-scoped deduplication across auto & manual joins | N/A | N/A | N/A |
| **Free Starter Credits** | 1,000 Founders Gift + 500 monthly credits | Limited free minutes | Limited free minutes | Limited free meetings |

---

## Get Started

- Launch **Flocci Donna**: [https://donna.flocci.in](https://donna.flocci.in)
- Browse the **Documentation Site**: [https://heyafsar.github.io/flocci-donna/](https://heyafsar.github.io/flocci-donna/)
- Explore the **Flocci Ecosystem**: [https://flocci.in](https://flocci.in)
- Manage **Account & Plans**: [https://account.flocci.in/plans](https://account.flocci.in/plans)

Part of [Flocci Technologies](https://flocci.in).
