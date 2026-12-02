# WebShop 训练与评测指南

本页记录 Ling-3.0-tiny LoRA 的训练设置、评测命令和适配器来源。Windows 问答台使用方法见[快速开始](README.md#快速开始)。

## 运行环境与训练配置

正式运行使用 Kaggle T4 × 2 实例中的一张 GPU，采用 Transformers、PEFT 与 bitsandbytes 的 4-bit NF4 QLoRA。底座为 `inclusionAI/Ling-3.0-tiny`，固定版本见下方命令。LoRA rank 8、alpha 16、dropout 0.05，学习率 0.00015，梯度累积 16 步，序列长度 1152，训练一轮。依赖和注意力投影层清单见[依赖文件](training/requirements.txt)与[训练配置](training/config.json)。

**Kaggle 训练**。导入[训练 Notebook](kaggle/webshop-ling-rag.ipynb)，启用 GPU 和 Internet。源码由 Notebook 下载并自动解压定位。先运行 `smoke`，再切换到 `train`。也可通过 `SOURCE_INPUT` 指定已挂载的源码 ZIP 或目录。

## 训练与规划评测命令

在 Linux CUDA 环境或 Kaggle Notebook 中从项目根目录执行。下方 `--split test` 使用包含 156 道题的测试集，对比基座与指定 LoRA 在原问法及改写问法上的规划表现。

~~~bash
python -m pip install -r training/requirements.txt
export CUDA_VISIBLE_DEVICES=0
export WEBSHOP_MODEL_REVISION=9a98e35fe1c9ee255f78dd64771c7ae15a799481
python training/train.py --smoke --output runs/smoke
python training/train.py --output runs/webshop
python training/evaluate.py --adapter runs/webshop/adapter --split test --output runs/webshop/test
~~~

`WEBSHOP_MODEL_REVISION` 固定为正式训练所用版本。更换模型版本、适配器或数据后，请为评测指定新的输出目录。

## 当前交付评测

基座与 `v1.0.0` LoRA 使用相同的生成设置和目录证据。测试集 JSONL 为每道题记录原问法、配对改写、对话上下文、目录证据和参考判定要点。文件的 SHA-256 与汇总指标中的 `data_sha256` 一致。

上面的 `training/evaluate.py` 命令复跑规划对照。正文格式和参考规划 token 损失也可在报告中查看。[测试集 JSONL](data/evaluation/webshop-new-156.jsonl) · [完整题目与逐题结果](docs/results/test/per-question.md) · [汇总指标](docs/results/test/comparison.json)

## 推理样例

连接后，Ling 在 Kaggle 上先理解问题并生成计划。问答台召回候选并提供目录证据，Ling 按原问题核选商品并生成连贯的回答。[输入与回答格式](docs/ANSWER-FORMAT.md)

设置环境变量 WEBSHOP_SERVICE_TOKEN 为至少 24 位的 ASCII 令牌。从[交付清单](DELIVERY.md#5-权重与数据链接)下载三个适配器文件到同一目录，例如 `runs/webshop/adapter`，再启动服务。

~~~bash
python training/serve.py --adapter runs/webshop/adapter --port 8008
~~~

独立 API 的开发测试可向 /v1/plan 发送带 Bearer 令牌的 JSON POST。

~~~json
{"question":"找 50 美元以内的 8.5 码女士鞋，给图片、历史价格和颜色。","context":{"previousResults":[]}}
~~~

预期计划包含 search、女士鞋、US 8.5、预算上限 50，以及图片、目录价、历史价格、尺码和颜色任务。输入和输出字段由 [`web/policy.js`](web/policy.js) 定义。

## 权重、数据与评测

LoRA 权重、两个配置文件、SHA-256 和三个数据集的下载入口见[交付清单](DELIVERY.md#5-权重与数据链接)。

正式训练运行一轮、78 个优化步骤，平均训练损失为 0.0290。[Kaggle 正式训练产物](https://www.kaggle.com/code/aaronyue77/webshop-ling-rag/output?scriptVersionId=372062430)

## 数据准备

SFT 样本按 ASIN 家族和近重复商品分组。

重建商品目录时，先将 WebShop 原始导出放到 `data/webshop-779.json`，运行 `node scripts/prepare-catalog.cjs`。重建问答样本运行 `node scripts/prepare-dataset.cjs`。

## AI 辅助记录

**协助编程和调试。** 我让 ChatGPT 把「找 50 美元以内的 8.5 码女士鞋，给图片、历史价格和颜色」这样的复合请求拆成任务规划、检索和回答三个步骤，再让它协助编写代码与回归测试。调试时，Ling 曾把提示词里的示例写进正文。删掉示例后重新测试，又遇到逐款推荐理由没有通过校验的情况。这个例子让我把检查重点放在每条理由能否从对应商品的目录记录中找到依据，以及目录缺少历史价格时，回答能否明确说明缺项。

**设置训练样本和进行评测。** 我让 ChatGPT 协助设计预算筛选、按上一轮序号追问和商品对比的中英文问法，并把问法写进数据生成脚本里面。脚本根据商品目录和预设任务来生成问题、对话上下文与参考计划，按 ASIN 家族和近重复商品分组划分训练集和验证集，避免相似的商品跨组。评测时，基座和 LoRA 使用同一个包含 156 道题的测试集和相同的生成设置。并且每道题都有另有一种改写问法，用来检查用户换一种说法后，模型能否保留原有的任务和约束。

**凉鞋追问的排查。** 我先让微调后的模型推荐 4 款女鞋。模型给出符合要求的清单后，我追问第二双有哪些颜色、鞋底是什么材质。LoRA 识别出了颜色和材质两项任务，却把追问当成了新搜索。我把对话记录交给 ChatGPT，请它对照上一轮清单、模型输出和参考计划逐项检查。结果发现模型输出了 `search`，`refs` 为空。参考计划应是 `detail`，并用 `refs: [2]` 指向上一轮的第 2 款。如果按原规划执行，检索会重新找商品，回答就可能引用另一双鞋的颜色和鞋底材质。[查看同类问题 W002 的评测记录](docs/results/test/per-question.md#w002)

**提示词修改与复测。** 我请 ChatGPT 拟定一条放进 `/v1/plan` 系统提示词的规则。用户指向上一轮已展示的商品并询问属性时，输出 `detail`，把原清单序号写进 `refs`，只提取本轮要求的任务。比如「第二双有哪些颜色」是查询详情，「再找一双类似第二双的凉鞋」才是新搜索。复测使用同一份四款女鞋清单，分别输入「第二双有哪些颜色？鞋底是什么材质？」「清单第 2 款的鞋底用什么材料？配色也列一下」「刚才排第二的那双，能选哪些颜色？鞋底是什么做的？」「第二双我本来想选金色，它还有什么颜色？鞋底是什么材质？」「我想核对第 2 双的鞋底材料和可选配色」。每题都检查四项，即动作是 `detail`、序号是 `[2]`、保留 `color` 任务、保留 `material` 任务。计划输出通过后，再核对正文引用的是否确实是原清单的第 2 款。
