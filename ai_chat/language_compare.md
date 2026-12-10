# Standardized Software Facility Evaluations

## Rating Scale (`A–E`)

* **A — Seamless:** Invisible / zero cognitive load. Happens automatically without you even noticing it as a task.
* **B — Easy:** Can be learned within a couple of hours.
* **C — Moderate:** Can be learned within a couple of weeks.
* **D — Challenging:** Requires significant training time. Takes months to become decent, years to be expert.
* **E — Impossible:** Out of scope. You cannot do it without workarounds.

---

## 1. Evaluation Profile: Microsoft Excel

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `B` — Runs on any standard PC/Mac and opens immediately with zero configuration, though it requires a paid license.
* **Conceptual & Syntax Forgiveness:** `B` — Visual grid, autocomplete formula hints, and point-and-click cell references forgive most structural confusion early on.
* **Learning Resources & Community:** `A` — Ubiquitous tutorials, forums, built-in templates, and decades of examples for virtually any task.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `C` — Immediate cell recalculation and Formula Evaluator help, but nested formulas and cryptic `#VALUE!` / `#REF!` errors become hard to trace.
* **Editing & Navigation Efficiency:** `B` — Fast keyboard shortcuts, drag-fill, and instant visual inspection for tabular data; becomes cramped when editing long formulas or VBA.
* **Safe Experimentation:** `C` — Multi-level Undo works for manual edits, but silent auto-formatting (e.g., dates/leading zeros) and accidental overwrites easily corrupt data without version diffs.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `A` — Anyone can build a functional tracker, budget, or calculation sheet in minutes without programming knowledge.
* **Configuring & Customizing:** `B` — Formatting, conditional rules, charts, and PivotTables can be customized via menus within a few hours.
* **Operational Self-Sufficiency:** `B` — Users can run, update, and share workbooks independently without IT or developer support.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `C` — Dynamic arrays, `LAMBDA`, Power Query, and VBA cover complex logic, though low-level memory/system control or modern software architecture is absent or clunky.
* **Extensibility & Integration:** `C` — Connects to CSVs, SQL databases, and web feeds via Power Query, but lacks native package management or clean REST/CLI integration without workarounds.
* **Engineering Workflow (VC, Testing, CI/CD):** `E` — Binary `.xlsx` files break text-based Git diffs, lack native unit-test frameworks, and cannot participate in standard CI/CD pipelines without external workarounds.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `D` — Performance degrades sharply with volatile formulas, large row counts (hundreds of thousands of rows), or heavy multi-user concurrent edits.
* **Security, Governance & Auditability:** `D` — Workbook passwords are weak, cell-level audit trails are minimal, and logic/data are entangled in the same file.
* **Day-2 Maintainability & Exit Cost:** `D` — Inherited workbooks with undocumented cross-sheet formulas and legacy macros take months to untangle safely.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Native Microsoft Excel (Desktop M365) out of the box (formulas, PivotTables, Power Query, VBA), excluding third-party add-ins or external runtimes.
* **Workbook Scale:** Standard small-to-medium workbooks (under ~100,000 rows).

#### Technical Prerequisites
* **Licensing & OS:** Active Microsoft 365 or standalone Excel license on Windows or macOS.
* **Hardware & Input:** Standard PC/Mac with local tabular data (`.xlsx`, `.csv`).

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `C` — *Nested `IF`/`XLOOKUP`, dynamic arrays, or basic VBA/Power Query.*
* **Debugging & Troubleshooting:** `C` — *Tracing formula precedents/dependents and resolving `#N/A` or `#REF!` errors.*
* **System & Environment Setup:** `A` — *No setup required beyond opening the application.*
* **Data & Structure:** `C` — *Structuring flat tables, relational lookups, and PivotTables.*
* **Domain / Business Understanding:** `B` — *Translating operational or financial rules into grid formulas.*

---

