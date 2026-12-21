# Human in the AI Age — Weekly Brief

**Issue:** 029
**Week of:** Monday, 11 January 2027
**Generated:** 2026-12-21 03:34 UTC
**Editor:** Cursor Cloud Agent (automated weekly research)

---

## 1. Executive Summary

Issue 028 asked you to *explain yours, then
ask* — generate a causal account for yourself,
then let the model stress-test it. This week
is the other chair. Copilots default to being
the tutor. You ask; they lecture. Learning by
teaching (LBT) flips that: you prepare as if
someone else will have to pass a test on what
you know, then you teach a novice who asks
questions, makes mistakes, and will not give
the answer back.

The old evidence is not a slogan. Catherine
Chase, Doris Chin, Marily Oppezzo and Daniel
Schwartz named the **protégé effect**:
eighth-graders who believed they were teaching
a computer agent spent more of their time on
learning activities than classmates using the
same software as an avatar of themselves
(*F*(1, 59) = 21.9), and the gain was largest
for lower-achieving students [1]. Logan
Fiorella and Richard Mayer split the
mechanism. Preparing to teach a Doppler
lesson helped on an immediate test (*d* =
0.59 vs study-only). Actually teaching it
(a short recorded lecture) was what survived
a week later (*d* = 0.79 vs study-only;
preparation-only *d* = 0.24, ns) [2]. Keiichi
Kobayashi's 2024 meta-analysis of 39 studies
puts the benefit of teaching after you
prepared to teach at *g* = 0.48; teaching
*without* that expectancy does not beat
studying (*g* = −0.02) [3].

The 2025–2026 AI evidence is a role test,
not a tool test. Haiyan Wang, Congyao Wang,
Jiawen Liu and Mei Cao (*JCAL*, **N = 68**
preservice teachers) assigned the *same*
model either as a novice learner (GAI-NL)
or as a teacher (GAI-T). Students who
explained to the novice beat students who
questioned the teacher on comprehension,
question generation, and self-efficacy —
not on objective recall, and not on
planning/monitoring [4]. Angxuan Chen, Yuang
Wei, Huixiao Le and Yan Zhang (*BJET*,
**N = 41**) found that teaching a ChatGPT
agent beat video instruction on a knowledge
test (adjusted **11.86 vs 10.53**) and on
code readability, but **not** on
correctness: the model prefers to emit
working code, so students skip debugging
[5]. Chenyang Wang and colleagues at EPFL
(Learning @ Scale 2026) put an Algorithm
Apprentice in a 546-student course for 11
weeks. Explanation-oriented turns predicted
fewer quiz attempts; copy-pasted external
content predicted more. Versus a reading
control the LBT condition was a modest
**4.9%** drop in expected attempts — and
students spent **14.4 vs 3.4 minutes** on
the two tasks [6].

**The single habit to start this week:**
*Teach the model, don't ask it.* After you
have material, open a chat whose job is to
be a confused student. You explain. It asks
one question at a time. It does not lecture
back. If you cannot teach it without
looking, you do not have it yet.

---

## 2. Why This Matters Now

Study Mode, Learning Mode, and "Socratic"
tutors still leave the human in the student
chair. The model asks; you answer; or more
often, the model explains and you nod. That
is Issue 014's hint-not-answer problem in a
friendlier skin. It is not LBT. Fiorella's
three parts of teaching are **preparing,
explaining, and interacting**. A copilot
that dumps a complete explanation skips all
three. A tutor-bot that quizzes you gets
you retrieval (Issue 024) without the
responsibility of a protégé.

Workplace copilots industrialise the tutor
role because it is what people type:
"explain this." Wang's control-group
students said the teacher-model gave
"more accurate and detailed information"
and then "I didn't want to think
independently." That is the coverage
hypothesis from Issue 028, now wearing a
helpful badge. The unused move is cheaper
than a custom tutor: one prompt that puts
the model in the student chair. Ethan and
Lilach Mollick have shipped that prompt
since 2023–24 ("Teach the AI" / AI as
Student). The 2026 experiments are the
first decent tests of whether the role
flip changes scores, not just vibes.

