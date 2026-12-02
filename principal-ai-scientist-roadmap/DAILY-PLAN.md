# 180-day Principal AI Scientist roadmap

Start: 2026-12-02. Target: 10–12 hours/week. Use public or synthetic data only. This is a learning plan, not completed research. Primary target: Principal Applied AI / Evaluation Scientist.

Each week: day 1 reading (60m), day 2 lecture (90m), day 3 implementation (90m), day 4 experiment (60m), day 5 rest, day 6 deep work (4h), day 7 review (2h). Final week is six days. Record commits, metrics, failures and questions. Links are established resources, not individually reverified.

## Week 1: Transformer foundations

Course: https://cs336.stanford.edu/

Paper: https://arxiv.org/abs/1706.03762

- [ ] Day 1 (2026-12-02): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 2 (2026-12-03): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 3 (2026-12-04): Set up Python/PyTorch and test tensor shapes
- [ ] Day 4 (2026-12-05): Implement scaled dot-product attention
- [ ] Day 5 (2026-12-06): Rest or catch up; no required work.
- [ ] Day 6 (2026-12-07): Implement causal mask and multihead attention
- [ ] Day 7 (2026-12-08): Compare against torch reference and test gradients; commit code, tests and experiment notes.

## Week 2: Tokenization and embeddings

Course: https://karpathy.ai/zero-to-hero.html

Paper: https://arxiv.org/abs/2104.09864

- [ ] Day 8 (2026-12-09): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 9 (2026-12-10): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 10 (2026-12-11): Implement byte-pair encoding
- [ ] Day 11 (2026-12-12): Implement embeddings and RoPE
- [ ] Day 12 (2026-12-13): Rest or catch up; no required work.
- [ ] Day 13 (2026-12-14): Test round-trip tokenization and positional invariance
- [ ] Day 14 (2026-12-15): Profile vocabulary size and sequence length; commit code, tests and experiment notes.

## Week 3: Modern decoder architecture

Course: https://cs336.stanford.edu/

Paper: https://arxiv.org/abs/2407.21783

- [ ] Day 15 (2026-12-16): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 16 (2026-12-17): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 17 (2026-12-18): Implement RMSNorm and SwiGLU
- [ ] Day 18 (2026-12-19): Build residual decoder blocks
- [ ] Day 19 (2026-12-20): Rest or catch up; no required work.
- [ ] Day 20 (2026-12-21): Implement grouped-query attention
- [ ] Day 21 (2026-12-22): Compare parameter counts and memory; commit code, tests and experiment notes.

## Week 4: Pretraining and scaling

Course: https://cs336.stanford.edu/

Paper: https://arxiv.org/abs/2203.15556

- [ ] Day 22 (2026-12-23): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 23 (2026-12-24): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 24 (2026-12-25): Prepare TinyStories splits
- [ ] Day 25 (2026-12-26): Train 10–30M parameter GPT with AdamW
- [ ] Day 26 (2026-12-27): Rest or catch up; no required work.
- [ ] Day 27 (2026-12-28): Compare learning curves across token budgets
- [ ] Day 28 (2026-12-29): Report perplexity, throughput and reproducibility; commit code, tests and experiment notes.

## Week 5: Supervised fine-tuning

Course: https://huggingface.co/learn/llm-course/chapter1/1

Paper: https://arxiv.org/abs/2203.02155

- [ ] Day 29 (2026-12-30): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 30 (2026-12-31): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 31 (2027-01-01): Generate statistical reasoning tasks with deterministic answers
- [ ] Day 32 (2027-01-02): Create train/dev/test splits by problem template
- [ ] Day 33 (2027-01-03): Rest or catch up; no required work.
- [ ] Day 34 (2027-01-04): Fine-tune small open-weight instruct model
- [ ] Day 35 (2027-01-05): Compare base and SFT held-out accuracy; commit code, tests and experiment notes.

## Week 6: Parameter-efficient training

Course: https://huggingface.co/docs/peft/

Paper: https://arxiv.org/abs/2305.14314

- [ ] Day 36 (2027-01-06): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 37 (2027-01-07): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 38 (2027-01-08): Implement LoRA on a linear layer
- [ ] Day 39 (2027-01-09): Run LoRA and QLoRA experiments
- [ ] Day 40 (2027-01-10): Rest or catch up; no required work.
- [ ] Day 41 (2027-01-11): Compare ranks and memory consumption
- [ ] Day 42 (2027-01-12): Report accuracy versus training cost; commit code, tests and experiment notes.

