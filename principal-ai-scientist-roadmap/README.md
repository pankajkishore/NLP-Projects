# Principal AI Scientist Roadmap

A six-month applied AI research curriculum for experienced data scientists. Start December 2, 2026; 180 days through May 30, 2027. Budget 10–12 hours/week, roughly $500–$1,350 optional compute/books/API costs. No proprietary data or credentials.

## Start here
- [180-day checklist](DAILY-PLAN.md)
- [Projects and research protocols](PROJECTS.md)
- [Career and interview plan](CAREER.md)

## Milestones
| Month | Focus | Evidence |
|---|---|---|
| 1 | Transformer internals | MiniGPT with tests and scaling report |
| 2 | Post-training | Statistical reasoning model comparison |
| 3 | Agents | Autonomous Data Scientist demo |
| 4 | Evaluation | Frozen benchmark and calibrated judges |
| 5 | Systems | Cost-aware routing service |
| 6 | Automated research | Bounded optimization and technical report |

## Setup
Use Python 3.11, git, a virtual environment and PyTorch. On macOS use CPU/MPS for small experiments; use rented CUDA GPUs for quantized training and vLLM. Check platform compatibility before installing GPU-specific packages.
```bash
git clone https://github.com/pankajkishore/NLP-Projects.git
cd NLP-Projects/principal-ai-scientist-roadmap
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install torch numpy pandas pytest jupyter duckdb scipy statsmodels
```
Install transformers, datasets, peft, trl, agent SDK, inspect-ai and serving dependencies in separate project environments as needed. Pin tested versions in lockfiles. Never commit API keys; ignore .env, checkpoints and private datasets. Set cloud spending limits.

## Progress
- [ ] Month 1: tested decoder and training curves
- [ ] Month 2: held-out post-training comparison
- [ ] Month 3: reproducible agent demo
- [ ] Month 4: benchmark and uncertainty report
- [ ] Month 5: deployed routing prototype
- [ ] Month 6: capstone report and interview portfolio

Weekly review: record hours, commits, tests, metrics, blockers, next action. If behind, prioritize the flagship agent and evaluation project over optional training sweeps.

## Core references
Stanford [CS336](https://cs336.stanford.edu/), Karpathy [Zero to Hero](https://karpathy.ai/zero-to-hero.html), Berkeley [CS285](https://rail.eecs.berkeley.edu/deeprlcourse/), [Full Stack Deep Learning](https://fullstackdeeplearning.com/llm-bootcamp/), [Hugging Face LLM course](https://huggingface.co/learn/llm-course/chapter1/1), [Agents course](https://huggingface.co/learn/agents-course/unit0/introduction). Books: Sebastian Raschka, Build a Large Language Model (From Scratch); Chip Huyen, AI Engineering; Sutton and Barto, Reinforcement Learning.

This is a proposed curriculum, not a guarantee of a job title or evidence of completed experiments.