## 2. Evaluation Profile: Neverwinter Nights Aurora Toolset

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `B` — Installs automatically alongside the base game (or Enhanced Edition) on standard consumer PCs; launches directly with zero external runtime configuration.
* **Conceptual & Syntax Forgiveness:** `B` — Tile-based area painting, drag-and-drop object placement, and the Script Wizard prevent syntax errors while building basic playable areas and quests.
* **Learning Resources & Community:** `B` — Extensive legacy documentation (NWN Lexicon), decades-old forum archives, and community modules remain available, though scattered across aging sites.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `C` — NWScript catches compile-time syntax errors immediately, and in-game testing is one click away, but runtime logic bugs require manual `SendMessageToPC` print-debugging.
* **Editing & Navigation Efficiency:** `C` — Visual 3D viewport and tree-structured conversation/blueprint editors work smoothly for small modules, though managing hundreds of scripts and dialogues in flat lists gets tedious.
* **Safe Experimentation:** `C` — Area baking and instant module playtesting allow rapid iteration, but `.mod` files are monolithic archives with no built-in undo history across saves or visual diffs.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `B` — Non-programmers can build playable dungeons, NPCs, branching dialogues, and fetch/kill quests within hours using the Conversation Editor and Script Wizard.
* **Configuring & Customizing:** `B` — Creature stats, loot tables, triggers, lighting, and encounter spawns are configured through structured property forms without touching code.
* **Operational Self-Sufficiency:** `B` — Creators can package, distribute, and host their `.mod` file locally or via the built-in server client without external infrastructure.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `C` — NWScript (C-like syntax) exposes deep control over game events, AI heartbeats, combat rules, and persistent variables, but lacks modern data structures (e.g., native arrays/maps) and core engine rendering overrides.
* **Extensibility & Integration:** `D` — Custom 2DA tables, hak paks (3D models/textures), and external database/OS hooks (NWNX) allow major expansion, but require complex file packaging or third-party binary injection.
* **Engineering Workflow (VC, Testing, CI/CD):** `E` — `.mod` archives bundle binary area data and compiled `.ncs` scripts into a single opaque file, breaking standard Git workflows, automated testing, and CI/CD without external unpacking workarounds.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `C` — Handles single-player campaigns and persistent multiplayer worlds (64+ players) reliably once optimized, though heavy `OnHeartbeat` scripts or large area counts degrade server tick rates.
* **Security, Governance & Auditability:** `D` — Module files lack role-based access control, audit logs, or multi-author merge safety; persistent server security relies on custom scripting and external NWNX plugins.
* **Day-2 Maintainability & Exit Cost:** `D` — Logic is fragmented across hundreds of tiny event-hook scripts (`OnEnter`, `OnUsed`, conversation nodes), making inherited modules slow to trace and impossible to port to another engine.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Evaluates the native **Aurora Toolset** (including the Area/Conversation Editors, Script Wizard, and built-in NWScript compiler) as shipped with *Neverwinter Nights* (2002 / Diamond / Enhanced Edition), excluding external C++ plugin frameworks (NWNX) or custom 3D modeling tools (Blender/3ds Max).
* **Project Scope:** Standard single-player adventure module or small-to-medium multiplayer persistent world.

#### Technical Prerequisites
* **Licensing & OS:** Owned copy of *Neverwinter Nights* (original Windows release or Enhanced Edition on Windows; Linux/macOS require Wine/compatibility layers for the Toolset).
* **Hardware & Assets:** Standard PC with the base game's tilesets, creature blueprints, and sound assets installed.

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `C` — *C-style procedural scripting (NWScript), event-driven hooks, conditionals, and local variable state tracking.*
* **Debugging & Troubleshooting:** `C` — *Resolving NWScript compiler errors, tracing quest-state flags, and log-based runtime debugging.*
* **System & Environment Setup:** `A` — *Zero environment setup beyond launching the bundled Toolset executable.*
* **Data & Structure:** `C` — *Structuring dialogue trees, quest journal states, blueprint palettes, and 2DA lookup tables.*
* **Domain / Business Understanding:** `B` — *Translating RPG pacing, D&D 3e rule mechanics, and narrative branching into playable encounters.*

---

