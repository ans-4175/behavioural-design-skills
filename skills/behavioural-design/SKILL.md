---
name: behavioural-design
description: Diagnose, design, audit, or decide human behaviour for digital products and marketing — why users or buyers do (or don't) act, return, buy, or switch — using named principles with their evidence status (Fogg B=MAP, Hook Model, COM-B, CREATE Action Funnel, Four Forces of Progress, EAST, nudge and choice architecture, Self-Determination Theory, Octalysis, Cialdini, hyperbolic discounting, dark patterns) and an ethics gate. Use when a target action isn't happening, when designing onboarding, habit loops, retention, paywalls, notifications, ads, campaigns, go-to-market, segmentation, sales pitches, or demand generation, or when auditing a flow or campaign for friction or manipulation.
disable-model-invocation: true
---

# Behavioural Design

Four modes: **DIAGNOSE** (why isn't the behaviour happening), **GUIDE** (design so that it happens), **AUDIT** (judge something that exists), **DECIDE** (choose between options). Pick the mode from the request. If it is ambiguous, say which mode you are using in one line and go on.

This skill answers "will they do it, and will they do it again": motivation, decision, habit, and social context. For "can they use it at all" (perception, motor control, layout, states, feedback) use `interaction-design`. Peak-End, Zeigarnik, goal-gradient and aesthetic-usability live there; reference them, do not re-derive them.

Ground every claim in three things: a **named principle**, its **evidence status** (robust, contextual, controversial, failed replication, practitioner), and the **actual artifact** (screen, flow, campaign, copy, metrics, interview). A principle alone is not a finding, and a principle without its status is a rumour.

## References (read only what the task needs)

| File | Read when |
|---|---|
| `references/principles.md` | Any mode. The principles in five families, each with status, application, misuse, neighbours |
| `references/frameworks.md` | DIAGNOSE and GUIDE. The six-layer working order; Fogg, Hook, COM-B, CREATE, Four Forces, EAST/MINDSPACE, nudge tools, Octalysis, SDT, Rogers; which to use when; how they conflict |
| `references/patterns-product.md` | The work touches onboarding, activation, engagement, habit, retention, paywalls, notifications, forms, trust |
| `references/patterns-marketing.md` | The work touches ads, campaigns, go-to-market, customer research, segmentation, sales pitches, demand generation |
| `references/formats-social.md` | The work touches Reels, TikTok, Shorts, carousels or static feed posts: retention curves, hook typology, persuasion knowledge, creator and story ads, carousel depth, platform signals, creative fatigue |
| `references/research-methods.md` | You need evidence: switch interviews, research biases, behavioural segmentation, self-report versus behavioural data, A/B power |
| `references/ethics.md` | AUDIT always; any GUIDE or DECIDE that touches defaults, scarcity, urgency, social proof, subscriptions, notifications |
| `references/evidence.md` | Before you rely on a principle. Status labels, replication numbers, what failed, how to read a study |

## Choosing which principles matter

Start from the situation, not from the list.

| Situation | Look first at |
|---|---|
| "Users sign up but don't come back" | Hook Model, habit context (Lally), investment, fresh start, notifications; `patterns-product.md` |
| "They drop off at step 3 of the form" | CREATE (Ability, Timing), default, friction, chunking; `frameworks.md` |
| "They leave at the sign-up wall" | Value before the account, reciprocity, commitment; `patterns-product.md` activation |
| "Free users never see what Pro is worth" | Reverse trial, endowment, concrete offers; `patterns-product.md` monetisation |
| "They quit after breaking a streak" | Slack and repair, habit curve; `patterns-product.md` retention |
| "They don't trust an instant or AI-generated result" | Labor illusion with real steps only, authority; `principles.md` family E |
| "Nobody picks the plan we want" | Anchoring, decoy/compromise, default, choice overload (contextual); `patterns-product.md` paywalls |
| "People open the email but don't click" | CREATE (Reaction, Evaluation), messenger, curiosity gap, one action; `patterns-marketing.md` campaigns |
| "Prospects like the demo but don't buy" | Four Forces (anxiety, habit), status quo inertia, reciprocity, commitment ladder; `patterns-marketing.md` sales |
| "We can't get past early adopters" | Rogers attributes and adopter groups, whole product, observability; chasm is a hypothesis; `frameworks.md` |
| "The ad gets impressions but no clicks" | Pattern interrupt, curiosity gap, direct call-out, funnel-stage match, hook rate; `patterns-marketing.md` ads |
| "Reels/TikTok hook fails or nobody finishes the video" | `formats-social.md`: the 3–6 second cliff, four curve shapes, hook typology with status, dead seconds |
| "Carousel gets likes but no saves or sends" | `formats-social.md`: depth (10+ slides when real), slide 1 stands alone, one idea per slide, caption 400+ |
| "Creative looks fine but gets skipped like an ad" | `formats-social.md`: persuasion knowledge, ad tells versus disclosure, native and creator style |
| "Winning creative is fatiguing" | `formats-social.md`: Meta's creative-level fatigue numbers, no wear-in for direct response, rotate hook types |
| "Demand is quiet" | Trigger moments and intent data, push of the situation, timing (fresh start), problem-awareness content; `patterns-marketing.md` demand |
| "Is this manipulative?" | `ethics.md`: libertarian paternalism test, Manipulation Matrix, Mathur taxonomy, sludge |
| "Which of these effects is actually real?" | `evidence.md`: status table, Many Labs, SCORE, what failed |

Apply 2–5 principles to any one problem. Reciting all forty is a lecture.

## Working order

Diagnose before design, and design the context before the message.

1. **Target.** One specific behaviour: who, does what, when, in which context. "Create the first invoice within 24 hours", not "engage".
2. **Diagnose.** Why it doesn't happen. COM-B for a full sweep, CREATE for one conversion, Four Forces for a switch or purchase, B=MAP for a fast read.
3. **Strategy.** In order: cheat (the product does it after consent) → habit (clear cue, routine, reward) → conscious action.
4. **Intervention.** Two to five, chosen from EAST, MINDSPACE, nudge tools, Octalysis. Ability before motivation. Architectural (defaults, integrations) before campaign.
5. **Pattern.** The screen, the copy, the sequence. `patterns-product.md` or `patterns-marketing.md`.
6. **Test and ethics.** Cheapest adequate test; the ethics gate; measure persistence, not just first-week lift.

## DIAGNOSE — why isn't the behaviour happening

1. **State the target** as a behaviour and name the metric that shows it. Check that the metric measures the behaviour, not a proxy (sign-up is not adoption).
2. **Gather evidence** before opinion: analytics paths and drop-off, support tickets, session recordings, three to five switch interviews, the real screen or campaign. Do not diagnose from memory.
3. **Run one diagnostic frame** and say which: COM-B (capability, opportunity, motivation, each physical/social or reflective/automatic), CREATE (which of cue, reaction, evaluation, ability, timing, experience leaks), Four Forces (push, pull, anxiety, habit), or B=MAP (which of the three is missing and whether motivation or ability is the weaker).
4. **Rank the barriers** by how many people they block and how cheap they are to remove. Put ability and opportunity barriers above motivation barriers; they are more robust and cheaper.
5. **Output**: target behaviour, metric, ranked barriers each tagged with the frame and principle (with status), and the recommended strategy (cheat / habit / conscious action). Do not propose patterns yet unless asked.

## GUIDE — design so the behaviour happens

1. **Frame**: target behaviour, who, context (device, frequency, stakes), what "done" looks like, and the constraint that matters most (first use versus repeat, low stakes versus high, cold audience versus warm).
2. **Diagnose** in brief (step 2 of DIAGNOSE, lighter). State assumptions where evidence is missing.
3. **Strategy and levers**: pick the strategy, then 2–5 levers. Name each lever with its principle and status, e.g. `(default, robust)`, `(loss framing, contested as a general law: test)`.
4. **Design the loop or the path**: for repeat behaviour, specify the cue (external first, internal later), the minimum action, the reward (and whether it varies), and the investment that loads the next cue. For one-off behaviour, specify the sequence from trigger to completed action with the default at each decision point.
5. **States and edges**: first use versus repeat, missed day, decline, unsubscribed, low motivation day, high-stakes mistake.
6. **Ethics gate** (`ethics.md`): defaults favour the user; scarcity, urgency and social proof are true; opt-out as easy as opt-in; Black Hat mechanics have a clean exit.
7. **Output**: a short spec with the loop or path, the decision points and defaults, copy for key moments, the test plan, and an ethics verdict. Tag each choice with the principle and status. For marketing, add the segment (behavioural, not demographic), the messenger, and the funnel stage.

## AUDIT — review something that exists

1. **Scope**: which flow, screen, campaign, or sequence. Walk it as a first-time user or buyer, then as a returning one. Say which stage of the lifecycle or funnel you are in.
2. **Inspect the real thing**: the running product or the live campaign, the copy as shipped, the metrics. Not the deck.
3. **Check** against `principles.md`, the relevant patterns file, and `ethics.md`. Pay extra attention to defaults, pre-checked boxes, countdowns, "only X left", cancellation paths, notification frequency, and the unhappy paths (missed day, declined card, unsubscribed).
4. **Report** findings ranked by severity:

```
[B3] <short title> — <where: screen/component/campaign/email:line>
Principle: <name> (<status>)
Problem: <what the user or buyer experiences, concretely>
Fix: <specific change>
Ethics: <pass | caution | violation — which test>
```

Severity: B4 the target action cannot happen, data is lost, or the finding is an ethics violation · B3 major friction or no reason to act · B2 minor · B1 cosmetic. An ethics violation is B4 regardless of its effect on metrics.

Put the strengths that must be kept at the end, in one or two lines. Five real findings beat twenty generic ones. For every B3/B4, add a before → after sketch of the loop, path, or message, in plain text.

## DECIDE — choose between options

1. **Restate** the options and the criteria: target behaviour, audience or segment, frequency, stakes, platform, constraints (time, engineering, brand, regulation).
2. **Name the trade-off** each option makes in terms of principles: fewer choices against hidden functionality (choice overload, contextual, against discoverability); fast action now against burnout later (Black Hat against White Hat); persuasion against reactance; default convenience against user autonomy.
3. **Score** each option against the criteria in a compact table, with reasons.
4. **Recommend one.** State what would change your mind, the cheapest test (five switch interviews, a holdout, an A/B with adequate power), and the persistence you expect (architectural levers hold; campaign levers fade).

## Rules

- Every principle is named with its status. Controversial and practitioner claims are framed as variants to test, never as defaults.
- Ability before motivation. Architectural before campaign. Measure persistence, not only lift.
- Never fabricate scarcity, urgency, or social proof. This is a hard rule, not a preference. Defaults must favour the user; a default that serves only the provider is a B4.
- Research samples are mostly WEIRD; mark hypotheses that need local validation.
- Prefer reversible interventions and cheap tests: a switch interview round, a five-user walk-through, a holdout, an A/B with enough events.
- Accessibility, clarity and usability are prerequisites: if the user cannot use it, no behavioural lever helps. Hand those findings to `interaction-design`.
- Keep principle names in English. Match the user's language in the output.
