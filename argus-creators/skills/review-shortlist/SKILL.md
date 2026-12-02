---
name: review-shortlist
description: Review and edit the list of channels Argus suggested for a campaign. Use when the user wants to compare suggested channels, see why a channel was suggested or set aside for this campaign, mark channels as a match or not, set channels aside or bring them back, move them between Recommended and More, pick them for outreach, or add a channel by link.
---

# Review the suggested channels for a campaign

Work on one search (`runId`, from `list_searches` or the conversation). The lists are Argus's suggestions for this one
campaign, based on public channel content and statistics. The user decides what to keep, change or contact; follow
their choices and do not make the choice for them.

- **See the lists:** `list_creators` with `list` = `recommended`, `more`, `saved` or `removed` (`removed` holds the
  channels set aside for this campaign, with the campaign criterion each one did not meet, such as audience language,
  budget or recent uploads).
- **Look closer:** `get_creator` gives the channel's last 10 videos with views and engagement, how its content matches
  the brief, past brand deals, brand-safety checks on its videos and, for a channel set aside, the criterion and
  evidence. Summarise the content; do not paste everything, and do not comment on the person.
- **Change a channel's place in the list** with `change_creator` and its `creatorId`, only when the user asks:
  - `rate` with `rating` `good` or `not_a_fit` records whether the channel matches this campaign (optional `reason`:
    wrong_audience, too_expensive, content_style, brand_safety, or the user's words). Ratings of `good` let
    `find_more_creators` look for similar channels.
  - `remove` sets a channel aside for this campaign (a `reason` is required) and `restore` brings it back; `move` with
    `to` = `recommended` or `more`; `reorder` with a `position`; `select` / `unselect` for outreach; `save` / `unsave`
    to the workspace's saved channels.
- **Add a channel** the user knows: `add_creator` with a YouTube or Twitch channel link. Argus checks it against the
  same campaign criteria and adds it to More.
- **Find similar channels:** `find_more_creators` after at least one `good` rating.

Rules:
- Every change is the user's decision. Before setting a channel aside, ask why if the user did not say (for example:
  over budget, audience doesn't match, content style, brand safety) and pass the user's own words as `reason`. Use a
  generic reason only if the user declines to give one.
- Confirm with the user before setting several channels aside at once; one by one is fine when they asked.
- Talk about channels in terms of content, audience and fit for this campaign, never as a judgement of the person.
- After changes, show the new state with `list_creators` rather than assuming it.
