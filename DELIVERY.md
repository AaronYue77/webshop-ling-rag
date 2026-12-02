# WebShop RAG 交付清单

本清单对应 [Ling Cookbook Issue #11](https://github.com/inclusionAI/ling-cookbook/issues/11)。交付使用 Ling-3.0-tiny 与 GitHub `v1.0.0` 发布的原版 LoRA 适配器。当前交付的评测口径是新版 156 道题及每题一个配对改写。

## 说明、代码与复现入口

| 交付项 | 文件或入口 | 内容 |
|---|---|---|
| 项目说明 | [README.md](README.md) · [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 电商问答场景、问答示例、系统架构、运行步骤和评测对照。 |
| 复现指南与 AI 使用记录 | [RECIPE.md](RECIPE.md) · [AI 辅助记录](RECIPE.md#ai-辅助记录) | 环境、训练与评测命令、推理请求样例、权重来源和 AI 辅助记录。 |
| 训练配置及依赖 | [config.json](training/config.json) · [requirements.txt](training/requirements.txt) | 基座、LoRA 参数、训练设置及 Python 依赖。 |
| 训练代码 | [train.py](training/train.py) · [common.py](training/common.py) · [训练与评测 Notebook](kaggle/webshop-ling-rag.ipynb) | 4-bit NF4 QLoRA、模型装载、训练及历史留出集对照。 |
| 数据与输入输出 | [训练集](data/sft/train.jsonl) · [验证集](data/sft/validation.jsonl) · [数据清单](data/sft/manifest.json) · [ASIN 分组](data/sft/asin-splits.json) · [输入与回答格式](docs/ANSWER-FORMAT.md) | 训练 1,246 条、验证 156 条，包含结构化规划目标。 |
| 数据构造 | [目录整理](scripts/prepare-catalog.cjs) · [样本生成](scripts/prepare-dataset.cjs) · [目录审计](data/catalog-audit.json) | 商品目录整理、问答样本生成和数据检查。 |
| 推理代码与样例 | [serve.py](training/serve.py) · [API 请求样例](RECIPE.md#推理样例) · [推理 Notebook](kaggle/webshop-ling-inference.ipynb) | FastAPI 推理、规划与回答接口及 Kaggle 启动。 |
| 当前交付评测 | [新版 156 题输入 JSONL](data/evaluation/webshop-new-156.jsonl) · [原问法及改写](docs/formal-test-questions.md) · [逐题评分与模型输出](docs/results/test/per-question.md) · [汇总指标](docs/results/test/comparison.json) | README 的九项指标均来自这轮复评，任务宏 F1 为 25.40% → 70.41%。独立复跑入口仍待补充。 |
| 历史留出集复现 | [evaluate.py](training/evaluate.py) · [历史留出集](data/sft/test.jsonl) · [逐题回放脚本](scripts/audit-questions.cjs) · [日志说明](LOGS.md) | 复现训练时的留出集评测。 |
| 演示与检查 | [Windows 问答台](WebShop.html) · [启动问答.cmd](启动问答.cmd) · [公开 Kaggle 推理](https://www.kaggle.com/code/aaronyue77/webshop-ling-inference) · [回归测试](tests/) | 交互演示和本地回归检查。 |

## 权重与数据下载

| 资产 | GitHub | Hugging Face |
|---|---|---|
| 全参微调模型权重 | 本项目使用 QLoRA，未产出全参微调权重。底座来源见[官方 Ling-3.0-tiny](https://huggingface.co/inclusionAI/Ling-3.0-tiny)。 | 不适用 |
| 原版 LoRA Adapter | [v1.0.0 Release](https://github.com/AaronYue77/webshop-ling-rag/releases/tag/v1.0.0) · [权重](https://github.com/AaronYue77/webshop-ling-rag/releases/download/v1.0.0/adapter_model.safetensors) · [适配器配置](https://github.com/AaronYue77/webshop-ling-rag/releases/download/v1.0.0/adapter_config.json) · [运行配置](https://github.com/AaronYue77/webshop-ling-rag/releases/download/v1.0.0/webshop-config.json) | 待发布 |
| 训练、验证与评测数据 | [训练集](data/sft/train.jsonl) · [验证集](data/sft/validation.jsonl) · [新版 156 题评测输入](data/evaluation/webshop-new-156.jsonl) · [公开评测结果](docs/results/test/) | 待发布 |

正式权重 `adapter_model.safetensors` 的 SHA-256 为 `a12308ed323e764e3a14fb3437a9371e8d839394cfa27f134e9db65c2e86b8c9`。

## 官方 Cookbook 提交

[认领登记](https://github.com/inclusionAI/ling-cookbook/issues/11#issuecomment-7250428918)已公开。Issue 指定的交付目录是 `guide/finetuning/ling-3.0-tiny/<your-project-name>/`，官方 Recipe PR 单独提交。
