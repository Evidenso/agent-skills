---
name: lovable-design-feedback
description: Use when reviewing or improving an existing published Lovable website or product with Evidenso. Run a live usability journey on the public page, turn participant evidence into proposed changes, and require explicit user approval before editing. Not for building a new project from scratch or testing a private editor preview.
---

# Lovable design feedback

Research first. Do not change the project until the user approves the proposed changes.
Do not substitute Lovable's browser test or your own critique for an Evidenso run.

## 1. Resolve the page

Identify the exact published public URL and route that matches the request.

- Use the project's published URL from Lovable context when it is unambiguous.
- If several routes could be intended, ask one concise question.
- If the project is not published, ask the user to publish it or provide a public Share Preview link.
- If the requested route requires sign-in, stop and explain that this Lovable workflow currently tests public pages only. Offer to test a public landing page instead. Never ask for or pass application credentials.
- Never claim that unpublished editor changes were tested.

## 2. Select the audience

Call `list_persona_groups` without filters. Choose the group that most closely matches the product's intended customer.

For a product aimed at solo founders building B2B SaaS, prefer `YC Founders V7` when it is available. Otherwise choose the closest founder or B2B software group and state the limitation.

## 3. Run the journey

Call `design_feedback` directly. Do not call `start_design_feedback`, because Lovable does not render Evidenso's interactive MCP workflow.

Pass:

- `url`: the exact public page URL
- `goal`: the user's requested evaluation goal, or this default when none is supplied: `Evaluate whether the product is immediately understandable, trustworthy, easy to navigate, and convincing enough to try.`
- `society_ids`: the selected group's ID
- `fresh_board`: `true`
- `use_session_context`: `false`

Wait for the complete Evidenso result before interpreting it.

## 4. Turn evidence into proposals

First validate the run:

- Distinguish voluntary participant abandonment from browser, capture, or tool failure.
- If participants only reached a login screen, stop and report that the protected product was not tested.
- If no usable participant evidence was collected, report the technical failure and stop. Do not invent product recommendations.
- Consolidate observations with the same root cause. Do not present three variations of one problem as three independent findings.

Return at most three findings, ordered by likely impact. For each finding include:

1. What participants experienced
2. The supporting quote, behavior, or participant count
3. Why it matters
4. The specific project change you propose

Also include the tested URL, selected audience, overall journey outcome, one positive signal worth preserving, and the Evidenso board link.

## Approval gate

End with:

> Approve all, approve selected finding numbers, or ask me to revise the proposals. I will not change the project until you approve.

Stop here. Do not edit files, publish, or rerun the journey without explicit user approval.

## 5. Implement approved changes

After approval:

1. Implement only the approved findings.
2. Preserve effective parts of the current design and avoid unrelated changes.
3. Verify the updated project in Lovable's preview.
4. Summarize exactly what changed.
5. Ask before publishing.
6. After publication, offer to rerun the same Evidenso goal with the same audience and compare the before and after outcomes.
