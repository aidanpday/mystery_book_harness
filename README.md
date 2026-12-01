# NOVEL FOCUS

We write novels using AI agentically. The goal is NOT to draft a complete novel, nor is it to deliver a quality end product. Our north star is to iterate quickly and to learn from each attempt. Art is complex, so we will try many possibilities to slowly hone in on a good path.

> **AI Agents:** Read [AGENTS.md](AGENTS.md) first for core project values (fast iteration, simple review, clear information boundaries) and the strict rule separating story details from generic instructions.

We run a breadth of experiments to prototype many possible options. Every prototype, a human evaluates the output. Overall quality is irrelevant because the purpose is to evaluate the **story idea** and the **generic instructions** independently, using the output as a proxy. Each experiment uses the same model to ensure apples-to-apples comparisons.

We follow the scientific process. Thus, we optimize for limited scope. Output must be fast for a human to review (i.e. concise) and must strictly test a small unit of the decision-making process. A novel is a complex web of interwoven ideas, and our goal is to reduce it to the smallest possible units.

Thus, we prototype each step of the novel individually, on its smallest parts. For example, if one step of the novel-writing process is to make character bibles, then we would prototype one character, over and over. Each step gets its own round of prototypes.

Within each iteration, we separate two independent axes: **story ideas** (what happens in the story) and **generic instructions** (how the AI is guided to write it, with zero story specifics). We brainstorm 25 options for each axis (50 total). A human selects a small handful of each (typically ~3 story ideas and ~3 generic instruction sets), and AI runs every combination (M×N, e.g., 3×3 = 9 prototypes) concurrently. Finally, a human reviews all outputs in a matrix scorecard.

The next iteration uses the winning 1–2 story ideas and winning 1–2 generic instruction approaches as separate "midpoints" for the next brainstorm. These new options must not copy the midpoints verbatim, but must test possibilities around them. The goal is to find the best story direction and the strongest generic instructions via breadth-first search.

## WORKFLOW

```text
HARNESS: pass a step & its generic base_instructions.md (+ optional context.md)
ITERATION:
    - split remaining questions into Story Idea Questions & Instruction Questions
    - brainstorm 25 Story Idea options + 25 generic Instruction options (50 total)
    - HUMAN: select ~3 Story Ideas (A, B, C...) and ~3 Instructions (1, 2, 3...)
    - write selected story briefs to ideas/idea_<Letter>.md (story details only)
    - write generic instructions to instructions/inst_<Number>.md (zero story details)
    - PER (idea_<Letter>, inst_<Number>) COMBO (concurrently, same model):
        - run inst_<Number>.md against idea_<Letter>.md + fixed controls
        - write clean deliverable to outputs/idea_<Letter>__inst_<Number>.md
HUMAN: review outputs in eval.md; pick best Story Idea(s) and best Instruction(s) separately
```

## HARNESS

This repository is the experimental harness that manages isolated step iterations. Rather than running an entire novel pipeline end-to-end, the harness tests **one novel-writing step at a time**, scoped down to its **smallest testable unit** (for example: one setting zone, one character profile, one clue chain, or one short scene).

Each iteration runs a concurrent **M×N matrix of prototypes** (typically ~3 story ideas × ~3 generic instruction sets) for that single unit. Because execution per prototype is a single pass with no intermediate artifacts, prototypes are fast to run and concise enough for a human to review side-by-side in minutes. Prototypes do not need end-product polish; their output serves strictly as a proxy to evaluate both the story idea and the generic instructions.

### Scientific Controls & Immutability

Fair, apples-to-apples comparisons require holding everything constant except the two cleanly separated independent variables:

- **Immutable across a step's iterations (Controls):**
  - `AGENTS.md` and `1_harness/` — project values, baseline parameters, story goals, style guardrails, iteration workflow, and the human evaluation template.
  - **The AI model** — every prototype in an experiment uses the exact same model.
  - **The step baseline** — the target step's generic `base_instructions.md` (defining the unit scope and base deliverable shape) and any fixed upstream `context.md` fixture.
- **Independent Variables within an iteration (Stored Separately):**
  - **Story Ideas (`3_runs/iteration_XX/ideas/idea_<Letter>.md`):** Selected story concepts and answers to open story questions.
  - **Generic Instructions (`3_runs/iteration_XX/instructions/inst_<Number>.md`):** Modified versions of `base_instructions.md` prioritizing each selected craft/procedural approach. Must contain **zero** specific story details—not even as examples.
