# 使用示例 (Examples)

> 展示如何使用知识库系统的常见场景。

---

## 📥 示例 1: 摄入学术论文

### 场景
你发现了一篇重要的论文，想要将其纳入知识库。

### 步骤

#### 1. 存入原始资源
```
将论文放入: raw-sources/papers/attention-is-all-you-need.pdf
```

#### 2. 触发摄入
对用户说：
```
请摄入 raw-sources/papers/attention-is-all-you-need.pdf
```

#### 3. LLM 自动执行
LLM 会创建以下页面：
```markdown
wiki/summaries/attention-is-all-you-need.md  # 论文摘要
wiki/entities/google-brain.md                # 提到的机构
wiki/entities/openai.md                      # 提到的机构
wiki/concepts/self-attention.md              # 核心概念
wiki/concepts/transformer.md                 # 架构概念
wiki/concepts/seq2seq.md                     # 相关技术
wiki/concepts/positional-encoding.md         # 技术细节
wiki/comparisons/attention-vs-rnn.md         # 对比分析
wiki/overviews/nlp-architecture-overview.md  # 更新概览
```

#### 4. 更新索引和日志
```markdown
wiki/index.md  # 添加所有新页面
wiki/log.md    # 记录摄入事件
```

---

## ❓ 示例 2: 查询知识库

### 场景
你想了解两个概念的区别。

### 提问
```
Transformer 和 RNN 有什么区别？
```

### LLM 执行流程
1. 查阅 `wiki/index.md` 找到相关页面
2. 读取 `wiki/concepts/transformer.md`
3. 读取 `wiki/concepts/rnn.md`
4. 检查是否存在 `wiki/comparisons/transformer-vs-rnn.md`
5. 如不存在，创建对比页面
6. 综合答案并引用来源

### 回答示例
```markdown
根据知识库中的信息：

**Transformer 的核心特点**:
- 完全基于注意力机制 [wiki/concepts/transformer.md](concepts/transformer.md)
- 并行处理序列 [wiki/comparisons/attention-vs-rnn.md](comparisons/attention-vs-rnn.md)
- 适合长距离依赖

**RNN 的核心特点**:
- 顺序处理序列
- 存在梯度消失问题
- 难以并行化

**主要区别**:
[详细对比...]

更多信息请查看: [wiki/comparisons/transformer-vs-rnn.md](comparisons/transformer-vs-rnn.md)
```

---

## 🔧 示例 3: Wiki 健康检查

### 场景
定期维护知识库，确保质量和一致性。

### 触发
```
对 Wiki 进行健康检查
```

### LLM 执行步骤

#### 1. 检测矛盾
```markdown
发现矛盾:
- wiki/concepts/attention.md 声称 "注意力是 2017 年提出的"
- wiki/entities/bahdanau.md 显示 "Bahdanau 注意力在 2014 年提出"

修复: 更新 attention.md 区分 "Bahdanau 注意力" 和 "Self-Attention"
```

#### 2. 标记过时
```markdown
超过 90 天未更新的页面:
- wiki/concepts/seq2seq.md (最后更新: 2025-12-01)
- wiki/overviews/nlp-history.md (最后更新: 2025-11-15)

建议: 检查是否有新进展需要补充
```

#### 3. 消除孤立页面
```markdown
发现 3 个孤立页面:
- wiki/entities/vaswani.md (无入链)
- wiki/concepts/multi-head-attention.md (无入链)
- wiki/comparisons/cnn-vs-rnn.md (无入链)

修复:
- 在 transformer.md 添加对 vaswani.md 的引用
- 在 attention.md 添加对 multi-head-attention.md 的引用
- 在 overviews/deep-learning-overview.md 添加对 cnn-vs-rnn.md 的引用
```

#### 4. 记录到日志
```markdown
### 🔧 Lint: 健康检查 (2026-04-07)
- **修复**: 1 个矛盾的页面 (attention.md)
- **标记**: 2 个需要更新的页面
- **消除**: 3 个孤立页面
- **补充**: 8 个缺失的交叉引用
```

---

## 🔍 示例 4: 使用 iflow-nb Skill 收集资料

### 场景
你想了解某个主题的最新研究。

### 步骤

#### 1. 使用 Skill 搜索
```
/iflow-nb 搜索 "large language model alignment" 相关论文
```

#### 2. 审核结果
Skill 会找到相关资源，你选择：
```
✓ 存入: rlhf-survey-2024.pdf
✓ 存入: constitutional-ai-paper.pdf
✗ 跳过: 不相关的文章
```

#### 3. 批量摄入
```
请摄入以下资源:
- raw-sources/papers/rlhf-survey-2024.pdf
- raw-sources/papers/constitutional-ai-paper.pdf
```

#### 4. LLM 执行
- 读取所有资源
- 创建/更新相关 Wiki 页面
- 建立概念间的关联
- 可能发现矛盾并提示你确认

---

## 📊 示例 5: 查看知识库统计

### 查询
```
知识库现在有多少内容？
```

### LLM 回答
```markdown
📊 知识库统计 (2026-04-07)

- **总页面数**: 42
- **最后更新**: 2026-04-07
- **孤立页面**: 0

**分类分布**:
- 摘要 (summaries): 12
- 实体 (entities): 8
- 概念 (concepts): 15
- 对比 (comparisons): 4
- 概览 (overviews): 3

**原始资源**:
- 论文: 15
- 文章: 8
- 数据: 3

**热门标签**:
- transformer (12)
- attention (10)
- nlp (8)
- alignment (5)
```

---

## 🎯 示例 6: 添加代码资源

### 场景
你发现了一个优秀的 GitHub 项目。

### 步骤

#### 1. 存入原始资源
```
raw-sources/code/transformer-implementation-pytorch/
├── README.md
├── model.py
├── train.py
└── requirements.txt
```

#### 2. 触发摄入
```
请摄入 raw-sources/code/transformer-implementation-pytorch/
```

#### 3. LLM 创建页面
```markdown
wiki/summaries/transformer-implementation-pytorch.md
wiki/entities/pytorch.md
wiki/concepts/model-architecture-patterns.md
wiki/comparisons/pytorch-vs-tensorflow-implementation.md
```

#### 4. LLM 分析代码
- 提取架构设计
- 识别关键函数
- 对比其他实现
- 更新相关概念页面

---

## 💡 最佳实践

### ✅ 推荐做法
1. **分类存储**: 按资源类型放入对应子文件夹
2. **命名规范**: 使用描述性文件名（小写+连字符）
3. **定期摄入**: 积累一批资源后批量摄入
4. **定期 Lint**: 每周或每月进行健康检查
5. **利用 Skill**: 使用 iflow-nb 自动收集资料

### ❌ 避免做法
1. **直接修改 Wiki**: 让 LLM 自动维护
2. **修改原始资源**: 保持不可变性
3. **忽略矛盾**: 及时处理不一致的内容
4. **孤立页面**: 确保所有页面都有入链

---

## 🚀 开始使用

现在你已经了解了基本用法，可以开始：

1. 添加你的第一个资源到 `raw-sources/`
2. 触发摄入流程
3. 探索生成的 Wiki
4. 提出问题测试知识库

祝你构建知识库愉快！🎉
