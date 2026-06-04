# Claude Code Upwork Skills

A set of 4 Claude Code skills for finding and evaluating Upwork jobs. This repo is a template: replace the placeholder profile, keywords, and proposal examples with your own private configuration before use.

## Skills

| Skill | Purpose | Trigger |
|-------|---------|---------|
| `fresh-job-hunter` | Scan 0-3h fresh jobs, low competition focus | `/追新单` |
| `tool-job-hunter` | Search configurable tool keywords | `/搜工具单` |
| `pain-job-hunter` | Search business pain + vertical scene keywords | `/搜痛点单` |
| `job-search` | Final evaluation, scoring, and proposal writing | `/upwork` |

## Ecosystem

```
tool-job-hunter ──┐
pain-job-hunter ──┼──→ job-search (final evaluator + proposal writer)
fresh-job-hunter ─┘
```

Three hunter skills surface candidates; `job-search` makes the final decision.

## Setup

1. Copy skill files to your Claude Code skills directory
2. Edit `references/user-profile.md` with your own Upwork profile details
3. Review `references/hard-soft-red-flags.md` and adjust thresholds for your situation

## File Structure

```
├── fresh-job-hunter.md
├── tool-job-hunter.md
├── pain-job-hunter.md
├── job-search.md
├── references/
│   ├── user-profile.md
│   ├── hard-soft-red-flags.md
│   ├── opportunity-model.md
│   ├── proposal-templates.md
│   └── tool-strategy.md
└── README.md
```