This is not Issue 028 again (the causal
account you write for yourself). It is not
Issue 003 (keep your hands on the
production). It is not Issue 009 (draft
before you delegate). It is not Issue 018
(walk a question to a human colleague).
Those briefs asked whether you generated,
whether you produced, whether you owned
the work, and whether a person still got
the hallway ask. This week asks **whose
student the model is**, and whether you
will take responsibility for its
understanding instead of consuming its
lecture.

---

## 3. Voices From the Field

### 3.1 Neuroscience & the Brain

- **Natalia Vélez, Alicia Chen, Taylor
  Burke, Fiery Cushman, and Samuel
  Gershman (Harvard).** *PNAS*, 2023.
  **Peer-reviewed fMRI. N = 28 teachers;
  N = 140 independent learners.** Teachers
  in the scanner chose examples that would
  help a future learner pick a rewarded
  option from similar lures. Behaviour
  fitted a model that maximises the
  learner's belief in the correct answer.
  Teachers' predictions of how well
  learners would do tracked the real
  learners' performance. Bilateral
  **temporoparietal junction (TPJ)** and
  **middle and dorsal medial prefrontal
  cortex (mPFC)** tracked the learner's
  posterior belief in the correct answer,
  over and above "how many examples so
  far." This is not an MRI of ChatGPT. It
  is a reason the *teacher* role is a
  different computation from producing a
  monologue: you have to represent what
  the other mind currently believes [7].

- **Wanling Zhu, Fuxing Wang, Richard
  Mayer, and Tao Liu.** *Learning and
  Instruction*, 2024. **Peer-reviewed
  fNIRS. N = 99** college students.
  Doppler multimedia lesson, then
  explain-to-a-person (**n = 33**),
  explain-to-self (**n = 34**), or restudy
  (**n = 32**). Both explanation groups
  beat restudy on **retention**, mental
  effort, and state anxiety. Explain-to-
  others beat restudy on **transfer**,
  social-presence ratings, and explanation
  quality, and showed more left **dlPFC**
  and left **TPJ** than explain-to-self.
  Both explanation groups showed more
  bilateral TPJ and right OFC than
  restudy [8].

