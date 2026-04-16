# ArchFlow

> **You are the architect. AI is the executor. Rules say "please don't." Structure says "you can't."**

[**中文文档**](./README_zh.md)

ArchFlow is a battle-tested methodology for developing large-scale software projects with AI coding assistants (e.g., Trae IDE, Cursor, Copilot). It systematically solves the three fundamental problems of AI-assisted coding — **context overflow**, **plausible hallucination**, and **attention decay** — through layered specifications, contract-first design, rule injection, and structural constraints.

---

## 🎯 Core Philosophy

| Problem | Symptom | Solution |
|---------|---------|----------|
| Context Overflow | AI forgets rules after ~20 turns | Layered specs — each slice gets its own conversation |
| Plausible Hallucination | AI generates code that *looks* right but is guessed | Contract before implementation — define "what is correct" first |
| Attention Decay | AI follows rules less as conversations grow | Small rule files (40–80 lines) + structural enforcement |

### Three Core Principles

1. **Divide and Conquer** — Never let AI handle too much at once. Project → Module → Slice.
2. **Rules Before Implementation** — Define "what is correct" before letting AI execute. Rules tell AI what it *should* do; structure ensures it *cannot* do wrong.
3. **Trust AI to Write Code, Never Trust AI to Report Results** — Let AI write code, let scripts verify results, and let *you* make the final call.

---

## 🏗️ The 5-Step Workflow

### Step 0: Setup (One-Time)

- Create `.trae/rules/` directory with 7 rule files
- Create `verify-structure.sh` for automated contract integrity and dependency assembly checks
- Configure CI structural constraints to ensure `contracts/` only allows type definitions and `composition-root` is the sole assembly point
- Create `PROGRESS.md` to track progress and public interface manifests

### Step 1: Project-Level `/spec` (Define Direction, Once)

**Goal:** Answer "what does this project look like?" Define direction only, not details.

- **You do:** Complete the pre-flight checklist (6 items), input `/spec` in Trae with your project overview
- **AI does:** Generate `spec.md` (project overview), `tasks.md` (module-level task list), `checklist.md` (acceptance criteria)
- **You review:** Line-by-line review, then confirm "Confirmed, start execution"

### Step 2: Module-Level `/spec` (Define Design, Per Module)

**Goal:** Answer "how should this module work?" Open a new conversation for each module in `tasks.md`.

- **You do:** Complete the pre-flight checklist (5 items), input `/spec` with module requirements
- **AI does:** Generate module spec, contract files (types/interfaces), skeleton files, slice task list, update `composition-root`
- **You review:** Verify contract definitions and slice decomposition, then proceed

### Step 3: Slice-Level `/plan` (Write Code, Per Slice)

**Goal:** Answer "how should this slice be coded?" Open a new conversation for each slice.

- **You do:** Complete the pre-flight checklist (4 items), input `/plan` with slice information
- **AI does (in order):**
  1. Output execution plan, wait for confirmation
  2. Implement code — fill skeleton files with business logic
  3. Update `composition-root`
  4. Write tests (positive + edge cases + slice integration)
  5. Run tests, paste full terminal output (trigger error recovery on failure, max 2 retries)
  6. Update `PROGRESS.md`
  7. Report completion status
- **You review:** Verify test output is genuinely passing, then proceed to next slice

### Step 4: Cross-Module Integration Testing (After All Modules)

- You map out inter-module call relationships
- AI writes cross-module tests for each dependent module pair
- You run the tests yourself and verify results

### Step 5: Integration Verification (Final Step)

- Run `verify-structure.sh`
- Run type checking (`tsc --noEmit`)
- Run full test suite (unit + integration + cross-module)
- Verify against `checklist.md` item by item
- Record quality metrics for continuous improvement

### Workflow Overview

| Step | Tool | Who | Output | Frequency |
|------|------|-----|--------|-----------|
| Step 0: Setup | Manual | You | rules + CI + scripts | Once |
| Step 1: Project `/spec` | `/spec` | You input + AI generates + You review | spec.md + tasks.md + checklist.md | Once |
| Step 2: Module `/spec` | `/spec` | You input + AI generates + You review | Contracts + skeletons + slice list | Per module |
| Step 3: Slice `/plan` | `/plan` | You input + AI implements + You confirm | Implementation + tests | Per slice |
| Step 4: Cross-Module Tests | Manual + AI | You map + AI writes + You run | Cross-module test report | Once |
| Step 5: Integration Verify | Manual | You | Verification report | Once |

---

## ✨ Key Highlights

### 📋 Contract-First Architecture

Define types and interfaces before any business logic. AI cannot implement what hasn't been specified — eliminating hallucination at its root.

### 🧠 Rule Injection System

7 focused rule files (40–80 lines each) boost AI rule compliance from ~40% to ~80%:

```
.trae/rules/
├── 01-core-principles.md      # Core iron laws (~40 lines)
├── 02-contract-first.md       # Contract-first spec format (~60 lines)
├── 03-task-execution.md       # Task execution rules (~60 lines)
├── 04-architecture-rules.md   # Architecture rules (~50 lines)
├── 05-test-integrity.md       # Test integrity rules (~60 lines)
├── 06-error-recovery.md       # Error recovery + hotfix (~50 lines)
└── 07-verification.md         # Integration verification rules (~40 lines)
```

