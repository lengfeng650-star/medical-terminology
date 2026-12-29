---
pretty_name: 医学术语数据集
license: other
license_name: source-specific
license_link: LICENSE
language:
- zh
- en
tags:
- medical
- terminology
configs:
- config_name: default
  data_files:
  - split: train
    path: data/terms.jsonl
---

# 医学术语数据集

收录原始词条及来源编码，共 1,000 条，每类 100 条。

[下载术语 JSONL](https://github.com/lengfeng650-star/medical-terminology/raw/refs/heads/main/data/terms.jsonl)

## 数据构成

疾病与手术编码、疾病与症状、解剖与表型、检验与生物医学、临床研究与公共卫生、药物与干预、医疗器械、医学影像、中文医学术语和综合医学术语共 10 类。

## 字段清单

| 对象 | 字段 |
| --- | --- |
| 词条 | `category`、`term`、`language`、`source`、`source_code` |

## 适用场景

医学词表检索、术语识别、编码核对和分类评测。

## 后续新增

中文语料实体、中医证候与治法、罕见病、肿瘤分类、临床遗传与变异、疫苗接种、药物基因组学、细胞系。

## 许可与署名

各术语沿用来源许可。[来源与许可](https://github.com/lengfeng650-star/medical-terminology/blob/main/LICENSE)

## 联系方式

[数巨有谱官网](https://www.shujuyoupu.com/) · [bussiness@shujuyoupu.com](mailto:bussiness@shujuyoupu.com)
