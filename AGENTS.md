# Agent Guide & Project Values

Read this file before doing any work in this repository. Every task, brainstorm, instruction file, and prototype must uphold these three core values and obey the strict information boundaries below.

## Core Values

1. **Fast Iteration**
   - Prototype one isolated novel-writing step at a time on its smallest testable unit.
   - Run single-pass experiments with lean, high-leverage instructions—no multi-stage rework loops, intermediate logs, or end-product polish.
   - Outputs exist strictly as proxies to evaluate the underlying story idea and the underlying instructions.

2. **Simple Review**
   - Optimize every human-facing file (`brainstorm.md`, `ideas/`, `instructions/`, `outputs/`, `eval.md`) for rapid top-down scanning.
   - Keep word counts tight, labels predictable, and deliverables clean (zero conversational preamble, zero meta-commentary, zero unfilled placeholders).
   - Separate story decisions from instruction decisions so a human reviewer can tell at a glance whether a strength or flaw came from the **story idea** or from the **instructions**.

3. **Clear Information Boundaries**
   - **Story details** and **instruction details** are both stored in this repository, **never mixed**.
   - Every file has a single, unambiguous job. Do not duplicate or leak information across boundaries.
   - **Define universal rules once:** Set project-wide style, tone, calibration, and implicit-fulfillment rules once in `1_harness/` so they apply to all outputs without being repeated in downstream instruction files unless intentionally overridden. Repeating rules causes models to exaggerate or announce them in outputs.

## The Generic Instructions Rule (Hard Invariant)

> Procedural and instruction files (`2_steps/*/base_instructions.md`, `3_runs/iteration_XX/instructions/*.md`, and `1_harness/04_workflow.md`) must contain **ZERO** specific details about the story—**not even as examples to encourage**.

- Never include character names, locations, plot twists, murder methods, props, or setting-specific scenarios inside any instruction file.
- Never hardcode story titles or specific zone/character names into deliverable templates inside instructions; use generic placeholders (e.g., `[Location Name]`, `[Zone Name]`, `[Character Name]`).
- An instruction file must remain reusable across completely different story ideas. If an instruction file can only produce one specific story output, it violates this rule.
- Story details belong **only** in story-designated files (`ideas/*.md`, the Story Idea section of `brainstorm.md`, `2_steps/*/context.md`, and the Story Idea sections of `eval.md`).

## Information Boundary Map

| Location | What Belongs Here | Strictly Forbidden |
| :--- | :--- | :--- |
| `AGENTS.md` | Project values, invariants, and information boundaries | Story specifics, step-level prompts |
| `1_harness/` | Universal controls, genre/fair-play goals, style rules, iteration workflow, evaluation template | Specific story canon, setting or plot examples |
| `2_steps/<NN>/base_instructions.md` | Generic step scope, word-count caps, neutral deliverable shape | Any specific story details or story-derived examples; restating universal `1_harness/` rules |
| `2_steps/<NN>/context.md` | Frozen upstream story canon/fixtures passed into downstream steps | Procedural rules, craft philosophy, style overrides |
| `3_runs/iteration_XX/brainstorm.md` | Split Story vs. Instruction questions; 25 Story Idea options + 25 generic Instruction options; human selections | Mixing story specifics into the 25 Instruction options (or craft rules into the 25 Story Idea options) |
| `3_runs/iteration_XX/ideas/` | Selected story briefs (`idea_A.md`, `idea_B.md`, ...) containing the story midpoint and story decisions | Author emulation, craft frameworks, formatting/prompting rules |
| `3_runs/iteration_XX/instructions/` | Generic modified `base_instructions.md` (`inst_1.md`, `inst_2.md`, ...) | Any story details, names, plot points, or story-specific examples; restating universal `1_harness/` rules unless overriding |
| `3_runs/iteration_XX/outputs/` | Clean, single-pass prototype outputs (`idea_X__inst_Y.md`) | Meta-commentary, preambles, unfilled placeholders |
| `3_runs/iteration_XX/eval.md` | Human matrix scores and separate winning Story Ideas vs. winning Instructions | Editing past frozen iteration folders |

## Immutability Rules

- **Controls:** Hold `1_harness/`, the target step's `base_instructions.md` (+ optional `context.md`), and the **exact same AI model** constant across every combination in an iteration.
- **Historical Runs:** Never modify completed iteration folders in `3_runs/`. Always write new runs to the next sequential `3_runs/iteration_XX/` folder.

