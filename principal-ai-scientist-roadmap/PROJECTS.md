# Project specifications and research protocols

## 1. MiniGPT
Implement BPE, causal attention, RoPE, RMSNorm, SwiGLU and decoder-only model in PyTorch. Train 10–30M parameters on TinyStories with AdamW, fixed splits and seeds. Test masks, tensor shapes, gradients, tokenizer round trips and checkpoint reload. Compare learned positions vs RoPE and standard vs grouped-query attention. Report perplexity, tokens/sec, peak memory, parameter counts and compute budget. Deliver source, tests, configs and training curves.

## 2. Statistical reasoning post-training
Use a small licensed open-weight model. Generate 2,000–5,000 public/synthetic tasks covering power, probability, regression, Bayesian inference and causal assumptions. Split by template to reduce leakage. Compare base, SFT, DPO and GRPO with verifiable numeric rewards; prioritize base/SFT/GRPO if compute limited. Use equal evaluation prompts and report training/inference budgets, pass@1, OOD accuracy, calibration and reward failures. Never treat unidentifiable causal questions as having a unique numerical answer.

## 3. Autonomous Data Scientist
Build typed tools over read-only DuckDB and isolated Python execution. Pipeline: planner -> data discovery -> SQL -> statistical analysis -> causal assumption review -> independent critic -> cited report. Use public Criteo uplift, UCI Online Retail or synthetic TPC-H data. Compare single agent, planner-executor and multi-agent critic under matched budgets. Enforce timeouts, tool allowlists, no network by default and human approval for external actions. Test missing columns, misleading correlations, injection-like dataset text and invalid SQL. Deliver demo, Docker setup, trace logs and evidence-linked report.

## 4. Evaluation platform
Construct 170 tasks: 30 SQL, 20 descriptive, 30 statistical, 30 causal, 20 experiment design, 20 business reasoning, 20 adversarial. Freeze a held-out set before tuning. Use deterministic validators where possible, blinded human labels and calibrated LLM judges otherwise. Compare paired task outcomes across architectures, bootstrap by task, report uncertainty and subgroup effects. Measure accuracy, unsupported claims, repeated-run reliability, p50/p95 latency, cost per success and judge position bias. Do not claim causal effects from observational data without identification assumptions.

## 5. Inference and routing
Serve a small model using vLLM on compatible CUDA hardware; profile batching, quantization, KV cache and throughput. Build complexity-based routing between small and strong models with bounded escalation and deterministic validation. Compare with always-strong baseline on the same frozen tasks. Aspirational target: 40% lower cost with under 2 percentage points accuracy degradation; report confidence intervals, all overhead and failure modes. Package FastAPI service with Docker, health endpoint, tracing and regression tests.

## 6. Bounded automated research
Use failure traces to propose workflow improvements within a fixed sandboxed search space (prompts, routing and tool-selection configuration). Freeze evaluator, permissions and compute budget outside the optimizer. Compare human proposals, random search and AI proposals; report equal-budget ablations and held-out generalization. Require human approval before deployment; do not allow changes to safeguards or evaluator. This is workflow optimization, not foundation-model recursive self-improvement.

## Research protocol template
- Question and falsifiable hypothesis
- Baseline, treatment and unit of analysis
- Dataset provenance, split and leakage audit
- Primary metric, secondary metrics, budget and stopping rule
- Random seeds, dependencies and hardware
- Results with uncertainty, negative results and ablations
- Limitations and reproducibility commands

## Final report
Title: Self-Optimizing Agentic Data Science: Reliability, Causal Evaluation and Inference Economics.
Write 10–15 pages: abstract, related work, methods, architecture, benchmark, results, limitations, reproducibility and next steps. Publish actual measured results only. A negative result is acceptable.