## 3. Evaluation Profile: CapCut

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `A` — Available free across Web, Windows, macOS, iOS, and Android; installs or opens in browser immediately with zero codec or project-settings configuration required before dropping clips in.
* **Conceptual & Syntax Forgiveness:** `A` — Magnetic timeline, drag-and-drop transitions, pre-built templates, and one-click presets eliminate timeline-sync errors and technical jargon on day one.
* **Learning Resources & Community:** `A` — Massive ecosystem of built-in templates, short-form tutorials, and creator walkthroughs across TikTok, YouTube, and CapCut's own learning hub.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `B` — Real-time preview playback and instant visual/audio waveform feedback make edits immediately clear, though "Pro" feature paywall locks only surface at export time if unspotted earlier.
* **Editing & Navigation Efficiency:** `B` — Fast trimming, auto-captions, beat-syncing, and keyframe controls accelerate short-form workflows, though dense multi-track timelines feel cramped compared to full NLEs.
* **Safe Experimentation:** `B` — Non-destructive timeline edits, instant undo, and cloud project syncing across mobile/desktop allow risk-free iteration, though frequent UI updates occasionally shift tool locations.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `A` — Non-editors can assemble polished, captioned, music-synced videos within minutes using templates or simple drag-and-drop cuts.
* **Configuring & Customizing:** `B` — Filters, speed ramps, aspect ratios (`9:16`, `16:9`), text animations, and export presets (1080p/4K, 30/60fps) are customized via straightforward sliders and menus.
* **Operational Self-Sufficiency:** `A` — Users render locally or in-browser and publish directly to TikTok, YouTube, or Instagram in one click without external encoding tools.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `C` — Supports multi-layer compositing, keyframes, masking, chroma key, optical flow, and basic LUT/color wheels, but lacks node-based compositing, deep audio bus routing, and granular codec/color-space control (e.g., RAW/LOG pipelines).
* **Extensibility & Integration:** `D` — Closed proprietary ecosystem with no open plugin SDK, scripting API, or third-party extension support (limited to built-in cloud assets and first-party integrations).
* **Engineering Workflow (VC, Testing, CI/CD):** `E` — Proprietary project files and cloud-tethered state cannot be diffed in Git, scripted via CLI, or integrated into automated CI/CD rendering pipelines.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `C` — Handles short-form and mid-length 1080p/4K timelines smoothly via proxy playback, but struggles with long-form multi-camera projects, heavy nested timelines, and strict broadcast delivery specs.
* **Security, Governance & Auditability:** `D` — Consumer-first cloud account model with minimal enterprise RBAC, audit trails, or data-residency guarantees for sensitive corporate footage.
* **Day-2 Maintainability & Exit Cost:** `D` — Projects cannot be cleanly exported as XML/AAF/EDL timelines to professional NLEs (Premiere, DaVinci Resolve), locking editable timelines inside CapCut.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Evaluates **CapCut (Desktop & Mobile/Web ecosystem)** under its standard free tier (noting where Pro-badged AI/export features exist), excluding separate ByteDance generative portals (e.g., standalone Dreamina workflows).
* **Project Scope:** Social media content, marketing clips, tutorials, and short-to-medium web videos (under ~15–20 minutes).

#### Technical Prerequisites
* **Licensing & OS:** Free CapCut account/client on Windows 10+, macOS 12+, iOS, Android, or modern desktop browser (Chrome/Edge/Safari); optional CapCut Pro subscription for diamond-badged AI/UHD features.
* **Hardware & Input:** Consumer smartphone or PC with hardware video decoding/encoding and local or cloud-accessible media files (MP4, MOV, MKV, etc.).

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `A` — *Zero programming or scripting logic required.*
* **Debugging & Troubleshooting:** `B` — *Diagnosing muted tracks, mismatched frame rates/resolutions, or Pro-locked assets blocking export.*
* **System & Environment Setup:** `A` — *Installing an app or opening a browser tab.*
* **Data & Structure:** `B` — *Organizing multi-track video, audio, overlay, and caption layers sequentially on a timeline.*
* **Domain / Business Understanding:** `B` — *Understanding pacing, aspect ratios, hook timing, and platform delivery specs (TikTok, Reels, YouTube).*

---

