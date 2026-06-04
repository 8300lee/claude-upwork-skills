# Hard & Soft Red Flags

Canonical red flag rules — shared by all 4 Upwork skills. The evaluator (`upwork-job-search`) is the final adjudicator. Hunter skills use lightweight inline summaries for first-pass filtering and defer to this file for edge cases.

---

## Hard Red Flags = Do Not Apply

Hard red flags override skill match and freshness. Any ONE = Do not apply.

### Location Restrictions

- "Only freelancers located in [country/region] may apply"
- "Must be located in [country/region]"
- "U.S. residents only" / "UK residents only" / "EU only"
- onsite / hybrid / local presence required

User is in YOUR_LOCATION. Worldwide / Remote / Any location is fine.

### Budget-Scope Severe Mismatch

- fixed <= $50 plus ongoing / maintain / multiple workflows / AI agents / full automation system / end-to-end system
- fixed <= $100 plus long-term maintenance / multiple full workflows / strategy + implementation all included
- client average spend per hire is extremely low and current scope is broad
- low budget but requires expert-level broad ownership or long-term接管 of business systems

### Direct Platform Experience Required (non-core platform)

- "must have direct experience with [platform]"
- "[platform] experience required"
- "only apply if you have used [platform]"
- "do not apply unless you have [platform] experience"

AND the platform is NOT in the user's core platforms list.

### Other Hard Red Flags

- full-time only / employment-only / not open to freelancers
- full-stack app build / mobile app build / SaaS build
- CTO / technical cofounder / technical partner
- mainly Meta/Facebook ads / media buying
- pure SDR / cold calling / appointment setting with no automation angle
- pure strategy consulting with no implementation
- proposals 50+ unless user explicitly asks for high-risk/high-value opportunities

---

## Soft Red Flags = Downgrade But Do Not Auto-Reject

Soft red flags lower score. They do NOT automatically eliminate a candidate.

- 30+ hrs/week
- long-term collaborator / seeking long-term partnership
- project-based → full-time
- new client with no spend or no hire history
- unclear budget / budget not specified
- missing proposal count
- broad automation ownership / end-to-end system ownership
- non-core platform involved but not required (preferred / nice to have)
- timezone preference (e.g. "EST/PST overlap preferred")
- market experience preference (e.g. "U.S. market experience preferred")
- language preference beyond normal English communication
- hourly below $20 but task is clear and can be used as first-review entry
- proposals 15-50 with strong fit and good buyer signal

---

## Keyword Judgment

- **must / only / required** = possible hard red flag → check carefully
- **preferred / nice to have / familiarity** = soft red flag

**Hard red flags > freshness > keyword fit.** Soft red flags lower score but do not automatically reject.

---

## Exclusion Directions

Skip these job types entirely:

- full-stack app / SaaS build / mobile app
- CTO / technical cofounder / technical partner
- large AI agent platform (building multi-agent systems from scratch)
- GoHighLevel / GHL (main GHL setup, agency buildout, campaign management, funnel build, or GHL operator role)
- Meta ads / media buying / pure campaign management
- pure SDR / cold calling / appointment setting (without automation angle)
- pure consulting strategy (only deliver a plan, no implementation)
- vague "need automation expert" with no workflow details (one-liner)
- employment-style roles where the first meaningful deliverable is unclear
- clearly spam / duplicate postings

---

## GoHighLevel / GHL Policy

GoHighLevel is NOT a core platform for the user.

**Keep as candidate only when:**
- the non-core platform is one endpoint in a configured-tool integration, or
- the job is a tiny workflow fix, integration fix, routing fix, or review/follow-up workflow with clear scope.

**Soft red flag:**
- GHL is involved but not the main required expertise.
- Client says GHL preferred / nice to have / familiarity.

**Hard red flag:**
- Job is mainly GHL setup, GHL agency buildout, GHL campaign management, GHL funnel build, or GHL operator role.
- Job says GHL experience required / must know GHL / only apply with GHL experience.
- Budget is low and client expects broad GHL ownership.

**Proposal guidance:**
- Do not claim to be a GHL specialist.
- Position around configured-tool workflow logic, review steps, routing, and destination-system integration.

---

## Inclusion Hard Conditions

Final output jobs must satisfy:

- Detail page loads normally (HTTP 200, not challenge/error/login-only)
- Not showing "This job is no longer available" / "closed" / "archived" / "hired"
- Has a clear description, not a one-liner
- Budget is in range (see budget priority table below)
- Can produce a 1-3 day first milestone; longer projects with clear first milestone → mark as "确认后可投"
- Not in exclusion directions

### Budget Priority Table

| Priority | Fixed | Hourly | Proposals |
|----------|-------|--------|-----------|
| Preferred | $50-$300 | $20-$50/hr | <= 20, especially 5-15 |
| Exception allowed | $30-$50 (only small bug fix / workflow fix / webhook fix, scope very clear, ~1 day) | $15-$20/hr (only if good client history, very clear task, usable as first-entry review) | 20-50 (only if extremely high demo match + good client history + specific description + enough budget + can write differentiated proposal) |

Exceptions must be noted in the risk field.

---

## Active Status Field

Each output job must be marked with one of:

- **Apply confirmed**: Page clearly shows Submit Proposal / Apply button (rare without login state). Do NOT access logged-in pages or use user cookies to confirm this.
- **Public active**: Public page shows no closed/archived/hired status, but user must manually confirm Apply button before spending connects. Most valid public pages fall here.
- **Do not apply**: Closed, archived, hired, page error — used only for internal elimination, does not appear in final 6 outputs.