### 🔒 Structural Constraints (Making Violations Impossible)

| Constraint | Implementation | Effect |
|------------|---------------|--------|
| `contracts/` — types only | CI blocks keywords (class implementations, function bodies) | AI cannot write business code in contracts |
| `composition-root` — sole assembly point | CI blocks other files from importing stateful service implementations | AI cannot bypass DI |
| Every module must have test directory | CI checks `__tests__/` exists with ≥1 test file | AI cannot skip tests |
| Contract before implementation | CI checks that referenced contract types already exist | AI cannot skip the contract phase |

### 🛡️ Four-Layer Test Defense

AI is both the athlete and the referee — an inherent conflict of interest. Four layers ensure honesty:

| Layer | Method | Key Action |
|-------|--------|------------|
| Layer 1: Forced Evidence Protocol | Require AI to paste raw output | No "tests passed" summaries — show actual output |
| Layer 2: Independent Test Scripts | `run-tests.sh` as independent referee | AI writes code only, never runs tests |
| Layer 3: Mandatory Error Reporting | Any error must stop and be reported | Including errors from other modules |
| Layer 4: Random Audits | You run full test suite every 3 slices | 30 seconds to catch most hidden issues |

### 📊 Quality Metrics

| Metric | Target | Indicates |
|--------|--------|-----------|
| First-pass test rate | ≥ 80% | Low → unclear contracts or oversized slices |
| Contract hotfix frequency | ≤ 2 per 10 slices | High → insufficient module design |
| Rollback frequency | 0 | Any → re-evaluate the workflow |
| Manual intervention count | As low as possible | High → rule injection needs improvement |

### 🧠 Model Selection Strategy

| Level | Recommended Model | Reason |
|-------|-------------------|--------|
| Project `/spec` | Strongest model | Highest error cost, affects entire project |
| Module `/spec` | Strong model | Requires deep design capability |
| Slice `/plan` (simple) | Medium model | Mostly execution |
| Slice `/plan` (complex) | Strong model | Requires stronger reasoning |
| Test writing | Medium model | Highly pattern-driven |

---

## 📜 The 10 Iron Laws

1. **You are the architect, AI is the executor** — Don't let AI think for you; let AI execute what you've already thought through.
2. **Layered specs, never all at once** — Project → Module → Slice.
3. **Contract before implementation** — Define types and interfaces before writing business code.
4. **One conversation per slice** — Prevent context overflow and attention decay.
5. **Small rules, structural reinforcement** — Rules 40–80 lines/file + CI hard constraints.
6. **Trust AI to write code, never trust AI to report results** — Scripts verify, you decide.
7. **Load context on demand** — Use public interface manifests for precise control.
8. **Never modify completed slices** — Completed slices stay untouched; use hotfix protocol if changes are needed.
9. **Test failures must be fixed** — Never silently skip or patch tests to make them pass.
10. **The deeper you think, the better AI performs** — AI is an amplifier, not a replacement.

---

## ⚠️ Common Pitfalls

| Pitfall | Symptom | Countermeasure |
|---------|---------|----------------|
| Plausible Hallucination | AI generates code that looks correct but is guessed | Verify spec.md item by item against your intent |
| Context Loss | AI forgets rules in long conversations | One conversation per slice, load only relevant contracts |
| Cross-Slice Modification | AI "incidentally" modifies completed slices | Explicitly forbidden by rules; trigger hotfix if needed |
| Test Evasion | AI simplifies tests or silently skips failures | Forced evidence protocol + independent test scripts |
| Over-Reliance on AI | Writing "build an e-commerce system" and expecting AI to figure it all out | The deeper you think, the better AI performs |

---

## 🚀 Who Is This For?

- **Solo Developers** building large projects with AI coding assistants who need a systematic engineering approach.
- **Tech Leads** who want to leverage AI for productivity without losing architectural control.
- **Teams** adopting AI-assisted development who need a disciplined, actionable workflow.

---

## 📖 Documentation

This repository contains the complete methodology documentation covering:

- **Chapter 1** Core Philosophy — Three problems of AI coding and their solutions
- **Chapter 2** Full Development Workflow Guide — Step 0 through Step 5 in detail
- **Chapter 3** Pre-Flight Checklists — Checklist items for every spec level
- **Chapter 4** Software Engineering in the AI Era — Traditional vs. AI-era approaches
- **Chapter 5** Rule Injection System — Structure and rationale of 7 rule files
- **Chapter 6** Rule File Details — Complete rule templates
- **Chapter 7** Test Defense — Four-layer defense and minimum viable approach
- **Chapter 8** Structural Constraints — CI-level hard constraint design
- **Chapter 9** Context Management — Public interface manifests and model selection
- **Chapter 10** Quality Metrics — Quantifiable quality indicators
- **Chapter 11** Common Pitfalls — Five major pitfalls and countermeasures
- **Chapter 12** 10 Iron Laws Quick Reference — Always-accessible quick reference

---

## 📄 License

MIT

---

> **In one sentence: Rules say "please don't," structure says "you can't." Combined, they are the most reliable approach. You make decisions, AI does the elaboration. The deeper you think, the better AI performs.**