## 4. Evaluation Profile: Microsoft Paint (MS Paint)

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `A` — Pre-installed on every Windows PC; opens instantaneously with zero installation, account login, or canvas setup required.
* **Conceptual & Syntax Forgiveness:** `A` — Direct pixel-canvas metaphor with self-explanatory icons (pencil, fill bucket, shapes, eraser) eliminates technical jargon and setup errors.
* **Learning Resources & Community:** `A` — Universally intuitive interface requiring virtually no documentation, backed by decades of basic guides and Windows 11 walkthroughs.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `B` — Every brushstroke, crop, or one-click AI background removal renders immediately on the canvas, though inspecting fine pixel edges requires manual zooming.
* **Editing & Navigation Efficiency:** `B` — Fast for quick crops, screenshot annotations, and basic layer stacking, but lacks custom keyboard shortcuts, brush dynamics, and precision selection tools.
* **Safe Experimentation:** `C` — Multi-level Undo (`Ctrl+Z`) and layer visibility/duplication help, but merged layers cannot be unmerged and saving as `.jpg` silently flattens transparency.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `A` — Anyone can paste a screenshot, draw annotations, crop, or generate a quick visual within seconds without training.
* **Configuring & Customizing:** `B` — Canvas dimensions, RGB/Hex colors, brush sizes, layers, and Cocreator AI styles are adjusted directly from the top toolbar.
* **Operational Self-Sufficiency:** `A` — Users save locally to standard image formats (`.png`, `.jpg`, `.bmp`) or copy-paste directly into documents and emails without external dependencies.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `D` — Windows 11 added layers, PNG transparency, and AI background removal/generation, but lacks adjustment layers, blend modes, vector paths, masks, and non-destructive filters.
* **Extensibility & Integration:** `E` — Closed utility with no plugin architecture, macro/scripting engine, or external tool hooks.
* **Engineering Workflow (VC, Testing, CI/CD):** `E` — Binary raster outputs (`.png`, `.bmp`) have no native project file format, CLI batch processing, or automated pipeline integration.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `D` — Lightweight and rock-solid for single low-to-medium resolution images, but slows down or lacks memory/color-management features (CMYK, 16-bit color) for print or high-resolution production.
* **Security, Governance & Auditability:** `E` — Purely local single-user utility with zero access controls, version history, or audit logging.
* **Day-2 Maintainability & Exit Cost:** `D` — Because Paint has no layered native project file (saving flattens to `.png`/`.jpg`), edited assets cannot be reopened with intact layer stacks for future revisions.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Evaluates modern **Microsoft Paint on Windows 11** (including layers, PNG transparency, one-click AI background removal, and Cocreator), excluding separate apps like Paint 3D or Microsoft Designer.
* **Project Scope:** Quick image annotations, screenshot markups, simple cutouts, and lightweight raster graphics.

#### Technical Prerequisites
* **Licensing & OS:** Windows 11 OS (Windows 10 legacy Paint lacks layers, transparency, and AI background removal); Microsoft account and AI credits required only for Image Creator/Cocreator.
* **Hardware & Input:** Standard Windows PC with mouse, touchpad, or stylus; local image file or clipboard image.

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `A` — *Zero programming or logical scripting required.*
* **Debugging & Troubleshooting:** `B` — *Checking active layer selection, undoing merged layers, and avoiding transparency loss when saving as JPEG.*
* **System & Environment Setup:** `A` — *Zero setup beyond launching the pre-installed Windows app.*
* **Data & Structure:** `B` — *Managing basic foreground/background layer stacking order and transparent PNG exports.*
* **Domain / Business Understanding:** `A` — *Translating simple visual communication needs (arrows, crops, cutouts) directly onto a canvas.*

---

