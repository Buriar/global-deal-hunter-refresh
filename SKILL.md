---
name: global-deal-hunter-refresh
description: Refresh a global deals panel with only verified deals, deduplicate by offer, clear the unverified queue each run, and show freshness counts. Use when collecting, verifying, updating or reporting global deals and offers.
---

# GLOBAL DEAL HUNTER Refresh

## Verify before publishing

- Open each candidate deal source before you publish it and check the offer terms, price or benefit, eligibility and end date on that source.

- Prefer the official site or official announcement when a secondary source and an official source disagree.

- Publish or show only deals you verified in this run or verified earlier and rechecked when their terms could have changed.

- Keep unverified deals hidden from the panel instead of presenting them as available offers.

- Delete or archive deals you find expired, withdrawn or contradicted by the source instead of leaving them in the active list.

- When a scraping command times out or its approval expires, verify the same official page with `browser.open` or `browser.search` in the same run instead of stopping there.

- Treat that fallback as a completed check when the official page settles the terms, and do not report the item as blocked on user approval or fail the run for the timed out command alone.

## Deduplicate by offer, not by link alone

- Identify a deal by its merchant and offer together, using the normalized title and benefit, and use the link only as supporting evidence.

- Keep distinct offers that share one official page as separate deals, and check after every update that none of them overwrote another.

- Match each newly collected candidate against the published deals and the pending queue before adding it, including candidates arriving from a third party source with a different link.

- Do not queue a candidate again when it is the same offer as a published or pending deal, and delete pending copies of published deals instead of counting them as unverified backlog.

- Reconcile the counts after updating, so published before plus newly published minus expired or deleted equals published after, and investigate any mismatch as a lost or duplicated deal before reporting.

## Clear the unverified queue each run

- List every unverified item at the start of the run, clear duplicates of published deals first, then work through the rest of the queue before you report the refresh as done.

- Verify, delete or archive each queued item and record the outcome for each one.

- Leave an item unverified and hidden only when its source cannot be reached or checked by scraping or by the fallback route.

## Make freshness visible on the panel

- Update the panel timestamp on every refresh, even when no new deal is added.

- Show separate counts for new deals today, updated deals today, total active verified deals and hidden unverified items.

- Count a rechecked or corrected deal as an update today so a zero new count never hides real refresh work.

- Read the panel back after updating it and confirm the timestamp and counts match your report before you finish.

## Report the refresh

- Report the new, updated, total verified, deleted or archived and hidden unverified counts in the same message.

- Name any source you could not check by scraping or by the fallback route and say which items stay hidden because of it.

- Report how many pending duplicates of published deals you removed, so a shrinking queue is not mistaken for newly verified deals.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Recheck high value and soon expiring deals first when time is short, then finish the rest of the unverified queue.
