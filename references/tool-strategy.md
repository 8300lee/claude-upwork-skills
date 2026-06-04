# Tool Strategy & Session Management

Canonical tool selection and session rules — shared by all 4 Upwork skills.

---

## Tool Selection Priority (Light to Heavy)

| Priority | Tool | When to Use |
|----------|------|-------------|
| 1 | `mcp__scrapling__get` / `bulk_get` | HTTP-level requests. Try first on Upwork public job list pages. |
| 2 | `mcp__scrapling__stealthy_fetch` (no `solve_cloudflare`) | HTTP returns 403/challenge. |
| 3 | `mcp__scrapling__stealthy_fetch` (`solve_cloudflare: true`) | Detail pages only, LAST RESORT. Subject to hard limits below. |

---

## solve_cloudflare Hard Limits (Rule 3)

`solve_cloudflare: true` is for LAST RESORT only:

- Max 10-15 **detail pages** per round (NOT list pages, NOT profile pages)
- Do NOT repeatedly request the same URL
- Do NOT use user login state / cookies
- Do NOT submit, save, favorite, or click apply buttons
- If challenge / blocked / 429 → stop immediately on that page, do NOT escalate retries
- Always try `stealthy_fetch` (without `solve_cloudflare`) or `get` / `bulk_get` FIRST

**Violating any of these = the entire run is invalid.**

---

## Forbidden

- Do NOT use `solve_cloudflare` on any profile page
- Do NOT carry login state / cookies
- Do NOT access pages that require login
- Do NOT scrape user's own profile page (profile is hardcoded in `references/user-profile.md`)

---

## Session Management

1. **Open one stealthy session** via `mcp__scrapling__open_session` (`session_type: "stealthy"`)
2. **Reuse the same session** for all fetch calls in this run
3. **If session times out or errors** → create a new one
4. **When done** → close session via `mcp__scrapling__close_session`
5. **Hunter skills**: close session after outputting candidates. Evaluator opens its own session for detail page inspection.

---

## Parallel Request Rules

- List pages: batch up to 4 parallel requests
- Detail pages: batch up to 4 parallel requests
- Don't exceed 4 concurrent requests to avoid triggering rate limits