## 5. Evaluation Profile: Oracle Database

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `D` — Installing, configuring instances, managing tablespaces/listeners, or provisioning cloud/on-prem clusters takes substantial setup effort, and commercial production licensing is complex and costly.
* **Conceptual & Syntax Forgiveness:** `C` — Standard SQL is familiar, and tools like SQL Developer or cloud consoles help, but relational constraints, transaction isolation, PL/SQL syntax, and strict types punish careless assumptions early on.
* **Learning Resources & Community:** `A` — Vast official documentation, certifications, enterprise training programs, and decades of community knowledge cover almost every scenario.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `C` — Rich execution plans, SQL error codes, alert logs, and diagnostic views give deep visibility, though interpreting optimizer plans and lock/latch contention takes serious practice.
* **Editing & Navigation Efficiency:** `C` — Querying and editing data in SQL clients or notebooks is straightforward once connected, while navigating large schemas, packages, and multi-tier configurations requires specialized IDE/admin tools.
* **Safe Experimentation:** `C` — Transactions (`COMMIT`/`ROLLBACK`), savepoints, and flash/recovery features protect data inside a session, but schema/data changes on shared or production instances require strict discipline and backups.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `D` — Non-technical users rarely spin up and model a database from scratch without DBA or developer assistance, though guided cloud wizards and natural-language/AI query helpers narrow simple read tasks.
* **Configuring & Customizing:** `D` — Tuning memory/storage parameters, backup policies, roles, partitions, and performance settings requires specialized database knowledge.
* **Operational Self-Sufficiency:** `D` — Routine querying can be self-served once credentials and views exist, but patching, upgrades, failover, and capacity management typically require dedicated DBAs or platform teams.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `A` — Converged engine supporting relational SQL, PL/SQL, JSON, spatial, graph, and vector search alongside fine-grained transaction control, partitioning, and indexing.
* **Extensibility & Integration:** `B` — Deep drivers, PL/SQL packages, external tables, sharding, and cloud/multicloud integrations (OCI, AWS, Azure, Google Cloud) support complex enterprise architectures.
* **Engineering Workflow (VC, Testing, CI/CD):** `C` — DDL/DML scripts, Liquibase/Flyway, and SQLcl/CI pipelines work well for schema migrations, though live database state, seed data, and environment drift still need careful test orchestration.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `A` — Built for high-concurrency OLTP, large datasets, high availability, zero-data-loss protection, and distributed/clustered topologies.
* **Security, Governance & Auditability:** `A` — Mature enterprise security controls including encryption, fine-grained access/masking, auditing, SQL firewalling, and compliance features.
* **Day-2 Maintainability & Exit Cost:** `D` — High operational maturity for long-lived systems, but deep reliance on proprietary SQL extensions, PL/SQL, and Oracle-specific features creates high migration and exit costs.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Evaluates **Oracle Database** (current enterprise/AI releases such as Oracle Database 26ai / 19c across on-premises, cloud, and autonomous deployments) as a database management system, excluding external application frameworks.
* **Workbook/Dataset Scale:** Targets multi-user transactional (OLTP), analytical/converged, or enterprise workloads rather than throwaway single-user scratchpads.

#### Technical Prerequisites
* **Licensing & OS:** Supported OS (such as Linux or Windows) or cloud tenancy, plus an appropriate Oracle license/subscription (free developer/express options exist only for non-production/limited use).
* **Hardware & Input:** Sufficient CPU, RAM, storage IOPS, and network access for the target workload, with structured or semi-structured data to store and query.

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `C` — *Writing SQL queries, joins, aggregations, constraints, and basic procedural logic (such as PL/SQL).*
* **Debugging & Troubleshooting:** `C` — *Reading SQL/runtime errors, checking execution plans, and isolating failed queries or locks.*
* **System & Environment Setup:** `D` — *Configuring database connections, users/privileges, storage/instances, or cloud/network settings.*
* **Data & Structure:** `C` — *Designing normalized tables, keys, indexes, data types, and JSON/relational structures.*
* **Domain / Business Understanding:** `C` — *Translating business entities, integrity rules, and reporting/transaction needs into schemas and queries.*

---

