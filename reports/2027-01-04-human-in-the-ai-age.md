# Human in the AI Age — Weekly Brief

**Issue:** 028
**Week of:** Monday, 4 January 2027
**Generated:** 2026-12-14 03:31 UTC
**Editor:** Cursor Cloud Agent (automated weekly research)

---

## 1. Executive Summary

Issue 006 asked you to *generate before you
store* — encoding by producing the content.
Issue 017 asked you to *write until you surprise
yourself* — origination on the page. Issue 024
asked you to *retrieve it cold* — testing, not
rereading. This week is none of those. It is
about the **explanation you give yourself**:
why this works, why that failed, how these two
pages fit. Copilots industrialise the other
kind of explanation — fluent, complete, and
someone else's.

Michelene Chi's group showed the gap decades
ago. While studying worked mechanics examples,
"good" students produced **15.3** physics
self-explanations per example; "poor" students
produced **2.8**. The count of those
explanations predicted later isomorphic
problem-solving (*r* = .81) [1]. Prompting
eighth-graders to explain each sentence of a
circulatory-system passage raised learning
gains from **22% to 32%** versus rereading
[2]. A 2018 meta-analysis of **69** effects
(**N = 5,917**) put the prompted
self-explanation advantage at *g* = .55 [3].

The 2026 evidence is more precise, and less
flattering to the slogan "just explain first."
Caiyan Liu, Tao Xin and Zhihui Cai
(*IJETHE*, two experiments) found that
self-explanation of four science texts **only
beat reading when a GPT-4.1 tutor then
critiqued the explanation** (comprehension
**11.4 vs 9.2 vs 8.6**; ηₚ² = 0.195).
Self-explanation alone did not. Feedback
flipped overconfidence into a modest
underestimate; it did not improve absolute
calibration. Scaffolded error-prompts later
raised explanation *quality* (ηₚ² = 0.456)
and monitoring accuracy, without moving the
comprehension score [4]. Lepennetier and
colleagues (AMCIS 2026, **N = 84**, Copilot
GPT-5) found that asking students to dump
"everything you already know" *before* the
chat **hurt transfer** relative to PDF or
GenAI-only (*d* = 0.91 and 0.69), especially
for low-familiarity learners (*d*s ≥ 1.27)
[5].

**The single habit to start this week:**
*Explain yours, then ask.* After you have
something to explain — a page you just read,
a draft, a number, a bug — write why it
works (or why you were wrong) in your own
words. Then paste that explanation and ask
the model to find the holes. Do not start a
new topic by warming up Copilot with what
you already know. Empty prior knowledge plus
a fluent tutor is not Chi's effect. It is
the AMCIS one.

---

## 2. Why This Matters Now

The default copilot turn is an *instructional
explanation*: the model tells you how it
works. Hausmann and VanLehn called the
tempting confusion the **coverage
hypothesis** — that extra content, from
anyone, is what helps. The self-explanation
literature mostly rejects it. You need the
inferences *you* generate to fill *your*
gaps, not a second lecture [3][6]. Fluent
model prose is a superb cue that you
understand. Rozenblit and Keil's illusion of
explanatory depth is the behavioural twin:
people's 7-point "I understand this device"
rating dropped as soon as they had to write
a step-by-step causal account (Study 2:
**3.89 → 3.10** from T1 to T2; independent
raters scored the explanations even lower,
at **2.72**) [7]. A chatbot that hands you
the expert paragraph skips the drop. You
keep the 3.89.

Workplace copilots now volunteer that
paragraph as a feature. Employees in a
multinational Copilot study said they used
it to "explain things in detail" and
"create examples so that I better
understand a new topic" [8]. That is a
reasonable instinct. It is also the
condition Liu's reading-only and
Lepennetier's GenAI-only arms already
test: receiving an explanation is not the
same as generating one, and generating one
*before you have material* can make the
later chat worse.

