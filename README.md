# UniMind: A Middleware Framework for Bridging Classical AI and Quantum Backends
*Current version: v1.3 | License: CC BY 4.0 (paper) / MIT (software) | Status: Preprint ready for submission*

## Overview
UniMind is a cross-language middleware framework targeting the compatibility gap between classical AI workloads and heterogeneous quantum-classical backends. Core components include:
1. An LLM-driven orchestration layer for intent interpretation and topology-aware code generation.
2. Unibit: A classical preprocessing representation for standardized quantum angle encoding
3. A multi-backend mapping engine supporting Qiskit, CUDA-Q, and classical simulation

## Current Status
The current, fully corrected preprint is **`unimind_paper_v1.3.pdf`** (top level of this repository). It contains the verified experimental results (seed-deterministic 8192-shot verification, corrected gate counts and deviation bounds), a CC BY 4.0 license, and a complete, fully-cited reference list. The earlier draft **`unimind-preprint-v0.1.pdf.pdf`** is retained for history only and is **superseded** by v1.3.

The full open-source implementation (C++17 topology detection, Rust accelerated Unibit engine, Python orchestration/circuit mapping, 43 passing pytest tests) lives in the canonical repository:
https://github.com/yxtan5022-maker/unimind-os

## Preliminary Citation
If referencing this work prior to formal publication, please cite as:
Tan, Y. X. (2026). UniMind: A Middleware Framework for Bridging Classical AI Workloads and Quantum Computing Backends (v1.3-preprint). GitHub. https://github.com/yxtan5022-maker/unimind-framework

## Next Steps
- Add LLM robustness benchmarking (Pass@k evaluation)
- Extend performance benchmarks for 1M+ sequence lengths
