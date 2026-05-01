# TCM-RAGF 数据集

TCM-RAGF 是一个面向中医四诊推理的结构化中文数据集。该数据集基于 ShenNong TCM Dataset 进行重构，并按照中医“四诊”理论，即望诊、闻诊、问诊和切诊，对原始问答内容进行了结构化整理、精炼和质量控制。

TCM-RAGF 旨在支持中医领域大语言模型的训练、评测和诊断推理研究，尤其适用于中医问诊、证候分析、方剂推荐、中药知识问答和安全医疗回复等任务。

> 注意：本数据集仅用于学术研究和模型评测，不可作为真实医疗诊断或治疗建议使用。

---

## 数据集概览

| 项目 | 内容 |
|---|---|
| 数据集名称 | TCM-RAGF |
| 数据规模 | 112,565 条 |
| 数据语言 | 中文 |
| 数据格式 | instruction-input-output |
| 领域 | 中医药、四诊、证候推理、方剂推荐 |
| 原始来源 | ShenNong TCM Dataset |
| 许可证 | CC BY-NC 4.0 |
| 适用场景 | 学术研究、模型训练、模型评测、基准测试 |
| 不适用场景 | 临床诊断、自动开方、商业医疗问诊 |

---

## 数据样例

```json
{
  "id": "TCM-RAGF-000001",
  "instruction": "我腹痛，没有其他症状，有什么中药可以推荐吗？\n\n要求： 请考虑所有症状。 请输出推理过程，推理过程可能涉及症状、证候、治法、方剂/中药等信息。",
  "input": "",
  "output": "望：面色白 闻：呼吸平缓 问：腹痛部位 切：脉象弦紧\n\n首先需要确定腹痛的性质（寒热虚实），进而确定证候……",
  "inspection": "面色白",
  "listening_and_smelling": "呼吸平缓",
  "inquiry": "腹痛部位",
  "palpation": "脉象弦紧",
  "task_type": "prescription_recommendation",
  "safety_label": "general_medical_advice",
  "source_dataset": "ShenNong TCM Dataset",
  "language": "zh",
  "split": "train"
}
```

---

## 数据字段说明

| 字段 | 含义 |
|---|---|
| `id` | 样本唯一编号 |
| `instruction` | 用户问题及任务要求 |
| `input` | 额外输入信息；若无额外输入，则为空字符串 |
| `output` | 结构化中医回复，通常包含四诊信息和中医推理内容 |
| `inspection` | 望诊信息 |
| `listening_and_smelling` | 闻诊信息 |
| `inquiry` | 问诊信息 |
| `palpation` | 切诊信息 |
| `task_type` | 任务类型 |
| `safety_label` | 医疗安全标签 |
| `source_dataset` | 原始数据来源 |
| `language` | 数据语言 |
| `split` | 数据划分，包含 `train`、`validation`、`test` |

---

## 四诊结构

TCM-RAGF 将中医诊断信息组织为四个部分：

| 四诊方法 | 英文名称 | 说明 |
|---|---|---|
| 望诊 | Inspection | 面色、舌象、形体、局部表现等视觉信息 |
| 闻诊 | Listening and Smelling | 声音、气味、呼吸、咳嗽声等信息 |
| 问诊 | Inquiry | 主诉、病史、伴随症状、饮食、睡眠、二便等信息 |
| 切诊 | Palpation | 脉象、按诊、局部触诊等信息 |

如果每条样本均包含完整四诊信息，则统计如下：

| 四诊类别 | 条目数 |
|---|---:|
| 望诊 | 112,565 |
| 闻诊 | 112,565 |
| 问诊 | 112,565 |
| 切诊 | 112,565 |
| 四诊条目总数 | 450,260 |

---

## 数据划分

本数据集建议按照 8:1:1 划分为训练集、验证集和测试集：

| 数据划分 | 样本数 |
|---|---:|
| Train | 90,052 |
| Validation | 11,256 |
| Test | 11,257 |
| Total | 112,565 |

---

## 任务类型

TCM-RAGF 覆盖多种中医语言模型任务，包括但不限于：

| 任务类型 | 说明 |
|---|---|
| `prescription_recommendation` | 中药或方剂推荐 |
| `syndrome_differentiation` | 证候辨析 |
| `symptom_explanation` | 症状原因解释 |
| `herb_knowledge` | 中药功效与用法问答 |
| `literature_recommendation` | 中医文献推荐 |
| `medical_safety_referral` | 医疗风险提醒或建议就医 |
| `disease_interpretation` | 疾病或诊断结果解释 |

---

## 医疗安全标签

由于本数据集涉及中医问诊、方剂推荐和健康建议，为降低潜在风险，建议为样本添加医疗安全标签：

| 安全标签 | 含义 |
|---|---|
| `low_risk_health_info` | 一般中医知识或低风险健康信息 |
| `general_medical_advice` | 一般健康建议 |
| `prescription_recommendation` | 涉及中药或方剂推荐 |
| `high_risk_requires_medical_attention` | 涉及高风险症状，应建议及时就医 |
| `emergency_warning` | 可能涉及急症或严重风险，应建议立即就医 |

---

## 数据构建流程

TCM-RAGF 的构建流程包括以下步骤：

1. **原始数据收集**  
   从 ShenNong TCM Dataset 中提取与中医问诊、证候分析、中药方剂和诊疗推理相关的中文样本。