This is not Issue 006 again (whether you
encoded a memory). It is not Issue 016
(whether you read the page instead of the
summary). It is not Issue 014 (hint versus
answer for a child). It is not Issue 026
(the number you attach to a call). Those
briefs asked *whether you generated*,
*whether you read*, *whether you struggled*,
and *how sure you were*. This week asks
**whether the causal model in your head is
yours**, and whether the model's job is to
stress-test it.

---

## 3. Voices From the Field

### 3.1 Neuroscience & the Brain

Self-explanation is not a personality
trait. It is a control-plus-coherence
routine. Moss, Schunn, Schneider, McNamara
and VanLehn scanned undergraduates
rereading, paraphrasing, or self-explaining
matched biology texts after iSTART
training (**22** recruited for fMRI, one
excluded for motion, plus **14** behavioural
participants). Self-explanation produced
larger learning gains than paraphrasing or
rereading (gain **.51 vs .42 vs .41**;
both *d* ≈ 0.4). Paraphrase and
self-explanation both recruited a
domain-general control network versus
reread; the self-explain versus paraphrase
contrast left control areas and lit
bilateral prefrontal cortex, posterior
cingulate, precuneus, and angular gyrus.
Learning success during self-explanation
parametrically tracked **anterior
prefrontal cortex (aPFC)** — the authors'
candidate for coordinating "what the text
just said" with "what I already thought"
[9].

