# Activity Log

**Robert Boettcher** (Sternenfisch / [RobertBoettcherSF](https://github.com/RobertBoettcherSF))

Public project status for this site. Figures were last checked against the public GitHub account on **2026-11-29**; figures from an earlier check carry their own date. Dated notes are in [Sternenfisch-Diary](https://github.com/RobertBoettcherSF/Sternenfisch-Diary), public as of **2026-11-06**.

**LLM usage disclosure:** AI assistance was used for these projects. Where a repository names the assistant, that credit is repeated in the entry.

## Current status

The Wikipedia [List of Algorithms](https://en.wikipedia.org/wiki/List_of_algorithms) survey in Ada was marked done on this page on **2026-09-20**, as one public repository per sheet. Those sheets have since been gathered into one repository, and the matching per-sheet repositories are archived. Work after that is SPARK proof records on the consolidated catalog, then separate software projects and the Manifest, [Make Sure Nothing Breaks](https://github.com/RobertBoettcherSF/make-sure-nothing-breaks).

- **Catalog.** [Ada-Algorithms](https://github.com/RobertBoettcherSF/Ada-Algorithms) (created 2026-09-24, last push 2026-10-11) holds **1,838** algorithm folders. On 2026-11-05 the account had **2,062** public repositories, of which **1,838** were archived: **929** named `Ada-SPARK-…` and **909** other names starting with `Ada-`. Archived copies stay on GitHub; further sheet work is in the monorepo.
- **SPARK proofs.** The monorepo proof index, last regenerated **2026-10-11**, records **522** Silver-proven non-trivial folders and **91** folders training-ready under rule v1. Counts and what they mean are below.
- **Since 2026-10-16.** Browser and Ada/WebAssembly projects, simulations, a logistics demo, and the Manifest, [Make Sure Nothing Breaks](https://github.com/RobertBoettcherSF/make-sure-nothing-breaks).
- **Manifest.** [Make Sure Nothing Breaks](https://github.com/RobertBoettcherSF/make-sure-nothing-breaks) (`make-sure-nothing-breaks`) is the Manifest: Alpha 3 of *Make Sure Nothing Breaks: Rebuilding the Foundations of Machine Intelligence*. README byline: Robert Boettcher, written with GrokBot. CC BY 4.0. Created 2026-10-23, last push 2026-10-29.

## Software projects and the Manifest

Newest first. Figures for this list were checked on **2026-11-29**. Live links are GitHub Pages URLs that responded on 2026-11-29, or the URL published in that repository's README.

| Published | Project | What is public |
| --- | --- | --- |
| 2026-11-29 | [rainpocket](https://github.com/RobertBoettcherSF/rainpocket) ([live](https://robertboettchersf.github.io/rainpocket/)) | RainPocket, an open solar-electric zaï-pit drill: an independent redesign inspired by Practica's Zainer. A Plain Ada controller, compiled to WebAssembly, drives the live 3D simulation; blueprints are parametric OpenSCAD. Written with Grok Bot. Software MIT; hardware design CERN-OHL-P-2.0. |
| 2026-11-28 | [ada-go](https://github.com/RobertBoettcherSF/ada-go) ([live](https://robertboettchersf.github.io/ada-go/)) | A Go (baduk / weiqi) engine in Plain Ada, compiled to WebAssembly. The browser page only draws. v0.6 plays legal Go on 9×9, 13×13 and 19×19, with MCTS/UCT in a Web Worker. Written with Grok Bot. MIT. |
| 2026-11-27 | [neuralese-ada](https://github.com/RobertBoettcherSF/neuralese-ada) ([live](https://robertboettchersf.github.io/neuralese-ada/)) | Plain Ada tools for neuralese, the dense vectors models use when they reason or talk without words. v0.3 imports hidden-state dumps, compares vectors, and quantises them to symbols and back. The live page is the design document. Written with Grok Bot. MIT. |
| 2026-11-26 | [ada-chess](https://github.com/RobertBoettcherSF/ada-chess) ([live](https://robertboettchersf.github.io/ada-chess/)) | A chess engine in Plain Ada, compiled to WebAssembly, with a browser window laid out like Fritz 5. Pieces are Unicode glyphs. v0.11 Auto players search in a Web Worker. Written with Grok Bot. MIT. |
| 2026-11-26 | [snake-clone](https://github.com/RobertBoettcherSF/snake-clone) ([live](https://robertboettchersf.github.io/snake-clone/)) | Snake on one page. The grid, movement, pellets, collisions, score and auto-player are Plain Ada, compiled to WebAssembly; JavaScript only draws. GNATprove reports no run-time errors in the Ada core; one Gold-level check remains open. MIT. |
| 2026-11-25 | [hunter-swarm](https://github.com/RobertBoettcherSF/hunter-swarm) ([live](https://robertboettchersf.github.io/hunter-swarm/)) | A self-playing maze chase: one score-hunting eater against four ghosts that play as a team. The rules, the maze and the pieces are original. The game logic is plain Ada, compiled to WebAssembly; the page only draws. MIT. |
| 2026-11-24 | [ai-island](https://github.com/RobertBoettcherSF/ai-island) ([live](https://robertboettchersf.github.io/ai-island/)) | A small island world in Plain Ada that any AI agent can play through a command line or the browser. MIT. |
| 2026-11-22 | [ADA-Hood-Simulator](https://github.com/RobertBoettcherSF/ADA-Hood-Simulator) | Now the Ada port of [Hood-Simulator](https://github.com/RobertBoettcherSF/Hood-Simulator) (steps 1-7 built): a browser strategy game set in Saint Volstead, 1932. The simulation is plain Ada 2022 with contracts, compiled to WebAssembly; TypeScript only draws. MIT. |
| 2026-11-21 | [bardo-visualization](https://github.com/RobertBoettcherSF/bardo-visualization) | An interactive tour of the Bardo states. The clock, the curves and the mantra syllables are Plain Ada, compiled to WebAssembly. MIT. |
| 2026-11-20 | [ada-fractal-explorer](https://github.com/RobertBoettcherSF/ada-fractal-explorer) ([GitHack](https://raw.githack.com/RobertBoettcherSF/ada-fractal-explorer/main/dist/index.html)) | A Mandelbrot explorer whose mathematics is plain Ada, compiled to WebAssembly. A small analogue of fractal-garden, not a port of that code. MIT. |
| 2026-11-20 | [ada-density-explorer](https://github.com/RobertBoettcherSF/ada-density-explorer) ([GitHack](https://raw.githack.com/RobertBoettcherSF/ada-density-explorer/main/index.html)) | An interactive page for learning physical density by moving sliders and watching the picture move with the numbers. Every calculation is Plain Ada, compiled to WebAssembly. No licence selected for the original source. |
| 2026-11-19 | [poncelet](https://github.com/RobertBoettcherSF/poncelet) | Design draft for a commercial desktop game engine and editor for Steam, with its core in Plain Ada. Projective geometry, fractals and density are first-release features. No code yet. All rights reserved. |
| 2026-11-14 | [godel-escher-bach](https://github.com/RobertBoettcherSF/godel-escher-bach) ([live](https://robertboettchersf.github.io/godel-escher-bach/)) | A browser companion to the themes of Gödel, Escher, Bach, one chapter at a time. The words and pictures are original. The rules are Ada compiled to WebAssembly. MIT. |
| 2026-11-14 | [holographic-principle](https://github.com/RobertBoettcherSF/holographic-principle) ([live](https://robertboettchersf.github.io/holographic-principle/)) | A child-friendly guided tour of the holographic principle. The physics is Ada compiled to WebAssembly; JavaScript only draws. MIT. |
| 2026-11-10 | [Megacorp-Simulator](https://github.com/RobertBoettcherSF/Megacorp-Simulator) ([GitHack](https://raw.githack.com/RobertBoettcherSF/Megacorp-Simulator/master/web/index.html)) | A campaign of generated cities, written in Ada 2012. The browser page draws what the Ada module computes. Version 0.28.0. MIT. |
| 2026-11-10 | [ADA-Megacorp-Simulator](https://github.com/RobertBoettcherSF/ADA-Megacorp-Simulator) | A headless simulation written in Ada, with a thin browser page that draws what the Ada program has already exported. Version 0.8.0. MIT. |
| 2026-11-10 | [Hood-Simulator](https://github.com/RobertBoettcherSF/Hood-Simulator) | A Prohibition-era crime strategy game: plan a gang's week at the desk, then watch it play out on the streets of a 3D city. Fan reimagining, built with Grok Bot. MIT. |
| 2026-11-09 | [Ada-Ark-Two-Simulator](https://github.com/RobertBoettcherSF/Ada-Ark-Two-Simulator) ([GitHack](https://raw.githack.com/RobertBoettcherSF/Ada-Ark-Two-Simulator/main/web/index.html)) | A browser walk-through and simulation of Ark Two, the community fallout shelter in Ontario built by Bruce M. Beach, shown in its ideal working state. Simulation logic in Ada. |
| 2026-11-08 | [ada-technological-horizons](https://github.com/RobertBoettcherSF/ada-technological-horizons) ([GitHack](https://rawcdn.githack.com/RobertBoettcherSF/ada-technological-horizons/1c5ab1f82cfd4623df6862eda4eb18b8d01efbd5/dist/index.html)) | An independent interactive exploration inspired by Stanisław Lem's Summa Technologiae. Original educational software, not an official edition. Calculators run in Ada compiled to WebAssembly. Release 0.1.37. No code licence selected. |
| 2026-11-07 | [wish-app-demo](https://github.com/RobertBoettcherSF/wish-app-demo) | Synthetic Wish App v0.3.0 static demo for the browser. The application source and its history stay in the private draft. This build contains no personal wishes, names, media or accounts. |
| 2026-11-06 | [eva-planner-ada](https://github.com/RobertBoettcherSF/eva-planner-ada) ([GitHack](https://raw.githack.com/RobertBoettcherSF/eva-planner-ada/main/dist/index.html?v=3)) | An independent Ada analogue of exploration-planning ideas: one EVA, two walkers, stations and points of interest on an invented map. Not a NASA product and not a fork of nasa/aegis. |
| 2026-11-06 | [core-flight-ada](https://github.com/RobertBoettcherSF/core-flight-ada) ([GitHack](https://raw.githack.com/RobertBoettcherSF/core-flight-ada/main/dist/index.html?v=14)) | Core Flight Ada: an independent Ada analogue of a cFS-style flight executive (a cyclic tick, a software bus, events, time, tables, a sample application, and a browser splash and console). Not a NASA product and not a fork of nasa/cFS. |
| 2026-11-06 | [interactive-formulas](https://github.com/RobertBoettcherSF/interactive-formulas) ([live](https://robertboettchersf.github.io/interactive-formulas/)) | A learning lab (page title Syllabus-Repo) for understanding relationships by changing values and following calculations. Chemistry, mathematics, physics and computer science cards, in UK English, German, Spanish and French. Visible stamp version 0.12. |
| 2026-11-06 | [Sternenfisch-Diary](https://github.com/RobertBoettcherSF/Sternenfisch-Diary) | Public diary — dated notes on Ada/SPARK, software, Fieldnotes, and books. |
| 2026-11-05 | [ada-ai-amplifier](https://github.com/RobertBoettcherSF/ada-ai-amplifier) ([live](https://robertboettchersf.github.io/ada-ai-amplifier/)) | Readable AI building blocks. Tensor kernels in SPARK, surrounding logic in plain Ada, drawing in the browser via WebAssembly. Visible stamp **v0.8.0-weights**. Created 2026-11-04. MIT. |
| 2026-11-03 | [irlmaier-simulation](https://github.com/RobertBoettcherSF/irlmaier-simulation) ([live](https://robertboettchersf.github.io/irlmaier-simulation/)) | README text: simulation after Conrad Adlmaier, „Blick in die Zukunft“ (1950–1961). |
| 2026-11-03 | [ui-mockups](https://github.com/RobertBoettcherSF/ui-mockups) ([live](https://robertboettchersf.github.io/ui-mockups/)) | Standalone HTML/CSS/JS interface mockups in DE/EN/ES/FR. Language and region follow the flag. Texts come from a small Ada core compiled to WebAssembly. Created 2026-10-23. MIT. |
| 2026-10-31 | [Jenseits-App](https://github.com/RobertBoettcherSF/Jenseits-App) ([GitHack](https://raw.githack.com/RobertBoettcherSF/Jenseits-App/main/index.html?v=5)) | Unofficial demo shell (splash + shell) for the Einblicke-ins-Jenseits channel. README: the page is not the channel, and this stand is placeholders after the splash. |
| 2026-10-30 | [colony4x](https://github.com/RobertBoettcherSF/colony4x) ([live](https://robertboettchersf.github.io/colony4x/)) | Clean-room browser 4X. README: built with assistance from Grok Bot; names and text are original. MIT. |
| 2026-10-29 | [spectrum-analyzer](https://github.com/RobertBoettcherSF/spectrum-analyzer) ([live](https://robertboettchersf.github.io/spectrum-analyzer/)) | Spectrum analyzer whose signal processing is Ada compiled to WebAssembly, including a ripple-control demo. JavaScript draws. MIT. |
| 2026-10-29 | [murmuration-spark](https://github.com/RobertBoettcherSF/murmuration-spark) ([live](https://robertboettchersf.github.io/murmuration-spark/)) | Reynolds boids (separation, alignment, cohesion) in Ada/SPARK, proved with GNATprove to SPARK Gold, run in the browser via WebAssembly. MIT. |
| 2026-10-29 | **Manifest:** [make-sure-nothing-breaks](https://github.com/RobertBoettcherSF/make-sure-nothing-breaks) | The Manifest. Alpha 3 essay: *Make Sure Nothing Breaks: Rebuilding the Foundations of Machine Intelligence*. README byline: Robert Boettcher, written with GrokBot. CC BY 4.0. Created 2026-10-23. |
| 2026-10-26 | [symmetry-visualizations](https://github.com/RobertBoettcherSF/symmetry-visualizations) ([live](https://robertboettchersf.github.io/symmetry-visualizations/dist/)) | 16 animated visualizations in plain Ada compiled to WebAssembly, for Ada students. MIT. |
| 2026-10-20 | [Diary-Sim](https://github.com/RobertBoettcherSF/Diary-Sim) ([live](https://robertboettchersf.github.io/Diary-Sim/)) | Deterministic language-development simulation in Ada 2022. Four beings keep diaries, teach and coin words, and grow a shared vocabulary. The live page is an in-memory WebAssembly preview; JavaScript only draws. |
| 2026-10-17 | [Logistic-Manager](https://github.com/RobertBoettcherSF/Logistic-Manager) ([live](https://robertboettchersf.github.io/Logistic-Manager/)) | Swift Drive, a synthetic Benin City ride demo. The live page runs one sample trip in Ada compiled to WebAssembly; the page only draws. The two-phone prototype (plain HTML/CSS/JS, small Node sync server) remains in the repository for local use. |
| 2026-10-16 | [logistics-manager-demo](https://github.com/RobertBoettcherSF/logistics-manager-demo) ([live](https://robertboettchersf.github.io/logistics-manager-demo/)) | Logistics manager UI demo. |

## Ada catalog and SPARK proofs

[Ada-Algorithms](https://github.com/RobertBoettcherSF/Ada-Algorithms) is the consolidated catalog: one folder per algorithm, grouped by topic and level (`<topic>/Ada/…`, `<topic>/SPARK2/…`, and the other SPARK levels). MIT. Its README describes the folders as educational sheets, and names larger projects that stay outside it: Logistics, Rule-30, and Blauer Sand / `lern_engine`.

[`TOPICS.md`](https://github.com/RobertBoettcherSF/Ada-Algorithms/blob/main/TOPICS.md) counts **12,703** files in the topic tree (Ada 6,024, SPARK1 0, SPARK2 6,218, SPARK3 16, SPARK4 445) and **1,838** source sheet repositories walked.

The headline table is generated by `make proof-index`. The monorepo README says those numbers are written by that command from the build and proof records. Last published regeneration: **2026-10-11**.

| Record | Folders |
| --- | ---: |
| Algorithm folders (duplicates counted once) | 1838 |
| Silver-proven, non-trivial (not stubs, more than 3 checks) | 522 |
| Training-ready under rule v1 (2026-10-11) | 91 confirmed + 0 pending re-score |
| Training-ready under the previous rule | 321 |
| Open findings (`tools/vv/findings.csv`) | 12 |
| Implementation candidates (stubs; `docs/IMPLEMENT.md`) | 129 |

In that README, Silver means proved free of run-time errors. The same README treats a correct answer as a separate claim. Training-ready under rule v1 is the stricter published bar (held-out tests, a proof pass, clean GNAT 12 and GNAT 14 builds, and the other gates in [`docs/VV.md`](https://github.com/RobertBoettcherSF/Ada-Algorithms/blob/main/docs/VV.md)). Per-folder rows are in [`PROOFS.md`](https://github.com/RobertBoettcherSF/Ada-Algorithms/blob/main/PROOFS.md). Open hard problems are in [`docs/HANDOVER.md`](https://github.com/RobertBoettcherSF/Ada-Algorithms/blob/main/docs/HANDOVER.md).

Commits from the monorepo's creation on 2026-09-24 through 2026-10-11 are the public record of the move into topic folders and of the proof, rescore, and handover sessions. The 2026-09-20 scores on this page (connected-component labeling, median filtering, Cooley–Tukey FFT, PN-Counter, and the other featured `Ada-SPARK-*` sheets) belong to repositories that are now archived. The index above is the later measurement.

## Still in their own repositories

These stayed unarchived. Dates are the last push visible on 2026-11-05.

| Project | Repository | Last push |
| --- | --- | --- |
| Ada Logistics Module | [Ada-Logistics-Module](https://github.com/RobertBoettcherSF/Ada-Logistics-Module) | 2026-09-21 |
| rogue_engine | [rogue_engine](https://github.com/RobertBoettcherSF/rogue_engine) | 2026-09-20 |
| Rule 30 | [Ada-Rule-30](https://github.com/RobertBoettcherSF/Ada-Rule-30) | 2026-09-24 |
| Sexagesimal system | [ada-sexagesimal-system](https://github.com/RobertBoettcherSF/ada-sexagesimal-system) | 2026-09-24 |
| Blauer Sand | [Blauer-Sand](https://github.com/RobertBoettcherSF/Blauer-Sand) | 2026-07-04 |
| lern_engine | [lern_engine](https://github.com/RobertBoettcherSF/lern_engine) | 2026-09-21 |
| Lui (Ada editor MVP) | [Lui](https://github.com/RobertBoettcherSF/Lui) | 2026-09-20 |
| VS Code SPARK on-ramp | [Ada-VSCode-SPARK-Workspace](https://github.com/RobertBoettcherSF/Ada-VSCode-SPARK-Workspace) | 2026-09-20 |
| Dev Container on-ramp | [Ada-Devcontainer](https://github.com/RobertBoettcherSF/Ada-Devcontainer) | 2026-09-20 |
| Logic Forge cores | [LogicForge-Exercises](https://github.com/RobertBoettcherSF/LogicForge-Exercises) | 2026-09-17 |
| Logic Forge GtkAda shell | [LogicForge-Ada-GUI](https://github.com/RobertBoettcherSF/LogicForge-Ada-GUI) | 2026-09-17 |
| Logic Forge Steam-oriented shell | [LogicForge-Steam-GUI](https://github.com/RobertBoettcherSF/LogicForge-Steam-GUI) | 2026-09-17 |

**Ada 2022 teaching sheets.** **159** repositories named `Ada-2022-*` are still public and unarchived (pushes on 2026-09-18 through 2026-09-20). The last edit of the old catalog linked the Chapin tutorial companions [Ada-2022-Tagged-Types](https://github.com/RobertBoettcherSF/Ada-2022-Tagged-Types) and [Ada-2022-Unchecked-Deallocation](https://github.com/RobertBoettcherSF/Ada-2022-Unchecked-Deallocation). Both are in that set.

Earlier research repositories whose names do not start with `Ada-` are still public as well. Examples: [fm_index](https://github.com/RobertBoettcherSF/fm_index), [isw-spark](https://github.com/RobertBoettcherSF/isw-spark), [spark-latin-squares](https://github.com/RobertBoettcherSF/spark-latin-squares), [Grafalgo-Ada-Implementation](https://github.com/RobertBoettcherSF/Grafalgo-Ada-Implementation), [tictactoe](https://github.com/RobertBoettcherSF/tictactoe).

## This page through 2026-09-20

Through 2026-09-20 this page was the sheet catalog: featured repositories, a short measured-verification table, topic tables, and generated lists of `Ada-SPARK-*` and `Ada-2022-*` repositories. The September project-status note marked the Wikipedia survey done and named logistics, rogue_engine, and the editor on-ramps as ongoing. Those repositories are still listed above. Sheet-by-sheet tables from that catalog are retired on this page; [Ada-Algorithms](https://github.com/RobertBoettcherSF/Ada-Algorithms) is the catalog.

The old catalog also linked `ada-code-examples` and `Sternenfisch-Diary`. On 2026-11-05, `ada-code-examples` was not visible as a public repository, so this page does not link it. [Sternenfisch-Diary](https://github.com/RobertBoettcherSF/Sternenfisch-Diary) is public as of 2026-11-06.

---

*"The only way to make software reliable is to make it verifiable."* — [Tony Hoare](https://en.wikipedia.org/wiki/Tony_Hoare)
