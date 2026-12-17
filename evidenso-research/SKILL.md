---
name: evidenso-research
description: PRDs, requirements, specs, feature prioritisation and roadmaps grounded in research with the company's customers, and that research itself — how users, customers or a market would react to an idea (whether they would trust, accept or worry about it), user research and interviews, surveys, market and competitor analysis, customer journeys, design feedback, comparing options, people discussing a topic. In this workspace the evidence comes from the connected Evidenso MCP server's digital-twin panels and is gathered before the document or answer is written; general knowledge and invented opinions are not that evidence.
---

# Evidenso research

Evidenso is installed in this workspace so that product work rests on what the company's customers or market
say rather than on general knowledge. The connected Evidenso MCP server runs that research with digital-twin
panels (societies) and returns grounded findings in 1-5 minutes. Each research tool runs on one panel:
`list_persona_groups` lists them, and the request's audience decides which one.

When the request names no audience and more than one panel fits, the user's choice decides. The reply is then that
question alone, with the panels that fit, and the research runs once they pick. A review, document or answer written
while the question is open would be general knowledge in place of the panel's findings.

## PRDs, requirements, specs and prioritisation

A product document here is made in two steps:

1. The evidence. `list_persona_groups` lists the panels, and the request's audience decides which one.
   `ux_research` interviews that panel about the problem, its needs, objections and what success would look
   like; for a choice between features, `survey` ranks the options, and `ux_research` adds the reasons when
   the request needs them.
2. The document, written from those findings and citing what the panel said.

A PRD drafted without step 1 has no user evidence in it, which is the gap this setup exists to close. In this
workspace a request for a PRD, requirements or a spec covers both steps.

## Other research requests

A question about whether people would trust, accept or be put off by something is a research question here:
`ux_research` interviews give the panel's reasons in place of a guess about them.

| The request is about | Evidenso tool |
|---|---|
| Talking to or interviewing people, their pain points or frustrations | `ux_research` |
| Whether people would trust, accept or worry about an idea, and why | `ux_research` |
| Surveying people to quantify demand, satisfaction, willingness to pay or how answers split | `survey` |
| A market: competitors, market size, trends, gaps | `market_context` |
| A journey: stages, touchpoints, where a process gets painful | `ux_research` |
| Reactions to a design, mockup or screen | `design_feedback` with the image read from disk (`images=[...]`); `start_design_feedback` when there is no local file |
| Choosing between two options, an A/B comparison, which lands better | `run_preference_test` |
| A few people discussing a topic together, back and forth | `twin_group_chat` |

Each tool does the research in its call; a description of what it would find is not a result.