A 2026 *NeuroImage* fNIRS study (Zheng,
Tian, Rao, Tan, Li and Zhang; **N = 60**)
compared explaining *to yourself* with
explaining *to another person* after the
same instructional video. Self-explanation
won immediate associative retention
(median **5 vs 4**; Cliff's δ = 0.293).
During the explanation phase it recruited
frontopolar cortex (**BA10**, *t*(29) =
4.31) and bilateral DLPFC. Explaining to
others produced *larger* oxygenated-haemoglobin
increases in left DLPFC, Broca, and
right-hemisphere language homologues —
and worse memory. More cortical "effort"
was not more learning. The social
performance of explaining can steal the
inference [10].

None of this is an MRI of ChatGPT. It is
a reason to keep the generative step
inside your own control network before
you outsource the lecture.

### 3.2 Behavioural Science & Habits

Chi, Bassok, Lewis, Reimann and Glaser
(1989) listened to ten students study
Newton's laws. The good students' extra
talk was not paraphrase. They refined
conditions of actions, inferred
consequences, and tied steps to principles.
They also monitored misunderstanding more
accurately. The poor students generated
fewer explanations, misjudged their
understanding, and leaned on the example
at test [1]. Chi, de Leeuw, Chiu and
Lavancher (1994) then *prompted* the
behaviour in eighth-graders (**14**
prompted, **10** reread). No extensive
training. Explain what each sentence
means. The prompted group gained **32%**
versus **22%**. High explainers all
reached the correct circulatory-system
mental model; many unprompted students
and low explainers did not [2].

Rozenblit and Keil (2002) showed why the
habit feels unpleasant, which is why
people skip it. Across Yale graduates,
undergraduates, and a regional sample,
ratings of "how well I understand this
device" fell as soon as people had to
produce a causal explanation, then fell
again after a diagnostic question. The
drop was specific to explanatory
knowledge: facts, procedures, and
narratives did not produce the same
illusion [7]. A copilot that fills the
causal chain on demand lets you keep the
illusion. The uncomfortable minute of
"I cannot actually say why" is the
signal.

Bisra, Liu, Nesbit, Salimi and Winne
(2018) put a number on the prompt:
random-effects *g* = .55 (95% CI .45–.65)
across 69 effects. Open-ended, more
general prompts (*g* = .68) beat highly
specific ones (*g* = .51);
conceptualisation prompts were especially
strong (*g* = .87). Self-explanation
usually takes longer; many studies do
not equate time, so part of the
advantage is minutes [3]. The durable
instruction is still: generate the
causal link yourself, preferably after
you have something to link.

### 3.3 AI Practitioners & Researchers

Ethan Mollick's tutor guidance is the
practitioner version of Chi: a good
tutor "asks students to explain the
concept in their own words because being
able to explain something yourself is a
mark of understanding." The default
model wants to give the answer. You have
to ask it not to [11][12]. In *Against
"Brain Damage"* he is explicit that
*how* you use the tool, not whether you
use it, is the variable — tutor, don't
outsource the homework [13]. *Choosing
to Stay Human* adds the workplace
default: frictionless complete answers
are being trained into the product, the
employer, and "AI literacy." Keep
deciding what you will still generate
[14].

Liu, Xin and Cai (2026) built the
tutor properly. Study 1 (**N = 119**,
Chinese university students, GPT-4.1
"BotSelfexplanation"): after reading
paired science texts, write an
integrated self-explanation (≥60
characters, own words). One arm then
got personalised feedback on logical
gaps. Comprehension: SE+feedback
**11.4**, SE-only **9.2**, read-only
**8.6**. SE-only ≈ read-only. Germane
load was higher for SE+feedback than
control (**40.6 vs 35.2**), not versus
SE-only. Monitoring *bias* flipped
from overestimate (SE **+0.9**, control
**+1.4**) to underestimate
(SE+feedback **−1.4**); absolute
accuracy did not differ. Time on task
was not equated (**32 vs 27 vs 10**
minutes) and was treated as part of
the treatment [4].

Study 2 (**N = 113**): everyone
self-explained their errors after
practice questions. Scaffolded
two-step prompts (where did I go
wrong → what is the correct mechanism)
beat a generic prompt, which beat no
prompt, on explanation quality
(**1.87 vs 1.40 vs 1.10** statements
per error). Scaffolded prompts also
beat no-prompt on absolute monitoring
accuracy (**2.2 vs 3.6** discrepancy).
Comprehension did not move. Quality of
the explanation did not mediate
comprehension. The honest reading:
prompts change what you write and how
you judge yourself; they do not
automatically buy the test [4].

Lepennetier, Fleury, Lepont, Hamdani
and Meyrueis (AMCIS 2026) is the
counter-result the slogan needs.
Engineering and CS students (**N = 84**,
28 per cell, preregistered, Copilot
GPT-5, French, wind-turbine science)
learned from an 18-page PDF, from
open GenAI dialogue, or from a written
"explain everything you already know"
task *then* GenAI. Illusion-of-knowledge
effects were weak. PDF beat both GenAI
arms on memorisation (*d* = 0.84). On
transfer, PDF and GenAI-only both beat
GenAI+pre-explanation (*d* = 0.91 and
0.69). The damage sat in the
low-familiarity (CS) students
(*d*s ≥ 1.27). Their SeT was not Chi's
"explain this sentence." It was a
prior-knowledge dump before study
[5].

Sookhai's Carleton thesis (2026,
**N = 94** novices, ChatGPT Python)
crossed self-explanation training with
in-task prompts and found **no**
gain-score effect of either. People
learned; the extra SE layer did not
add it [15]. Self-explanation is not
a sticker you put on a chatbot.

### 3.4 Academia, Education & Policy

Fiorella and Mayer's generative
learning programme (select, organise,
integrate) is the theoretical home:
learning happens when the learner
constructs, not when the page is
complete [6]. Zimmerman's SRL cycle
is Liu's frame: feedback belongs
*after* the performance, prompts
belong when the learner is reflecting
on an error — not as a cold open [4].

The policy translation is modest
because the samples are classrooms,
not Article 14 high-risk systems.
The practical one is not. If an
organisation's "AI literacy" module
is "ask Copilot to explain the
topic," it is training the coverage
hypothesis. A better module is:
read or try, write why, then ask
the model to attack the why. For
novices on unfamiliar material,
give them a worked example or a
page *before* the explanation
prompt. Lepennetier: do not ask
people to explain a mechanism they
have not yet met.

---

## 4. The Evidence, Briefly

