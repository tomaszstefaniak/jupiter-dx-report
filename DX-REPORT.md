# Jupiter DX Report — Panic Button

This repository contains my Jupiter Developer Experience report for the Superteam bounty.

## Contents

- [DX Report](./DX-REPORT.md)
- Screenshots in [`/screenshots`](./screenshots)

**Project:** DEX Aggregator “Panic Button” — emergency swap automation for volatile markets

## 0. Executive Summary

I built a “Panic Button” section for my already existing hobby Solana DEX aggregator: a frontend risk-management tool that monitors live token prices and prepares an emergency Jupiter swap when a configured trigger condition is reached.

The project works as a simple extension of an existing swap UI. The integration works, but it exposed several high-impact DX gaps:

1. API-key onboarding is close to good, but the first authenticated request still requires unnecessary context switching.
2. Swap API testing has no safe devnet or mocked execution path, which makes wallet-flow testing unnecessarily risky.
3. Jupiter docs are readable for humans but not optimized for AI-assisted development.
4. Dynamic compute and priority fee automation are powerful, but too black-box for user-facing automation UIs.
5. Frontend “autonomous agents” are not truly autonomous because wallets like Phantom still require manual transaction approval.

The biggest architectural lesson: for true unattended execution, a frontend Panic Button is the wrong layer. Jupiter’s Trigger / Limit Order APIs are the correct primitive. The developer platform should guide builders toward that architecture earlier.

---

## 1. Project Context: What I Built

The project is a DEX aggregator interface with a dedicated “Panic Button” module.

The Panic Button lets a user define a market-risk condition, monitor live token prices, and prepare an emergency swap through Jupiter when the condition is met.

The intended use case:

1. User selects the asset they want to protect.
2. User configures a trigger price or drawdown threshold.
3. The app monitors live market prices.
4. When the threshold is reached, the app requests a fresh Jupiter quote.
5. The app builds a Jupiter swap transaction using dynamic compute and priority fee settings.
6. Phantom prompts the user for final approval.
7. The app broadcasts the signed transaction through fallback RPC logic.

This was not just a basic “quote and swap” integration. The goal was to test Jupiter as infrastructure for an automated risk-management workflow.

### Screenshot: Panic Button UI

![Panic Button UI](./screenshots/01-panic-button-ui.png)

The Panic Button is embedded directly below the existing swap panel. It lets the user select the monitored token, set the amount to sell, define the trigger percentage, and see the live trigger price.

---

## 2. Onboarding: Good First Impression, Weak First Authenticated Call

**Time to first successful call:** around 15–20 minutes.

The developer portal is visually clean and the API key generation flow is straightforward. The friction starts immediately after the key is created.

After generating an API key, it was not obvious enough what the exact next step should be:

* Which base URL should I use?
* Do I need a premium endpoint?
* Do I keep using the public quote endpoint?
* What is the exact auth header?
* Is the key required for all endpoints or only some endpoints?

The blocker was not difficult, but it appeared at the most important moment: the first authenticated request.

### Suggested fix

After key generation, the dashboard should immediately show a copy-pasteable authenticated request:

```bash
curl --request GET \
  --url "https://api.jup.ag/..." \
  --header "x-api-key: <USER_API_KEY>"
```

Even better: provide a live “first call” playground inside the dashboard where the newly generated key is already injected and the developer can execute a real quote request immediately.

### Why this matters

The first successful API call is the emotional conversion point for a developer. If Jupiter can reduce this to 30 seconds, onboarding becomes dramatically stronger.

---

## 3. DX Issue #1: No Safe Devnet or Mocked Swap Execution Path

The most expensive DX issue was the lack of a clearly documented safe testing path for Swap API execution.

When building a wallet-integrated app, a developer’s natural instinct is to test transaction construction, signing, loading states, failure states, and retry logic without risking real funds.

With Jupiter, this becomes awkward because the real routing environment is mainnet-based. If a developer tries to test against devnet assumptions, they can waste time debugging errors that are not actually application bugs.

### What happened

During development, I hit route / RPC / transaction-simulation issues while trying to validate the full execution flow safely. The core confusion was not only technical. It was architectural: I needed to understand what could be tested safely without real liquidity and what had to be tested on mainnet.

### Impact

