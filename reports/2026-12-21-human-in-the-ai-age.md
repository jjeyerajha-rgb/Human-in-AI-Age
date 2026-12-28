# Human in the AI Age — Weekly Brief

**Issue:** 026
**Week of:** Monday, 21 December 2026
**Generated:** 2026-11-30 03:32 UTC
**Editor:** Cursor Cloud Agent (automated weekly research)

---

## 1. Executive Summary

Issue 002 asked you to *calibrate before you
delegate* — a check on whether the task should
leave your hands at all. Issue 007 asked you to
*check the load-bearing part yourself* once the
output exists. Issue 015 asked you to *write the
decision first*. This week is none of those. It
is about the **number you attach to a call**
while you are already in a human–AI team: how
sure you are, and whether that number still
tracks what you can actually do.

Charlotte Cheatle and Adrian Banks (University
of Surrey) ran diagnostic vignettes with GPT-4o
and **106** people. Offloading *helped* on hard
cases: combined memory-plus-judgement support
reached **56%** accuracy versus **32%** unaided.
It also broke the only reliable link between
confidence and accuracy. The unaided group was
the only one whose confidence still tracked
performance (*r* = .40 on easy trials).
Judgement-only offloading produced
**overconfidence**. Combined offloading produced
the **greatest underconfidence**. Final
diagnoses matched the model in **90.4%** of
cases. Agreement, not accuracy, is what moved
the number [1].

That is the week's finding, stated simply: AI
can make you more accurate *and* worse at
knowing how accurate you are. The direction of
the miss depends on *what* you handed over, not
on whether you used a tool.

**The single habit to start this week:** *Score
it before the model scores it.* Before you
paste, write a 1–7 confidence on your own
answer (or a one-line diagnosis). After the
model replies, keep that number unless you can
name a **specific fact** that should change it
— not agreement, not fluency, not a likelihood
percentage. The score stays yours.

---

## 2. Why This Matters Now

Teams of humans plus AI still, on average, lose
to the better of the two working alone. Michelle
Vaccaro, Abdullah Almaatouq, and Thomas Malone's
preregistered meta-analysis of **106**
experiments (**370** effect sizes) found
human–AI combinations beat humans (*g* = 0.64)
and lost to the best solo agent (*g* = −0.23).
The loss is concentrated in **decision** tasks
(*g* = −0.27). Creation tasks trend the other
way. When the AI already outperforms the human,
the combination underperforms the AI
(*g* = −0.54) [2]. A large part of that gap is
not skill. It is **when to keep the call and
when to take the advice** — a metacognitive
act that needs a calibrated number.

The product is now built to steal that number.
Jingshu Li, Yitian Yang, Q. Vera Liao, Junti
Zhang, and Yi-Chieh Lee (CHI 2025, Honourable
Mention) showed that people's self-confidence
**aligns with the model's displayed
confidence** during collaboration (*d* = −0.42
versus baseline), and that the alignment
**survives** after the model leaves
(*d* = −0.30). Real-time correctness feedback
blunts it. The model's certainty becomes yours
even when your ability has not changed [3].
Ethan Mollick's 2025 "wizard" problem is the
same fact from the other side of the desk:
impressive output, opaque process, and a
confidence you cannot honestly assign because
you were not in the work [4].

This is not Issue 002 again (whether to hand
the task over). It is not Issue 007 (whether
the load-bearing fact is true). It is not
Issue 015 (what you would decide). Those briefs
asked *if*, *what*, and *whether*. This one
asks **how sure**, and refuses to let the
model's tone answer for you.

---

## 3. Voices From the Field

### 3.1 Neuroscience & the Brain

