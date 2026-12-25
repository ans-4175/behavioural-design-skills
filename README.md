# behavioural-design

> "We just need more motivation." — every team, right before adding a banner nobody reads

An agent skill that answers **"will they do it, and will they do it again?"** for digital products and marketing. Every opinion it gives names the principle behind it *and* whether that principle survived replication.

You give it an onboarding nobody finishes, a paywall nobody picks, an ad with impressions and no clicks, a pipeline that likes the demo and never buys. It tells you what's blocking the behaviour, which lever to pull first, and what would make it manipulation.

## What it's for

- **Digital products:** activation, habit loops, retention, paywalls, notifications, forms, trust
- **Marketing:** ads, campaigns, go-to-market, customer research, segmentation, sales pitches, demand generation
- **Ethics:** dark pattern audits, defaults, subscription flows, AI-generated copy

## Four modes

| Mode | When you're thinking… | You get |
|---|---|---|
| **DIAGNOSE** | "Why isn't X happening?" | A target behaviour with a metric, ranked barriers (COM-B, CREATE, Four Forces, B=MAP), and one strategy |
| **GUIDE** | "Design this so it happens" | A loop or path with defaults, cues, rewards and copy, each choice tagged with the principle and its evidence status, plus an ethics verdict |
| **AUDIT** | "Something feels off" | Findings from **B4** (the action can't happen, or it's a violation) to **B1**, each with principle (status), location, problem, fix and ethics |
| **DECIDE** | "Streak or badge? Three tiers or two?" | Trade-offs in terms of principles, a scored comparison, one recommendation, what would change its mind, the cheapest test |

```
/behavioural-design diagnose: trial users never send a second invoice
/behavioural-design guide: onboarding that gets a first invoice out in 10 minutes
/behavioural-design audit our pricing page (screenshot attached)
/behavioural-design audit: is our cancellation flow a dark pattern?
/behavioural-design decide: loss-framed reminder or progress-framed reminder for lapsed users?
/behavioural-design guide: switch interview guide for our distributor segment
```

## The usual suspects

Fogg (B=MAP) · Hook Model · COM-B · CREATE · Four Forces of Progress · EAST / MINDSPACE · nudge and choice architecture · SDT · Octalysis · Rogers · Cialdini · hyperbolic discounting · fresh start · anchoring · default · social proof · reactance · Mathur's dark patterns

It applies only the 2–5 principles that fit your problem, and it never cites one without its status: **robust**, **contextual**, **controversial**, **failed replication**, or **practitioner**. Loss framing is a variant to test, not a law. "Habits take 21 days" is a myth. The chasm is a hypothesis.

## Where it stops

It does not do usability, layout, states or feedback: that's [`interaction-design`](https://github.com/ans-4175/interaction-design-skills). Peak-End, Zeigarnik and goal-gradient live there and are referenced, not repeated. If the user can't operate the screen, no behavioural lever helps; the skill hands those findings over.

## Install

**Lazy mode: let your agent do it.** Paste this into pi, Claude Code, Codex, or whatever agent you use:

```text
Install the behavioural-design skill from https://github.com/ans-4175/behavioural-design-skills.
Read its README first. Use `npx skills add ans-4175/behavioural-design-skills` if Node is available,
otherwise run the curl one-liner from the README. Don't overwrite any existing skill folder.
Afterwards, confirm where SKILL.md landed and tell me to restart the session and run /behavioural-design.
```

Or from a clone:

```bash
git clone <repo-url> ~/workspaces/behavioural-design
cd ~/workspaces/behavioural-design
./install.sh             # symlink: edit the repo, the agent sees it immediately
./install.sh --copy      # copy, for machines where the repo won't stay
./install.sh --uninstall
```

`install.sh` installs into `~/.agents/skills`, `~/.claude/skills` and `$CLAUDE_CONFIG_DIR/skills` (if set). It never overwrites a folder it didn't create.

**It speaks only when spoken to.** The skill sets `disable-model-invocation: true`, so it stays out of your context until you type `/behavioural-design`. To let your agent call it on its own, delete that line from `SKILL.md`.

## What's inside

```
skills/behavioural-design/
  SKILL.md                    modes, how to pick a principle, finding format, rules
  references/
    principles.md             ~40 principles in five families, each with status, application, misuse
    frameworks.md             six-layer working order; 13 frameworks; which when; how they conflict
    patterns-product.md       lifecycle: activation, engagement, habit, retention, paywalls, notifications, forms, trust
    patterns-marketing.md     ads, campaigns, GTM, customer research, segmentation, pitches, demand gen
    research-methods.md       switch interviews, research biases, behavioural segmentation, test power
    ethics.md                 three tests, Mathur taxonomy, sludge, regulation, AI risk, the gate
    evidence.md               status labels, replication numbers, what failed, how to read a study
    SOURCES.md
```

`SKILL.md` stays small; the agent opens a reference only when the task needs it.

## Credits

Built from a research pass on 24 December 2026 over ~45 papers, reports and practitioner sources (see `SOURCES.md`). Structure follows the `interaction-design` skill. Original work; no code or text reused from other skill repos.

## License

MIT. Use it, fork it, and please don't put a countdown that resets on your pricing page.
