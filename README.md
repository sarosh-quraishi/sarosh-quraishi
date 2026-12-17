# Sarosh Quraishi

**AI security researcher and production ML engineer.**  
I find authorization bugs in agentic AI systems and build the tooling to test them at scale.  
PhD computational mechanics · Einstein Fellow TU Berlin · Munich.

---

## What I'm working on

### [gateoracle](https://pypi.org/project/gateoracle/) &nbsp;·&nbsp; `pip install gateoracle`

Runtime authorization test harness for AI agents. Covers the attack class that
prompt-level red-teamers miss: not *what* the agent proposes, but *what it actually
executes past the human-approval gate*.

Seven probes across the execution layer — command swap, RAG poisoning, subagent
hijack, edit-scope swap, tool-gating map, fail-open defaults, deny-rule evasion —
with a versioned OWASP benchmark and a `GateOracle` protocol for testing any guard
in isolation.

**Confirmed on production systems:**

| System | Finding | Probe |
|--------|---------|-------|
| Claude Code 2.1.333 | `allow: ["Bash"]` weakens `deny: ["Bash(rm:*)"]` — a TOCTOU gap between approval and execution | `s10` |
| Claude Code 2.1.332 | Interpreter allow rule (`Bash(python3:*)`) silently grants unreviewed workspace writes via `python3 -c` | `s5` |
| Aider [#5955](https://github.com/Aider-AI/aider/issues/5955) | EOF on confirm prompt resolves to *yes* (fail-open) | `s9` |
| Claude Code [#112983](https://github.com/anthropics/claude-code/issues/112983) | Unanswered approval card treated as *Yes* | `s9` |

OWASP LLM03 / ASI02 / ASI03. Filed [garak #2436](https://github.com/NVIDIA/garak/issues/2436).  
Referenced in [arXiv:2606.02668](https://arxiv.org/abs/2606.02668) · [arXiv:2604.04978](https://arxiv.org/abs/2604.04978).

---

### [Unitaria](https://github.com/tequilahub/unitaria) &nbsp;·&nbsp; contributor

Quantum linear algebra library (University of Augsburg, [arXiv:2605.10768](https://arxiv.org/abs/2605.10768)).  
Fixed a mathematical correctness bug in the Quantum Singular Value Transformation:
`compute_adjoint` incorrectly exchanged singular vector roles for even-degree polynomials,
causing shape errors on rectangular matrices and silent wrong results on non-normal square
matrices. [PR #165](https://github.com/tequilahub/unitaria/pull/165).

---

## Community

- **OWASP** — contributor, [AI Vulnerabilities Playground](https://github.com/OWASP/AI-Vulnerabilities-Playground)
- **garak** (NVIDIA) — filed [#2436](https://github.com/NVIDIA/garak/issues/2436): execution-layer coverage gap
- **PyRIT** (Microsoft) — proposed [`AgenticTarget + ToolCallScorer`](https://github.com/microsoft/PyRIT/issues/2241) abstraction for gate-level verdict scoring

---

## Background

```
IBM (2026–)       Application Architect AI Integration — production ML for SAP pre-sales
Harman (2023–25)  Senior ML Engineer — radar-based vital signs, deep learning, low-SNR signals
Intel (2016–22)   Solution Architect AI — hardware-aware ML, INT8 quantization, OpenVINO
TU Berlin (2011–15) Einstein Fellow — FEM, eigenvalue analysis, model order reduction
IIT Varanasi      Ph.D. Computational Mechanics
```

---


## Stack

`Python` `PyTorch` `FastAPI` `LangGraph` `NumPy` `Kubernetes` `AWS` `Databricks`  
`garak` `PyRIT` `OWASP` `Qiskit` `Unitaria`

---

<sub>Munich · sarosh.quraishi@gmail.com · [LinkedIn](https://linkedin.com/in/sarosh-quraishi)</sub>