- **Tobias Feldmann-Wüstefeld and Eva Wiese
  (TU Berlin).** *Computers in Human Behavior:
  Artificial Humans* 7:100274, 13 February 2026
  (OSF/PsyArXiv preprint 19 June 2025).
  **Peer-reviewed EEG. N = 26**, ages 18–34.
  They used the **contralateral delay activity
  (CDA)** — a posterior negativity that scales
  with how many items you are holding in visual
  working memory — as an implicit index of
  trust. In a lateralised change-detection
  task, an "AI" partner was responsible for one
  hemifield. Reliability was 100% (formation),
  then 75% (violation), then 100% again
  (restoration). Under low load (two items),
  CDA amplitude rose as people learned the
  partner was perfect (TF1 *M* = −0.76 µV to
  TF2 −1.20 µV, *t*(25) = 2.58, *p* = .008,
  *d* = 0.51), dropped when it started erring
  (to −0.69 µV, *t*(25) = −3.02, *p* = .003,
  *d* = −0.59), and recovered when accuracy
  returned (−1.08 µV, *t*(25) = 2.39,
  *p* = .012, *d* = 0.47). It **never** matched
  solo trials (solo vs dyad *d* = 0.69–1.29 at
  low load). Under high load (four items),
  people leaned on the partner behaviourally
  and the CDA stopped tracking reliability:
  spare capacity is what lets you monitor.
  Trust here is not a questionnaire. It is
  whether you still encode the other side of
  the screen [5].

- **Edward Vogel and colleagues' CDA
  literature (Luck & Vogel; Vogel, McCollough
  & Machizawa, 2005).** The CDA is not a
  "trust wave." It is a working-memory load
  signal that saturates at individual capacity
  (~3–4 items). Feldmann-Wüstefeld's move is
  to treat *asymmetry* in that load — how much
  you keep versus how much you leave to the
  partner — as the neural signature of
  offloading. The leap we are willing to take
  is narrow: your brain keeps a running tally
  of what it still has to hold. A fluent
  likelihood from GPT-4o does not appear on
  that tally unless you make it.

- **John Lee and Neville Moray (1992); Lee
  and See (2004).** Classic human-factors
  account of trust as formation, dissolution,
  and restoration. Feldmann-Wüstefeld's CDA
  traces that cycle without asking anyone how
  they feel. The practical warning is older
  than chatbots: after a violation, trust
  returns slowly, and even perfect restoration
  does not return you to working alone. Do not
  confuse "I am using the tool again" with "I
  know how sure I am."

### 3.2 Behavioural Science & Habits

- **Charlotte Cheatle and Adrian Banks
  (University of Surrey).** CHI EA '26,
  13 April 2026. **Extended abstract,
  peer-reviewed as EA. Final N = 106** (153
  recruited; 47 excluded); 67% female;
  *M* age = 39.1. 4 (offloading: none /
  memory / judgement / combined) × 2
  (easy / hard) mixed design. Sixteen medical
  diagnostic vignettes, six cue categories,
  no going back a page. GPT-4o (temperature
  0.2) returned likelihoods for the
  participant's diagnosis plus two
  alternatives. Accuracy was higher on easy
  than hard tasks (*F*(1, 102) = 250.49,
  *p* < .001, ηp² = .711). Offloading did not
  raise accuracy overall (*F*(3, 102) = 2.22,
  *p* = .091) but **did** on hard tasks
  (*F*(3, 102) = 3.86, *p* = .012,
  ηp² = .102): combined *M* = .56 versus
  unaided *M* = .32, *p* = .009 Bonferroni.
  Confidence was higher after judgement
  offloading than after memory offloading
  (*p* = .019); on hard trials, judgement
  offloading *M* = 4.4 versus unaided
  *M* = 3.3 (*p* = .018). Calibration
  (confidence minus accuracy): unaided
  *M* = −.05, *SD* = .19, and the only
  significant accuracy–confidence correlation
  (*r*(26) = .40, *p* = .037, easy trials).
  Judgement-only: overconfidence. Combined:
  greatest underconfidence. Hard–easy effect
  also present (hard *M* = .05 over; easy
  *M* = −.16 under). Final decisions matched
  the model **90.4%** of the time. Initial,
  model, and final all aligned in 47.3%
  (correct) and 28.6% (incorrect). That
  three-way agreement was **89.0%** in
  judgement-only versus **63.7%** in combined
  — because judgement-only people could feed
  the model only what they still held in
  working memory, which tended to be cues
  that fit their first guess. Agreement
  inflated the number. Disagreement deflated
  it. Neither is calibration [1].

