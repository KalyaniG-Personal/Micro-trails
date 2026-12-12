# Micro-Trials

**Is this AI tool helping my students learn, and keeping them in charge?**

Micro-Trials is a free web tool that lets any K–12 teacher run a fair, small-scale experiment to test whether an AI tool really helps students learn, and whether students keep their own thinking (agency) while using it.

**Live demo:** https://kalyanig-personal.github.io/Micro-trails/
**Living 3D classroom:** [https://mathdial-classroom-quest.lovable.app](https://kalyanig-personal.github.io/Micro-trails/classroom.html]
(Open the demo trial to see a full result immediately.)

---

## The problem

Schools are adopting AI tutors, writing assistants and lesson tools quickly, usually based on vendor claims or impressions. Two things make this risky:

1. **Formal research is too slow for AI.** A traditional study takes years; AI tools change every few months.
2. **Scores alone are misleading with AI.** Homework scores can rise because the AI did the work. A student can do well *with* AI and fail *without* it.

Teachers need a quick, fair way to answer: *Does this tool help my students learn, and are they still doing the thinking?*

## What Micro-Trials does

- **Guided trial wizard (about 15 minutes).** It recommends a fair design for the teacher's situation, assigns pseudonymous student IDs at random with a re-checkable seed, and builds the schedule. Every student uses the tool at some point.
- **Measures the three dimensions of student agency** (see below).
- **Evidence card.** A plain-language verdict, the chance the tool helped, a plausible range, a confidence grade with reasons, an offloading alert, and next steps.
- **Per-student view.** Flags students who show one, two or all three agency warning signs, with a suggested action, so the teacher knows whom to check in with.
- **Evidence map.** Pools results from many classrooms (random-effects meta-analysis) to compare tools on learning *and* agency.
- **Calibration check.** Simulates 3,000 classrooms with known true effects to show that the tool's probability statements can be trusted.

## The three things we measure about student agency

Based on the framework *"From mission control to the classroom: Three things to measure about student agency,"* presented at the hackathon.

| Factor | What it tells us | Warning sign | How Micro-Trials measures it |
|---|---|---|---|
| **1 · Cognitive load** | Can the student still think and decide? | Lost, or idle, with the AI | Workload check after an AI session: full **NASA-TLX** (6 scales, Raw TLX) or a 1-minute 5-question student version |
| **2 · Automation bias** | Does the student still question the AI? | Accepting a wrong AI answer without noticing | **Planted-error check**: one AI-style answer with a deliberate mistake; the % of students who miss it |
| **3 · Skill preservation** | Can the student still do it without the AI? | Doing well with AI, failing without it | **AI-off quizzes** at the start and end of each unit, plus a homework-vs-quiz offloading check |

## How a trial works

1. **Ask.** Choose the AI tool, subject, grade and skill.
2. **Design.** The wizard recommends one of three fair designs:
   - **Unit crossover** (one class): half the students use the tool in Unit 1, the other half in Unit 2. Each student is compared with themselves.
   - **Section switch** (2+ sections): whole sections take turns using the tool.
   - **Student randomization** (tool used per assignment): each student is randomly assigned to use the tool or not.
3. **Run.** Give AI-off quizzes, a workload check and one planted-error check per unit. Log weekly whether the tool was used as planned.
4. **Decide.** Read the evidence card and per-student view; export results to the shared evidence map.

## The statistics (computed by code, never by AI)

- **Learning effect:** the difference in AI-off quiz gains with vs. without the tool. Crossover designs average over both orders to cancel unit difficulty.
- **Bayesian summary:** combines the estimate with a cautious prior (normal, mean 0, SD 8 points) to give the chance the tool helped and a 90% plausible range. Displayed probabilities are capped at ">99%".
- **Confidence grade:** based on sample size, missing data, how consistently the tool was used, interval width, and design.
- **Pooling:** DerSimonian–Laird random-effects meta-analysis across classrooms.
- **Calibration:** in 3,000 simulated classrooms, 90% plausible ranges contained the true effect about 90% of the time (run it yourself on the Method page).

Claude is used only to **draft content** (matched quizzes, planted-error items, plain-language summaries), never to compute results.

## Living 3D classroom (`classroom.html`)

An interactive 3D classroom where a **teacher agent** runs a live Micro-Trial with **student agents** on **real math word problems**, so you can watch the protocol in action and test whether Micro-Trials finds the truth.

**What happens in the room**
- Students take AI-off quizzes problem by problem (progress and scores float above their heads), practice with or without the AI tutor, raise their hands when stuck, chat between activities, and face a planted AI error.
- The whiteboard shows live per-problem results, the planted AI answer, pop-quiz tallies and, at the end, the evidence card. A wall clock runs through the school day.
- **You can step in:** click any student and choose "Ask a question" (AI-off), ask a random student, or give the whole class a one-problem pop quiz.

**The agents**
- **Teacher agent:** a rule-based planning agent (perceive → decide → act) that runs in the browser with no AI service. Her priorities are your requests first, then raised hands, then observation rounds. She speaks only in verbatim teacher moves from MathDial, chosen by situation: openers, praise, corrective "telling", or guiding "focus" and "probing" moves. Coaching mode favors guiding moves and agency routines.
- **Student agents:** hidden ability, reliance on AI and skepticism drive their behavior. Each answers each real problem with a probability set by their skill and the problem's number of solution steps (a logistic item-response model).

**What is real and what is simulated**
- **Real data:** 72 MathDial word problems (from GSM8K), their correct first steps, real incorrect student solutions (used as the planted AI errors and as wrong answers), and verbatim teacher moves with their MathDial labels.
- **Simulated:** the students, their traits, behavior and scores.

**Reports:** a protocol checklist, the evidence card and agency panel, teacher talk-move counts (share of guiding moves), raised hands answered, your AI-off checks, pop quizzes, and a check against the hidden truth. A stress test runs 40 classrooms instantly, and the "Data & references" tab lists every source plus the full Campus data catalog.

### Data sources

Datasets were found through the **Campus data** catalog for the AI in Education Hackathon: https://campusdata.online/#/datasets

| Dataset | How it is used | License | Source |
|---|---|---|---|
| **MathDial** | Problems, correct first steps, real incorrect solutions (planted errors), verbatim teacher moves | CC BY 4.0 | https://github.com/eth-nlped/mathdial |
| **GSM8K** | Original source of the MathDial word problems | MIT | https://github.com/openai/grade-school-math |
| **Education Dialogue** (Google Research) | Two teacher probing questions from the catalog's sample rows | See repository | https://github.com/google-research-datasets/education-dialogue |
| **EdNet KT1** | Catalog sample rows (47–67 s per answer) set the average answer time; illustrative only | CC BY-NC 4.0 | https://github.com/riiid/ednet |
| **ASSISTments** skill-builder | Catalog sample rows (attempt counts) set "attempts before correct"; illustrative only | Public use (per catalog) | https://www.assistments.org/ |

**Dataset citations**
- Macina, J., Daheim, N., Chowdhury, S., Sinha, T., Kapur, M., Gurevych, I., & Sachan, M. (2023). MathDial: A Dialogue Tutoring Dataset with Rich Pedagogical Properties Grounded in Math Reasoning Problems. *Findings of EMNLP 2023*, 5602–5621.
- Cobbe, K., et al. (2021). Training Verifiers to Solve Math Word Problems. arXiv:2110.14168.
- Choi, Y., et al. (2020). EdNet: A Large-Scale Hierarchical Dataset in Education. *AIED 2020*.
- Heffernan, N. T., & Heffernan, C. L. (2014). The ASSISTments Ecosystem. *International Journal of Artificial Intelligence in Education, 24*(4), 470–497.
- Rasch, G. (1960). *Probabilistic Models for Some Intelligence and Attainment Tests* (item-response model).

## Using Claude without an API key

The site has no server and needs no API key. Wherever AI helps, the app shows a ready-made prompt:

1. Copy the prompt.
2. Paste it into [claude.ai](https://claude.ai).
3. Paste Claude's answer back into the app.

## Privacy and ethics

- **No student names.** Students are IDs (S01, S02…); teachers keep their own private key.
- **No server.** Data stays in the teacher's browser (local storage) unless they export it.
- **No one is held back.** Every design gives all students the tool at some point.
- **Not diagnoses.** Per-student flags are prompts for a conversation, not labels or grades.
- Classroom practice research is often exempt from formal review, but **district policies vary**; check yours and consider a short notice to families.

## Limitations

- **Small samples:** single-classroom results are often uncertain; the tool says so, and pooling across classrooms addresses it.
- **Heuristic thresholds:** the flag thresholds (workload under 30 or over 70; 50% missed planted errors; 20-point homework gap) are practical starting points, not validated cut-offs.
- **Planted errors are teacher-presented:** they test whether students question AI-style output, not the real tool making a real mistake. One item per unit is a rough measure.
- **Crossover carryover:** crossover designs assume tool use in Unit 1 doesn't change learning in Unit 2.
- **Teacher-made quizzes vary in quality;** AI drafts help, but teachers should review every item.
- **Demo data is simulated.** The demo trial and sample evidence use fictional tools (MathMentor, WriteWise, ReadAlong, SciSpark, QuizForge) and simulated classrooms. They are not results about any real product.

## Run it or deploy it

Micro-Trials is two static HTML files with no build step and nothing to install. `classroom.html` loads Three.js from a CDN, so it needs an internet connection.

- **Locally:** download `index.html` and open it in a browser.
- **GitHub Pages:**
  1. Put `index.html` and `classroom.html` in the root of a public repository.
  2. Go to **Settings → Pages**, choose branch **main** and folder **/(root)**, and save.
  3. After about a minute, the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Project structure

```
index.html       The teacher app: HTML, CSS and JavaScript in one file
classroom.html   Living 3D classroom: teacher agent, student agents, real MathDial problems (uses Three.js from a CDN)
README.md        This file
```

## Related work

Micro-Trials builds on earlier platforms that made classroom experiments easier:

- **Terracotta** (Indiana University): experiments inside the Canvas LMS.
- **E-TRIALS** (ASSISTments): randomized trials inside ASSISTments, mainly for researchers.
- **Ed Tech RCE Coach** (Mathematica / U.S. Dept. of Education): rapid-cycle evaluation for district leaders.

**What's different here:** built for individual K–12 teachers, works without any LMS or platform, focused on AI tools, measures student agency (not just scores), and explains results in plain language.

## References

- Hart, S. G., & Staveland, L. E. (1988). Development of NASA-TLX (Task Load Index): Results of empirical and theoretical research.
- Parasuraman, R., & Manzey, D. H. (2010). Complacency and bias in human use of automation: An attentional integration. *Human Factors.*
- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning.
- DerSimonian, R., & Laird, N. (1986). Meta-analysis in clinical trials. *Controlled Clinical Trials.*
- Motz, B., et al. (2023). Terracotta: A tool for conducting experimental research on student learning. *Behavior Research Methods.*
- Macina, J., et al. (2023). MathDial (see Data sources above).
- Three.js (r128), MIT License: https://threejs.org

## Roadmap

- [ ] Shared database so the evidence map fills automatically (instead of file export/import)
- [ ] Validated, ready-made quiz and planted-error banks for common skills
- [ ] Coordinated multi-classroom trials run by districts or research partners
- [ ] Validate the agency thresholds with pooled real-classroom data
- [ ] **Co-Pilot Gym:** an AI tutor designed to protect agency, with built-in planted errors, solo-mode problems and workload checks

## Credits

- Agency framework: *"From mission control to the classroom: Three things to measure about student agency,"* presented at the Applied AI in Education Hackathon.
- Built with the help of Claude.

## License

Add a license of your choice (for example, MIT) before sharing or reusing this project.
