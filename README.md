# behavioural-design

> "We just need more motivation." — every team, right before adding a banner nobody reads

An agent skill that answers **"will they do it, and will they do it again?"** for digital products and marketing. Every opinion it gives names the principle behind it *and* whether that principle survived replication.

You give it an onboarding nobody finishes, a paywall nobody picks, an ad with impressions and no clicks, a pipeline that likes the demo and never buys. It tells you what's blocking the behaviour, which lever to pull first, and which of the fixes on the table are nudges and which are dark patterns with a style guide.

## Why the evidence labels

Half the famous effects on the pop-psychology shelf did not survive replication. Ego depletion: dead in 23 labs. Loss aversion as a universal law: contested since 2018. "Habits take 21 days": a plastic surgeon's anecdote. A skill that cites these as facts will confidently design the wrong thing, so every principle here carries a status, **robust**, **contextual**, **controversial**, **failed replication**, or **practitioner**, and the contested ones are framed as tests, never as defaults.

Most behavioural-design advice is a 2014 blog post with a logo. This one reads the replication tables.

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
/behavioural-design audit: why does our Reel lose 60% of viewers between seconds 3 and 6?
/behavioural-design guide: a 10-slide carousel that earns saves, not just likes
/behavioural-design guide: switch interview guide for our distributor segment
```

A finding looks like this:

```
[B3] No reason to act now — pricing page, below the fold
Principle: hyperbolic discounting (robust); timing (EAST)
Problem: the trial promises value "over time" and asks for a decision today; the cost is now, the benefit is discounted to nothing
Fix: show the first-week outcome on the page; start the paid clock on first use, not on sign-up
Ethics: pass, provided the first-week outcome is real
```

## The usual suspects

Fogg (B=MAP) · Hook Model · COM-B · CREATE · Four Forces of Progress · EAST / MINDSPACE · nudge and choice architecture · SDT · Octalysis · Rogers · Cialdini · hyperbolic discounting · fresh start · anchoring · default · social proof · reactance · persuasion knowledge · narrative transportation · Mathur's dark patterns

Reciting all forty would be a lecture. It applies the 2–5 that fit your problem, in a fixed order of preference: **ability before motivation** (make it easier before you make it more attractive), **architectural before campaign** (defaults and integrations persist; messages fade), **fit the behaviour the platform counts** (finish, send, save, dwell, not "engagement"), and **never fabricate scarcity, urgency or social proof** (a hard rule, not a preference).

## Where it stops

It does not do usability, layout, states or feedback: that's [`interaction-design`](https://github.com/ans-4175/interaction-design-skills). Peak-End, Zeigarnik and goal-gradient live there and are referenced, not repeated. If the user can't find the button, no behavioural lever helps; the skill hands those findings over, and so should you.

## Install

**Lazy mode: let your agent do it.** Paste this into pi, Claude Code, Codex, or whatever agent you use:

```text
Install the behavioural-design skill from https://github.com/ans-4175/behavioural-design-skills.
Read its README first. Use `npx skills add ans-4175/behavioural-design-skills` if Node is available,
otherwise run the curl one-liner from the README. Don't overwrite any existing skill folder.
Afterwards, confirm where SKILL.md landed and tell me to restart the session and run /behavioural-design.
```

Or pick your speed:

**One command, via [skills.sh](https://skills.sh)** (needs Node)
```bash
npx skills add ans-4175/behavioural-design-skills
```

**One command, no Node, no clone**
```bash
curl -fsSL https://raw.githubusercontent.com/ans-4175/behavioural-design-skills/main/install.sh | bash
# changed your mind:
curl -fsSL https://raw.githubusercontent.com/ans-4175/behavioural-design-skills/main/install.sh | bash -s -- --uninstall
```

**Clone it if you plan to tinker**
```bash
git clone https://github.com/ans-4175/behavioural-design-skills ~/workspaces/behavioural-design
cd ~/workspaces/behavioural-design
./install.sh             # symlink: edit the repo, the agent sees it immediately
./install.sh --copy      # copy, for machines where the repo won't stay
./install.sh --uninstall # remove what it installed
```

`install.sh` installs into `~/.agents/skills`, `~/.claude/skills` and `$CLAUDE_CONFIG_DIR/skills` (if set). It never overwrites a folder it didn't create. Re-run the curl line to update.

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
    formats-social.md          Reels/TikTok/Shorts, carousels, static posts: retention curves, hook typology, persuasion knowledge, creators, platform signals, fatigue
    research-methods.md       switch interviews, research biases, behavioural segmentation, test power
    ethics.md                 three tests, Mathur taxonomy, sludge, regulation, AI risk, the gate
    evidence.md               status labels, replication numbers, what failed, how to read a study
    SOURCES.md
```

`SKILL.md` stays small (about 1,600 words); the agent opens a reference only when the task needs it.

## Credits

Built from a research pass on 24 December 2026 over ~45 papers, reports and practitioner sources (see `SOURCES.md`). Structure follows the `interaction-design` skill. Original work; no code or text reused from other skill repos.

## License

MIT. Use it, fork it, and please don't put a countdown that resets on your pricing page.
