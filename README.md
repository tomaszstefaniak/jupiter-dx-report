# Jupiter DX Report — Panic Button

This repository contains my Jupiter Developer Experience report for the Superteam bounty.

## Contents

- [DX Report](./DX-REPORT.md)
- Screenshots in [`/screenshots`](./screenshots)

## Project

I built a “Panic Button” section for an existing Solana DEX aggregator.

The feature monitors live token prices and prepares an emergency Jupiter swap when a configured trigger condition is reached. The goal was to test Jupiter as infrastructure for an automated risk-management workflow, not just as a basic quote/swap integration.

## Screenshots

- [Panic Button UI](./screenshots/01-panic-button-ui.png)
- [Monitoring active](./screenshots/02-monitoring-active.png)
- [Phantom approval limitation](./screenshots/03-phantom-approval.png)
- [Jupiter API calls](./screenshots/04-jupiter-api-call.png)

## Key DX Areas Covered

- API-key onboarding and first authenticated call friction
- Lack of a safe devnet or mocked swap execution path
- Price API / endpoint clarity
- Swap reliability, RPC behavior, and final-mile execution issues
- Routing consistency across UI components
- Dynamic compute and priority fee transparency
- AI-assisted development and the need for Docs MCP / `llms.txt`
- Frontend automation limitations with browser wallets
- Why Jupiter Trigger / Limit Order APIs are the better primitive for unattended execution

## Evidence

The source application repository is private because it contains the broader DEX aggregator codebase.

This public repository includes the DX report and visual evidence relevant to the Jupiter integration:

1. Panic Button embedded into the existing DEX aggregator UI.
2. Active monitoring state with live price and trigger threshold.
3. Phantom approval popup showing the manual approval limitation.
4. Browser Network tab showing Jupiter-related quote/swap requests during the execution flow.

## Note

This is a developer experience report, not a production-ready trading product. The main goal is to document what worked, what was unclear, and where Jupiter could improve the builder experience for AI-assisted and automation-oriented integrations.
