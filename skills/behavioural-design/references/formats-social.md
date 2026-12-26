# Social formats: short-form video, carousels, static posts

The format layer between principle and pattern. Principles say *why* (curiosity gap, variable reward, social proof); this file says *how* the why shows up in Reels, TikTok, carousels and feed posts, *what to measure* for each, and *what the platform counts*. Measure with `adsctl-meta-analyst` (Meta video); produce with `meta-ads` and `adsctl`; pull concept patterns from `ad-creative-patterns` where your wiki has it.

Status labels as everywhere in this skill: robust, contextual, controversial, failed replication, practitioner, plus **platform** for first-party statements by an interested party (Mosseri, Meta Analytics, published X code), which are facts about the platform, not independent research.

## The layer, and the one rule

```
principle   curiosity gap · variable reward · social proof · persuasion knowledge
   ↓
mechanism   0–3 s stop the scroll · 3–6 s second reason to stay · 3–8 s promise or open loop
            8 s–CTA deliver · a new element every 2–3 s · every slide stands alone
   ↓
metric      hook rate (3 s views ÷ impressions) · hold rate (ThruPlay ÷ 3 s) · completion
            swipe · send · save · dwell · "not interested"
   ↓
signal      IG: watch time, likes, sends · TikTok: finished · X: copy-link, reply
```

**Never judge a hook by CTR.** Hook rate diagnoses the first three seconds, hold rate the body, outbound CTR the offer and the landing page. Three different problems, three different fixes. `adsctl-meta-analyst` already separates them for Meta video; do the same by hand for carousels and static posts.

## Short-form video (Reels, TikTok, Shorts)

### Retention, in numbers (practitioner, large samples)

- **Hook rate**: 25.4% average across 88,329 Meta video ads (Zebracat 2026). Practitioner ranges: Meta feed 25–40%, Reels 30–45%, TikTok 30–50%, YouTube pre-roll 15–30%; B2B/SaaS 10–20%; top quartile of Meta ads above 35%. Orientation, not targets.
- **Completion**: Facebook/Instagram video ads 6.9%, half the audience gone before second 1 (autoplay counts every scroller as a viewer); ads under 15 s 27.2%, half gone by second 7; short organic social 61.3% because a 24-second video ends before people decide to leave (Focus Digital 2027, 216k plays plus Google quartile data). Each doubling of length costs about 4.7 points of completion.
- **The cliff is between 3 and 6 seconds.** Viewers who passed the hook are still deciding. Without a second reason by second 6 (a new visual, a specific promise, an open question) the scroll resumes.
- **Faces and whose story.** A talking head holds 2.4× longer than b-roll with voiceover; customer testimonials complete at 42% versus founder/brand stories at 17%; brand stories lose a third of viewers in the first tenth because of slow, logo-heavy openings (Focus Digital). Meta: a human face +25% CTR on Reels (platform).
- **Dead seconds**: every 2–3 seconds something new must arrive (visual, caption, claim). Not hyperactive cuts; no empty seconds.

### Four curve shapes, four diagnoses

| Shape (p25→p100 of hooked viewers) | Meaning | Fix |
|---|---|---|
| Cliff after 3 s (25% hold below 40%) | Hook worked; the next moment gave no reason to stay | Strengthen the second hook at 3–6 s |
| Gradual linear decline | Normal for 30–60 s | Fix the weakest section, usually just before the CTA |
| Flat, then a drop at the CTA | Engaging; the CTA jars or disconnects | Smooth the transition or move the CTA earlier |
| Flat and high to the end | Creative–audience fit | Scale before testing new concepts |

### Structure

1. Frame 0: motion or a face, plus a text overlay of five words or fewer that states the premise (sound-off).
2. 0–3 s: one hook, specific about the payoff, no logo.
3. 3–8 s: the second reason to stay (promise, new visual, a question the video will answer).
4. 8 s–CTA: deliver what the hook promised; a new element every 2–3 s.
5. CTA before the end; smooth transition into it.
6. Length: 15–30 s for Reels and Stories (practitioner); longer only with real depth.
7. Test concepts (hook, emotion, format), not colour variants.

### Hook typology, with status

