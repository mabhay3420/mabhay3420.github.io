---
layout: page
title: Projects
subtitle: Compilers, systems and ML
usemathjax: true
---

## Compilers

1. **HPSSA Construction in LLVM** (undergraduate project, mentor: Prof. Subhajit Roy, CSE IIT Kanpur):
Implemented [HPSSA construction](https://dl.acm.org/doi/10.1145/3078659.3078660) as an LLVM pass over IR and CFG,
with efficient CFG traversals and compact data structures to keep compile-time overhead low.
Presented at the [LLVM-CGO Performance Workshop, April 2022](https://llvm.org/devmtg/2022-04-03/#hot-path); Best Software Award, IIT Kanpur 2023.
[Code](https://github.com/HPSSA-LLVM/HPSSA-LLVM) | <a href="../FILES/HPSSA_REPORT.pdf" target="_blank">Report</a> | <a href="../FILES/HPSSA_PPT.pdf" target="_blank">Presentation</a> | <a href="../FILES/HPSSA_LLVM_CGO.pdf" target="_blank">LLVM-CGO talk</a>

2. **Ball–Larus Path Profiler in LLVM**: An acyclic path profiler ([Ball & Larus](https://dl.acm.org/doi/10.5555/243846.243857))
built to generate execution profiles for validating HPSSA. [Code](https://github.com/HPSSA-LLVM/BallLaurus-Profiler)

3. **State Machine Compiler**: A small language for state machines, compiled to Rust and then lowered to LLVM IR.
[Code](https://github.com/mabhay3420/state_machine_compile_rust) | Blog series:
[Intro]({% post_url 2024-05-03-State-Machine-Compiler--Intro %}),
[Rust macros]({% post_url 2024-05-05-state-machine-compiler---rust-macros %}),
[A small language]({% post_url 2024-05-07-state-machine-compiler---a-small-language %}),
[LLVM IR]({% post_url 2024-08-09-state-machine-compiler-llvm-ir %})

4. **Go → MIPS Compiler** (CS335 course project): Multi-stage compiler for a Go subset using Lex/Yacc, with 3-address-code IR,
control flow for functions and recursion, and MIPS emission with calling-convention support.
[Code](https://github.com/gagan-aryan/Group_11_CS335_Project)

## Performance and systems

1. **[Transformer in C++](https://github.com/mabhay3420/transformer)**: Core Transformer modules (attention, FFN, layernorm) in modern C++,
with micro-benchmarks and profilers guiding optimizations in fusion, layout, cache locality and allocations.

2. **[Sliced LLC in ChampSim](https://github.com/encrypted-soul/champsim-sliced-llc)** (course project): Modeled per-core LLC slices with a hash-based
slice decoder, and evaluated sliced vs. shared LLC on SPEC CPU2017 traces (IPC, LLC misses per instruction) across cache sizes, hash functions and core counts.

3. **[gemOS](https://github.com/mabhay3420/cs330_gemos)** (course project): Pipes and persistent pipes, a minimal debugger with breakpoints and backtraces,
user-level threads, and a page-fault handler with a 4-level page-table walk.

## ML and applications

1. **[LexSearch](https://github.com/mabhay3420/lex-search)**: Semantic search over podcast transcripts with FAISS vector indexing and phrase-level retrieval,
served through a FastAPI backend, a React UI and a Discord bot.

2. **[Artificial Neural Networks](https://github.com/mabhay3420/Deep-learning-Projects/tree/master/Introduction_2_ANN)**: CNNs (LeNet on MNIST and CIFAR-10),
autoencoders for denoising, word2vec and a character-level Seq2Seq model. Summer project under Programming Club, IIT Kanpur.

3. **[Deep Into CNN](https://github.com/mabhay3420/Deep-Into-CNN)**: Mentored 22 students through CNN fundamentals and implementations of AlexNet, VGG, ResNet,
Inception and Xception in PyTorch (Programming Club, IIT Kanpur).

4. **[Mathematics Of Deep Learning](https://github.com/mabhay3420/Deep-learning-Projects/tree/master/Mathematics_of_dl)**: Implementing and visualizing algorithms
from the [Deep Learning Book](https://www.deeplearningbook.org/) from scratch.

## Earlier work

1. **[IITK-COIN](https://github.com/mabhay3420/iitk-coin)**: Backend of a pseudo coin system written in Go.
2. **[Basic Coding](https://github.com/mabhay3420/coding-basics)**: Implementations of basic data structures and algorithms.