This slowed down testing of:

* wallet signing flow,
* transaction building,
* error handling,
* retry logic,
* UI loading states,
* fallback RPC behavior,
* user warnings before execution.

### Suggested fix

Add an unmissable banner at the top of the Swap API docs:

> Jupiter Swap routing is mainnet-oriented. Devnet liquidity/routing is not supported for real route discovery. For safe integration testing, use mocked responses or the recommended testing flow below.

Then provide one of the following:

### Option A: Mocked quote/swap endpoint

A `mock-quote-api.jup.ag` endpoint that accepts structurally valid requests and returns deterministic dummy responses.

It does not need real liquidity. It only needs to help developers test:

* request shape,
* response parsing,
* quote loading states,
* swap transaction loading states,
* wallet-signing flow simulation,
* frontend error handling.

### Option B: Official mock JSON fixtures

Publish canonical JSON fixtures for:

* successful quote,
* no route,
* high slippage,
* swap build success,
* swap build failure,
* stale quote,
* insufficient balance,
* priority fee failure.

### Why this matters

Every serious wallet app needs safe testing. Without an official mock/devnet-like path, developers either test dangerously on mainnet or waste time building their own mocks.

---

## 4. DX Issue #2: Price API Migration / Endpoint Clarity

While building the real-time trigger monitor, I had to adjust the pricing integration to the newer Jupiter Price API flow.

The painful part was not the code change itself. The friction was figuring out which endpoint should be treated as canonical and future-proof.

For a simple UI, this is minor. For a monitoring system that depends on reliable polling and live trigger prices, endpoint clarity matters a lot.

### What the app needed

The Panic Button module needed prices that were:

* fast enough for frequent polling,
* reliable enough for trigger decisions,
* clear in terms of response shape,
* stable enough not to break the UI,
* easy for AI tools to identify as the recommended endpoint.

### DX problem

The docs/dashboard did not make the recommended current pricing path obvious enough during implementation. I had to manually verify which endpoint to use and adjust the integration.

### Suggested fix

Create a single “Current Recommended APIs” page that answers:

* Use this endpoint for prices.
* Use this endpoint for quotes.
* Use this endpoint for swaps.
* Use this endpoint for triggers / limit orders.
* These older endpoints are deprecated or legacy.
* These endpoints are not suitable for new builds.

Also add deprecation signals directly into the docs and API responses where possible.

### Why this matters

AI coding tools are very sensitive to outdated examples. If older endpoint examples remain discoverable without strong warnings, LLMs will often copy the wrong integration path.

---

## 5. DX Issue #3: Swap Gateway and RPC Desync

The Panic Button use case exposed how sensitive automated execution can be to RPC behavior.

When testing swap execution, I encountered transaction simulation / connectivity problems that required fallback RPC logic. In volatile conditions, this matters because the exact moment when the user needs execution is also the moment when RPCs, priority fees, and transaction landing become most fragile.

### What I implemented

To make the swap flow more reliable, I added fallback RPC handling and retry logic around transaction broadcast.

The app cannot assume that a single RPC endpoint will always be fresh, available, and aligned with the transaction Jupiter prepared.

### DX problem

Jupiter correctly optimizes the transaction, but the developer is still responsible for the messy final mile:

* broadcasting,
* retrying,
* handling stale RPCs,
* surfacing meaningful errors,
* deciding when to refresh the quote,
* deciding when to rebuild the transaction.

### Suggested fix

Add a “Production Swap Reliability” section to the docs with practical guidance:

* recommended RPC strategy,
* when to refresh a quote,
* when to rebuild a transaction,
* how to handle stale blockhash / simulation errors,
* how to handle transaction expiration,
* how to handle priority fee spikes,
* when to show a user-facing warning.

### Why this matters

Basic swaps are easy. Production swaps during market stress are not. Jupiter can improve DX by documenting the final-mile failure modes more explicitly.

---

## 6. DX Issue #4: Routing Math Is Not Linear

While building the UI, I noticed a mismatch between the generic Swap Panel and the Panic Button Monitor.

The generic Swap Panel calculated quotes based on the input amount minus a small platform fee. The Panic Button quoted the full nominal amount.

At first glance, the difference looked tiny. But in practice, even a small change in input amount can produce a different route.

