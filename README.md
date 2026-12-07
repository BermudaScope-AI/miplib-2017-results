# Better feasible solutions for open MIPLIB 2017 instances

[简体中文](README_zh.md) · [v37 Results](https://bermudascope-ai.github.io/miplib-2017-results/v37/) · [v38 Results](https://bermudascope-ai.github.io/miplib-2017-results/v38/)

## 🗓️ Timeline

- **September 24, 2026** · MIPLIB released v37. [MIPLIB release history](https://miplib.zib.de/download.html)
- **December 3, 2026 at 18:29 (UTC+8)** · BermudaScope first published its MIPLIB results and reported improvements on 105 instances. [First deployment](https://github.com/BermudaScope-AI/miplib-2017-results/actions/runs/47086533094)
- **December 5, 2026 at 17:06 (UTC+8)** · BermudaScope published the **106 improvements shown here** against the v37 reference values, along with a feasible solution for `nucorsav`, which had no published feasible value in v37. [Original CSV commit](https://github.com/BermudaScope-AI/miplib-2017-results/blob/c10ddb9b765eef49e8005ac50ec790a67b79de4d/results/results.csv) · [Deployment record](https://github.com/BermudaScope-AI/miplib-2017-results/actions/runs/47502479075)
- **December 6, 2026** · MIPLIB released v38. [MIPLIB announcement](https://miplib.zib.de/news.html)

---

This repository documents **BermudaScope’s** exploration of open MIPLIB 2017 instances and the solutions it found.

## 📐 About MIPLIB 2017

MIPLIB 2017 is a widely used public benchmark library for mixed-integer programming (MIP). It brings together challenging optimization models from academic research and industrial applications and has long served to evaluate solvers and optimization algorithms. MIPLIB marks instances as **Open** when they have yet to be reported solved and maintains the best-known objective value for each instance with a known feasible solution. [MIPLIB 2017](https://miplib.zib.de/)

Large open instances can involve tens of thousands of constraints and integer variables. Researchers and practitioners often tackle them with commercial solvers such as Gurobi, COPT, and CPLEX, which draw on decades of algorithmic and engineering work. Many open instances remain unresolved for years even with these tools. Improving known solutions with open-source tools and custom algorithms requires understanding the structure of each model and turning that insight into instance-specific formulations and search methods. Our original evaluation covers the **212 instances listed as open in MIPLIB v37** and uses v37 as its baseline. [MIPLIB v37 open instances](https://miplib.zib.de/downloads/open-v30.test)

## 📌 Key results · Better feasible solutions on 106 open instances (v37 baseline)

**BermudaScope achieved the following without using any commercial solvers:**

- **Better feasible solutions on 106 instances.** The independently verified objective values improve on the corresponding MIPLIB v37 baselines.
- **A feasible solution for `nucorsav`.** MIPLIB v37 lists no feasible value for this instance. We independently verified a feasible solution found by BermudaScope.
- **Independent checks on the original models.** We recomputed and verified all reported solutions against the original MIPLIB MPS files using the feasibility tolerances described in the MIPLIB 2017 paper. Some solutions satisfy the original models with zero violations.

### 📁 Result files

- **Original results from our v37 exploration.** The December 5 publication is preserved at its original path. [`results.csv`](results/results.csv)
- **December 5 results compared with v38.** This one-time comparison pairs the original publication with the MIPLIB v38 release values. [`bermuda-2026-12-05-vs-miplib-v38.csv`](results/bermuda-2026-12-05-vs-miplib-v38.csv)
- **Ongoing v38 results.** This file follows the original results format and starts with previously verified solutions that improve on v38. Further improvements against v38 will be recorded here. [`results(v38).csv`](results/results%28v38%29.csv)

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
