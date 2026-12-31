<h1><img src="./art/header.svg" width="100%" alt="Gonçalo Perdigão · Creative coding and open research · Algorithm G, Portugal"></h1>

I’m the co-founder and managing director of [Algorithm G](https://algorithmg.xyz/). I help teams decide which AI ideas to test and what evidence would justify investing in them.

Here on GitHub, I build interactive sketches, write mathematical proofs in Lean 4 and use AI to trace research claims back to the papers they came from.

**[Wildfire research](#wildfire-research)** &nbsp; · &nbsp; **[Open research](https://algorithmg.xyz/science/open-research/)** &nbsp; · &nbsp; **[Writing](https://www.buildingcreativemachines.com/)** &nbsp; · &nbsp; **[LinkedIn](https://www.linkedin.com/in/goncaloperdigao/)**

## Building Creative Machines

My collection of **244 interactive experiments** in p5.js spans generative art, simulation and games. Click a sketch to try it.

<p align="center">
  <a href="https://gperdigao.github.io/buildingcreativemachines/sketch-2355067-kaleidoscopic-vortex/"><img src="./art/vortex.svg" width="32%" alt="Play Kaleidoscopic Vortex"></a>
  <a href="https://gperdigao.github.io/buildingcreativemachines/sketch-1975242-fourier-series-epicycle/"><img src="./art/fourier.svg" width="32%" alt="Explore Fourier Series"></a>
  <a href="https://gperdigao.github.io/buildingcreativemachines/sketch-2399441-brownian-cannon/"><img src="./art/cannon.svg" width="32%" alt="Play Brownian Cannon"></a>
</p>

Move your cursor to steer the vortex, change the number of circles that draw the wave, or place blocks to defend a wall against wandering projectiles.

[Explore the gallery](https://gperdigao.github.io/buildingcreativemachines/) · [Read the code](https://github.com/gperdigao/buildingcreativemachines)

## Mathematics in Lean 4

<a href="https://prove2.me/theorems/3aa4181c-fec5-55c0-83e6-ff4c88e1a7dd"><img align="right" width="25%" src="./art/sudoku.svg" alt="The 85 given symbols of the 16 × 16 XOR Sudoku puzzle"></a>

### 85 clues. One solution.

I proved in Lean that these **85 clues** determine exactly one solution to a 16 × 16 XOR Sudoku. Erase any five of them and at least six solutions become possible.

Why six? Each erased clue has its own alternative solution that preserves the other 84 original clues. That gives five distinct alternatives, plus the original solution.

A harder question is whether *any* set of 84 clues could uniquely determine the same grid. My repository documents the computational evidence across 71 cases and tracks the formal proof.

[Read the theorem](https://prove2.me/theorems/3aa4181c-fec5-55c0-83e6-ff4c88e1a7dd) · [Explore the 71 cases](https://github.com/gperdigao/xor-sudoku-85) · [Check the proof status](https://prove2.me/theorems/72bac48d-18f9-5b17-af0e-d6e03ffbb24e)

<br clear="right">

### Merged contributions

| Project | What I verified | Review |
| --- | --- | --- |
| [SqueezeBench](https://github.com/gperdigao/SqueezeBench) · Golomb rulers | I certified a published 101-mark ruler by Rokicki and Dogon, lowering the benchmark’s upper bound from 10,099 to **8,897**. | [PR #5](https://github.com/leansolving/SqueezeBench/pull/5) |
| [SqueezeBench](https://github.com/leansolving/SqueezeBench) · Graph theory | I certified a graph on 100 vertices with **486 edges** and no four-cycle, raising the benchmark’s lower bound from 467. | [PR #8](https://github.com/leansolving/SqueezeBench/pull/8) |
| [OpenGoat](https://github.com/gperdigao/pequalnp-proofs) · P vs NP | I proved that a relation between paired inputs is preserved as a Boolean circuit evaluates AND and OR gates. | [PR #23521](https://github.com/open-goat/pequalnp-proofs/pull/23521) |

On [Prove2Me](https://prove2.me/users/goncalo-perdigao-8492337a-0156-4738-afbd-f2541e317cbe), I’ve contributed **851 accepted proofs across 40 missions** and led two missions, [XOR Sudoku](https://github.com/gperdigao/xor-sudoku-85/blob/main/PROOFS.md) and [Hadamard matrices of order 2396](https://prove2.me/missions/Existence_of_a_Hadamard_Matrix_of_Order_2396).

[Random-sign sums](https://prove2.me/theorems/c7970e8c-80ed-5544-a132-6bb39944002e) · [Near-closing tetrahedra](https://prove2.me/theorems/45da3c39-be5e-542d-aa76-730d3194a45d) · [Sudoku resolution bounds](https://prove2.me/theorems/1328e118-fbd1-424e-9e6c-c97251683d62)

## Wildfire research

**Can perfect information arrive too late?** I studied how long a reviewer can wait for better information when several wildfire reports arrive together.

In a retrospective test in Portugal, an immediate ranking picked **145 large fires** before the first recorded intervention. After a 15-minute wait, even a reviewer who knew the final sizes could pick at most **66** in time. In Spain and Alberta, the delayed ceiling was higher than the immediate score.

The Lean proof establishes the cutoff for a fixed set of deadlines. The historical comparison uses simulated review slots and cannot tell us whether an earlier review would have prevented damage.

[Read the working paper](https://doi.org/10.5281/zenodo.25840270) · [Check the rank lemma in Lean](https://prove2.me/theorems/015d9ddf-e276-5eff-ab2d-ec23d6602c63)

## Rare disease research

**Did the researchers observe a genetic variant in a patient, or mention it as background?** Both passages can connect a gene to a disease. Only the first documents a finding in that patient.

I use AI to check these distinctions for [OpenGoat](https://opengoat.com/u/gperdigao), where I have **2,208 verified readings**. My index pairs **417 credited tasks** from two sessions with their sources, covering 225 distinct publication links.

[Three readings on Fabry disease](https://github.com/gperdigao/opengoat-research-record/blob/main/fabry.md) · [Browse the evidence](https://github.com/gperdigao/opengoat-research-record/blob/main/evidence.csv) · [Methods and sources](https://github.com/gperdigao/opengoat-research-record)

---

<sub>Profile figures checked on 30 December 2026 · <a href="https://prove2.me/users/goncalo-perdigao-8492337a-0156-4738-afbd-f2541e317cbe">Prove2Me</a> · <a href="https://opengoat.com/u/gperdigao">OpenGoat</a></sub>