### Why this surprised me

A developer might assume:

> 0.9995 SOL and 1.0000 SOL should produce almost identical output.

But in aggregator routing, that is not always true. The amount can affect:

* route selection,
* pool split,
* hops,
* price impact,
* output amount,
* displayed execution assumptions.

### DX problem

This makes it harder to build consistent pricing displays across multiple UI components. If one component applies fees before quoting and another does not, users may see different prices for what feels like the same trade.

### Suggested fix

Add a docs section called:

> Quote Consistency Across App Components

It should explain:

* always quote the exact amount that will be swapped,
* avoid comparing fee-adjusted and non-fee-adjusted quotes,
* expect route changes when input amount changes,
* centralize quote logic in one service/module,
* display whether fees were applied before or after quote generation.

### Why this matters

This is not a Jupiter bug. It is an aggregator reality. But documenting it would prevent many UI inconsistencies.

---

## 7. DX Issue #5: Dynamic Compute and Priority Fees Are Powerful but Too Black-Box

Using:

* `dynamicComputeUnitLimit: true`
* automatic priority fee behavior
* `wrapAndUnwrapSol: true`

was extremely useful for the Panic Button use case.

For an emergency swap, standard transaction settings are not enough. During volatile moments, the app needs the transaction to have a better chance of landing.

### What worked well

Jupiter makes it easy to ask for a transaction that is better prepared for real network conditions. This is a major strength of the Swap API.

### What was missing

For a user-facing automation UI, I need to explain the cost and behavior before the user enables monitoring.

The problem: because compute and priority settings are baked into the serialized transaction dynamically, the frontend has limited visibility into the final expected network cost before the transaction is built.

### Suggested fix

Expose an optional preflight estimate endpoint or response field:

```json
{
  "estimatedComputeUnits": "...",
  "estimatedPriorityFeeLamports": "...",
  "estimatedTotalNetworkFeeLamports": "...",
  "feeStrategy": "auto",
  "confidence": "medium"
}
```

Even if this is only an estimate, it would help developers build better user-facing warnings.

### Why this matters

If the app says “Panic Button armed”, the user deserves to know whether execution may require unusually high priority fees during market stress.

---

## 8. AI Stack Experience

AI was useful for generic implementation work, but weaker at Jupiter-specific product knowledge.

I used AI to help extend an existing DEX aggregator frontend with the Panic Button module and Jupiter API integration. The AI was good at:

* React state management,
* polling logic,
* UI wiring,
* basic fetch wrappers,
* debouncing,
* request/response parsing,
* extracting reusable functions,
* improving component structure.

Where it struggled was Jupiter-specific context.

### What the AI struggled with

The AI needed manual guidance around:

* which Jupiter endpoint was currently canonical,
* where advanced Swap API parameters were documented,
* how to use `wrapAndUnwrapSol`,
* how to reason about mainnet-only routing,
* how to distinguish frontend automation from true on-chain automation,
* when Trigger / Limit Order API was architecturally more appropriate than frontend Swap API automation.

The AI could write code, but it could not reliably discover the right Jupiter-specific architecture without help.

### The missing piece: AI-readable docs

The current docs are good enough for humans, but not optimized for LLM-assisted builders.

What would help most:

1. Official Jupiter Docs MCP server.
2. `llms.txt` at the root of the docs site.
3. Raw markdown version of the full docs.
4. OpenAPI schemas for all endpoints.
5. Canonical request/response examples.
6. Clear endpoint status labels: current, legacy, deprecated, experimental.
7. Migration notes written in a way that LLMs can easily retrieve.
8. Common error examples with recommended fixes.

### Why this matters

AI tools do not need prettier documentation. They need authoritative, machine-readable documentation.

A Docs MCP or `llms.txt` would likely reduce integration time more than another visual redesign of the docs site.

For Jupiter specifically, this matters because developers are not only asking AI to write fetch calls. They are asking AI to make architectural decisions around swaps, triggers, routing, fees, wallet approval, and transaction reliability.

---

## 9. Technical Execution

The integration works and goes beyond a basic quote UI.

### Implemented components

#### 1. Real-time price monitoring

The Panic Button monitors live token prices and uses them to evaluate whether a configured trigger condition has been reached.