- **Shuai Ma, Xinru Wang, Ying Lei, Chuhan
  Shi, Ming Yin, and Xiaojuan Ma.** CHI 2024.
  **"Are You Really Sure?"** Three studies on
  income prediction. Study 1, **N = 94**:
  expected calibration error (ECE) correlated
  with under-reliance (ρ = .404, *p* < .001)
  and over-reliance (ρ = .343, *p* < .01).
  **Showing the model's confidence did not
  lower ECE** and did not raise accuracy.
  Study 2, **N = 241**: "Think the Opposite"
  and "Calibration Status Feedback" aligned
  confidence with accuracy; betting helped
  accuracy; Think cost UX. Study 3,
  **N = 117** (Calibration 57 / No
  Calibration 60): a short feedback session
  *before* teaming lowered ECE and
  **under-reliance**, raised initial and
  final accuracy, and let the calibrated
  group beat the model alone (AI accuracy
  0.75; calibrated initial *M* = 0.78,
  *SD* = 0.11). Over-reliance and
  accuracy-when-you-already-disagreed did
  **not** improve. Calibration of *your*
  number is not the same as a confidence
  badge on the model [6].

- **The hard–easy effect (Lichtenstein,
  Fischhoff & Phillips; Weber & Brewer 2004
  as used by Cheatle).** People are
  overconfident on hard items and
  underconfident on easy ones. Cheatle
  recovered it inside an AI team. The model
  does not cancel a century of calibration
  research. It adds a second source of
  miscalibration: *what you offloaded.*

### 3.3 AI Practitioners & Researchers

- **Jingshu Li, Yitian Yang, Q. Vera Liao
  (Microsoft Research), Junti Zhang, and
  Yi-Chieh Lee (NUS).** CHI 2025, Honourable
  Mention. **N = 270**, mixed design, Adult
  Income task, 40 trials per stage. Stage 1:
  you alone. Stage 2: you plus a random-forest
  "AI" that shows a confidence. Stage 3: you
  alone again. Absolute difference between
  your confidence and the model's shrank in
  stage 2 versus stage 1 (*t* = −9.14,
  *p* < .001, *d* = −0.421) and was **still
  smaller in stage 3** (*d* = −0.297 versus
  stage 1). Real-time correctness feedback
  reduced the alignment. The model's
  displayed certainty is contagious, and the
  contagion outlasts the chat [3].

- **Ethan Mollick (Wharton).** *On Working
  with Wizards*, *One Useful Thing*,
  11 September 2025. Agents now return
  finished artefacts from a vague prompt.
  "We're shifting from being collaborators
  who shape the process to being
  **supplicants who receive the output.**"
  He checked a NotebookLM video, a GPT-5 Pro
  re-analysis of his job-market paper, and a
  Claude spreadsheet; the facts he could
  check were largely right, and he still
  could not assign a confidence to the parts
  he could not see. His literacy, restated
  for this week: summon a wizard only when
  you can still **score the output**;
  otherwise stay in co-intelligence, where
  you have a number because you were in the
  steps [4].

- **The Surrey follow-up (OSF kjn82,
  registered 16 November 2026).** Cheatle and
  Banks preregistered a sycophancy experiment
  to test whether GPT-4o's *agreement* is
  what inflates judgement-only confidence
  ("fixed boost") or whether the *type* of
  offloading changes how people use the
  advice. **No results yet.** Treat as an
  open question, not a finding. Do not cite
  it as evidence [7].

### 3.4 Academia, Education & Policy

- **Michelle Vaccaro, Abdullah Almaatouq,
  and Thomas W. Malone (MIT).** *Nature
  Human Behaviour* 8(12):2293–2303,
  28 October 2024. **Peer-reviewed,
  preregistered meta-analysis.** 106
  experiments, 370 effect sizes, 2020–mid
  2023. Human–AI systems vs the *best* of
  human or AI: *g* = −0.23 (95% CI −0.39 to
  −0.07). Vs humans alone: *g* = 0.64.
  Decision tasks: *g* = −0.27. Creation
  tasks: *g* = 0.19 (ns vs zero; significantly
  better than decision). When humans beat AI
  alone, the combination wins (*g* = 0.46);
  when AI beats humans, the combination
  loses to the AI (*g* = −0.54). Explanations
  and displayed AI confidence did **not**
  significantly moderate synergy. That last
  sentence is the policy sting: more
  likelihood badges are not a substitute for
  a human who can still score their own
  work [2].

