# Better feasible solutions for open MIPLIB 2017 instances

[简体中文](README_zh.md) · [v37 Results](https://bermudascope-ai.github.io/miplib-2017-results/v37/)

This repository documents **BermudaScope’s** exploration of open MIPLIB 2017 instances and the solutions it found.

## 🗓️ Timeline

- **Sep 24, 2026** — MIPLIB 2017 **v37** released (212 open instances). ([Release history](https://miplib.zib.de/download.html))
- **Dec 3–5, 2026** — BermudaScope published its results against the v37 baseline, totaling **106** improved instances and a feasible solution for `nucorsav` (107 verified solutions in all). ([CSV commit](https://github.com/BermudaScope-AI/miplib-2017-results/blob/c10ddb9b765eef49e8005ac50ec790a67b79de4d/results/results.csv) · [Deployment](https://github.com/BermudaScope-AI/miplib-2017-results/actions/runs/47502479075))
- **Dec 6, 2026** — MIPLIB 2017 **v38** released (210 open instances). ([Announcement](https://miplib.zib.de/news.html))

---

## 📐 About MIPLIB 2017

MIPLIB 2017 is a widely used public benchmark library for mixed-integer programming (MIP). It brings together challenging optimization models from academic research and industrial applications and has long served to evaluate solvers and optimization algorithms. MIPLIB marks instances as **Open** when they have yet to be reported solved and maintains the best-known objective value for each instance with a known feasible solution. [MIPLIB 2017](https://miplib.zib.de/)

Large open instances can involve tens of thousands of constraints and integer variables. Researchers and practitioners often tackle them with commercial solvers such as Gurobi, COPT, and CPLEX, which draw on decades of algorithmic and engineering work. Many open instances remain unresolved for years even with these tools. Improving known solutions with open-source tools and custom algorithms requires understanding the structure of each model and turning that insight into instance-specific formulations and search methods. Our original evaluation covers the **212 instances listed as open in MIPLIB v37** and uses v37 as its baseline. [MIPLIB v37 open instances](https://miplib.zib.de/downloads/open-v30.test)

## 📌 Key results · Better feasible solutions on 106 open instances (v37 baseline)

**BermudaScope achieved the following without using any commercial solvers:**

- **Better feasible solutions on 106 instances.** The independently verified objective values improve on the corresponding MIPLIB v37 baselines.
- **A feasible solution for `nucorsav`.** MIPLIB v37 lists no feasible value for this instance. We independently verified a feasible solution found by BermudaScope.
- **Independent checks on the original models.** We recomputed and verified all reported solutions against the original MIPLIB MPS files using the feasibility tolerances described in the MIPLIB 2017 paper. Some solutions satisfy the original models with zero violations.
- **Continuing with the MIPLIB v38 baseline.** Following the release of MIPLIB v38, we archived the published findings and data snapshot from our v37 evaluation, along with the [v37 results page](https://bermudascope-ai.github.io/miplib-2017-results/v37/), as the final record of that work. We continue solving and exploring instances using v38 as the latest baseline. Newly discovered feasible solutions that improve on this baseline will be added to the [v38 results page](https://bermudascope-ai.github.io/miplib-2017-results/v38/) after independent verification.

**MIPLIB v38 · December 22, 2026.** Of 210 open instances, **59** have better feasible solutions than the fixed v38 baseline. Of these, 21 have zero violations and 38 meet the MIPLIB 2017 paper’s feasibility tolerances. Across all 210 instances, we verified **109 global lower bounds** and **101 feasible solutions with zero violations**, including solutions from MIPLIB and other sources. Matching bounds establish **39 exact global optima**, including 25 confirmed through retrospective checks. These counts overlap. The CSV’s `global_optimality` field refers to the listed solution. The [v38 results page](https://bermudascope-ai.github.io/miplib-2017-results/v38/) shows the bounds and optimality of the original model.

### 📁 Result files

- **Original results from our v37 exploration.** [`results.csv`](results/results.csv)
- **December 5 results compared with v38.** Compares BermudaScope’s published v37 results with the corresponding MIPLIB v38 baseline values for each instance. [`v37-results-vs-v38.csv`](results/v37-results-vs-v38.csv)
- **Ongoing v38 results.** The initial release includes solutions found and published as part of the v37 evaluation that still improve on the v38 baseline. New solutions found in the v38 evaluation will be added after independent verification. [`results(v38).csv`](results/results%28v38%29.csv)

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