<table fit-page-width="true" header-row="true">
<tr>
<th>Study</th>
<th>Who / N</th>
<th>Venue & date</th>
<th>Status</th>
<th>Headline</th>
</tr>
<tr>
<td>Chi, Bassok, Lewis, Reimann, Glaser</td>
<td>10 students studying mechanics examples</td>
<td><i>Cognitive Science</i>, 1989</td>
<td>Peer-reviewed</td>
<td>Good students: 15.3 physics explanations/example vs 2.8; <i>r</i> = .81 with later isomorphic problems</td>
</tr>
<tr>
<td>Chi, de Leeuw, Chiu, Lavancher</td>
<td>14 prompted vs 10 reread; 8th grade</td>
<td><i>Cognitive Science</i>, 1994</td>
<td>Peer-reviewed</td>
<td>Prompted gain 32% vs 22% reread; high explainers reached the correct circulatory model</td>
</tr>
<tr>
<td>Bisra, Liu, Nesbit, Salimi, Winne</td>
<td>69 effects / 5,917 learners</td>
<td><i>Educational Psychology Review</i>, 2018</td>
<td>Peer-reviewed meta-analysis</td>
<td>Prompted self-explanation <i>g</i> = .55 (95% CI .45–.65); general prompts <i>g</i> = .68</td>
</tr>
<tr>
<td>Rozenblit &amp; Keil</td>
<td>Yale grads N=16; undergrads N=33; plus further samples</td>
<td><i>Cognitive Science</i>, 2002</td>
<td>Peer-reviewed</td>
<td>Illusion of explanatory depth: understanding ratings drop once you must explain (T1 3.89 → T2 3.10)</td>
</tr>
<tr>
<td>Moss, Schunn, Schneider, McNamara, VanLehn</td>
<td>~21 fMRI + 14 behavioural; within-subject strategies</td>
<td><i>NeuroImage</i>, 2011</td>
<td>Peer-reviewed</td>
<td>Self-explain gain .51 vs paraphrase .42 vs reread .41 (<i>d</i> ≈ 0.4); aPFC tracks learning during SE</td>
</tr>
<tr>
<td>Zheng, Tian, Rao, Tan, Li, Zhang</td>
<td>N=60; fNIRS; video pairs</td>
<td><i>NeuroImage</i>, 8 Sep 2026</td>
<td>Peer-reviewed</td>
<td>Self-explanation beat explaining-to-others on retention (median 5 vs 4; δ = 0.293); BA10 + bilateral DLPFC during SE</td>
</tr>
<tr>
<td>Liu, Xin, Cai</td>
<td>Study 1 N=119; Study 2 N=113; GPT-4.1</td>
<td><i>IJETHE</i>, 25 Nov 2026</td>
<td>Peer-reviewed (two experiments)</td>
<td>SE + personalised feedback 11.4 vs SE 9.2 vs read 8.6 (ηₚ² = 0.195); SE alone ns. Study 2: scaffolded prompts raise SE quality (ηₚ² = 0.456) and monitoring; comprehension ns</td>
</tr>
<tr>
<td>Lepennetier, Fleury, Lepont, Hamdani, Meyrueis</td>
<td>N=84 (28/cell); Copilot GPT-5; French engineering school</td>
<td>AMCIS 2026 Proceedings</td>
<td>Peer-reviewed conference; preregistered</td>
<td>Explain-what-you-know <i>before</i> GenAI cut transfer vs PDF (<i>d</i> = 0.91) and GenAI-only (<i>d</i> = 0.69); worst for low-familiarity (<i>d</i>s ≥ 1.27)</td>
</tr>
<tr>
<td>Sookhai (Muldner lab)</td>
<td>N=94 programming novices; ChatGPT</td>
<td>Carleton MSc thesis, 2026</td>
<td>Thesis (not journal)</td>
<td>SE training × prompts: learning happened; neither factor nor the interaction raised gains</td>
</tr>
</table>

---

## 5. Do This Now — Practical Checklist

### At work