## 6. Evaluation Profile: Scratch

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `A` — Free, browser-based (with an optional offline desktop app), requires zero installation or account creation to open the editor and start snapping blocks together.
* **Conceptual & Syntax Forgiveness:** `A` — Snap-together visual blocks physically prevent syntax errors, typos, and mismatched brackets while making control flow and event triggers immediately legible.
* **Learning Resources & Community:** `A` — Built-in interactive tutorials, starter project cards, educator guides, and a massive library of remixable public projects cover almost every beginner mechanic.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `B` — Live stage execution highlights active scripts with a yellow glow and displays variable/list watchers in real time, though diagnosing race conditions across concurrent sprites takes manual stepping.
* **Editing & Navigation Efficiency:** `B` — Drag-and-drop block palettes, integrated costume/sound editors, and right-click duplication feel effortless for small projects, but large scripts with dozens of blocks become tedious to scroll and organize.
* **Safe Experimentation:** `B` — Clicking any block stack runs it immediately without compiling, and public projects can be remixed non-destructively, though undo history resets per sprite/costume switch and lacks visual diffs.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `A` — Beginners, kids, and non-programmers can build interactive stories, animations, and playable arcade games within an hour using built-in sprites and sounds.
* **Configuring & Customizing:** `A` — Sprite costumes, backdrops, sound effects, and hardware extensions (micro:bit, LEGO, webcam motion) are customized through simple visual tabs and menus.
* **Operational Self-Sufficiency:** `A` — Creators share, embed, and run projects directly in the browser with a single click—no hosting, build steps, or deployment pipeline required.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `D` — Covers loops, conditionals, events, clones, custom blocks (procedures), and basic lists, but lacks first-class functions/objects, nested data structures, file I/O, and low-level memory or network control.
* **Extensibility & Integration:** `D` — Limited to official curated hardware/translation extensions; custom third-party plugins, arbitrary REST APIs, or external libraries require unsupported community mods (e.g., TurboWarp).
* **Engineering Workflow (VC, Testing, CI/CD):** `E` — `.sb3` project files are zipped JSON/asset archives without native text diffs, unit-testing frameworks, package managers, or CI/CD integration.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `D` — Fixed `480×360` stage resolution, ~30 FPS cap, 300-clone limit, and single-threaded browser execution stall on complex physics or data-heavy workloads.
* **Security, Governance & Auditability:** `E` — Educational/public-sharing platform with no enterprise RBAC, private organizational governance, secrets management, or audit logging.
* **Day-2 Maintainability & Exit Cost:** `D` — Logic scattered across dozens of individual sprites and broadcast messages becomes hard to trace at scale, and projects cannot be cleanly exported to production languages without manual rewrites.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Evaluates standard **Scratch 3.0** (MIT web editor and official offline desktop app) out of the box, excluding third-party modified runtimes or compilers (such as TurboWarp or Leopard).
* **Project Scope:** Interactive animations, educational simulations, prototypes, and 2D games up to moderate complexity.

#### Technical Prerequisites
* **Licensing & OS:** Free under Scratch's open terms; runs in any modern desktop or tablet web browser (Chrome, Firefox, Safari, Edge) or via the offline app on Windows, macOS, ChromeOS, and Android.
* **Hardware & Input:** Standard consumer PC, Chromebook, or tablet with internet access (for web use/sharing) and optional built-in sprites/audio or local image/sound files.

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `B` — *Event-driven triggers, loops, conditionals, coordinate math, variables, and message broadcasts.*
* **Debugging & Troubleshooting:** `B` — *Watching live variable monitors, isolating sprite scripts, and tracing timing/broadcast conflicts.*
* **System & Environment Setup:** `A` — *Zero setup required beyond opening a browser URL.*
* **Data & Structure:** `B` — *Managing scalar variables, single-dimension lists, and per-sprite local vs. global state.*
* **Domain / Business Understanding:** `B` — *Translating game rules, animation timing, or interactive story flows into event-driven sprite behaviors.*

---

