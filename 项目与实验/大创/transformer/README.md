# Transformer 教学项目

从零理解并应用 Transformer 的 Jupyter 教学项目，适合已了解基本思路但不知如何动手实现的学习者。

## 为什么用 Jupyter？

- **逐步执行**：每个概念独立成块，可单独运行观察输出
- **图文并茂**：Markdown 穿插解释，边看边练
- **可视化**：方便画注意力权重、位置编码等
- **交互式**：可修改参数（如 `num_heads`、`d_model`）观察变化

## 项目结构

```
transformer/
├── 01_Transformer从零入门.ipynb   # 核心：从注意力到完整编码器
├── 02_实战_文本分类.ipynb        # 应用：真实数据训练分类器
├── requirements.txt
└── README.md
```

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 启动 Jupyter

```bash
jupyter notebook
```

或使用 VS Code / Cursor 直接打开 `.ipynb` 文件运行。

### 3. 学习顺序

1. 打开 `01_Transformer从零入门.ipynb`，按顺序运行每个单元格
2. 理解：缩放点积注意力 → 多头注意力 → 位置编码 → 编码器块
3. 完成后再运行 `02_实战_文本分类.ipynb`，用真实数据训练

## 学习路线图

| 笔记本 | 内容 |
|--------|------|
| 01 | 缩放点积注意力、多头注意力、位置编码、编码器块、分类头 |
| 02 | 词表构建、DataLoader、训练循环、预测与评估 |

## 扩展方向

- 使用 `transformers` 库的预训练模型（如 BERT）做下游任务
- 加入 Decoder 做生成任务（机器翻译、摘要）
- 用中文数据集（如 ChnSentiCorp、THUCNews）替换示例数据

## 参考

- 论文：[Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- PyTorch 官方 Transformer 教程