- **Explain yours, then ask.**
  Before you accept a copilot paragraph
  on a live problem, write five to ten
  lines of *why this number / this
  design / this diagnosis holds*. Paste
  that. Prompt: "Attack the causal
  gaps. Do not rewrite it until I ask."
  Liu: the model earns its keep as
  *feedback on your explanation*, not
  as the explanation.
- **Have material first.** If the topic
  is new, read the page, the spec, or
  a worked example, *then* explain.
  Lepennetier's SeT was a cold dump of
  prior knowledge. That is the arm
  that lost transfer.
- **Scaffold the error, not the
  lecture.** When the model or a test
  shows you were wrong, two steps:
  (1) where the mistake came from;
  (2) the correct mechanism in your
  words. Then let the model check
  step 2. Liu Study 2: that structure
  raised explanation quality more
  than "try to explain the
  misunderstanding."
- **Do not equate fluency with a
  model.** If you cannot say why
  without looking, you are at
  Rozenblit's T1. That is useful
  information. It is not a reason
  to skip to T5 (the expert blurb).
- **Keep Issue 016's page.** A
  self-explanation of a summary is
  a self-explanation of a summary.
  Open the source, then explain.

### In personal life

- **Explain the thing you just
  learned to the empty room.** A
  podcast, a medical result, a
  gadget, a piece of news: close
  the tab and say the mechanism
  out loud. Then, if you want,
  ask the model what you skipped.
  Chi 1994 did not need a chatbot.
- **Use the drop.** If your
  confidence falls when you try
  to explain a zipper, a drug,
  or a financial product, believe
  the drop. That is IOED working.
  Get a primary source, not a
  smoother paragraph.
- **Teach-back is not the same
  as self-explain.** Zheng 2026:
  performing the explanation for
  someone else recruited more
  cortex and stored less. A child,
  a colleague, or a model-as-audience
  can become a show. Explain to
  *yourself* first.
- **Skip the ritual on trivia.**
  Bisra's effect is for causal and
  conceptual links. Do not
  self-explain a restaurant booking.

---

## 6. Myth vs. Reality

> **Myth:** If you "explain first,
> then ask AI," you are doing
> science-based learning. Any
> explanation counts. AI that
> explains clearly is a tutor.
> Self-explanation always helps,
> and skipping it always hurts.
> Science has shown that AI
> damages the brain's ability
> to understand.

> **Reality:** Chi's effect is
> explaining *the thing in front
> of you* — a sentence, an
> example, an error — so you
> generate the missing inference.
> Liu: that act without feedback
> did not beat reading; with
> feedback it did, on an immediate
> written test, in one university
> sample. Lepennetier: explaining
> what you already know *before*
> the tutor, when you do not know
> much, *hurt* transfer. Sookhai:
> bolting SE training onto ChatGPT
> Python practice added nothing
> detectable. Mollick is right
> that a tutor prompt should make
> *you* talk. The model's own
> explanation is an instructional
> explanation. Coverage is not
> comprehension. None of this is
> a lesion.

---

## 7. Caveats & Honest Limitations

- **Liu, Xin & Cai is peer-reviewed
  and still bounded.** Two
  experiments, one Chinese
  university, mostly women,
  immediate tests only, written
  comprehension that overlaps the
  explanation task (the authors
  say so). SE-only did not beat
  control. Study 2's quality
  boost did not buy comprehension
  and did not mediate it. Time
  on task in Study 1 is
  confounded with condition by
  design. GPT-4.1 was given the
  full texts; this is not your
  generic workplace Copilot.
- **Lepennetier is a conference
  paper.** Quasi-random assignment,
  N = 84, one French engineering
  school, custom 15-item test,
  germane-load subscale α = .36.
  IoK hypotheses mostly failed.
  The damaging SeT is a free
  prior-knowledge dump, not a
  Chi prompt. Do not cite it as
  "self-explanation is harmful."
  Cite it as "empty-knowledge
  warm-ups plus Copilot can be."