## Week 7: Preference optimization

Course: https://huggingface.co/docs/trl/index

Paper: https://arxiv.org/abs/2305.18290

- [ ] Day 43 (2027-01-13): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 44 (2027-01-14): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 45 (2027-01-15): Construct preferred/rejected answer pairs
- [ ] Day 46 (2027-01-16): Derive DPO loss
- [ ] Day 47 (2027-01-17): Rest or catch up; no required work.
- [ ] Day 48 (2027-01-18): Train DPO adapter
- [ ] Day 49 (2027-01-19): Measure accuracy and preference bias; commit code, tests and experiment notes.

## Week 8: Reasoning RL

Course: https://rail.eecs.berkeley.edu/deeprlcourse/

Paper: https://arxiv.org/abs/2501.12948

- [ ] Day 50 (2027-01-20): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 51 (2027-01-21): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 52 (2027-01-22): Study policy gradients and GRPO
- [ ] Day 53 (2027-01-23): Implement deterministic numeric reward
- [ ] Day 54 (2027-01-24): Rest or catch up; no required work.
- [ ] Day 55 (2027-01-25): Run small GRPO experiment with capped budget
- [ ] Day 56 (2027-01-26): Compare base/SFT/DPO/GRPO and reward hacking; commit code, tests and experiment notes.

## Week 9: Agent foundations

Course: https://huggingface.co/learn/agents-course/unit0/introduction

Paper: https://arxiv.org/abs/2210.03629

- [ ] Day 57 (2027-01-27): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 58 (2027-01-28): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 59 (2027-01-29): Define typed tool schemas
- [ ] Day 60 (2027-01-30): Build read-only DuckDB query tool
- [ ] Day 61 (2027-01-31): Rest or catch up; no required work.
- [ ] Day 62 (2027-02-01): Build isolated Python statistics tool
- [ ] Day 63 (2027-02-02): Test invalid arguments and tool failures; commit code, tests and experiment notes.

## Week 10: Retrieval and planning

Course: https://www.anthropic.com/research/building-effective-agents

Paper: https://arxiv.org/abs/2302.04761

- [ ] Day 64 (2027-02-03): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 65 (2027-02-04): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 66 (2027-02-05): Create data dictionary and retrieval index
- [ ] Day 67 (2027-02-06): Build planner-executor workflow
- [ ] Day 68 (2027-02-07): Rest or catch up; no required work.
- [ ] Day 69 (2027-02-08): Add provenance and query validation
- [ ] Day 70 (2027-02-09): Evaluate retrieval and planning failures; commit code, tests and experiment notes.

## Week 11: Multi-agent systems

Course: https://academy.langchain.com/

Paper: https://arxiv.org/abs/2303.11366

- [ ] Day 71 (2027-02-10): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 72 (2027-02-11): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 73 (2027-02-12): Build statistical analyst and critic
- [ ] Day 74 (2027-02-13): Implement causal assumption checks
- [ ] Day 75 (2027-02-14): Rest or catch up; no required work.
- [ ] Day 76 (2027-02-15): Compare single agent and multi-agent workflow
- [ ] Day 77 (2027-02-16): Measure cost and correctness on paired tasks; commit code, tests and experiment notes.

## Week 12: Reliable orchestration

Course: https://openai.github.io/openai-agents-python/

Paper: https://arxiv.org/abs/2308.03688

- [ ] Day 78 (2027-02-17): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 79 (2027-02-18): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 80 (2027-02-19): Add checkpoints and retries
- [ ] Day 81 (2027-02-20): Add timeout, budget and permission controls
- [ ] Day 82 (2027-02-21): Rest or catch up; no required work.
- [ ] Day 83 (2027-02-22): Generate evidence-backed reports
- [ ] Day 84 (2027-02-23): Demo end-to-end autonomous data scientist; commit code, tests and experiment notes.

## Week 13: Benchmark construction

Course: https://inspect.aisi.org.uk/

Paper: https://arxiv.org/abs/2211.09110

