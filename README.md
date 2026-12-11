# Lead-Gen Research & Ad Audit — Claude Skill

A Claude skill that runs a full lead-generation review the way a senior performance marketer would:

1. **Intake** – business, funnel stages, targets, budgets, platforms
2. **Market understanding** – demand, seasonality, buyer language (free tools)
3. **Competition research** – Meta Ad Library, Google Ads Transparency Center, LinkedIn Ad Library, landing pages
4. **Free toolkit plan** – which free tools to use for what
5. **Settings & configuration audit** – Meta, Google, LinkedIn, Microsoft, YouTube checklists built for the *lead* objective
6. **Performance, funnel & budget audit** – CPL → Cost per QL → cost per appointment → CAC, pacing, wasted spend, reallocation
7. **Report** – health score (0–100), findings, 30-day action plan

Read-only by default: it never changes a live campaign without your explicit yes.

## Structure
```
SKILL.md                                  # workflow Claude follows
references/free-tools.md                  # free research & audit tools
references/meta-lead-checklist.md         # 29 Meta lead-gen checks
references/google-lead-checklist.md       # 29 Google Ads lead-gen checks
references/other-platforms-checklist.md   # LinkedIn, Microsoft, YouTube, portals
references/budget-funnel-math.md          # formulas, thresholds, reallocation rules
templates/audit-report-template.md        # report layout
```

## Install
- **Claude app**: zip this folder and upload it under Settings → Capabilities → Skills (if your plan/org allows custom skills).
- **Claude Code**: copy the folder to `~/.claude/skills/lead-gen-research-audit/`.

## Data sources
Works best with an ads connector (Meta/Facebook MCP, Google Ads MCP, etc.). Without one, export campaign reports as CSV and attach them, plus a CRM lead export with campaign/UTM and lead status.

## Example prompts
- "Run a full lead-gen audit for my Meta and Google accounts, last 90 days."
- "Research my top 5 competitors' ads and find gaps."
- "Check my Meta lead campaign settings."
- "Why is my cost per qualified lead going up?"

## Author
Prabhat Kumar Malviya · [github.com/busykya](https://github.com/busykya)

MIT License.
