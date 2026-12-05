<p align="center">
  <img src="./assets/header.svg" alt="The Real Brofessor — Purkora engineering record" width="100%">
</p>

<p align="center">
  <strong>Founder, <a href="https://purkora.com">Purkora</a></strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/TheRealBrofessor?tab=repositories">Public repositories</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TheRealBrofessor/cortexzero-engine/releases">Releases</a>
</p>

I build systems where **small local models, field software, and communications infrastructure** meet. The work is documented in public: implementation, raw results, release artifacts, limitations, and the parts that still need work.

<br>

<p align="center">
  <img src="./assets/evidence-ledger.svg" alt="Evidence ledger for CortexZero, Tower Inspection, and AIsteno" width="100%">
</p>

## Systems in public

### [CortexZero](https://github.com/TheRealBrofessor/cortexzero-engine)

**RELEASED** · A Python reference engine built around a narrow idea: the small model routes; reviewed code and human-written packs control answers, checks, actions, safety, and evidence. The repository includes the engine, benchmark sets, scored results, fine-tuning scripts, and release artifacts.

**Current evidence:** best held-out v4 result of **0.897** with a fine-tuned 1B router. The README also documents the failure cases and limits of that result.

`Python` `Local inference` `Structured routing` `Evidence logs` `Safety boundaries`

---

### [Tower Inspection](https://github.com/TheRealBrofessor/tower-inspection)

**ACTIVE** · An offline Flutter application for conducting tower-site inspections in the field: structured status capture, photographs, observations, review, and source-faithful PDF reporting.

**Current evidence:** signed Android release, 18 inspection items, local SQLite persistence, offline photo workflow, and report generation. The iOS project exists but still requires Mac/Xcode compilation.

`Flutter` `Dart` `SQLite` `Offline-first` `PDF reporting`

---

### [AIsteno](https://github.com/TheRealBrofessor/AIsteno)

**EXPERIMENTAL** · A local memory-compression tool with deliberately separate modes for exact archives, reversible shorthand, and structured fact-preserving summaries.

**Current evidence:** dry-run-first write controls, secret-aware pack mode, reversible archive format, and a dependency-free test path.

`Python` `Local tooling` `Memory systems` `Secret handling`

## Through Purkora

[Purkora](https://purkora.com) is the company context for this work: applied engineering, proprietary product development, and research across AI systems, custom software, telecommunications inspection, RF analysis, and communications resilience.

Current work is separated from longer-term research. A repository, benchmark, mockup, or proposed technology is not presented as a deployed customer capability unless evidence supports it.

## Working method

| Build | Measure | Report |
|---|---|---|
| Turn a narrow problem into a working system. | Keep raw tests, benchmarks, and failure cases visible. | State what works, what does not, and what comes next. |

<sub>Claims on this profile are tied to the linked public repositories and their current documentation.</sub>