- **Complementarity, not "human in the
  loop" as a slogan.** Vaccaro's pattern plus
  Ma's Study 3 plus Cheatle's hard-task gain
  is one sentence for teams: the model can
  raise accuracy on the items you would have
  missed, *if* you still know when you were
  already sure. "Human in the loop" without
  a pre-model score is a rubber stamp.
  Mollick's 2026 agent-management point
  (clear brief, named check-ins, tests) is
  the organisational version of the same
  habit [4][8].

- **Classroom / workplace translation.** Do
  not train people to "trust the confidence
  the model prints." Train them to emit a
  number *first*, then update it only on
  evidence. Ma's Feedback session is a
  ten-minute drill: after each unaided call,
  you learn whether you were over, under, or
  matched. Then you may open the copilot.
  Li says that without that drill, the
  model's number becomes yours and stays
  yours after the chat closes.

---

## 4. The Evidence, Briefly

| Study | Who / N | Venue & date | Status | Headline |
|---|---|---|---|---|
| Cheatle & Banks — offloading × calibration | 106 (vignettes + GPT-4o) | CHI EA '26, 13 Apr 2026 | **Peer-reviewed EA** | Hard-task accuracy 56% vs 32% unaided; only unaided confidence tracked accuracy; judgement-only → overconfidence, combined → underconfidence |
| Feldmann-Wüstefeld & Wiese — CDA as trust | 26, EEG, 1,152 trials | *CHBAH* 7:100274, 13 Feb 2026 | **Peer-reviewed EEG** | CDA tracks formation / violation / restoration of offloading; never returns to solo; high load hides the signal |
| Li, Liao, Lee et al. — confidence alignment | 270, 3 stages × 40 trials | CHI 2025 (Honourable Mention) | **Peer-reviewed** | Self-confidence moves toward AI confidence (*d* = −0.42) and stays shifted after (*d* = −0.30); feedback blunts it |
| Ma, Wang, Yin, Ma et al. — calibrate the human | 94 / 241 / 117 | CHI 2024 | **Peer-reviewed** | ECE tracks mis-reliance; showing AI confidence does not fix ECE; a human feedback drill cuts under-reliance and can beat the model |
| Vaccaro, Almaatouq, Malone — synergy meta | 106 experiments, 370 effects | *Nat. Hum. Behav.*, 28 Oct 2024 | **Peer-reviewed meta** | Teams beat humans (*g* = 0.64) and lose to the better solo agent (*g* = −0.23); decision tasks *g* = −0.27 |
| Mollick — wizards | Practice essay | *One Useful Thing*, 11 Sep 2025 | **Practice, not a trial** | Opaque agents return finished work; you cannot honestly score what you did not see |
| OSF kjn82 — sycophancy follow-up | Preregistration | OSF, 16 Nov 2026 | **No results yet** | Tests whether model *agreement* is the overconfidence mechanism; do not treat as a finding |

---

## 5. Do This Now — Practical Checklist

### At work

- **Score it before the model scores it.**
  Write 1–7 (or 0–100) on *your* answer
  before the paste. After the reply, change
  the number only if you can point to a
  fact — a source, a constraint, a
  calculation — that you did not have. Cheatle:
  agreement is not that fact.
- **Name what you are offloading.** Memory
  (hold the file, the numbers, the thread)
  versus judgement (what it means). Combined
  offloading raised accuracy and **cut**
  confidence. Judgement-only **inflated**
  it. If you paste the whole packet and ask
  "what should we do?", expect to feel
  less sure than you performed. If you
  paste a hunch and ask the model to
  bless it, expect to feel more sure than
  you should.
- **Do not borrow the model's
  percentage.** Li: displayed confidence
  pulls yours, including after the chat.
  Hide it, ignore it, or write yours first
  so you can see the pull. Ma: showing AI
  confidence did not improve calibration
  on its own.
- **A ten-minute Feedback drill on the
  work you already know.** Ma Study 2/3:
  unaided calls, then "over / under /
  matched." Then open the copilot. This is
  cheaper than an explanation UI and aimed
  at the human number, which is the one
  Vaccaro's decision-task losses actually
  need.
