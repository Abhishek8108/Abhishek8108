# Abhishek Kumbhar

AI/ML Engineer at [See.Sense](https://seesense.cc) · building production ML systems
where model quality, system performance, and deployment constraints collide.

## What I work on

- **ML inference & serving** — model compression, quantisation, efficient deployment
- **Geospatial & telemetry** — trip processing pipelines, signal extraction from IoT sensor data
- **LLMs & RAG** — retrieval-grounded workflows, evidence-backed inference
- **MLOps** — feature pipelines, registry infra, evaluation systems
- **AI research** — SLM compression (int6/int8 quantisation, Quantisation Noise Annealing), speculative decoding, hybrid n-gram/neural architectures, linear attention alternatives to softmax, patent holder in mobility intelligence

## Open source

Active contributor to ML infrastructure tooling. 7 merged PRs across 6 repos:

| PR | Repo | Description |
|----|------|-------------|
| [#227](https://github.com/NVIDIA/kvpress/pull/227) | NVIDIA/kvpress | Fix silent window eviction — use `scores.max().item() + 1` as sentinel across 4 KV-cache compression presses |
| [#3927](https://github.com/LearningCircuit/local-deep-research/pull/3927) | LearningCircuit/local-deep-research | Fix missing Llama.cpp provider in settings dropdown — add entry + golden master update |
| [#1460](https://github.com/lightseekorg/smg/pull/1460) | lightseekorg/smg | Fix silent drop of `continuous_usage_stats` in `StreamOptions` serde deserialisation (Rust) |
| [#9550](https://github.com/skypilot-org/skypilot/pull/9550) | skypilot-org/skypilot | Fix RunPod custom image failure — `None` serialised as `"None"` in GraphQL mutation |
| [#6369](https://github.com/feast-dev/feast/pull/6369) | feast-dev/feast | Fix feature view name conflict check scoped incorrectly across projects |
| [#6243](https://github.com/feast-dev/feast/pull/6243) | feast-dev/feast | Fix missing `project_id` filter in SnowflakeRegistry UPDATE path |
| [#6248](https://github.com/feast-dev/feast/pull/6248) | feast-dev/feast | Fix `project_id` scoping in `get_user_metadata` and `delete_project` |

## Stack

Python · Rust · PyTorch · scikit-learn · MLflow · BentoML · Feast · AWS · Docker · PostgreSQL

## Contact

- LinkedIn: [abhishek-kumbhar](https://www.linkedin.com/in/abhishek-kumbhar)
- Email: finabhishek5@gmail.com
