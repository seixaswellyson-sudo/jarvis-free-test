# PRD: Jarvis on free models (short)

Goal: see if the Jarvis voice UI (upstream: charlesdove977/jarvis, MIT) can run on a free model via free-claude-code (fcc), and whether it can talk to Instinct.

Scope: test only. No changes to upstream code. No paid services.

Success: (1) bridge boots against fcc proxy, (2) a headless coding task finishes on a free model, (3) one working message path Jarvis -> Instinct.

Non-goals: new UI. If a UI is ever built here it follows the upstream HUD design; no generic template look.

Branching (gitflow): main = upstream copy, develop = integration, feature/* = work, PR into develop.
