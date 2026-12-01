# Iteration Workflow

This document defines the exact agentic procedure for running one batch **iteration** on a single isolated step in `2_steps/<NN_step_name>/`.

Every agent must read `AGENTS.md` first and uphold the **Generic Instructions Rule**: story details and instruction details are stored separately, and instruction files must never contain any specific story details—not even as examples to encourage.

## 1. Load Fixed Controls & Prior Midpoints

1. Read the project values and harness baseline:
   - `AGENTS.md`
   - `1_harness/01_project.md`
   - `1_harness/02_goals.md`
   - `1_harness/03_style.md`
2. Read the target step's baseline:
   - `2_steps/<NN_step_name>/base_instructions.md`
   - `2_steps/<NN_step_name>/context.md` (if present)
3. Determine the next sequential two-digit iteration folder: `3_runs/iteration_XX/` (starting at `iteration_01`).
4. If a prior iteration in `3_runs/` exists for this target step (or is specified by the user), read its `eval.md` and extract two **separate** midpoints:
   - **Story Idea Midpoint(s):** Winning story elements and open story questions to carry forward.
   - **Instruction Midpoint(s):** Winning generic craft/procedural approaches and open instruction questions to carry forward (step-specific craft/structural approaches only—do not repeat universal rules already set in `1_harness/`).

## 2. Brainstorm 25 Story Options + 25 Instruction Options (`brainstorm.md`)

Generate `3_runs/iteration_XX/brainstorm.md` as an isolated task. Do not intentionally generate better or worse options—all 25 in each list must be viable, and there is no need to preemptively rank them.

### Split Remaining Questions

At the top of `brainstorm.md`, include the summary metadata (`Step`, `Story Idea Midpoint`, `Instruction Midpoint`, `Target Scope`, and constraints) followed by two separate question lists:

- **`### Story Idea Questions`:** Open questions strictly about story content (premise, setting specifics, character roles, motives, plot mechanisms, etc.).
- **`### Instruction Questions`:** Open questions strictly about generic craft, style emulation, structure, prompting leverage, or calibration (zero story specifics).

### Split Human Selection

Place `## Human Selection` directly below the questions with two selection blocks:

- **`### Selected Story Ideas (Pick ~3)`:** Lettered slots `A.`, `B.`, `C.` (`[    ]`, extensible to M selections) for option numbers `01`–`25` from `## 25 Story Idea Options`.
- **`### Selected Instructions (Pick ~3)`:** Numbered slots `1.`, `2.`, `3.` (`[    ]`, extensible to N selections) for option numbers `01`–`25` from `## 25 Instruction Options`.

### Two Separate 25-Option Lists (50 Total)

Format both lists for a rapid top-down scan:
- Each option uses a bare two-digit heading (`### 01` through `### 25`) with no title, label, or explanation.
- Keep each option **30–60 words total**, with **no bold field titles** on the summary or bullets.
- Every option must remain testable within the step's single-unit conciseness cap.

1. **`## 25 Story Idea Options`** (`### 01`–`### 25`):
   - **First iteration (no story midpoint):** Survey the broadest viable field of distinct story concepts.
   - **Follow-up iteration (story midpoint provided):** Anchor around the story midpoint without copying it verbatim; vary concrete story decisions to answer the `Story Idea Questions`.
   - Structure: a brief summary followed by one succinct bullet (**2–10 words** each) per Story Idea Question.
   - **Boundary:** Include only story content—no author emulation, craft theory, or prompting rules.

2. **`## 25 Instruction Options`** (`### 01`–`### 25`):
   - **First iteration (no instruction midpoint):** Survey diverse fiction-writing frameworks, craft philosophies, author/work stylistic traits, and structural priorities.
   - **Follow-up iteration (instruction midpoint provided):** Test generic variations in emphasis, framing, author/work emulation, or structural technique around the instruction midpoint to answer the `Instruction Questions`.
   - Structure: a brief summary of the generic approach, one concise bullet naming any emulated author/work and relevant craft traits, and one succinct bullet (**2–10 words** each) per Instruction Question.
   - **Boundary (Strict):** Zero specific story details—not even as illustrative examples. Every option must apply cleanly to any story idea.

## 3. Materialize Separate Inputs (`ideas/` & `instructions/`)

Once the human records their selections in `brainstorm.md` (M story ideas × N instruction options), write the two input sets into separate folders so they never contaminate each other:

1. **Story Idea Briefs (`3_runs/iteration_XX/ideas/`):**
   - For each selected story idea (`A`, `B`, `C`, ...), create `3_runs/iteration_XX/ideas/idea_<Letter>.md`.
   - Record the story midpoint (if any) and the concrete answers from the selected Story Idea option.
   - Keep it factual, concise, and strictly free of craft/procedural instructions.

2. **Generic Instruction Files (`3_runs/iteration_XX/instructions/`):**
   - For each selected instruction option (`1`, `2`, `3`, ...), create `3_runs/iteration_XX/instructions/inst_<Number>.md`.
   - Derive it from the target step's `base_instructions.md`, modified to prioritize that generic instruction approach.
   - Keep instructions minimal, direct, and focused on the core craft/procedural hypothesis.
   - Preserve the step's single-unit scope and word-count ceiling.
   - **Do not repeat universal controls:** Fixed controls (`1_harness/01_project.md`, `02_goals.md`, `03_style.md`) are always provided at execution time. Do not restate universal style rules, tonal scales, 5/10 calibration targets, or bans inside `inst_<Number>.md` unless the instruction variant is deliberately overriding one—repeating rules causes models to exaggerate or explicitly announce them.
   - **Hard Invariant:** Include **zero** specific story details—no character names, setting names, plot twists, or story-specific examples, and no story-specific titles in the deliverable template (use generic placeholders such as `[Location Name]` or `[Unit Title]`).

## 4. Run All M×N Combinations Concurrently (`outputs/`)

Launch all M×N combinations concurrently using the **exact same AI model** in fresh, isolated contexts:

For every pair `(idea_<Letter>, inst_<Number>)`:
1. Provide the agent with:
   - Fixed controls (`1_harness/01_project.md`, `1_harness/02_goals.md`, `1_harness/03_style.md`, and `2_steps/<NN_step_name>/context.md` if present)
   - Story details (`3_runs/iteration_XX/ideas/idea_<Letter>.md`)
   - Generic instructions (`3_runs/iteration_XX/instructions/inst_<Number>.md`)
2. Execute in a single pass with no intermediate files, rework loops, or change logs.
3. Write *only* the requested unit output to `3_runs/iteration_XX/outputs/idea_<Letter>__inst_<Number>.md`—zero unfilled placeholders (`TODO`, `[...]`), zero meta-commentary, and zero conversational preambles.

## 5. Prepare the Human Evaluation Scorecard (`eval.md`)

1. Copy `1_harness/05_evaluation_template.md` to `3_runs/iteration_XX/eval.md`.
2. Pre-populate:
   - The metadata header (`<Step Name>`, `Iteration <XX>`, `Step`, `Story Idea Midpoint(s)`, and `Instruction Midpoint(s)`).
   - The **Selected Story Ideas** index (`idea_A`...) and **Selected Instructions** index (`inst_1`...) with 1-sentence summaries.
   - One **Combination Scorecard** per `(idea_<Letter>, inst_<Number>)` run, adjusting the template to match the exact M×N count.
3. Leave all score fields, `Good` / `Bad` notes, and both closing selection sections (`Best Story Ideas to Pursue` and `Best Instructions to Pursue`) blank for the human reviewer to complete.