| Hook | Mechanism | Status | Note |
|---|---|---|---|
| Direct call-out ("If you run Meta ads and…") | attentional bias to self-relevance | practitioner strong; mechanism robust | attracts the right viewers, repels the wrong ones |
| Motion or pattern interrupt in frame 0 | attention captured by sudden onset | robust (attention basics) | in UGC feeds, polish reads as an ad (below) |
| Specific payoff ("why your hook rate is under 20%") | concreteness; maps the right audience | contextual (curvilinear) | beats the generic "are you making these mistakes?" |
| Open loop / cliffhanger | curiosity gap (Loewenstein 1994) | contextual, curvilinear | too vague backfires; overused, the pattern is recognised and skipped |
| Question | curiosity plus self-reference | mixed (3 negative, 2 positive, 4 null across 9 experiments) | not a default |
| Specific number / contradiction | concreteness plus violated expectation | practitioner | the "hooks explain 73% of engagement" claim has no primary source |
| Face with legible emotion in frame 0 | face attention, liking | platform plus practitioner strong | B2B: a spokesperson with a specific claim beats a product shot |

**The curiosity gap is curvilinear, not a rule.** Aubin Le Quéré and Matias (2025, Scientific Reports, registered report) meta-analysed 8,977 headline experiments from the Upworthy archive (27,616 tests). When the baseline headline is too vague, more concreteness raises click-through; when headlines are already too concrete, more concreteness lowers it. This reconciles nine earlier experiments that disagreed. Consistent with Kang et al. (2009): curiosity peaks when confidence about the answer is middling (0.45–0.55). Facebook also cut clickbait reach from 2014 to 2017. Teach "the right amount of information", never "always open a loop".

### Persuasion knowledge: why looking like an ad gets you skipped

- Friestad and Wright (1994): consumers learn marketers' tactics and cope. Eisend and Tarrahi (2022), meta-analysis of 173 samples: persuasion knowledge consistently attenuates advertising effectiveness, with contextual moderators. Status: robust as a model.
- Van Reijmersdal et al. (2016): three resistance routes to disclosure, counterarguing (cognitive), irritation (affective), lower purchase intent (behavioural), fully mediating the effect on brand attitude. Boerman et al. (2012): disclosure activates persuasion knowledge; longer disclosures more so. Beckert et al. (2021) "disclosure paradox": affective routes can override expected resistance.
- Hübner, Henseler and Thalmann (2026, systematic review of 30 studies): social-feed browsing is relational, entertaining and habitual; recognition and persuasion knowledge may operate differently from editorial contexts; parasocial bonds with influencers obscure commercial intent. Hypothesis (Whiddon et al. 2026, no data yet): routinised "#ad" norms plus parasocial familiarity reduce cognitive resistance on short-form.

**Two forces pull in opposite directions.** Disclosure lowers effect and is required (law, ethics, platform rules). Unnecessary *ad tells* lower effect for no reason. Remove the tells, keep the disclosure.

Ad tells: logo or brand before value; music intro; generic b-roll; "we" narration; promo text in frame 0; the same cliffhanger shape in every ad.

Platform and practitioner evidence for native style: Meta, lower production value drove higher ad recall; TikTok/Neuro-Insight (n=57, platform-commissioned) TopView +40% detail memory versus TV, in-feed +23%; "Don't make ads, make TikToks"; Spark Ads amplify organic winners.

### Narrative transportation, and whose story

Green and Brock (2000): transportation is focused imagination in a story; transported readers counterargue less. Van Laer et al. (2014), meta-analysis of two decades: medium persuasive effects on beliefs, attitudes and intentions; a substantial negative correlation between counterarguing and transportation. Ratcliff and Sun (2020): narratives elicit less counterarguing than non-narrative text. Shen (2010), Sukalla et al. (2017): transportation and identification reduce reactance.

**Whose story wins:** the customer's (42% completion) over the brand's (17%). Viewers identify with someone like them, not with the brand. Creator story structure: problem, struggle, discovery, result, told by the user. Ethics: Krause and Rucker (2020) found stories raise persuasion most when facts are weak; do not use story to carry weak claims.

### Parasocial relationships and creator ads

Horton and Wohl (1956). Lou and Kim (2019, n=500 US adolescents): entertainment value, expertise, trustworthiness, attractiveness and similarity build parasocial relationships, which predict purchase intent; 70% of teenage YouTube users treat influencers as peers. Buvár et al. (2026, field experiment, n=304, fitness micro-influencer): self-disclosure strengthens the parasocial buffer against influencer–brand incongruence; without self-disclosure the interaction disappears. Incongruence hurts through credibility (Schouten et al. 2020); self-disclosure that reads as manipulative hurts credibility (AlRabiah et al. 2022). Platform: creator partnership ads −19% CPA (Meta); Spark Ads (TikTok).

Use: choose congruent creators; let them tell it their way; boost organic posts that already resonated.

### Sound-off, captions, safe zones (practitioner)