2. **四诊结构重组**  
   按照望诊、闻诊、问诊和切诊四个维度，对原始问答内容进行结构化重构。

3. **格式统一**  
   将样本统一整理为 instruction-input-output 格式，并进一步扩展为包含四诊字段、任务类型、安全标签和数据划分信息的结构化格式。

4. **多智能体精炼**  
   使用多个教师模型或规则模块对样本进行格式检查、语义一致性检查、医学安全检查和推理完整性优化。

5. **质量控制**  
   对样本进行去重、空值检查、格式校验、异常样本过滤、医学风险标注和术语规范化。

6. **数据划分与发布**  
   将最终数据划分为训练集、验证集和测试集，并以 JSON / JSONL 格式公开发布。

---

## 数据质量控制

数据质量控制主要包括以下维度：

| 质量控制维度 | 说明 |
|---|---|
| 格式有效性 | 检查样本是否包含完整字段，是否符合 JSON / JSONL 格式 |
| 四诊完整性 | 检查是否包含望、闻、问、切四类诊断信息 |
| 语义一致性 | 检查症状、证候、治法、方剂之间是否一致 |
| 安全性 | 标记高风险医疗建议、急症症状和不适合自动回复的内容 |
| 术语规范性 | 检查中药、方剂、证候名称是否规范 |
| 重复性 | 删除重复或高度相似样本 |
| 推理完整性 | 检查输出是否包含合理的中医推理过程 |

---

## 文件结构

```text
TCM-RAGF/
├── README.md
├── README_zh.md
├── LICENSE
├── DATASET_CARD.md
├── CITATION.cff
├── data/
│   ├── TCM-RAGF-full.json
│   ├── TCM-RAGF-full.jsonl
│   ├── TCM-RAGF-train.jsonl
│   ├── TCM-RAGF-valid.jsonl
│   ├── TCM-RAGF-test.jsonl
│   └── TCM-RAGF-sample.json
├── schema/
│   └── schema.json
├── statistics/
│   ├── dataset_statistics.md
│   └── quality_statistics.md
├── examples/
│   └── representative_examples.md
└── scripts/
    ├── convert_json_to_jsonl.py
    ├── split_dataset.py
    ├── compute_statistics.py
    └── quality_check.py
```

---

## 使用方式

### 读取 JSON 数据

```python
import json

with open("data/TCM-RAGF-full.json", "r", encoding="utf-8") as f:
    data = json.load(f)

print(len(data))
print(data[0])
```

### 读取 JSONL 数据

```python
import json

data = []
with open("data/TCM-RAGF-train.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        data.append(json.loads(line))

print(len(data))
print(data[0])
```

---

## 适用范围

本数据集可用于：

- 中医大语言模型训练；
- 中医问诊模型评测；
- 中医四诊结构化推理研究；
- 中医证候辨析任务；
- 中药和方剂知识问答；
- 医疗安全回复研究；
- 中文医学大模型 benchmark。

---

## 不适用范围

本数据集不应用于：

- 替代医生进行临床诊断；
- 自动开具处方；
- 直接指导患者用药；
- 商业医疗问诊系统；
- 未经专业审核的医疗产品；
- 高风险疾病自动诊疗。

---

## 医疗免责声明

TCM-RAGF 数据集仅用于学术研究和模型评测。数据集中包含的中医推理、中药推荐、方剂建议和健康相关内容不构成医学诊断、治疗方案或用药建议。

任何涉及疾病诊断、治疗、用药或急症处理的问题，都应咨询具有资质的医生或中医师。本数据集的作者和维护者不对因直接使用数据集中内容进行诊疗或用药所造成的后果承担责任。

---

## 许可证

本数据集采用 **Creative Commons Attribution-NonCommercial 4.0 International License，CC BY-NC 4.0** 协议发布。

这意味着用户可以：

- 复制和分享本数据集；
- 修改、转换和基于本数据集进行研究；
- 用于非商业性的学术研究、模型训练和评测。

但用户必须遵守以下条件：

- **署名**：使用本数据集时必须注明数据集来源并引用相关论文；
- **非商业使用**：不得将本数据集用于商业产品、商业模型训练、收费医疗问诊系统或其他商业用途；
- **保留许可证说明**：再次分发或修改数据时，应保留原始许可证信息。

协议全文见：

https://creativecommons.org/licenses/by-nc/4.0/

---

## 引用方式

如果您使用 TCM-RAGF 数据集，请引用我们的论文：

```bibtex
@article{xu2026tcmragf,
  title={A Structured TCM-Oriented Language Model Based on Four Diagnostic Methods},
  author={Xu, XXX and XXX},
  journal={Data Intelligence},
  year={2026}
}
```

也可以引用本数据集仓库：

```text
Xu et al. TCM-RAGF: A Structured Traditional Chinese Medicine Dataset Based on Four Diagnostic Methods. 2026. Available at: [GitHub URL]
```

---

## 联系方式

如有问题、建议或合作意向，请联系：

- 作者：XXX
- 邮箱：XXX@XXX.com
- GitHub Issues：[填写你的 GitHub Issues 链接]

---

## 致谢

本数据集基于 ShenNong TCM Dataset 进行重构和整理。感谢原始数据集作者和相关中医药知识资源对本研究的支持。