- [ ] Day 85 (2027-02-24): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 86 (2027-02-25): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 87 (2027-02-26): Define task taxonomy and scoring rubric
- [ ] Day 88 (2027-02-27): Generate SQL and statistics benchmark tasks
- [ ] Day 89 (2027-02-28): Rest or catch up; no required work.
- [ ] Day 90 (2027-03-01): Generate causal and adversarial tasks
- [ ] Day 91 (2027-03-02): Freeze holdout and audit leakage; commit code, tests and experiment notes.

## Week 14: Judge calibration

Course: https://github.com/openai/evals

Paper: https://arxiv.org/abs/2306.05685

- [ ] Day 92 (2027-03-03): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 93 (2027-03-04): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 94 (2027-03-05): Label a stratified sample manually
- [ ] Day 95 (2027-03-06): Implement blinded randomized judge comparisons
- [ ] Day 96 (2027-03-07): Rest or catch up; no required work.
- [ ] Day 97 (2027-03-08): Measure agreement and position bias
- [ ] Day 98 (2027-03-09): Report judge calibration and uncertainty; commit code, tests and experiment notes.

## Week 15: Causal AI evaluation

Course: https://matheusfacure.github.io/python-causality-handbook/landing-page.html

Paper: https://arxiv.org/abs/2310.06770

- [ ] Day 99 (2027-03-10): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 100 (2027-03-11): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 101 (2027-03-12): Define paired randomized architecture experiment
- [ ] Day 102 (2027-03-13): Calculate power and minimum detectable effect
- [ ] Day 103 (2027-03-14): Rest or catch up; no required work.
- [ ] Day 104 (2027-03-15): Estimate heterogeneous effects by task complexity
- [ ] Day 105 (2027-03-16): Report confidence intervals and cost per success; commit code, tests and experiment notes.

## Week 16: Reliability and monitoring

Course: https://arize.com/docs/phoenix

Paper: https://arxiv.org/abs/2503.14499

- [ ] Day 106 (2027-03-17): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 107 (2027-03-18): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 108 (2027-03-19): Add tracing and failure taxonomy
- [ ] Day 109 (2027-03-20): Run repeated trials and perturbation tests
- [ ] Day 110 (2027-03-21): Rest or catch up; no required work.
- [ ] Day 111 (2027-03-22): Implement regression gates
- [ ] Day 112 (2027-03-23): Publish evaluation dashboard and limitations; commit code, tests and experiment notes.

## Week 17: GPU fundamentals

Course: https://cs336.stanford.edu/

Paper: https://arxiv.org/abs/2205.14135

- [ ] Day 113 (2027-03-24): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 114 (2027-03-25): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 115 (2027-03-26): Estimate FLOPs and memory
- [ ] Day 116 (2027-03-27): Profile attention and matrix operations
- [ ] Day 117 (2027-03-28): Rest or catch up; no required work.
- [ ] Day 118 (2027-03-29): Compare mixed precision throughput
- [ ] Day 119 (2027-03-30): Document bottlenecks and hardware assumptions; commit code, tests and experiment notes.

## Week 18: Inference optimization

Course: https://docs.vllm.ai/

Paper: https://arxiv.org/abs/2309.06180

- [ ] Day 120 (2027-03-31): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 121 (2027-04-01): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 122 (2027-04-02): Deploy small model with vLLM on cloud GPU
- [ ] Day 123 (2027-04-03): Benchmark batching and KV cache
- [ ] Day 124 (2027-04-04): Rest or catch up; no required work.
- [ ] Day 125 (2027-04-05): Compare quantized and full precision models
- [ ] Day 126 (2027-04-06): Report p50/p95 latency and accuracy; commit code, tests and experiment notes.

## Week 19: Distributed training

Course: https://pytorch.org/tutorials/distributed/home.html

Paper: https://arxiv.org/abs/1909.08053

- [ ] Day 127 (2027-04-07): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 128 (2027-04-08): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 129 (2027-04-09): Study data/tensor/pipeline parallelism
- [ ] Day 130 (2027-04-10): Implement DDP smoke test
- [ ] Day 131 (2027-04-11): Rest or catch up; no required work.
- [ ] Day 132 (2027-04-12): Study FSDP memory tradeoffs
- [ ] Day 133 (2027-04-13): Run small multi-device experiment or document simulation; commit code, tests and experiment notes.

## Week 20: Model routing

Course: https://fullstackdeeplearning.com/llm-bootcamp/

