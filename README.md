# LLM Cost Optimization: What Each Lever Actually Saves, How Agent Loops Break the Math, and Whether a Router Like Vynaris Is Worth the Fee

Every dollar of an LLM API bill traces back to three numbers: which model handled the request, how many tokens each request carried, and how many requests you sent. Get those three wrong in a few ordinary ways — a frontier model on a classification job, a 3,000-token system prompt copied into every call, an agent without a step limit — and you can overspend by a factor of five without a single line of code changing.

This article walks through the levers with the numbers attached, including the ones most guides gloss over (cache writes that cost *more* than base input, agent runs where input tokens grow with the square of the step count, and the uncomfortable argument that you maybe shouldn't optimize at all). It ends with an honest look at Vynaris, an OpenAI-compatible routing gateway, because that's the tool this piece is affiliated with — the commission disclosure is right up front, and every price below is something you can check against the vendor's own pages in about two minutes.

One market fact to frame everything: enterprise LLM spend more than doubled in the first half of 2025 alone, from $3.5 billion to $8.4 billion, per Menlo Ventures' mid-year market update. The FinOps Foundation's 2026 State of FinOps report puts organizations treating AI spend as a managed discipline at 98%, up from 31% two years earlier. The bills got big fast, and the finance side noticed.

## Vynaris plans and pricing, straight from the official pages

Vynaris sits between your code and the model providers. You point any OpenAI- or Anthropic-compatible SDK at `https://api.vynaris.com/v1` by changing the base URL and key, and it routes each request through a quality-safe frontier pool, stepping down to cheaper models only when current, exact-version eval evidence certifies a cheaper model for that task. Every response ships with a cost receipt: the model that actually served it, what it cost, and what the same tokens would have cost at the requested model's list price.

| Plan | Price & billing | What's different | Buy |
| --- | --- | --- | --- |
| Router, pay-as-you-go | Prepaid top-ups from $20; credit never expires, refundable on request minus processor fees. Billed at provider list price +3% on your first $500 of monthly usage, then +1% | Full model pool, per-request cost receipts, per-key spend caps, no overages — requests stop at a zero balance, never mid-stream | [ Vynaris pricing page](https://vynaris.com/pricing?via=i7m8f9h4) |
| $20/month plan | $20 monthly, added to your balance at each renewal; unused credit rolls over | Same routed billing as pay-as-you-go | [ Vynaris pricing page](https://vynaris.com/pricing?via=i7m8f9h4) |
| $50/month plan | $50 monthly credit | Adds access to Vynaris-hosted reduced-refusal models; Monero (XMR) accepted at +20% | [ Vynaris pricing page](https://vynaris.com/pricing?via=i7m8f9h4) |
| $150/month plan | $150 monthly credit | Same as the $50 plan with more credit | [ Vynaris pricing page](https://vynaris.com/pricing?via=i7m8f9h4) |
| Enterprise | $5,000/year | Gateway installed on your own infrastructure, routing through your own provider accounts at your rates — Vynaris never appears in the compute bill | [ Vynaris enterprise page](https://vynaris.com/enterprise?via=i7m8f9h4) |

A few terms worth knowing before you click: there is no free signup credit — a human has to load at least $20 of prepaid balance before the first billable request. Payments run through a merchant-of-record partner (cards, wallets, bank methods, stablecoins, local currencies); Monero is only available on the $50 and $150 plans, paid directly and final. The hosted uncensored models, available on those two plans or callable directly at published rates (Qwen3.8-27B at $1/$7 per million tokens, DeepSeek-V4-Flash at $2/$11, GLM-5.3 at $5/$20, all with 128K context and no prompt or output retention), are positioned for authorized security testing — not a reason most cost-optimizers would sign up, but it's part of what the plans include.

## What one request actually costs

Concrete numbers first, because the levers only make sense against them.

Take Claude Sonnet 5.5, listed by Anthropic at $2 per million input tokens and $10 per million output tokens. A request with 3,000 input tokens and 800 output tokens costs $0.006 for the input and $0.008 for the output — $0.014 total. The output is about a fifth of the tokens in that request but more than half its cost. Run that same request shape a million times a month and you're at $14,000.

Now look at the spread within one vendor's lineup. Claude Opus 5.5 runs $4/$20 per million tokens; Haiku 5.5 runs $0.10/$0.50. Same provider, forty times apart on input and output alike. OpenAI's range is wider still: its top and bottom tiers sit eighty times apart. And output tokens cost five times input across both vendors' mainline pricing, so a chatty model is an expensive model — a fact that matters more than most prompt-tuning advice acknowledges.

## The levers, ranked by what they actually save

The honest ranges below come from the FinOps Foundation, published routing research, and vendor documentation. Where a figure is a vendor's own claim, it says so.

**1. Model routing — 30–60% of model spend, and the biggest lever for most teams.** Classification, extraction, summarization, and FAQ-style answers run fine on small models. The FinOps Foundation reports that routing each request to the cheapest model able to handle it cuts average cost per query by 60–80%; the foundational RouteLLM paper showed over 85% cost reduction while retaining 95% of flagship quality — on historical GPT-4-era baselines, which were cleaner than real traffic. In production stacks today, 30–60% of model spend is the defensible expectation. The prerequisite is an eval gate per task type, because the main risk isn't the router failing loudly, it's quality regressing silently on edge cases.

**2. Prompt caching — up to 90% off repeated input, with two gotchas the brochures skip.** OpenAI discounts cached input by up to 90% automatically, best-effort. Anthropic charges 0.1× base input for cache reads — Opus 5.5 cache hits run $0.20 per million tokens. But cache *writes* cost more than base input on Anthropic: 1.25× for a 5-minute cache, 2× for an hour. A prefix that gets written and rarely reused raises your bill. Two mechanical rules follow: stable content goes first, variable content last (a prompt that changes in its first line will never hit the cache), and you check cached-token counts in responses rather than assuming hits, because prompts below a model's minimum cacheable length are processed uncached without any error.

**3. Batch APIs — flat 50%, if your work can wait 24 hours.** Evals, backfills, enrichment, anything asynchronous. OpenAI and Anthropic both halve the rate. The tradeoff is latency, nothing else — output is unchanged.

**4. Output caps and structured output — cheap to set, disproportionately valuable.** Because output tokens bill at five times input, capping `max_tokens`, asking for JSON with defined fields instead of prose, and telling the model to skip restating the question often beat any input optimization on cost-per-dollar-effort. One caution: a cap set too tight truncates the answer mid-thought, which costs you the call *and* the result. For reasoning models, remember that thinking is billed as output — a short visible answer can carry a long, expensive reasoning trace behind it — so it's worth testing whether a lower reasoning-effort setting clears your quality bar.

**5. Input trimming — 10–30% of total spend, unglamorous, ongoing.** Chat APIs are stateless, so a 20-turn conversation without caching pays for the first message twenty times. Summarize old turns instead of resending them, send only the retrieved chunks that matter rather than whole documents, strip unused tool definitions from agent prompts, and compress the system prompt — a 3,000-token system prompt sent a million times is three billion tokens.

**6. Question whether the call needs to happen at all.** Frequently the largest single saving, and the one that isn't a code change. Not every feature needs a model in the loop, and the decision is a product call, not an engineering one.

**7. Commit only after you have a baseline.** Provisioned throughput and committed-spend deals lower unit prices, but usage patterns shift fast in a feature's first months. The FinOps Foundation recommends 60–90 days of measured usage before committing — the same logic that governs reserved versus on-demand in cloud.

One more hidden line item: retries. A response that fails JSON parsing or times out after the provider already generated it gets retried, and you pay for both attempts. Fixing parse prompts and timeouts is lever work too.

## Agents: where the bill stops being linear

Everything above assumes each request is a decision you made. An agent makes that decision itself, repeatedly, and each step resends a context that grows with the tool results it has collected.

The arithmetic is worse than it looks. Because the full history is re-sent every turn, input tokens grow with roughly the square of the step count. Twenty steps that each add 2,000 tokens send 420,000 input tokens in total — not 40,000.

A documented case makes the tail risk real. An autonomous coding agent got stuck in a loop and ran for 11 days, generating $47,000 in API costs with zero alerts. No exception was thrown; no limit was hit, because no limit existed. Caching and routing would have trimmed the per-call price. The agent would still have run for 11 days.

Here's the same shape at scale, using a fintech refund agent with a 5,000-token system prompt and tool schema, 2,000 tokens added per step, 300 output tokens per step, at illustrative rates of $3/$15 per million tokens:

| Scenario | Model calls | Input tokens | Estimated cost |
| --- | --- | --- | --- |
| Single chatbot answer | 1 | 6,000 | $0.03 |
| Healthy agent run | 20 | 520,000 | $1.65 |
| Stuck loop, 24 hours | 2,400 | 360,000,000 | $1,080 |

The healthy run costs 65× the chatbot answer, which is expected and usually worth paying. The loop costs 650× the healthy run, in one day, for zero business value. Two lessons sit in that table. First, input tokens are roughly 95% of this agent's bill, which is why caching and context discipline pay so well here. Second, a 50% cache discount turns $1,080 into $540 — a cost ceiling turns it into $10. Optimization lowers the average; governance caps the tail. You need both.

The runtime controls that cap the tail: a maximum step count per task, a per-run token or dollar ceiling, stop-after-N repeated tool failures, loop detection, and routing routine steps (like choosing which tool to call) to a smaller model while reserving the strong model for the final answer. The tradeoff to watch: a limit set too low kills runs that were on track, so track completion rate next to cost per task.

The industry backdrop explains why this matters beyond the invoice. Gartner predicts over 40% of agentic AI projects will be canceled by the end of 2027, citing escalating costs, unclear business value, and inadequate risk controls. Capgemini found 71% of organizations cannot fully trust autonomous agents for enterprise use. A CFO cannot approve a cost with no upper bound.

## A full worked example, end to end

A support feature handles 1 million requests a month, each with 2,000 input tokens and 400 output tokens, all on a Sonnet-class model at $2/$10:

| Step | Monthly total |
| --- | --- |
| Baseline: everything on the $2/$10 model | $8,000 |
| Route 70% of requests to a $0.10/$0.50 model | $2,680 |
| Then cap output at 250 tokens | $2,177.50 |

Routing alone removes two-thirds of the bill. Caching the shared prompt prefix and moving the async share to the batch API cuts further. Real savings depend entirely on how much traffic the small model handles without hurting quality — which is why the evaluation comes *before* the routing, not after the incident. You can price your own traffic shape in the [👉 Vynaris LLM cost calculator](https://vynaris.com/calculator?via=i7m8f9h4) instead of doing the arithmetic by hand.

## The case for doing less

The strongest argument against all of this is that the market moves faster than you can. Stanford's AI Index documented a roughly 280-fold drop in inference cost for GPT-3.5-level performance between late 2022 and late 2024. Frontier prices keep falling too — Claude Opus 5.5 landed at $4/$20, 20% below the $5/$25 of Opus 5 and Opus 4.8. If prices drop an order of magnitude every year or two, an engineering quarter spent on routing tiers and cache layouts can be obsolete before it pays back.

The honest threshold version: if your total AI bill is $5,000 a month, a heroic 40% reduction saves $2,000, and that doesn't cover the engineering. Below some spend level, the correct optimization is to write simple code against one good model and spend your time on the product.

If you're above the threshold, self-hosting adds two more levers with published numbers: FP8 quantization on current GPUs is effectively lossless across model scales and well-tuned INT8 sits within 1–3% of full precision, halving or quartering memory per checkpoint (roughly half the serving infrastructure), and GPU spot capacity discounts 60–90% on eligible batch work, provided you have checkpointing and retry logic in place.

## Where Vynaris fits — and where it doesn't

Now the part where I have a stake, stated plainly: the links in this article are affiliate links to Vynaris, and I earn a commission if you sign up through them. That cuts both ways — the last thing either of us wants is a renewal bill that feels like a trap, so here's the full picture including the reasons to walk away.

**What it does well.** Three things separate Vynaris from calling providers directly. The routing layer steps down to cheaper models only when eval evidence certifies the cheaper model for that task — not heuristically. The per-request cost receipt makes every other optimization in this article measurable: you see the model that served each call, what it cost, and what the same tokens would have cost at the model you asked for, exported as a ledger. That request-level data is the prerequisite for everything else; without it, teams optimize in the dark and hope. And the spend controls are enforced at request time — per-key caps, no overages, balance never goes materially negative — which is the governance half of the agent story above, included rather than built.

**The fee math.** Routed billing is upstream cost plus 3% until your monthly usage passes $500, then 1%. That fee sits on top of the provider price, so it pays for itself only if routing or caching saves more than it charges. A single routing downgrade on a request that moves from a $4/$20 model to a $0.10/$0.50 model saves 95%+ on that call — the fee is noise next to that. If instead your traffic always runs on one specific model and routing rarely fires, you're paying up to 3% for nothing, and calling the provider directly is the better deal. The receipt tells you which situation you're in within the first few hundred requests.

**What you should know before buying.** Independent reviews of the service (as of late 2026) note it's an early beta: the savings figures on its homepage are the vendor's own, and live routing statistics were not yet published at review time. The third-party traffic hop matters if you're under compliance constraints that forbid gateways. Reasonable reasons to skip Vynaris: you need an established vendor with a track record and compliance paperwork, you always want one specific model regardless of cost, or you can't send traffic through a third party. And if you have engineering capacity to spare, a self-hosted gateway like LiteLLM gives you budgets and virtual keys for free — you trade the maintained eval-certified routing and receipts for the work of building and benchmarking that layer yourself. Both are legitimate choices; they answer different questions.

For teams that want the gateway on their own infrastructure with their own provider accounts, the Enterprise plan at $5,000/year covers installation, updates, and patches, with Vynaris absent from the compute bill entirely.

## A checklist to run before you spend on anything

1. Instrument first. Per-request logs of model, tokens, and cost — this is non-negotiable and it's what every later decision reads from.
2. Set runtime ceilings: max steps, per-run token and dollar caps, stop conditions on repeated tool failures. This is the $47,000-prevention layer.
3. Lay out prompts cache-aware: stable first, variable last, and verify cached-token counts in responses.
4. Cap output and demand structured output before trimming a single input token, because output bills at five times input.
5. Eval on your own traffic before routing anything — the 37%-cheaper routing benchmark one vendor published (94.1% vs. 94.3% quality, run on its own 557 held-out requests) is a data point, not a guarantee for your workload.
6. Batch everything that can wait 24 hours.
7. Wait 60–90 days before any committed-spend deal.
8. Translate the bill into cost per outcome — per resolved ticket, per generated report. In CloudZero's 2026 survey of 260 finance leaders, 87% said they need to tie AI spend to business outcomes within the year; only 22% could. The teams in that 22% keep their budgets.

Do the cheap configuration work, cap the tail, and measure against your own traffic before believing anyone's savings number — including mine. If the numbers hold up on your workload, the [👉 Vynaris pricing page](https://vynaris.com/pricing?via=i7m8f9h4) is where the top-ups and monthly plans live; if they don't, you've lost twenty minutes and gained a baseline you needed anyway.