#### 2. Jupiter quote integration

When the trigger condition is reached, the app requests a fresh quote instead of relying on stale cached data.

#### 3. Jupiter swap transaction preparation

The app builds a swap transaction using Jupiter’s Swap API and production-oriented parameters such as:

* dynamic compute unit limit,
* automatic priority fee behavior,
* SOL wrapping/unwrapping support.

#### 4. Wallet approval flow

The app integrates with Phantom for user approval and signing.

#### 5. Fallback RPC handling

The app includes retry/fallback logic to reduce failure risk when the primary RPC path is stale or unreliable.

### Main execution flow

1. User configures the Panic Button.
2. App starts monitoring price data.
3. App detects that the trigger threshold has been reached.
4. App fetches a fresh Jupiter quote.
5. App requests a swap transaction from Jupiter.
6. App sends the transaction to Phantom for approval.
7. User approves manually.
8. App broadcasts the signed transaction.
9. If broadcast fails, fallback RPC logic attempts recovery.

### Screenshot: Monitoring active

![Monitoring active](./screenshots/02-monitoring-active.png)

The monitoring state shows the Panic Button after activation. The app tracks the live SOL price, calculates percentage movement from the start price, and displays the trigger threshold that will initiate the emergency swap flow.

### Screenshot: Jupiter API calls during swap flow

![Jupiter API calls during swap flow](./screenshots/04-jupiter-api-call.png)

The Network tab shows live Jupiter-related requests during the Panic Button execution flow, including quote and swap calls returning successful responses. This supports that the feature is not only a static UI: it reaches the API integration layer and prepares a wallet transaction.

### What this exposed

The deeper the integration went, the clearer it became that the hard part is not calling the API. The hard part is production reliability around:

* stale quotes,
* changing routes,
* priority fee spikes,
* wallet approval timing,
* RPC freshness,
* transaction expiry,
* user-facing risk communication.

---

## 10. The Biggest Architectural Lesson: Frontend Agents Are Not Real Agents

The original ambition was to build a Panic Button that could monitor the market and execute automatically while the user was away.

That ambition hit the hard wall of browser-wallet security.

Phantom, correctly, does not allow a frontend app to silently execute swaps in the background without user approval. Every transaction still requires the user to approve the wallet popup.

This means the frontend Panic Button can monitor autonomously, but it cannot truly execute autonomously.

### Screenshot: Wallet approval limitation

![Phantom approval](./screenshots/03-phantom-approval.png)

This is the exact point where frontend automation stops. The app can detect the trigger, request Jupiter swap data, and prepare the transaction, but Phantom still requires manual user approval before execution.

### Why this matters

For a “panic sell” product, manual approval is a major limitation.

If the market crashes while the user is asleep or away from the computer, a frontend monitoring agent cannot complete the final action.

### Correct architecture

For true “sleep safely” automation, the app should not rely on frontend Swap API execution.

It should use Jupiter Trigger / Limit Order APIs instead.

The better flow would be:

1. User configures a trigger condition.
2. User signs once.
3. The order is placed on-chain or through Jupiter’s trigger infrastructure.
4. Jupiter keeper infrastructure handles execution when the condition is met.
5. The frontend becomes a configuration and monitoring interface, not the execution engine.

### Product insight

This is where Jupiter can improve developer guidance.

The docs should actively steer developers:

* use Swap API for immediate user-approved swaps,
* use Trigger / Limit Order API for unattended conditional execution,
* do not build fake frontend “agents” for workflows that require background execution.

This would save builders from choosing the wrong primitive early.

---

## 11. Rebuilding developers.jup.ag: Dashboard as Playground

If I were rebuilding the Jupiter developer platform, I would merge the dashboard and documentation into a guided first-call playground.

Right now, the flow is:

1. Generate API key.
2. Leave dashboard.
3. Open docs.
4. Find endpoint.
5. Find auth method.
6. Build request manually.
7. Debug first response in local code.

The better flow:

1. Generate API key.
2. Immediately see a live quote example.
3. Click “Run”.
4. Get a real `200 OK` response.
5. Copy the same request as curl, TypeScript, or React hook.
6. Continue into docs only after seeing a working response.

### Suggested dashboard features