Paper: https://arxiv.org/abs/2406.18665

- [ ] Day 134 (2027-04-14): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 135 (2027-04-15): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 136 (2027-04-16): Build complexity classifier
- [ ] Day 137 (2027-04-17): Implement routing and bounded escalation
- [ ] Day 138 (2027-04-18): Rest or catch up; no required work.
- [ ] Day 139 (2027-04-19): Compare quality-cost Pareto frontier
- [ ] Day 140 (2027-04-20): Package service with FastAPI and Docker; commit code, tests and experiment notes.

## Week 21: Automated research

Course: https://github.com/stanfordnlp/dspy

Paper: https://arxiv.org/abs/2408.06292

- [ ] Day 141 (2027-04-21): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 142 (2027-04-22): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 143 (2027-04-23): Define bounded optimization search space
- [ ] Day 144 (2027-04-24): Cluster agent failure traces
- [ ] Day 145 (2027-04-25): Rest or catch up; no required work.
- [ ] Day 146 (2027-04-26): Generate testable improvement hypotheses
- [ ] Day 147 (2027-04-27): Implement sandboxed proposal runner; commit code, tests and experiment notes.

## Week 22: Controlled self-optimization

Course: https://inspect.aisi.org.uk/

Paper: https://arxiv.org/abs/2504.08066

- [ ] Day 148 (2027-04-28): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 149 (2027-04-29): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 150 (2027-04-30): Freeze evaluation and spending limits
- [ ] Day 151 (2027-05-01): Compare human and AI proposals
- [ ] Day 152 (2027-05-02): Rest or catch up; no required work.
- [ ] Day 153 (2027-05-03): Run controlled optimization rounds
- [ ] Day 154 (2027-05-04): Require independent evaluation and human approval; commit code, tests and experiment notes.

## Week 23: Research synthesis

Course: https://cs336.stanford.edu/

Paper: https://arxiv.org/abs/2312.09390

- [ ] Day 155 (2027-05-05): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 156 (2027-05-06): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 157 (2027-05-07): Run ablations and uncertainty analysis
- [ ] Day 158 (2027-05-08): Audit holdout leakage and failed experiments
- [ ] Day 159 (2027-05-09): Rest or catch up; no required work.
- [ ] Day 160 (2027-05-10): Draft methods and results
- [ ] Day 161 (2027-05-11): Write limitations and reproducibility instructions; commit code, tests and experiment notes.

## Week 24: Portfolio and interviews

Course: https://fullstackdeeplearning.com/

Paper: https://arxiv.org/abs/2305.05176

- [ ] Day 162 (2027-05-12): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 163 (2027-05-13): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 164 (2027-05-14): Polish repository READMEs
- [ ] Day 165 (2027-05-15): Practice LLM and agent system design
- [ ] Day 166 (2027-05-16): Rest or catch up; no required work.
- [ ] Day 167 (2027-05-17): Prepare leadership stories with measurable outcomes
- [ ] Day 168 (2027-05-18): Publish report and record demo; commit code, tests and experiment notes.

## Week 25: Buffer and replication

Course: https://pytorch.org/tutorials/

Paper: https://arxiv.org/abs/2001.08361

- [ ] Day 169 (2027-05-19): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 170 (2027-05-20): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 171 (2027-05-21): Reproduce weakest experiment from clean environment
- [ ] Day 172 (2027-05-22): Fix missing tests and documentation
- [ ] Day 173 (2027-05-23): Rest or catch up; no required work.
- [ ] Day 174 (2027-05-24): Review training and inference economics
- [ ] Day 175 (2027-05-25): Conduct mock technical interview; commit code, tests and experiment notes.

## Week 26: Final assessment

Course: https://inspect.aisi.org.uk/

Paper: https://arxiv.org/abs/2310.03714

- [ ] Day 176 (2027-05-26): Read paper; summarize hypothesis, method, evidence and limitations.
- [ ] Day 177 (2027-05-27): Study relevant course module; derive key equations and answer one interview question.
- [ ] Day 178 (2027-05-28): Run final frozen benchmark
- [ ] Day 179 (2027-05-29): Compare results against preregistered targets
- [ ] Day 180 (2027-05-30): Rest or catch up; no required work.
- [ ] Day 180 (2027-05-30): Prepare research presentation and role-specific resume; Document next-quarter learning priorities.