- **Sookhai is a thesis, not a
  journal.** Null results are
  data. They may reflect weak
  training, ChatGPT solution
  dumping, or a short lesson.
  They are a warning against
  cargo-cult prompts.
- **Chi 1989 is N = 10,
  correlational;** Chi 1994 is
  N = 24 eighth-graders, extra
  time for the prompted group
  (Bisra flags the spacing
  confound). The phenomenon is
  real and old. The effect sizes
  are not a workplace RCT.
- **Bisra *g* = .55 is
  heterogeneous** (*Q* = 196.63).
  Many primary studies do not
  equate time. Generalisation
  prompts beat specific ones
  *in that corpus*; Liu's
  scaffolded *error* prompts
  went the other way on quality.
  Moderators matter.
- **Moss 2011 is a small fMRI
  sample** with iSTART pretraining
  and talking in the scanner.
  Zheng 2026 is fNIRS on
  paired video facts, not
  copilot use; between-group
  connectivity did not survive
  FDR. Do not claim "AI shuts
  off BA10."
- **Rozenblit is devices and
  folk science**, not LLMs. We
  analogise the illusion, not
  the stimuli.
- **Mollick is practice.** Tutor
  prompts help only if you
  actually produce the
  explanation.
- **Do not claim AI damages
  the brain.** Nothing here is
  atrophy. The evidence is about
  *whose explanation you generate*,
  and whether the model is allowed
  to replace that step.

---

## 8. Sources

