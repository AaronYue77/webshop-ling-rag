# WebShop RAG 交付清单

## 1. 说明文档

| 交付项 | 文件或入口 | 内容 |
|---|---|---|
| 项目说明 | [README.md](README.md) · [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 电商问答场景、问答示例、系统架构、运行步骤和评测对照。 |
| 复现指南与 AI 使用记录 | [RECIPE.md](RECIPE.md) · [AI 辅助记录](RECIPE.md#ai-辅助记录) | 环境、训练与评测命令、推理请求样例、权重来源和 AI 辅助记录。 |
| 输入与回答格式 | [输入与回答格式](docs/ANSWER-FORMAT.md) | 结构化规划、目录证据与回答格式。 |

## 2. 训练配置文件

| 交付项 | 文件或入口 | 内容 |
|---|---|---|
| 训练配置及依赖 | [config.json](training/config.json) · [requirements.txt](training/requirements.txt) | 基座、LoRA 参数、训练设置及 Python 依赖。 |
| 训练代码 | [train.py](training/train.py) · [common.py](training/common.py) · [训练与评测 Notebook](kaggle/webshop-ling-rag.ipynb) | 4-bit NF4 QLoRA、模型装载与训练。 |

## 3. 推理样例代码

| 交付项 | 文件或入口 | 内容 |
|---|---|---|
| 推理代码与样例 | [serve.py](training/serve.py) · [API 请求样例](RECIPE.md#推理样例) · [推理 Notebook](kaggle/webshop-ling-inference.ipynb) | FastAPI 推理、规划与回答接口及 Kaggle 启动。 |

## 4. 评测方案及代码

| 交付项 | 文件或入口 | 内容 |
|---|---|---|
| 测试集评测 | [评测方案](RECIPE.md#当前交付评测) · [原问法及改写](docs/formal-test-questions.md) · [逐题评分与模型输出](docs/results/test/per-question.md) · [汇总指标](docs/results/test/comparison.json) · [规划评测脚本](training/evaluate.py) | 在包含 156 道题的测试集上对照基座与 LoRA，支持重跑原问法和改写问法的规划对照。 |
| 回归检查 | [回归测试](tests/) | 本地测试入口。 |

## 5. 权重与数据链接

| 名称 | GitHub链接 |
|---|---|
| LoRA 适配器 | [适配器下载](https://github.com/AaronYue77/webshop-ling-rag/releases/tag/v1.0.0) · [权重](https://github.com/AaronYue77/webshop-ling-rag/releases/download/v1.0.0/adapter_model.safetensors) · [适配器配置](https://github.com/AaronYue77/webshop-ling-rag/releases/download/v1.0.0/adapter_config.json) · [运行配置](https://github.com/AaronYue77/webshop-ling-rag/releases/download/v1.0.0/webshop-config.json) |
| 训练集（1,246 题） | [训练数据](data/sft/train.jsonl) |
| 验证集（156 题） | [验证数据](data/sft/validation.jsonl) |
| 测试集（包含 156 道题） | [测试数据](data/evaluation/webshop-new-156.jsonl)，每道题附配对改写 |

| 交付项 | 文件或入口 | 内容 |
|---|---|---|
| 数据清单与分组 | [数据清单](data/sft/manifest.json) · [ASIN 分组](data/sft/asin-splits.json) | SFT 的样本数、商品分组与划分记录。 |
| 数据构造 | [目录整理](scripts/prepare-catalog.cjs) · [样本生成](scripts/prepare-dataset.cjs) · [目录审计](data/catalog-audit.json) | 商品目录整理、问答样本生成和数据检查。 |

正式权重 `adapter_model.safetensors` 的 SHA-256 为 `a12308ed323e764e3a14fb3437a9371e8d839394cfa27f134e9db65c2e86b8c9`。

## 6. 演示方案链接

| 交付项 | 文件或入口 | 内容 |
|---|---|---|
| Windows 问答台 | [下载项目 ZIP](https://github.com/AaronYue77/webshop-ling-rag/archive/refs/heads/main.zip) · [启动与连接指南](README.md#快速开始) | 下载并解压 ZIP，再双击 `启动问答.cmd`。 |
| Kaggle 模型连接 | [打开推理 Notebook](https://www.kaggle.com/code/aaronyue77/webshop-ling-inference) | 启动推理后，将 Kaggle 的连接 URL 粘贴到问答台。 |

## 官方 Cookbook 提交

[认领登记](https://github.com/inclusionAI/ling-cookbook/issues/11#issuecomment-7250428918)已公开。Issue 指定的交付目录是 `guide/finetuning/ling-3.0-tiny/<your-project-name>/`，官方 Recipe PR 单独提交。