- **Immutable once recorded (Experimental Record):**
  - Once an iteration folder (`3_runs/iteration_01/`, `3_runs/iteration_02/`, etc.) completes and a human records scores in `eval.md`, that iteration directory is frozen. A follow-up iteration on that step reads the chosen Story Idea midpoint(s) and Instruction midpoint(s) separately from the completed `eval.md` and writes to a fresh `3_runs/iteration_XX/` folder.

### Choosing Story Ideas & Generic Instructions

The harness explores creative possibilities via breadth-first search along two decoupled axes. Within each iteration, 25 story idea options and 25 generic instruction options are brainstormed in `brainstorm.md`.

Every instruction option must be rigorously defensible, drawing on fiction-writing frameworks, structural theories, and craft advice from respected authors—while remaining **100% generic** so it can be applied to any story idea without leaking story specifics.

How options are generated depends on whether a prior iteration on that step has established midpoints:

- **If no midpoint is given (first iteration on a step):** Survey the widest possible space of viable choices—25 fundamentally different story ideas and 25 distinct craft philosophies, focal priorities, and structural approaches.
- **If midpoint(s) are given (follow-up iteration on a step):** Anchor around each midpoint separately without copying verbatim. Vary concrete story answers around the Story Idea midpoint, and vary craft emphasis, framing, author/work emulation, or structural technique around the Instruction midpoint.

Once the human selects ~3 Story Ideas and ~3 Instruction options, the harness materializes them into `ideas/` and `instructions/`, then runs every `(idea, instruction)` pair concurrently in isolated contexts to produce `outputs/idea_<Letter>__inst_<Number>.md`.

## REPOSITORY STRUCTURE

```text
.
├── AGENTS.md                   # AI agent values, invariants, & information boundaries
├── 1_harness/                  # Universal baseline rules, controls, & templates
│   ├── 01_project.md
│   ├── 02_goals.md
│   ├── 03_style.md
│   ├── 04_workflow.md
│   └── 05_evaluation_template.md
├── 2_steps/                    # Isolated novel-writing steps & baseline fixtures
│   └── <NN_step_name>/
│       ├── base_instructions.md # Generic step instructions (zero story specifics)
│       └── context.md          # Optional frozen upstream story canon fixture
└── 3_runs/                     # Iteration runs & historical learnings
    ├── 0_early_learnings.md
    └── iteration_XX/           # One combinatorial iteration batch
        ├── brainstorm.md       # Split questions, 25 Story + 25 Instruction options, selections
        ├── ideas/              # Selected story briefs only (idea_A.md, idea_B.md, ...)
        ├── instructions/       # Generic instruction variants only (inst_1.md, inst_2.md, ...)
        ├── outputs/            # M×N prototype outputs (idea_A__inst_1.md, ...)
        └── eval.md             # Matrix evaluation scorecard copied from 05_evaluation_template.md
```

### 1_harness/

Holds the fixed project baseline and universal execution rules shared across experiments:

- **`01_project.md`:** High-level project parameters—genre (whodunnit mystery), target audience profiles, bounded "bottle" setting scope, and AI experimentation rules (fixed model, strict story/instruction separation, combinatorial testing, single-unit conciseness).
- **`02_goals.md`:** Baseline story truth (fabula vs. syuzhet principles, mystery fair-play constraints, and positive/negative artistic inspirations).
- **`03_style.md`:** Tonal calibration scale, universal content bans (no money, no legal statutes), and prose rules for drafting steps.
- **`04_workflow.md`:** Operational guide for running an iteration on a step: splitting questions, brainstorming 25 story + 25 generic instruction options, materializing `ideas/` and `instructions/` separately, running all M×N combinations concurrently into `outputs/`, and preparing `eval.md`.
- **`05_evaluation_template.md`:** Consolidated human matrix review template copied into each iteration as `3_runs/iteration_XX/eval.md`.

### 2_steps/

Organizes the novel-writing process by individual step, holding each step's neutral base definition and any fixed input fixtures:

- **`<NN_step_name>/base_instructions.md`:** Minimal, framework-neutral, **strictly generic** instructions for that step's isolated unit (for example, *one* character in `02_character_bible/` or *one* clue chain in `04_clues_syuzhet/`), including conciseness limits and base deliverable fields. Zero story specifics.
- **`<NN_step_name>/context.md`:** Optional frozen upstream story canon for downstream steps that depend on prior story decisions. Keeping `context.md` separate and fixed ensures every prototype in an iteration starts from identical story assumptions without polluting `base_instructions.md`.

### 3_runs/

Stores all batch iteration runs (`iteration_01/`, `iteration_02/`, etc.) alongside historical learnings from earlier experiments:

- **`iteration_XX/`:** A single combinatorial batch run for one target step:
  - **`brainstorm.md`:** Split `Story Idea Questions` and `Instruction Questions`, `25 Story Idea Options` (`01`–`25`), `25 Instruction Options` (`01`–`25`), and `Human Selection` blocks picking ~3 of each.
  - **`ideas/`:** One file per selected story idea (`idea_A.md`, `idea_B.md`, ...), storing story details only.
  - **`instructions/`:** One file per selected generic instruction option (`inst_1.md`, `inst_2.md`, ...), modified from `base_instructions.md` with **zero** story specifics.
  - **`outputs/`:** One clean single-pass output per `(idea, instruction)` combination (`idea_A__inst_1.md`, ...).
  - **`eval.md`:** Human matrix evaluation scorecard copied from `1_harness/05_evaluation_template.md`, scoring Story Idea Promise, Instruction Clarity & Generality, and Combo Fit, and selecting winning Story Ideas and winning Instructions separately.
- **`0_early_learnings.md`:** Historical notes from earlier novel-generation experiments that predate the batch step-prototyping harness, retained as craft and failure-mode reference material.

## Instructions per step

One model brainstorms `3_runs/iteration_XX/brainstorm.md` as its only task: **25 Story Idea options** and **25 generic Instruction options** (50 total). Do not intentionally generate better or worse options—all 25 in each list must be viable and unranked.

Format `brainstorm.md` for a quick top-down pass to tell whether each option has promise:
- **Top-level summary:** Keep the summary at the top (`Step`, `Story Idea Midpoint`, `Instruction Midpoint`, `Target Scope`, and constraints), followed by split `### Story Idea Questions` and `### Instruction Questions`.
- **Human selection:** Keep `## Human Selection` split into `### Selected Story Ideas (Pick ~3)` (`A.`, `B.`, `C.`...) and `### Selected Instructions (Pick ~3)` (`1.`, `2.`, `3.`...).
- **Two 25-option sections with bare numeric subtitles:** Name the sections `## 25 Story Idea Options` and `## 25 Instruction Options`. Each option subtitle must be just the two-digit number (`### 01`–`### 25`) without any title, text, or explanation.
- **30–60 words per option, summary first, no explicit bold labels:**
  - In `## 25 Story Idea Options`: brief summary of the story idea first, followed by one succinct bullet (**2–10 words** each) per Story Idea Question. No procedural or style-emulation rules.
  - In `## 25 Instruction Options`: brief summary of the generic craft/procedural approach first, one concise bullet naming any emulated author/work and relevant traits, and one succinct bullet (**2–10 words** each) per Instruction Question. **Zero specific story details, not even as examples.**

The human selects ~3 Story Ideas and ~3 Instructions. Next, an agent writes the selected briefs into `ideas/` and the generic instructions into `instructions/`. Lastly, concurrent subagents using the same model generate one output per `(idea, instruction)` combination in `outputs/`.

### Step 1: Setting

Story Idea options should explore distinct, unique setting concepts (no duplicate archetypes within the 25 options). Instruction options should explore generic craft philosophies and author/book stylistic traits without referencing any specific setting or plot.

### Step 2: Character

Once Story Ideas and Instructions are selected, all combinations in an iteration should target a character with the same role in the story (e.g., criminal, investigator, suspect, or bystander) to keep comparisons apples-to-apples, rotating roles across iterations.

### Step 3: Fabula

TODO

### Step 4: Syuzhet

TODO

### Step 5: Timeline

TODO

### Step 6: Scene list

TODO

### Step 7: Story beats

TODO

### Step 8: Prose

TODO