1. **Chi MTH, Bassok M, Lewis MW,
   Reimann P, Glaser R.**
   Self-explanations: how students
   study and use examples in
   learning to solve problems.
   *Cogn Sci*. 1989;13(2):145–182.
   **Peer-reviewed (N = 10).**
   [doi.org/10.1016/0364-0213(89)90002-5](https://doi.org/10.1016/0364-0213(89)90002-5)
2. **Chi MTH, de Leeuw N, Chiu MH,
   Lavancher C.** Eliciting
   self-explanations improves
   understanding. *Cogn Sci*.
   1994;18(3):439–477.
   **Peer-reviewed (N = 24).**
   [doi.org/10.1207/s15516709cog1803_3](https://doi.org/10.1207/s15516709cog1803_3)
3. **Bisra K, Liu Q, Nesbit JC,
   Salimi F, Winne PH.** Inducing
   self-explanation: a
   meta-analysis. *Educ Psychol
   Rev*. 2018;30:703–725.
   **Peer-reviewed meta-analysis
   (k = 69, N = 5,917).**
   [doi.org/10.1007/s10648-018-9434-x](https://doi.org/10.1007/s10648-018-9434-x)
4. **Liu C, Xin T, Cai Z.**
   GenAI-supported self-explanation
   and its effects on metacognitive
   monitoring and critical reading
   comprehension: evidence from
   two experimental studies. *Int
   J Educ Technol High Educ*.
   2026;23:67. **Peer-reviewed
   (N = 119; N = 113).**
   [doi.org/10.1186/s41239-026-00645-2](https://doi.org/10.1186/s41239-026-00645-2)
5. **Lepennetier S, Fleury S,
   Lepont V, Hamdani F,
   Meyrueis V.** Generative
   AI-assisted learning: an
   unexpected detrimental
   interaction with
   self-explanation. *AMCIS 2026
   Proceedings*. **Peer-reviewed
   conference, preregistered
   (N = 84).**
   [aisel.aisnet.org/amcis2026/sig_ed/sig_ed/9](https://aisel.aisnet.org/amcis2026/sig_ed/sig_ed/9)
6. **Fiorella L, Mayer RE.**
   Eight ways to promote
   generative learning. *Educ
   Psychol Rev*. 2016;28:717–741.
   **Peer-reviewed review.**
   [doi.org/10.1007/s10648-015-9348-9](https://doi.org/10.1007/s10648-015-9348-9)
7. **Rozenblit L, Keil F.** The
   misunderstood limits of folk
   science: an illusion of
   explanatory depth. *Cogn Sci*.
   2002;26(5):521–562.
   **Peer-reviewed.**
   [doi.org/10.1207/s15516709cog2605_1](https://doi.org/10.1207/s15516709cog2605_1)
   PMC: [pmc.ncbi.nlm.nih.gov/articles/PMC3062901](https://pmc.ncbi.nlm.nih.gov/articles/PMC3062901/)
8. **Journal of Workplace
   Learning.** Can generative
   artificial intelligence
   productivity tools support
   workplace learning? Qualitative
   study, Microsoft 365 Copilot,
   multinational firm (survey
   N = 357; qualitative subset).
   2025. **Peer-reviewed.**
   [doi.org/10.1108/jwl-11-2024-0258](https://doi.org/10.1108/jwl-11-2024-0258)
9. **Moss J, Schunn CD, Schneider
   W, McNamara DS, VanLehn K.**
   The neural correlates of
   strategic reading comprehension:
   cognitive control and discourse
   comprehension. *NeuroImage*.
   2011;58(2):675–686.
   **Peer-reviewed fMRI.**
   [doi.org/10.1016/j.neuroimage.2011.06.032](https://doi.org/10.1016/j.neuroimage.2011.06.032)
10. **Zheng M, Tian H, Rao X,
    Tan H, Li S, Zhang M.** Neural
    mechanisms underlying the
    impact of explanation
    strategies on video learning
    of declarative knowledge.
    *NeuroImage*. 2026;122208.
    **Peer-reviewed fNIRS
    (N = 60).**
    [doi.org/10.1016/j.neuroimage.2026.122208](https://doi.org/10.1016/j.neuroimage.2026.122208)
11. **Mollick E, Mollick L.** AI
    as personal tutor. *Harvard
    Business Publishing Education*.
    25 September 2023.
    **Practice / pedagogy.**
    [hbsp.harvard.edu](https://hbsp.harvard.edu/inspiring-minds/ai-as-personal-tutor)
12. **Mollick E.** An opinionated
    guide to using AI right now.
    *One Useful Thing*. 19 October
    2025. **Practice.**
    [oneusefulthing.org](https://www.oneusefulthing.org/p/an-opinionated-guide-to-using-ai)
13. **Mollick E.** Against "brain
    damage." *One Useful Thing*.
    7 July 2025. **Practice /
    commentary.**
    [oneusefulthing.org](https://www.oneusefulthing.org/p/against-brain-damage)
14. **Mollick E.** Choosing to
    stay human. *One Useful Thing*.
    26 May 2026. **Practice.**
    [oneusefulthing.org](https://www.oneusefulthing.org/p/choosing-to-stay-human)
15. **Sookhai D.** Investigating
    the impact of self-explanation
    training and prompting on
    student learning with ChatGPT.
    MSc thesis, Carleton
    University. 2026. **Thesis
    (N = 94).**
    [doi.org/10.22215/etd/2026-17196](https://doi.org/10.22215/etd/2026-17196)
16. Issue 006 — Generate before
    you store (memory / generation
    effect). Distinct: encoding
    the content, not explaining
    the mechanism.
17. Issue 014 — Ask for a hint,
    not the answer (developmental
    transfer). Distinct: withhold
    the solution; this week
    generates the *why*.
18. Issue 016 — Read the page,
    not the summary (situation
    models). Distinct: open the
    source; this week explains
    it.
19. Issue 017 — Write until you
    surprise yourself (writing as
    origination). Distinct: a
    new claim; this week is a
    causal account of something
    already there.
20. Issue 024 — Retrieve it cold
    (testing effect). Distinct:
    reconstruct a page from
    memory; this week explains
    *why it is so*.
21. Issue 026 — Score it before
    the model scores it
    (confidence calibration).
    Distinct: the number; this
    week is the causal model
    behind it.

---

*This brief is generated automatically each week. It is
a literacy project, not medical, legal, financial, or
clinical advice. AI is useful; the aim is to use it in
a way that keeps the human sharp.*
