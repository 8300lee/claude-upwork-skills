# Proposal Templates

Two templates. The evaluator selects the right one based on the candidate's source hunter (tool-type vs pain-type).

---

## Template 1: Tool-Type Proposal

For jobs found by `upwork-tool-job-hunter`. Client explicitly mentions tools (n8n, Make, Zapier, HubSpot, etc.).

```
Hi,

I can help build/fix this workflow. From your post, it sounds like the goal is [business result], and the automation path is [tool/source] → [processing step] → [destination].

I'd approach it in 3 steps:

1. review the current setup and confirm the expected input/output
2. build or fix the workflow with error handling and test data
3. document the final setup so you can maintain it

I work with n8n/Make, Google Sheets, Airtable, HubSpot, Claude/OpenAI, APIs, and webhooks, especially for lead qualification, CRM updates, enrichment, and outreach workflows.

For a first milestone, I'd deliver [specific v1 deliverable] within [timeframe].

Quick question: [sharp question based on the post]?
```

---

## Template 2: Pain-Type Proposal

For jobs found by `upwork-pain-job-hunter`. Client describes a business problem, not tools. Lead with understanding of their pain.

```
Hi,

It sounds like the main issue is turning [raw leads / manual research / inbound inquiries / CRM records] into [qualified leads / follow-up-ready opportunities / clean CRM updates] without so much manual work.

I'd build this as a lightweight workflow:

1. collect the input from [source]
2. clean/enrich/classify the key fields
3. decide the next step using clear rules or AI scoring
4. write the result into [CRM / Google Sheet / Airtable]
5. generate a follow-up draft or notify the right person

For v1, I'd keep it small: one source, one qualification logic, one output, and a short handoff note so your team can maintain it.

I've built similar AI-assisted lead qualification and outreach workflows using Make/n8n, Google Sheets, HubSpot/Airtable, and Claude/OpenAI.

Quick question: where do these leads currently come from, and where should a qualified lead end up?
```

---

## GHL Proposal Rule

When GHL appears in a job:
- Do not say "I work with GHL regularly" unless user has confirmed GHL experience.
- Say "I can work around GHL as the CRM layer while handling the Make/n8n/API workflow logic."
- Emphasize review/follow-up automation, routing, dedupe, notifications, and integration logic.
- Ask a sharp question about the trigger/source/destination rather than presenting as a GHL expert.

---

## Proposal Rules

- Keep 3-8 sentences
- Always mention a specific v1 / first milestone
- Always end with ONE sharp question (shows you read the post)
- Never use generic "I'm excited about this opportunity" fluff
- Never list every skill — mention only the 2-4 most relevant ones
- For pain-type: lead with the business problem, mention tools second
- For tool-type: lead with the workflow path, mention business result second
- For GHL jobs: follow the GHL Proposal Rule above