## 7. Evaluation Profile: Doom II Level Editor (Ultimate Doom Builder)

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `B` — Free and open-source on Windows (with native Linux Flatpak builds available); requires pointing the game configuration to a local `DOOM2.WAD` (or `freedoom2.wad`) and a source port executable before your first test run.
* **Conceptual & Syntax Forgiveness:** `C` — Drawing 2D sectors and adjusting floor/ceiling heights in 3D Visual Mode feels immediate, though Doom's 2.5D engine rules (one-sided vs. two-sided linedefs, missing textures/HOMs, sector tags, and vanilla static limits) trip up newcomers.
* **Learning Resources & Community:** `A` — Over three decades of Doomworld forums, ZDoom Wiki documentation, video series, and thousands of open `.wad` maps to inspect directly.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `B` — Real-time OpenGL 3D Visual Mode previews lighting, slopes, and textures instantly, and the built-in Map Analysis tool (`F4`) flags unclosed sectors, missing textures, and invalid tags before launching.
* **Editing & Navigation Efficiency:** `B` — Fast 2D grid drawing, automatic sector splitting/merging, texture auto-alignment, and single-key (`F9`) live playtesting in your chosen source port make iteration very brisk.
* **Safe Experimentation:** `B` — Deep multi-level undo/redo and automatic timestamped `.backup` WAD saves protect against geometry mistakes, though binary `.wad` lumps lack visual diff tools.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `B` — Non-programmers can draw rooms, place monsters/weapons, and wire doors, lifts, and crushers within a couple of hours using built-in linedef action presets.
* **Configuring & Customizing:** `B` — Sector brightness, floor/ceiling flats, monster skill flags, sound-blocking lines, and Boom/UDMF trigger properties are configured through structured dialog forms.
* **Operational Self-Sufficiency:** `B` — Creators save self-contained `.wad` (or `.pk3`) files and distribute them directly for single-player or multiplayer source ports without external servers or build pipelines.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `B` — Supports classic Doom/Boom formats up to full UDMF (Universal Doom Map Format) with 3D floors, dynamic lights, slopes, ACS scripting, and ZScript/DECORATE actor definitions.
* **Extensibility & Integration:** `C` — Includes an integrated UDBScript JavaScript automation API and custom game-configuration files, though custom textures, sprites, and audio still rely on pairing with a companion WAD manager (such as SLADE 3).
* **Engineering Workflow (VC, Testing, CI/CD):** `D` — Standard `.wad` files are monolithic binary containers that break line-by-line Git diffs and automated CI/CD unless unpacked into directory-structured `.pk3` workflows with text-based UDMF maps.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `B` — Built-in node builders (ZDBSP) compile massive slaughter-maps and intricate UDMF worlds reliably, provided authors respect their target port's performance and static limits.
* **Security, Governance & Auditability:** `E` — Community hobbyist desktop tool with zero user authentication, role-based access control, or audit logging.
* **Day-2 Maintainability & Exit Cost:** `C` — Unmarked sector tags and sprawling voodoo-doll conveyor logic in complex maps take time to reverse-engineer, though open WAD/UDMF specs ensure maps remain readable decades later.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Evaluates **Ultimate Doom Builder (UDB)**—the modern standard descendant of the *Doom Builder* family for editing *Doom II* levels—excluding external asset/lump editors (SLADE 3) and the 1990s MS-DOS command-line tools (DEU/DETH).
* **Project Scope:** Custom single-player or multiplayer *Doom II* maps ranging from vanilla-compatible levels to modern GZDoom/Boom source-port releases.

#### Technical Prerequisites
* **Licensing & OS:** Free/open-source editor running on Windows (64-bit/32-bit) or Linux via Flatpak (OpenGL 3.3+ GPU required); requires a legally owned `DOOM2.WAD` (or open `freedoom2.wad`) and a compatible source port (e.g., GZDoom, DSDA-Doom, PrBoom+).
* **Hardware & Input:** Standard desktop/laptop with mouse and keyboard (heavily shortcut-driven for 2D/3D mode switching).

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `B` — *Configuring trigger-action pairs (`W1`/`WR`/`S1`/`SR`), sector tags, voodoo-doll conveyor logic, or optional ACS scripts.*
* **Debugging & Troubleshooting:** `B` — *Interpreting Map Analysis checks, fixing unclosed sectors, missing textures (Hall of Mirrors), and blocked monster paths.*
* **System & Environment Setup:** `B` — *Linking IWAD resources, node builders, and target source-port executables in Game Configurations.*
* **Data & Structure:** `C` — *Understanding Doom's vertex–linedef–sidedef–sector geometry hierarchy and tag-linking relationships.*
* **Domain / Business Understanding:** `B` — *Translating combat pacing, ammo/health economy, sightlines, and monster infighting into spatial encounters.*

---

## 8. Evaluation Profile: Adobe Photoshop

### Rubric 1: Entry & Accessibility (The Floor)
* **Setup & Access Barrier:** `C` — Requires a paid Creative Cloud subscription, Creative Cloud Desktop installer, account login, and generative credit awareness on a reasonably capable PC/Mac.
* **Conceptual & Syntax Forgiveness:** `C` — Guided tooltips, contextual taskbars, and the conversational AI Assistant help newcomers, but raster vs. vector layers, masks, selections, blend modes, and Smart Objects overwhelm beginners quickly.
* **Learning Resources & Community:** `A` — Unmatched ecosystem of official tutorials, built-in Discover walkthroughs, courses, and decades of community guides for every niche.

### Rubric 2: User Experience & Ergonomics (Day-to-Day Feel)
* **Feedback & Debugging Clarity:** `C` — Live canvas previews and History states show visual changes immediately, though diagnosing why an edit failed (active mask vs. pixel layer, locked channel, Smart Object boundaries, or clip masks) trips up non-experts.
* **Editing & Navigation Efficiency:** `C` — Deeply customizable workspaces, Actions, and keyboard shortcuts make seasoned operators extraordinarily fast, while dense menus and dozens of modal panels slow down occasional users.
* **Safe Experimentation:** `B` — Non-destructive Adjustment Layers, Smart Objects, layer masks, History snapshots, and Cloud Document version history allow fearless iteration once disciplined habits are formed.

