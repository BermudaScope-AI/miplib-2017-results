# Better feasible solutions for open MIPLIB 2017 instances

[简体中文](README_zh.md) · [Interactive results](https://bermudascope-ai.github.io/miplib-2017-results/)

This repository presents BermudaScope’s exploration of the open instances in MIPLIB 2017.

## 🌟 What is BermudaScope?

BermudaScope is an AI system built to support the full research process. **Researchers steer exploration. Models carry out verification.**

- 🧭 **Researcher-led exploration.** Researchers use their insight and creativity to choose questions and guide the direction of inquiry.
- 🌳 **Transparent reasoning and ongoing correction.** A multi-agent system and in-house specialized models derive, verify, and revise results on a visible reasoning tree.
- 🔬 **Cross-disciplinary research support.** The system supports complex research tasks in foundational theory, computational science, and the natural sciences.

## 📌 Better feasible solutions on 105 open instances

**Across the 212 open instances in MIPLIB v37, BermudaScope found feasible solutions with better objective values than the published best-known values on 105 instances.** We independently checked these solutions against the original MPS models using the tolerances described in the MIPLIB 2017 paper. We also independently verified a feasible solution for `nucorsav`, which has no published feasible value in v37. [View the instance results](https://bermudascope-ai.github.io/miplib-2017-results/)

## 🔬 What BermudaScope did

Large mixed-integer programs (MIPs) can have tens of thousands of constraints. BermudaScope uses a workflow that combines its own mathematical reasoning with open-source tools such as HiGHS, SCIP, SoPlex, and GMP. This workflow can run without calling a commercial solver.

- **Structural analysis and tailored modeling.** BermudaScope analyzes the model’s mathematical structure, reformulates the model where useful, constructs valid cuts, and designs algorithms tailored to the instance.
- **Parallel exploration.** The system pursues multiple modeling and search strategies in parallel.
- **Iteration based on feedback.** When a search stalls, BermudaScope investigates the cause and uses its findings to revise subsequent searches. It keeps looking for solutions with better objective values that satisfy every constraint of the original model exactly.

## 📄 License

This repository is licensed under [Apache License 2.0](LICENSE).
