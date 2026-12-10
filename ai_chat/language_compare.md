# template
## Rating Scale (`0–4`)

* **0 — Impossible:** Out of scope. You cannot do it without workarounds.
* **1 — Challenging:** Requires significant training time. Takes months to become decent, years to be expert.
* **2 — Moderate:** Can be learned within a couple of weeks.
* **3 — Easy:** Can be learned within a couple of hours.
* **4 — Seamless:** Invisible / zero cognitive load. Happens automatically without you even noticing it as a task.

### Core Capabilities
* **Logic & Programming:** `[0–4]` — *e.g., Conditions, loops, state, algorithms, data structures.*
* **Debugging & Troubleshooting:** `[0–4]` — *e.g., Reading error logs, isolating bugs, testing hypotheses.*
* **System & Environment Setup:** `[0–4]` — *e.g., Installing tools, managing files/permissions, deploying, using Git.*
* **Data & Structure:** `[0–4]` — *e.g., Modeling tables, schemas, queries, formats.*
* **Domain / Business Understanding:** `[0–4]` — *e.g., Translating real-world rules or user needs into working software.*


---

## Evaluation Profile: `[Facility / Tool Name]`

### Context & Unit of Analysis
* **Tool / Facility Name:** `[Name]`
* **Abstraction Layer:** `[Instruction Set / Query Language / General Language / IDE / ETL Platform / Turnkey CMS]`
* **Evaluation Boundary:** `[Core artifact alone | Typical ecosystem/stack — specify what is included]`

---

### Rubric A: Entry & Accessibility (The Floor)
*Evaluates how easily someone can start, understand, and operate the tool without specialized background.*
* **Setup & First Working Output:** `[0–4]` — *Time and effort from zero to a functional result.*
* **Cost & Hardware Barrier:** `[0–4]` — *Ability to run on standard hardware and free/accessible licensing.*
* **Conceptual & Syntax Forgiveness:** `[0–4]` — *Protection against syntax errors, jargon, and low-level traps.*
* **Learning Resources & Community:** `[0–4]` — *Availability of clear tutorials, examples, and troubleshooting help.*

---

### Rubric B: User Experience & Ergonomics (Day-to-Day Feel)
*Evaluates friction during active creation, inspection, and iteration.*
* **Feedback & Debugging Clarity:** `[0–4]` — *Quality of error messages, live previews, logs, and state inspection.*
* **Editing & Navigation Efficiency:** `[0–4]` — *Speed and comfort of writing, structuring, and refactoring work.*
* **Safe Experimentation:** `[0–4]` — *Ease of undoing mistakes, sandboxing changes, and avoiding destructive errors.*

---

### Rubric C: Non-Technical Autonomy (Low/No-Code & Domain Users)
*Evaluates what a non-programmer can accomplish independently.*
* **Creating From Scratch:** `[0–4]` — *Ability to build a complete, useful artifact without writing code.*
* **Configuring & Customizing:** `[0–4]` — *Ability to modify behavior, layout, or rules via UI/settings.*
* **Operational Self-Sufficiency:** `[0–4]` — *Ability to run, update, and maintain the result without developer intervention.*

---

### Rubric D: Technical Power & Engineering (The Ceiling)
*Evaluates depth, control, and software-engineering rigor for technical builders.*
* **Expressiveness & Granular Control:** `[0–4]` — *Ability to implement complex logic, edge cases, and performance tuning.*
* **Extensibility & Integration:** `[0–4]` — *Ability to connect with APIs, external data, libraries, and custom code.*
* **Engineering Workflow (VC, Testing, CI/CD):** `[0–4]` — *Support for text-based diffs, version control, automated tests, and team collaboration.*

---

### Rubric E: Production & Organizational Readiness (Enterprise Axis)
*Evaluates viability for critical business operations, teams, and long-term maintenance.*
* **Scalability & Runtime Reliability:** `[0–4]` — *Performance under load, concurrency, large data volumes, and uptime demands.*
* **Security, Governance & Auditability:** `[0–4]` — *Role-based access, secrets handling, compliance, and audit trails.*
* **Day-2 Maintainability & Exit Cost:** `[0–4]` — *Upgrade safety, hiring pool, long-term support, and freedom from lock-in.*