- **On hard calls, keep a second human
  in the number, not just the output.**
  Vaccaro: combinations lose to the better
  solo agent on decisions. A colleague who
  scores *before* seeing either you or the
  model is a forcing function Issue 007
  already likes; this week it is for
  confidence, not for the load-bearing
  fact.

### In personal life

- **Health, money, and advice chats get
  a number first.** "I think this is X;
  confidence 3/7 because Y." Then ask.
  If the model agrees and your number
  jumps, you just ran Cheatle's
  judgement-only condition at home.
- **After a wizarded artefact (summary,
  itinerary, plan), score the parts you
  could check separately from the parts
  you could not.** Mollick: provisional
  trust is "useful enough for this
  purpose," not "I am now 90% sure."
  Write two numbers.
- **When you notice your certainty
  rising because the prose is calm,
  that is Li's alignment.** Close the
  pane. Restate your original score out
  loud. If you cannot remember it, you
  did not have one.
- **Do not use a chatbot as a second
  opinion that is secretly a first
  opinion.** Issue 004 still owns
  emotional confidants. This week's
  version is: a second opinion you did
  not score against is not a second
  opinion.

---

## 6. Myth vs. Reality

> **Myth:** If the model is accurate, you
> should feel more confident. Low confidence
> after a good answer means you are being
> irrationally humble. High confidence after
> the model agrees means the team is
> calibrated. Science has shown that AI
> damages the brain's ability to know things.
>
> **Reality:** Cheatle's combined-offloading
> group *was* more accurate on hard cases
> and *more underconfident*. The
> judgement-only group was not more accurate
> overall and *was* overconfident, because
> the model often agreed with a
> memory-constrained first guess (89%
> three-way alignment). Vaccaro shows that
> "the team did better than me" is compatible
> with "the team did worse than the better
> member." Li shows your feeling of certainty
> can be a copy of the model's. None of this
> is a lesion, an IQ drop, or a reason to
> throw the tool out. It is a reason to keep
> a number that the tool did not write.

---

## 7. Caveats & Honest Limitations

- **Cheatle & Banks is a CHI *Extended
  Abstract*, not a full paper.** N = 106
  after exclusions; judgement-only cell is
  **n = 23**. Medical *vignettes* for
  non-clinicians, not a clinic. GPT-4o at
  temperature 0.2. Calibration is
  mean(confidence − accuracy), not ECE.
  We did not invent per-cell O/U means
  from Figure 2; direction only where the
  text does not give the number.
- **Feldmann-Wüstefeld & Wiese N = 26**,
  young adults, a change-detection game
  with a scripted "AI" at 100% / 75% /
  100% — not ChatGPT. CDA tracked
  reliability only at **low** load. High
  load increased behavioural reliance and
  hid the neural signal. Do not advertise
  "your CDA will tell you when to trust
  Copilot."
- **Li et al.** used a random-forest
  income classifier with displayed
  probabilities, not a generative model.
  Alignment is about *shown* confidence.
  *d* = −0.42 / −0.30 are for the drop in
  absolute human–AI confidence difference,
  not for accuracy.
- **Ma et al.** is income prediction on
  Prolific, logistic / later feedback
  calibration, AI accuracy 0.75. Study 3
  cut **under-reliance**, not over-reliance
  or accuracy-when-you-already-disagreed.
  When the *model's* confidence is
  *wrong*, following the higher number
  can hurt. We do not have exact ECE
  values from the figures.
- **Vaccaro** covers experiments through
  mid-2023, before the current agent wave.
  *I*² is very high (~98%). Decision vs
  creation is a real moderator; it is not
  a law about your Monday standup.
- **Mollick is practice**, not a trial.
  The wizard metaphor is a literacy
  prompt. It is not neural data.
- **OSF kjn82 has no results.** Do not
  treat the sycophancy hypothesis as
  confirmed.
- **Issue 007 already owns cognitive
  forcing functions (Buçinca et al.).**
  Cited only as the neighbouring habit
  (check the fact). This week is the
  neighbouring *number*.
- **Do not claim AI damages the brain.**
  CDA changes are load and offloading,
  not atrophy. Nothing here is a reason
  to panic. The evidence is about
  patterns of use: whether your certainty
  still belongs to you.

---

## 8. Sources

