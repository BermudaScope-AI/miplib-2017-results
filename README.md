# Better feasible solutions for open MIPLIB 2017 instances

[简体中文](README_zh.md) · [Interactive results](https://bermudascope-ai.github.io/miplib-2017-results/) · [Instance results (CSV)](results/results.csv)

This repository presents BermudaScope’s results on open MIPLIB 2017 instances and the independent checks of its reported solutions.

## 📐 About MIPLIB 2017

MIPLIB 2017 is a widely used public benchmark library for mixed-integer programming (MIP). It brings together challenging optimization models from academic research and industrial applications and has long served to evaluate solvers and optimization algorithms. MIPLIB marks instances as **Open** when they have yet to be reported solved and maintains the best-known objective value for each instance with a known feasible solution. [MIPLIB 2017](https://miplib.zib.de/)

Large open instances can involve tens of thousands of constraints and integer variables. Researchers and practitioners often tackle them with commercial solvers such as Gurobi, COPT, and CPLEX, which draw on decades of algorithmic and engineering work. Many open instances remain unresolved for years even with these tools. Improving known solutions with open-source tools and custom algorithms requires understanding the structure of each model and turning that insight into instance-specific formulations and search methods. This evaluation covers the **212 open instances** listed by MIPLIB and uses the published **v37** values as a common baseline. [MIPLIB open instances](https://miplib.zib.de/tag_open.html)

## 📌 Key results: Better feasible solutions on 105 open instances

**BermudaScope’s open-source solving workflow uses no commercial solvers.**

- **105 improvements over MIPLIB v37.** BermudaScope found feasible solutions with objective values better than the v37 best-known values on 105 instances.
- **A feasible solution for `nucorsav`.** MIPLIB v37 lists no feasible value for this instance. We independently verified a feasible solution found by BermudaScope.
- **Independent checks on the original models.** We recomputed and verified all reported solutions against the original MIPLIB MPS files using the feasibility tolerances described in the MIPLIB 2017 paper. Some solutions satisfy the original models with zero violations.

[Browse the instance results](https://bermudascope-ai.github.io/miplib-2017-results/) · [Download the CSV](results/results.csv)

## 🔬 BermudaScope’s solving workflow

BermudaScope treats each open instance as a separate research problem. Its open-source solving workflow combines mathematical reasoning with tools such as HiGHS, SCIP, SoPlex, and GMP.

- **Structural analysis and tailored modeling.** The system examines the original model for features such as symmetry, network flows, variable coupling, and numerical sensitivity. It uses those features to construct equivalent formulations, derive valid cuts, and design tailored search algorithms.
- **Parallel exploration on a visible reasoning tree.** The system pursues multiple modeling and heuristic strategies in parallel and records intermediate evidence and experiments on the tree.
- **Iteration based on feedback.** When a search stalls or exposes a numerical problem, the system investigates the cause and adjusts its strategy in response to experimental feedback. Candidate improvements are checked against the original model.

## 🌟 About BermudaScope

BermudaScope is an AI system designed to support the full research process. **Researchers steer exploration. Models carry out verification.**

- 🧭 **Researcher-led exploration.** Researchers define the questions and steer the inquiry. On this benchmark, BermudaScope carries out model analysis and solution search, and the reported results undergo independent verification.
- 🌳 **Transparent reasoning and ongoing correction.** A multi-agent system and in-house specialized models derive, verify, and revise results on a visible reasoning tree.
- 🔬 **Cross-disciplinary research support.** BermudaScope supports research in foundational theory, operations research, computational science, and the natural sciences.

## 📄 License

This repository is licensed under [Apache License 2.0](LICENSE).