# example excel
## Rating Scale (`A–E`)

* **A — Seamless:** Invisible / zero cognitive load. Happens automatically without you even noticing it as a task.
* **B — Easy:** Can be learned within a couple of hours.
* **C — Moderate:** Can be learned within a couple of weeks.
* **D — Challenging:** Requires significant training time. Takes months to become decent, years to be expert.
* **E — Impossible:** Out of scope. You cannot do it without workarounds.

---

## Evaluation Profile: Microsoft Excel

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & First Working Output:** `A` — Open a workbook and type values or basic sums immediately; zero environment configuration.
* **Cost & Hardware Barrier:** `B` — Runs on any standard PC/Mac; requires a paid license, though widely pre-installed in workplaces.
* **Conceptual & Syntax Forgiveness:** `B` — Visual grid, autocomplete formula hints, and point-and-click cell references forgive most structural confusion early on.
* **Learning Resources & Community:** `A` — Ubiquitous tutorials, forums, built-in templates, and decades of examples for virtually any task.

---

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `C` — Immediate cell recalculation and Formula Evaluator help, but nested formulas and cryptic `#VALUE!` / `#REF!` errors become hard to trace.
* **Editing & Navigation Efficiency:** `B` — Fast keyboard shortcuts, drag-fill, and instant visual inspection for tabular data; becomes cramped when editing long formulas or VBA.
* **Safe Experimentation:** `C` — Multi-level Undo works for manual edits, but silent auto-formatting (e.g., dates/leading zeros) and accidental overwrites easily corrupt data without version diffs.

---

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `A` — Anyone can build a functional tracker, budget, or calculation sheet in minutes without programming knowledge.
* **Configuring & Customizing:** `B` — Formatting, conditional rules, charts, and PivotTables can be customized via menus within a few hours.
* **Operational Self-Sufficiency:** `B` — Users can run, update, and share workbooks independently without IT or developer support.

---

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `C` — Dynamic arrays, `LAMBDA`, Power Query, and VBA cover complex logic, though low-level memory/system control or modern software architecture is absent or clunky.
* **Extensibility & Integration:** `C` — Connects to CSVs, SQL databases, and web feeds via Power Query, but lacks native package management or clean REST/CLI integration without workarounds.
* **Engineering Workflow (VC, Testing, CI/CD):** `E` — Binary `.xlsx` files break text-based Git diffs, lack native unit-test frameworks, and cannot participate in standard CI/CD pipelines without external workarounds.

---

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `D` — Performance degrades sharply with volatile formulas, large row counts (hundreds of thousands of rows), or heavy multi-user concurrent edits.
* **Security, Governance & Auditability:** `D` — Workbook passwords are weak, cell-level audit trails are minimal, and logic/data are entangled in the same file.
* **Day-2 Maintainability & Exit Cost:** `D` — Inherited workbooks with undocumented cross-sheet formulas and legacy macros take months to untangle safely.

---

## Annex: Assumptions & Prerequisites

### Assumptions
* **Evaluation Boundary:** Native Microsoft Excel (Desktop M365) out of the box (formulas, PivotTables, Power Query, VBA), excluding third-party add-ins or external runtimes.
* **Workbook Scale:** Standard small-to-medium workbooks (under ~100,000 rows).

### Technical Prerequisites
* **Licensing & OS:** Active Microsoft 365 or standalone Excel license on Windows or macOS.
* **Hardware & Input:** Standard PC/Mac with local tabular data (`.xlsx`, `.csv`).

### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `C` — *Nested `IF`/`XLOOKUP`, dynamic arrays, or basic VBA/Power Query.*
* **Debugging & Troubleshooting:** `C` — *Tracing formula precedents/dependents and resolving `#N/A` or `#REF!` errors.*
* **System & Environment Setup:** `A` — *No setup required beyond opening the application.*
* **Data & Structure:** `C` — *Structuring flat tables, relational lookups, and PivotTables.*
* **Domain / Business Understanding:** `B` — *Translating operational or financial rules into grid formulas.*
