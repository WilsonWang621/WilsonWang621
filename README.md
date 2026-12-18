<div align="center">
  <img src="./assets/profile-hero.svg" width="100%" alt="Wilson Wang / 王文轩" />
</div>

<p align="center">
  <a href="https://wilsonwang621.github.io/">Website</a> ·
  <a href="https://wilsonwang621.github.io/blog/">Writing</a> ·
  <a href="https://wilsonwang621.github.io/projects/">Projects</a> ·
  <a href="mailto:200706215314@sjtu.edu.cn">Email</a>
</p>

## About me

Hi, I'm **Wenxuan (Wilson) Wang**, a second-year computer science student in the ACM Honors Class at Zhiyuan College, Shanghai Jiao Tong University.

I'm interested in computer architecture and compilers. I wrote [RxCompiler](https://github.com/WilsonWang621/RxCompiler) in C++17 to compile programs written in Rx, a Rust-like language. It checks types and generates LLVM IR or RV32IM assembly. A teammate and I built [ParaRISC](https://wilsonwang621.github.io/CPU/), an out-of-order RV32IM processor in Chisel that can issue up to three instructions per cycle.

I'm also studying optimization and probability theory in preparation for AI research. In my free time, I run and play basketball, football, and tennis.

## Selected projects

<div align="center">
  <img src="./assets/project-board.svg" width="100%" alt="ParaRISC CPU, RxCompiler, CUDA Playground, Tomasulo Simulator, and RaftConfig" />
</div>

| Project | What I worked on |
| --- | --- |
| [ParaRISC CPU](https://github.com/Team-Homework/ParaRISC) | I built the dual-fetch front end and integrated the non-blocking data cache. In [simulation](https://github.com/Team-Homework/ParaRISC/blob/main/docs/modules/memory-results.md), our core passed all 19 correctness tests and achieved a geometric mean of **1.1212 instructions per cycle** across six benchmarks. |
| [RxCompiler](https://github.com/WilsonWang621/RxCompiler) | I added register allocation across function calls and scalar `mem2reg`. Across [13 benchmarks and 39 inputs](https://github.com/WilsonWang621/RxCompiler/blob/main/benchmarks/README.md), the v4 backend used **53.01%** fewer simulated cycles in total than v2. |
| [CUDA Playground](https://github.com/WilsonWang621/CUDA-playground) | I explored how CUDA kernels reuse data in tiled matrix multiplication, online softmax, and fused attention. |
| [Tomasulo Simulator](https://github.com/WilsonWang621/RISC-V-CPU-Simulator) | I used my C++17 RV32I simulator to compare bimodal, GShare, and tournament predictors on 41 million conditional branches. |
| [RaftConfig](https://github.com/WilsonWang621/Raft-2026) | A configuration store that runs a Raft cluster in one Go process. You can disconnect the leader in the React dashboard and watch the cluster elect a replacement. |

My earlier coursework includes [PacMan AI](https://github.com/WilsonWang621/PacMan-2026), [Ticket System](https://github.com/WilsonWang621/Ticket-System-2026), and [Bookstore](https://github.com/WilsonWang621/Bookstore-2025).

## Writing and notes

- [Building a Tomasulo simulator](https://wilsonwang621.github.io/notes/tomasulo-two-day-build-log/) — How I kept the order of C++ function calls from changing the outcome of a simulated clock cycle.
- [Linear algebra](https://wilsonwang621.github.io/blog/linear-algebra-complete-notes/) — My course notes, from systems of equations to spectral decomposition.
- [Algorithms](https://wilsonwang621.github.io/algorithms/) — Notes on search, dynamic programming, string matching, and range queries.

## Languages and tools

`C++` · `Chisel / Scala` · `Verilog` · `CUDA` · `Python` · `Go` · `ANTLR4` · `LLVM IR` · `Verilator` · `CMake` · `Linux` · `Git`

---

<sub>Shanghai, China · <200706215314@sjtu.edu.cn></sub>