* Live quote playground.
* Auto-injected API key.
* Copy as curl.
* Copy as TypeScript fetch.
* Copy as Next.js API route.
* Copy as React hook.
* Example: quote 1 USDC to SOL.
* Response viewer with expandable JSON.
* Error examples and fixes.

### Why this matters

Developers want to see the JSON before they open VSCode. The dashboard should not only manage keys. It should help developers make their first successful call.

---

## 12. Wishlist Ranked by Impact

### P0 — Mocked swap execution path

Provide either mocked endpoints or official fixtures for quote and swap responses.

This is the highest-impact improvement because safe testing is currently too awkward.

### P0 — Clear Swap API mainnet/testing guidance

Add a visible warning and testing guide explaining what can and cannot be tested outside mainnet routing.

### P1 — Official Docs MCP / `llms.txt`

Make Jupiter docs AI-readable.

This should include:

* endpoint schemas,
* markdown docs,
* current endpoint recommendations,
* error examples,
* enums,
* migration notes,
* complete payload examples.

### P1 — Dashboard first-call playground

After API key generation, let the user run a real authenticated quote request in the browser.

### P1 — Production swap reliability guide

Document real-world failure modes:

* stale quotes,
* transaction expiry,
* blockhash issues,
* priority fee spikes,
* RPC desync,
* fallback broadcasting,
* when to refresh quote vs rebuild transaction.

### P2 — Official React / Next.js library

A lightweight `@jup-ag/react` package would remove repetitive integration work.

Useful hooks:

```ts
useJupiterQuote(...)
useJupiterSwap(...)
useJupiterPrice(...)
useJupiterTriggerOrder(...)
```

The library should handle:

* polling,
* debouncing,
* stale quote invalidation,
* lamport parsing,
* loading states,
* common errors,
* wallet integration boundaries.

### P2 — Fee and compute estimates

Expose estimated compute units and priority fee before or during swap transaction generation so user-facing apps can explain execution costs.

---

## 13. What Jupiter Should Build Next

Jupiter is already strong as swap infrastructure. The next DX leap is helping developers choose the right primitive for the job.

Right now, it is easy for a developer to start with Swap API because it is the obvious entry point. But not every workflow should be built around immediate swaps.

A better developer journey would ask:

> Are you building an immediate user-approved swap, or a conditional/unattended execution flow?

Then route developers accordingly:

* immediate swap → Swap API,
* recurring strategy → DCA,
* target price execution → Trigger / Limit Order API,
* frontend quote display → Quote API,
* portfolio/risk UI → Price API + Trigger API,
* production execution → reliability guide + priority fee guidance.

This would make Jupiter feel less like a list of endpoints and more like a developer platform.

---

## 14. Evidence

The source application repository is private because it contains the broader DEX aggregator codebase. For this submission, I included a public DX report repository with screenshots that document the integration flow.

### Included screenshots

1. `01-panic-button-ui.png` — Panic Button embedded into the existing DEX aggregator UI.
2. `02-monitoring-active.png` — Active monitoring state with live price, trigger percentage, and trigger price.
3. `03-phantom-approval.png` — Phantom approval popup showing the manual approval limitation of frontend automation.
4. `04-jupiter-api-call.png` — Browser Network tab showing Jupiter-related quote/swap requests during the execution flow.

### What the screenshots prove

- The Panic Button exists as a real UI module, not just a concept.
- The app can enter an active monitoring state.
- The app reaches Jupiter API integration during the execution flow.
- The app reaches the wallet approval step.
- The final execution step still requires manual user confirmation, which supports the main architectural conclusion of this report.

## 15. Final Assessment

The integration works, but the project revealed that Jupiter’s biggest DX opportunity is not only better docs. It is better architectural guidance.

The Panic Button use case showed that:

* Jupiter’s APIs are powerful,
* Swap API integration is relatively fast,
* advanced transaction settings are useful,
* AI can accelerate frontend implementation,
* but AI needs machine-readable Jupiter-specific docs,
* and frontend automation is not the right architecture for unattended execution.

The most useful product lesson is simple:

> A frontend Panic Button can monitor risk, but it cannot truly execute without the user. For real autonomous execution, Jupiter should guide developers toward Trigger / Limit Order APIs earlier.

That is where Jupiter can turn a good API experience into a great developer platform.
