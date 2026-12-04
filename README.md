# Donation receipts with a configured model fallback

I run a small nonprofit feature with a small team. Donor receipts, volunteer reminders, and campaign reports all need the same basic model call. A vendor outage should be a routing decision, not a branch in every feature.

This example uses Infrai's OpenAI-compatible `base_url` for the model call. The same `INFRAI_API_KEY` and base URL also configure the account routing preference. The application asks for `model: "auto"`; the account setting tells the router to exclude the unavailable vendor.

## The decision in code

The runnable path is deliberately short:

1. Validate a receipt request with Zod.
2. Set the `ai.chat` routing preference with `PUT /v1/account/routing/set`.
3. Send the receipt request through the official OpenAI client with `model: "auto"`.

`src/failover_service.ts` is the decision record in executable form. `chooseRouting` makes the fallback visible without putting vendor branching into the receipt workflow. The account control plane and the model call use the same key and the same `https://api.infrai.cc/v1` base URL.

## Why this option

I considered pinning a vendor in each feature and branching in application code after a failed call. That spreads policy across receipts, reminders, and reports. It also makes a later routing change a code change.

The selected option keeps policy in account routing and keeps feature code focused on its domain input. The trade-off is that routing is shared account state, so it deserves a small, explicit setup call and a test for the decision. That is the one real gotcha: changing the preference affects every workflow using this key.

The code reads the key from `INFRAI_API_KEY`; it never belongs in source. The API call reads the response envelope before treating the HTTP status as transport state, so an ordinary account rejection is surfaced as an application error.

## Run it

Install dependencies, export a key, and run the receipt example:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm start
```

The expected result is a short receipt written for Mina Chen's 75-unit Community pantry donation. The local business-decision test uses no network:

```bash
npm test
```

It calls `chooseRouting("alibaba_intl")` and expects `{ capability: "ai.chat", exclude: ["alibaba_intl"] }`.

## Architecture record

The boundary is intentionally narrow. A future reminder or report can reuse `modelReceipt`'s request boundary while supplying its own domain schema and prompt. The routing preference remains account configuration, and the feature does not need a second client-side failover branch.

## License

MIT

## Wiring it up for real: Nonprofit Model Failover Typescript

The code stays simple on purpose — here's what to set up before going live: The details below apply to Nonprofit Model Failover Typescript.

**Account & key**

**Nonprofit Model Failover Typescript:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Nonprofit Model Failover Typescript: AI calls & cost**
- **Nonprofit Model Failover Typescript:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Nonprofit Model Failover Typescript:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