Sharethrough/Digiday (2021): 63% keep their phone on mute; 75% say they often watch video muted (85% of millennials, 64% of Gen X); an experiment with 750 people found captions raised ad comprehension by 56%, to parity with editorial content. Verizon (2019): 69% watch in public with sound off. TikTok differs: sound-on culture, music as the hero (platform). Design for both: legible without sound (captions, text overlay in frame 0), rewarding with sound (trending audio, voiceover). Keep text and CTAs outside the platform's UI zones.

### "TikTok brain" is not a design basis

Head (2025, narrative review of 14 studies): heavy use associates with shorter self-reported attention, lower GPA and procrastination, mostly correlational and self-report; addicted users perform worse on Stroop (n=44). Sutrisno (2025, thesis, N=110, Attention Network Task, 10 minutes of TikTok versus a puzzle): no significant differences on any network. Wilmer et al. (2017): perceived attention decline does not track objective performance. The "8-second attention span" has no source.

Design for the context (autoplay, sound-off, voluntary scroll, unpredictable feed), not for a cognitive deficit. Ethics: the feed is already a variable-reward habit machine; apply the user-control test in `ethics.md` before adding to it.

### Creative fatigue, in numbers

Analytics at Meta (2023): fatigue lives at the **creative** level, not the ad (several ads with the same visuals are experienced as one); a mean of 4.2 prior exposures per impression; 19% of impressions seen more than five times; the likelihood of click or conversion falls roughly as (N+1)^−0.43, about −45% after four repeat exposures; **no wear-in for direct-response objectives** (monotonic decline; brand objectives may differ); across ~26,000 experimental cases, adding a new creative to fatigued ad sets lifted conversion rate by 8% on average, dose-dependent. ARF (2025): true wear-out is rarer than assumed and occurs with heavy short-term frequency or poor creative. Classic mechanism: two-factor (Berlyne 1970), novelty then habituation.

Use: ad-level frequency is not a fatigue metric (Meta says so); judge at the creative level; rotate hook types (direct claim, problem statement, open loop) to prevent pattern recognition; diversification is the structural answer.

### Platform signals (platform, first-party)

| Platform | Named signals | Behaviour to trigger |
|---|---|---|
| Instagram (Mosseri, Jan 2025) | watch time, likes, sends; sends matter more for non-followers, likes for followers; Explore: likes, saves, shares; Reels: watched to the end, reshares; Feed: predicted "several seconds" (dwell) | finish, send, save, dwell |
| TikTok (2020 newsroom; Help Center) | user interactions; watched in full versus skipped; follower count not a direct factor (2020); rewatches count as views | finish, rewatch, share |
| X (published code, 2026) | copy-link 20, reply 5, quote 5, DM share 5, follow 4, like 0.708; report −234, mute −58.8, not interested −53.07, block −31.2 | link shares, replies; avoid "not interested" |
| YouTube | watch time weighted by whether viewers say they were glad they watched | watch without regret |
| LinkedIn | dwell time plus likes, comments, reshares; down-weights engagement bait | stop, do not scroll past |

Three readings. Likes are the cheapest signal everywhere. Sends are reciprocity and identity ("this made me think of you"); saves are future utility; watching to the end is open loops plus no dead seconds plus the right length; dwell is carousel depth. Misleading hooks win a click and lose the viewer, and negative feedback is expensive wherever it is published. For paid ads these signals shape delivery quality and cost rather than organic rank; Meta uses the 3-second view rate as a creative-quality diagnostic.

**Principle: fit the behaviour the platform counts.** Decide which counted behaviour the creative is for (finish, send, save, reply, dwell) before writing it, then measure that behaviour.

## Carousels (Instagram; the same logic for TikTok photo carousels)

### Numbers (practitioner, large samples)