### Rubric 3: Non-Technical Autonomy (Low/No-Code & Domain Users)
* **Creating From Scratch:** `B` — One-click background removal, Generative Fill/Expand, Harmonize, and natural-language AI Assistant commands let non-designers assemble clean composites and marketing visuals within hours.
* **Configuring & Customizing:** `C` — Adjusting brushes, adjustment layers (Curves, Clarity & Dehaze, Color Balance), typography, and export presets takes weeks of practice to master cleanly.
* **Operational Self-Sufficiency:** `B` — Users export directly to web, social, or print formats (`PNG`, `JPG`, `WebP`, `TIFF`, `PDF`) and share review links via Creative Cloud without developer or IT help.

### Rubric 4: Technical Power & Engineering (The Ceiling)
* **Expressiveness & Granular Control:** `A` — Industry-benchmark pixel, mask, channel, 16/32-bit color, CMYK/ICC profile, Camera Raw, generative partner models (Firefly, Topaz, Flux), and non-destructive compositing control.
* **Extensibility & Integration:** `B` — Modern UXP (Unified Extensibility Platform) JavaScript plugins/scripts, legacy ExtendScript/Actions, tight Adobe suite round-tripping (Lightroom, Illustrator, After Effects), and cloud Photoshop REST APIs.
* **Engineering Workflow (VC, Testing, CI/CD):** `D` — `.psd` and `.psb` files are large binary blobs that resist line-based Git diffs and unit tests, though UXP scripts and Adobe's cloud Photoshop API enable headless batch automation.

### Rubric 5: Production & Organizational Readiness (Enterprise Axis)
* **Scalability & Runtime Reliability:** `B` — Handles massive multi-gigabyte `.psb` canvases, high-DPI print layouts, and GPU-accelerated filters reliably on workstation hardware, though complex documents demand heavy RAM and scratch-disk headroom.
* **Security, Governance & Auditability:** `B` — Creative Cloud for Enterprise provides SSO, admin license/asset governance, Content Credentials (C2PA provenance), and Cloud Document version history, though local `.psd` files lack granular cell/layer audit logs.
* **Day-2 Maintainability & Exit Cost:** `C` — Cleanly named layer stacks and Smart Objects are maintainable across teams, but complex `.psd` effects, adjustment layers, and UXP workflows suffer partial fidelity loss if migrated to non-Adobe tools.

### Annex: Assumptions & Prerequisites

#### Assumptions
* **Evaluation Boundary:** Evaluates **Adobe Photoshop (Desktop 2026 / v27.x)** including native raster/vector tools, Camera Raw, integrated AI tools (Firefly, Harmonize, Topaz upscaling, AI Assistant), and UXP scripting, excluding standalone Lightroom or Illustrator workflows.
* **Project Scope:** Commercial photo retouching, multi-layer compositing, print/web asset production, and automated batch image pipelines.

#### Technical Prerequisites
* **Licensing & OS:** Active Adobe Creative Cloud subscription (Photography, Single App, or Creative Cloud Pro plan with monthly generative credit allocation) on Windows 10/11 or macOS.
* **Hardware & Input:** Multi-core PC/Mac with dedicated GPU acceleration, 16 GB+ RAM (32 GB+ recommended for heavy composites), fast SSD scratch disk, and optional pen tablet.

#### User Profile Prerequisites (Core Capabilities)
* **Logic & Programming:** `B` — *Zero code needed for interactive editing; `C` if automating batch pipelines via Actions or UXP JavaScript.*
* **Debugging & Troubleshooting:** `C` — *Diagnosing active layer/mask focus, blend mode interactions, color profile mismatches, and Smart Object edit states.*
* **System & Environment Setup:** `B` — *Installing Creative Cloud Desktop, configuring GPU/scratch-disk preferences, and managing color profiles.*
* **Data & Structure:** `C` — *Organizing non-destructive layer hierarchies, masks, channels, Smart Objects, and linked assets.*
* **Domain / Business Understanding:** `C` — *Translating visual direction, color spaces (sRGB vs. CMYK), resolution/DPI, and brand constraints into production-ready assets.*