- **Honest collision with Issue 028.**
  Zheng, Tian, Rao, Tan, Li and Zhang
  (*NeuroImage*, 2026, **N = 60**) found
  self-explanation beat explaining-to-
  others on immediate associative
  retention of video facts (median **5 vs
  4**; Cliff's δ = 0.293), even though
  explaining to others recruited *more*
  cortex. Different task: paired video
  facts versus a causal science lesson
  with a transfer test. Do not flatten
  them. A lecture performance to an
  audience can steal the inference
  (Zheng). An interactive teacher role
  with a learner whose beliefs you track
  (Vélez; Zhu's transfer arm) is a
  different demand. The workplace
  translation is not "always perform for
  someone." It is "track a novice's
  current model, including a model that
  is a chatbot playing dumb."

### 3.2 Behavioural Science & Habits

- **Catherine Chase, Doris Chin, Marily
  Oppezzo, and Daniel Schwartz
  (Stanford).** *Journal of Science
  Education and Technology*, 2009.
  **Peer-reviewed. Study 1: 62
  eighth-graders.** Same Betty's Brain
  software; only the cover story changed.
  Teachable-agent (TA) students spent a
  greater proportion of time on learning
  activities (*F*(1, 59) = 21.9), made
  more map edits and quizzes, and read
  nearly twice as long. The TA advantage
  was largest on harder items and for
  **lower-achieving** students, whose
  maps were about twice as connected as
  their avatar peers. Study 2 (fifth
  grade, verbal protocol): TA students
  spent more time overall and much more
  in revision after failure (**8.6 vs 2.5
  min**); 60% of TA students showed
  negative affect after the agent's
  failure. The extra work is
  *responsibility for a protégé*, not a
  prettier interface [1].

- **John Nestojko, Dung Bui, Nate
  Kornell, and Elizabeth Ligon Bjork.**
  *Memory & Cognition*, 2014.
  **Peer-reviewed. Experiment 1: N = 56
  UCLA undergraduates.** Nobody taught.
  Expecting to teach (versus expecting a
  test) raised free-recall of idea units
  (**.17 vs .13**, *d* = 0.56), recall
  efficiency (*d* = 0.79), and
  organisation (ARC **.81 vs .67**, *d* =
  0.65). Main points were remembered
  especially well. The expectancy alone
  retunes encoding toward a teachable
  structure [9].

- **Logan Fiorella and Richard Mayer.**
  *Contemporary Educational Psychology*,
  2013. **Peer-reviewed. Two experiments,
  Doppler lesson.** Immediate test: both
  preparation (*d* = 0.59) and actual
  teaching (*d* = 0.82) beat study-only.
  One-week delay: only actual teaching
  survived (*d* = 0.79); preparation-only
  *d* = 0.24, ns. Preparing gets you
  tonight. Teaching gets you next week
  [2].

- **Keiichi Kobayashi.** *Educational
  Psychology Review*, 2024.
  **Peer-reviewed meta-analysis. 39
  studies** of teaching after preparatory
  learning: *g* = 0.27 overall. The
  moderator is the one that matters:
  teaching after studying *with* teaching
  expectancy, *g* = 0.48 (95% CI
  0.34–0.63); teaching after studying
  *without* it, *g* = −0.02 (ns). A
  second meta of 14 studies found
  teaching still beats "study with
  expectancy but never teach," *g* =
  0.38. Preparing catalyses teaching;
  performing a lecture you did not
  prepare for does not [3].

### 3.3 AI Practitioners & Researchers

- **Haiyan Wang, Congyao Wang, Jiawen
  Liu, and Mei Cao.** *Journal of
  Computer Assisted Learning*, 29 July
  2026. **Peer-reviewed.
  Quasi-experiment. N = 68** preservice
  teachers (33 GAI-NL, 35 GAI-T), same
  ERNIE 3.5 backbone, flipped-classroom
  unit. The novice was prompted to ask
  one question at a time (Request for
  Explanation, Examples, Verification
  Reasoning, Opposing Perspective). The
  teacher-role control was "ask the
  model." Gains concentrated in
  **explanation, application, and
  question generation**, not in objective
  items. Self-efficacy and metacognitive
  knowledge were higher for the teachers
  of the novice; planning/monitoring was
  not. Perceived usefulness was higher;
  ease of use was not. One student: the
  novice "followed my reasoning. The
  result sounded unreasonable, which
  forced me to carefully organize my
  language." Control students: after the
  teacher-bot, "I didn't want to think
  independently." Same weights. Different
  chair [4].

- **Angxuan Chen, Yuang Wei, Huixiao Le,
  and Yan Zhang.** *British Journal of
  Educational Technology*, 2026
  (online 1 August 2025). **Peer-reviewed.
  N = 41** CS undergraduates (20 teach
  ChatGPT; 21 video). Knowledge ANCOVA:
  adjusted **11.86 vs 10.53** (*F* =
  35.54; published η² = 0.74 — treat
  that figure as a small-sample ANCOVA,
  not a policy constant). Code
  *clearness* favoured teaching (*F* =
  7.39, η² = 0.37); **correctness did
  not** (video slightly higher).
  Self-efficacy and cognitive-strategy
  scores rose. The authors' own reading:
  ChatGPT is trained to emit working
  code, so the tutee never hands you a
  bug to catch. If you want debugging,
  the novice has to be allowed to be
  wrong [5].

- **Chenyang Wang, Christopher Petrie,
  Miltiadis Stouras and colleagues
  (EPFL).** Learning @ Scale 2026.
  **Peer-reviewed conference. 11-week
  field deployment; 546 enrolled, 453
  consented; 3,809 dialogues / 35,702
  student messages; GPT-4o Algorithm
  Apprentice.** 53.3% of dialogues were
  Detailed, 19.5% Minimal, **27.2%
  External Content Use** (rising toward
  30–35% by weeks 10–11). Deep learning
  acts (elaboration, show reasoning,
  examples) predicted fewer quiz
  attempts (IRR **0.973** per act; still
  significant after controlling for
  number of turns). External-content
  acts predicted *more* attempts (IRR
  **1.03**). Versus instructor-provided
  reading, LBT IRR **0.95** (*p* = .012)
  — with **14.38 vs 3.42 minutes**
  on-task. The authors say so. Do not
  sell this as a clean causal 5% [6].

- **MatlabTutee (CHI 2025).** Four
  studies, **N = 119** in total.
  Comparative week: Human tutee
  (**N = 12**), MatlabTutee (**N = 11**),
  expert MatlabGPT (**N = 11**). The
  tutee prompt can *play dumb*, not as
  cleanly as a trained human. Overall
  self-efficacy did not move. **100%**
  of LBT students reported making
  mistakes while teaching — the illusion
  of explanatory depth doing its job.
  High prior self-efficacy ticked *down*
  in LBT, which the authors read as
  calibration, not harm [10].

- **Ethan and Lilach Mollick.**
  "Instructors as Innovators" (arXiv
  2407.05181, 2024) and the Harvard
  "AI as Learner" / More Useful Things
  **Teach the AI** prompt: the model
  plays an inquisitive or sceptical
  novice, asks one question at a time,
  may misunderstand once, and does not
  take the teacher chair. Practice, not
  an RCT. It is the prompt the 2026
  papers are testing in classrooms [11].

### 3.4 Academia, Education & Policy

- **Fiorella's three moves** — prepare,
  explain, interact — are the
  instructional translation. Nestojko
  is prepare. Fiorella 2013's delayed
  arm is explain. Wang's GAI-NL
  questions are interact. Kobayashi
  says skipping prepare empties the
  rest. An "AI literacy" module that
  only trains people to write better
  tutor prompts is training the
  student chair.

- **Roscoe and Chi (2007)** distinguished
  tutor *knowledge-telling* (reciting)
  from *knowledge-building* (repairing
  a model in response to a question).
  Explique's copy-paste dialogues are
  knowledge-telling at scale. The
  protégé effect is not "words went
  toward a chatbot."

- Policy remains modest. These are
  classrooms, not Article 14 high-risk
  systems. The practical claim is
  smaller and sharper: if the
  organisation's default is "ask
  Copilot to explain," it is buying
  Wang's teacher-bot arm. A better
  default for anything you still need
  to *know* is: read or try, then
  teach a novice instance, then (Issue
  028) let a second instance attack
  the explanation.

---

## 4. The Evidence, Briefly

| Study | Who / N | Venue & date | Status | Headline |
|---|---|---|---|---|
| Chase, Chin, Oppezzo, Schwartz — protégé effect | 62 8th-graders (Study 1); 5th-grade protocol (Study 2) | *J. Sci. Educ. Technol.* 2009 | **Peer-reviewed** | Same software; "my student" vs "my avatar": more time on learning (*F*(1,59)=21.9); low-achievers gained most; 8.6 vs 2.5 min revising after failure |
| Nestojko, Bui, Kornell, Bjork | N=56 UCLA; expectancy only | *Mem. Cogn.* 2014 | **Peer-reviewed** | Expect-to-teach vs expect-a-test: recall *d*=0.56; efficiency *d*=0.79; ARC .81 vs .67 |
| Fiorella & Mayer | Doppler; prepare vs teach vs study | *Contemp. Educ. Psychol.* 2013 | **Peer-reviewed** | Immediate: teach *d*=0.82, prepare *d*=0.59 vs control. Delay: only teach survives (*d*=0.79) |
| Kobayashi meta | 39 studies; 14-study follow-up | *Educ. Psychol. Rev.* 2024 | **Peer-reviewed meta-analysis** | Teach after expectancy *g*=0.48; without expectancy *g*=−0.02; teach vs prepare-only *g*=0.38 |
| Vélez, Chen, Burke, Cushman, Gershman | fMRI N=28 teachers; N=140 learners | *PNAS* 2023 | **Peer-reviewed fMRI** | TPJ and mPFC track the learner's belief in the correct answer |
| Zhu, Wang, Mayer, Liu | fNIRS N=99; Doppler | *Learn. Instr.* 2024 | **Peer-reviewed fNIRS** | Explain-to-others and to-self beat restudy on retention; others beat restudy on transfer; left dlPFC/TPJ for social teaching |
| Wang, Wang, Liu, Cao — GAI as novice | N=68 preservice teachers; ERNIE 3.5 | *JCAL* 29 Jul 2026 | **Peer-reviewed** | Novice-learner role beat teacher-role on explanation, application, question quality, self-efficacy; objective items and planning/monitoring ns |
| Chen, Wei, Le, Zhang — ChatGPT tutee | N=41 CS students | *BJET* 2026 | **Peer-reviewed** | Knowledge 11.86 vs 10.53; readability up; correctness ns (model emits working code) |
| Wang et al. — Explique Algorithm Apprentice | 546 enrolled / 453 consented; 3,809 dialogues | L@S 2026 | **Peer-reviewed conference** | Deep acts IRR 0.973 on quiz attempts; paste IRR 1.03; vs reading IRR 0.95, time 14.4 vs 3.4 min |
| MatlabTutee | 4 studies, N=119 | CHI 2025 | **Peer-reviewed conference** | Can play dumb; 100% of LBT students made teaching mistakes; overall self-efficacy ns |

---

## 5. Do This Now — Practical Checklist

### At work

- **Teach the model, don't ask it.** For
  anything you still need to *know*
  (a design, a regulation, a root
  cause, a customer's constraint), do
  not start with "explain this." Open a
  dedicated chat. Prompt: "You are a
  smart novice. You have not studied
  this. Ask me one question at a time.
  Do not explain it back until I say
  you may. If I am vague, ask for an
  example. Make one honest mistake I
  have to catch." Then teach. Wang:
  same model, student chair vs teacher
  chair.
- **Prepare first.** Kobayashi: teaching
  without expectancy is a wash. Read
  the spec, the page, or last week's
  notes (Issue 016, Issue 028) *as if
  a junior colleague will be tested*.
  Then teach. Empty-knowledge
  performances are Lepennetier's
  warning, not Chase's effect.
- **Do not paste.** Explique: roughly
  a quarter of "teaching" dialogues
  were external content, and those
  predicted *more* quiz attempts. If
  the explanation is someone else's
  (including another model's), you are
  knowledge-telling. Close the other
  tab.
- **Let the novice be wrong.** Chen:
  a tutee that only emits correct code
  trains readability, not debugging.
  Ask it to try a step and fail. Catch
  the failure. That is interact, not
  recite.
- **Keep Issue 028's second move.** After
  the novice is satisfied, paste *your*
  explanation into a second chat:
  "Attack the causal gaps. Do not
  rewrite until I ask." Teacher, then
  critic. Not tutor, then more tutor.

### In personal life

- **Teach the thing you just learned to
  a confused-student prompt.** A lab
  result, a gadget, a piece of news, a
  financial product: close the article
  and teach. If you cannot get through
  three questions without looking, you
  are at Rozenblit's T1 (Issue 028)
  with a social twist. Then open a
  primary source, not a smoother
  paragraph.
- **Use a person when the stakes are
  relational.** Issue 018 still holds.
  A chatbot protégé is for *your*
  understanding. It is not a substitute
  for walking a real question to a
  colleague, a clinician, or a friend.
- **Skip the ritual on trivia.**
  Teaching a restaurant booking is not
  LBT. Reserve the chair for causal
  and conceptual knowledge you might
  need when the model is closed.

---

## 6. Myth vs. Reality

**Myth:** Any chat where you "explain it
to the AI" is learning by teaching.
Asking Copilot to explain a topic is a
tutor, so it is even better. Teaching a
chatbot always helps, and skipping it
always hurts. Neuroscience has shown
that explaining to others is always
better (or always worse) than explaining
to yourself. Science has shown that AI
damages the brain's ability to teach or
learn.

**Reality:** The effect is a **role plus
a preparation**, not a word count toward
a text box. Wang: the same model as
*novice* beat the same model as
*teacher* on the generative measures
that matter, and did not move objective
recall. Kobayashi: teaching without
expectancy is indistinguishable from
studying. Fiorella: only the people who
actually taught still had the Doppler
lesson a week later. Chen: a too-smart
tutee skips the skill you needed.
Explique: paste-teaching is associated
with *worse* quiz efficiency. Zhu 2024
and Zheng 2026 disagree on self vs
other for retention versus transfer;
neither is a lesion study. None of this
is atrophy.

---

## 7. Caveats & Honest Limitations

- **Wang, Wang, Liu and Cao is
  peer-reviewed and still a
  quasi-experiment.** One Chinese
  teachers' college, one flipped-
  classroom unit, immediate tests,
  metacognitive-knowledge subscale α =
  0.66. Objective items did not move.
  Planning/monitoring did not move.
  Do not cite it as "AI-as-student
  raises all scores."
- **Chen, Wei, Le and Zhang is
  N = 41.** The published η² = 0.74
  on the knowledge ANCOVA is
  unusually large for that sample;
  report the adjusted means and *F*,
  and do not treat 0.74 as a
  population effect. Correctness did
  not improve. Short-term only. No
  dialogue coding.
- **Explique is a conference paper
  with a time-on-task confound.**
  IRR 0.95 versus reading is real in
  the model and modest, and students
  spent four times as long teaching.
  Quiz attempts are not a concept
  inventory. 27% paste is a design
  problem, not a footnote.
- **MatlabTutee cells are tiny**
  (N ≈ 11–12 in the comparative
  week). Overall self-efficacy ns.
  CHI, not a journal.
- **Chase 2009 is children and a
  concept-map agent**, not Copilot.
  Nestojko never had anyone teach.
  Fiorella 2013 is a Doppler lecture
  on video, not an interactive
  novice.
- **Kobayashi *g* = 0.48 is the
  expectancy-present slice**, not
  every "I explained it to ChatGPT"
  moment. The zero for no-expectancy
  teaching is the warning.
- **Vélez is example-selection in
  the scanner**, not dialogue with
  an LLM. Zhu 2024 is fNIRS on a
  science text. Zheng 2026 (Issue
  028) found the opposite pattern
  on a different memory test. Cite
  both; do not pick a winner for
  the brain.
- **Mollick is practice.** The
  Teach the AI prompt helps only
  if the model stays in the student
  chair and you actually teach.
- **Do not claim AI damages the
  brain.** Nothing here is atrophy.
  The evidence is about *which role
  you assign the model*, and whether
  you prepared to occupy the other
  one.

---

## 8. Sources

1. **Chase CC, Chin DB, Oppezzo MA, Schwartz DL.** Teachable agents and the protégé effect: increasing the effort towards learning. *J Sci Educ Technol*. 2009;18:334–352. **Peer-reviewed.** [doi.org/10.1007/s10956-009-9180-4](https://doi.org/10.1007/s10956-009-9180-4)
2. **Fiorella L, Mayer RE.** The relative benefits of learning by teaching and teaching expectancy. *Contemp Educ Psychol*. 2013;38(4):281–288. **Peer-reviewed.** [doi.org/10.1016/j.cedpsych.2013.06.001](https://doi.org/10.1016/j.cedpsych.2013.06.001)
3. **Kobayashi K.** Interactive learning effects of preparing to teach and teaching: a meta-analytic approach. *Educ Psychol Rev*. 2024;36. **Peer-reviewed meta-analysis (k = 39).** [doi.org/10.1007/s10648-024-09871-4](https://doi.org/10.1007/s10648-024-09871-4)
4. **Wang H, Wang C, Liu J, Cao M.** The contribution of generative artificial intelligence as a novice learner to students in the learning by teaching model. *J Comput Assist Learn*. 2026;42:e70299. **Peer-reviewed (N = 68).** [doi.org/10.1002/jcal.70299](https://doi.org/10.1002/jcal.70299)
5. **Chen A, Wei Y, Le H, Zhang Y.** Learning by teaching with ChatGPT: the effect of teachable ChatGPT agent on programming education. *Br J Educ Technol*. 2026;57(1):163–184. **Peer-reviewed (N = 41).** [doi.org/10.1111/bjet.70001](https://doi.org/10.1111/bjet.70001)
6. **Wang C, Petrie C, Stouras M, Ettlin N, George A, Mejia-Domenzain P, Swamy V, Käser T, Svensson O.** Turning 500+ students into teachers: a semester-long study of an AI teachable agent in an undergraduate algorithms course. *Proceedings of the ACM Conference on Learning @ Scale*. 2026. **Peer-reviewed conference (N = 546 / 453).** [doi.org/10.1145/3774398.3811623](https://doi.org/10.1145/3774398.3811623)
7. **Vélez N, Chen AM, Burke T, Cushman FA, Gershman SJ.** Teachers recruit mentalizing regions to represent learners' beliefs. *Proc Natl Acad Sci USA*. 2023;120(22):e2215015120. **Peer-reviewed fMRI (N = 28).** [doi.org/10.1073/pnas.2215015120](https://doi.org/10.1073/pnas.2215015120)
8. **Zhu W, Wang F, Mayer RE, Liu T.** Effects of explaining a science lesson to others or to oneself: a cognitive neuroscience approach. *Learn Instr*. 2024;91:101897. **Peer-reviewed fNIRS (N = 99).** [doi.org/10.1016/j.learninstruc.2024.101897](https://doi.org/10.1016/j.learninstruc.2024.101897)
9. **Nestojko JF, Bui DC, Kornell N, Bjork EL.** Expecting to teach enhances learning and organization of knowledge in free recall of text passages. *Mem Cogn*. 2014;42:1038–1048. **Peer-reviewed (N = 56).** [doi.org/10.3758/s13421-014-0416-z](https://doi.org/10.3758/s13421-014-0416-z)
10. **Playing Dumb to Get Smart: Creating and Evaluating an LLM-based Teachable Agent within University Computer Science Classes.** *CHI 2025*. **Peer-reviewed conference (N = 119 across four studies).** [doi.org/10.1145/3706598.3713644](https://doi.org/10.1145/3706598.3713644)
11. **Mollick E, Mollick L.** Instructors as innovators: a future-focused approach to new AI learning opportunities, with prompts. arXiv:2407.05181. 2024. **Practice / working paper.** [arxiv.org/abs/2407.05181](https://arxiv.org/abs/2407.05181)
12. **Mollick E, Mollick L.** AI as learner. *Harvard Business Publishing Education*. 25 September 2023. **Practice.** [hbsp.harvard.edu](https://hbsp.harvard.edu/inspiring-minds/ai-as-learner)
13. **Mollick E, Mollick L.** Teach the AI (student exercise). *More Useful Things*. **Practice.** [moreusefulthings.com/student-exercises](https://www.moreusefulthings.com/student-exercises)
14. **Roscoe RD, Chi MTH.** Understanding tutor learning: knowledge-building and knowledge-telling in peer tutors' explanations and questions. *Rev Educ Res*. 2007;77(4):534–574. **Peer-reviewed review.** [doi.org/10.3102/0034654307304324](https://doi.org/10.3102/0034654307304324)
15. **Biswas G, Leelawong K, Schwartz D, Vye N.** Learning by teaching: a new agent paradigm for educational software. *Appl Artif Intell*. 2005;19(3–4):363–392. **Peer-reviewed.** [doi.org/10.1080/08839510590910200](https://doi.org/10.1080/08839510590910200)

---

*This brief is generated automatically each week. It is a literacy project, not medical, legal, financial, or professional advice. Always consult primary sources before acting.*