- Socialinsider 2026 (67.5M posts, 579k brand accounts): carousel engagement 0.55% versus Reels 0.52% and images 0.37% (2025; overall engagement −24% YoY); carousels earn the most saves and views at every account size because of **double exposure** (reshown later with a different slide); Reels earn the most comments; images −17% YoY. Second report (21.3M posts): median comments Reels 33 / carousels 25 / images 20; saves 35 / 37 / 10; shares 5 / 3 / 1.
- Eden 2026 (655,385 carousels, 12,159 creators; "breakout" = at least 2× the author's median): breakout rises almost monotonically from 23.4% at 3 slides to about 32% at 14–20 slides; the median 18–20-slide deck runs 13–15% above its author's baseline; only 16.7% of carousels use 11+ slides. **But** within the same account (3,828 creators who posted at least five of each) carousels break out 28.1% and single photos 27.6%: the format switch alone is worth about half a point. Carousels earn 1.8 comments per 100 likes versus 1.2 for photos (+50%); Reels 2.7. Captions of 400+ characters +3 points; hashtags a 2.6-point spread (65% use none); posting hour about 3 points; cadence of 3+ carousels a week 30.1% versus 23% for less than monthly.
- **A myth to retire:** "64% finish an 8-slide carousel, 24% finish a 20-slide one, lose 3–5% per slide past 10" circulates widely and cannot be traced to any primary source. No platform or vendor publishes a per-slide drop-off curve.

### Mechanisms

| Mechanism | Principle (status) | In the carousel |
|---|---|---|
| "1/10" indicator and slides already passed | endowed progress, goal-gradient (robust) | the deck reads as progress already begun |
| an unfinished deck | Zeigarnik (moderate) | each slide is a step; people finish what they started |
| one idea per slide | chunking (robust) | one claim plus one proof or visual |
| slide 1 does not resolve | curiosity gap (contextual, curvilinear) | problem plus promise, not the answer; not too vague |
| the swipe | investment (Hook), small commitment | every swipe raises involvement and counts as engagement |
| save | future utility, mental accounting | checklists, steps, benchmarks, "save for later" |
| comment | identity, opinion | carousels are conversation engines; ask for a view |
| resurfacing from a random slide | platform signal | every slide stands alone: title plus context |

### Patterns

- Slide 1 is a self-contained hook (it may be shown second): problem plus specific promise, legible at thumbnail size.
- One idea per slide; slides 2 to N carry the content; the last slide carries the CTA and, for utility content, "save for later".
- Depth: 10+ slides when there is real depth (Eden); 4–6 for one insight. Never padding.
- Caption of 400+ characters: context, the story behind the deck, a question worth answering.
- Fits: step-by-step education, benchmarks, before/after, "mistakes 1–7", case studies.
- Metrics: saves, sends/shares, comments per reach, dwell (proxy: second exposure), not likes.

## Static posts (Instagram feed, TikTok photo)

Numbers: single images 0.37% engagement (2025), −17% YoY, falling volume (Socialinsider); within the same account a photo performs like a carousel on likes (Eden). Static loses to interactive formats on almost every metric but still earns its place for announcements, brand moments and warm retargeting.

- **Processing fluency** (robust): one focal point, enough contrast, little text, legible at a glance.
- **Visual complexity** (Pieters, Wedel and Batra 2010, eye-tracking; moderate, lab): feature complexity (density, clutter) lowers attention; design complexity (distinctive irregular forms) raises it. Too busy loses; too plain also.
- **Self-reference in the text** (attentional bias; practitioner strong): "If you're a [segment]…" holds the first glance.
- **Ad tells** (persuasion knowledge): stock-looking stock, a big centred logo, "Sale!" with no reason. A static that reads like an organic post (meme-native, tip, customer quote) does better in feed.
- **Mere exposure and fatigue**: one frame is one creative; it fatigues faster, so rotate concepts, not colours.
- In Reels and TikTok a static competes with motion: a slow zoom or parallax on a 3–5 second loop gives a static image a frame-0 hook without losing fluency.

## Ethics for formats

- Disclosure is required and must be clear (FTC; Indonesia's Law 8/1999 and Regulation 80/2019; platform rules). Persuasion knowledge costs some effect; that is the price of honesty.
- Open loops must be honoured. A hook that promises X and delivers Y triggers "not interested" (heavily weighted on X, flagged on TikTok) and teaches viewers to skip you.
- Native is not disguise. Lo-fi and creator style remove unnecessary ad tells; they do not hide paid status.
- Stories are not a blanket for weak facts (Krause and Rucker 2020).
- AI-generated creators and synthetic faces need their own disclosure; never fake a parasocial bond.
- Teens are the population in most parasocial and attention studies (Lou and Kim 2019; Head 2025); do not target vulnerability; Regulation 80/2019 applies.
- Run the user-control test in `ethics.md` on anything that adds to the feed's habit load.

## Hand-offs

- Retention curve numbers on Meta video: `adsctl-meta-analyst` (thumbstop, hold, p25→p100, social proof velocity, placement). This file explains the shapes; that skill measures them.
- Launch and iterate: `meta-ads`, `adsctl`.
- Concept patterns (number-led, before/after, social proof, text-only typography): the `ad-creative-patterns` concept where your wiki has it; `patterns-marketing.md` here for the ads section proper.