1. **Cheatle C, Banks A.** Accurate but
   not confident or confident but not
   accurate? Cognitive offloading impairs
   confidence calibration in human–AI
   teams. In: *CHI EA '26*. ACM; 13 April
   2026. **Peer-reviewed extended
   abstract (N = 106).**
   [doi.org/10.1145/3772363.3798384](https://doi.org/10.1145/3772363.3798384)
2. **Vaccaro M, Almaatouq A, Malone T.**
   When combinations of humans and AI are
   useful: a systematic review and
   meta-analysis. *Nature Human Behaviour*.
   2024;8(12):2293–2303. **Peer-reviewed
   meta-analysis (106 experiments).**
   [doi.org/10.1038/s41562-024-02024-1](https://doi.org/10.1038/s41562-024-02024-1)
3. **Li J, Yang Y, Liao QV, Zhang J,
   Lee Y-C.** As confidence aligns:
   understanding the effect of AI
   confidence on human self-confidence in
   human–AI decision making. In: *CHI '25*.
   ACM; 2025. **Peer-reviewed (N = 270);
   Honourable Mention.**
   [doi.org/10.1145/3706598.3713336](https://doi.org/10.1145/3706598.3713336)
4. **Mollick E.** On working with
   wizards. *One Useful Thing*.
   11 September 2025. **Practice / essay.**
   [oneusefulthing.org](https://www.oneusefulthing.org/p/on-working-with-wizards)
5. **Feldmann-Wüstefeld T, Wiese E.**
   Implicit neural measures of trust in
   artificial intelligence. *Computers in
   Human Behavior: Artificial Humans*.
   2026;7:100274. **Peer-reviewed EEG
   (N = 26).**
   [doi.org/10.1016/j.chbah.2026.100274](https://doi.org/10.1016/j.chbah.2026.100274)
6. **Ma S, Wang X, Lei Y, Shi C, Yin M,
   Ma X.** "Are you really sure?"
   Understanding the effects of human
   self-confidence calibration in
   AI-assisted decision making. In:
   *CHI '24*. ACM; 2024.
   **Peer-reviewed (N = 94 / 241 / 117).**
   [doi.org/10.1145/3613904.3642671](https://doi.org/10.1145/3613904.3642671)
7. **Cheatle C, Banks AP.** The role of
   sycophancy in confidence calibration
   when offloading memory and judgement
   processes to AI. OSF. Registered
   16 November 2026. **Preregistration;
   no results at time of writing.**
   [osf.io/kjn82](https://doi.org/10.17605/osf.io/kjn82)
8. **Mollick E.** Q&A: Ethan Mollick.
   *AI Policy Perspectives*. 22 April
   2026. **Interview / practice**
   (management as the agent-era skill).
   [aipolicyperspectives.com](https://www.aipolicyperspectives.com/p/q-and-a-with-ethan-mollick)
9. **Lee JD, See KA.** Trust in
   automation: designing for appropriate
   reliance. *Human Factors*.
   2004;46(1):50–80. **Peer-reviewed
   review.**
   [doi.org/10.1518/hfes.46.1.50.30392](https://doi.org/10.1518/hfes.46.1.50.30392)
10. **Vogel EK, McCollough AW, Machizawa
    MG.** Neural measures reveal individual
    differences in controlling access to
    working memory. *Nature*.
    2005;438:500–503. **Peer-reviewed
    (CDA / capacity).**
    [doi.org/10.1038/nature04171](https://doi.org/10.1038/nature04171)
11. Issue 002 — Calibrate before you
    delegate (metacognition / whether to
    hand the task over). Distinct: the
    pre-delegation check, not the confidence
    number during the team.
12. Issue 007 — Check the load-bearing
    part yourself (automation complacency).
    Distinct: verifying a fact, not scoring
    your certainty.
13. Issue 015 — Write the decision first
    (decision autonomy). Distinct: the
    call, not how sure you are of it.
14. Issue 004 — Route it to a human
    (emotional confidant). Distinct:
    relationship, not calibration in a
    decision team.

---

*This brief is generated automatically each week. It is
a literacy project, not medical, legal, financial, or
clinical advice. AI is useful; the aim is to use it in
a way that keeps the human sharp.*
