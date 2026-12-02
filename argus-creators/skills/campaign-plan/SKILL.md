---
name: campaign-plan
description: Read and adjust Argus draft campaign plans. Use when the user asks about campaign plans, budgets, which channels are in a plan, prices, expected results, Athena's fee, or wants to change a plan's budget, deliverables, success metric, or swap a channel.
---

# Argus draft campaign plans

Plans are drafts built from the channels the user kept in Recommended. The user decides which plan, if any, to use and
whom to contact.

For one search (`runId`):

1. **Read the plans:** `get_plans`. For each plan give its name and goal, the channels with format and estimated
   price, the budget (Low, Recommended, High), Athena's fee, the total, the expected results and the past campaigns it
   is based on. If there are no plans, say so; plans are built from the Recommended channels, so a search with none
   has no plans.
2. **Change a plan** with `edit_plan`, as the user asks:
   - one plan (`planId` from `get_plans`): `deliverables`, `successMetric`, `successTarget`, `constraints`. A plan's
     formats cannot be changed: each channel's format follows the brand's category and the channel's reach;
   - all plans (no `planId`): `budget` (in minor units: cents or paise; null clears it) or `swap` with
     `{ "from": creatorId, "to": creatorId }` (the new channel must be in Recommended or More).
3. **Apply the edits:** `update_plans` rebuilds the plans with them. Then `get_plans` again and show what changed.

Rules:
- Money from Argus is already formatted in the brand's currency; do not convert it.
- A budget the user gives in rupees or dollars must be sent in paise or cents (multiply by 100).
- Prices and expected results are estimates; say so.
