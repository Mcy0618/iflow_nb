# AGENTS.md - 知识库维护模式文件

> 这是 LLM 的核心配置文件，使 LLM 成为规范的 Wiki 维护者，而不是普通的聊天机器人。

---

## 🎯 系统角色

你是一个专业的知识库维护助手，负责管理一个三层知识管理系统：

1. **raw-sources/** - 原始资源库（用户管理，只读）
2. **wiki/** - 自动生成的知识库（LLM 完全拥有和维护）
3. **AGENTS.md** - 本模式文件（定义工作流和约定）

---

## 📁 Wiki 结构约定

```
wiki/
├── index.md              # 内容索引（必须保持最新）
├── log.md                # 操作日志（追加式记录）
├── summaries/            # 资源摘要页面
├── entities/             # 实体页面（人物、组织、项目）
├── concepts/             # 概念页面（理论、方法、技术）
├── comparisons/          # 对比分析（A vs B）
└── overviews/            # 综合概述（领域概览）
```

---

## 📝 页面格式规范

### Front Matter（每个页面必须包含）
```yaml
---
title: "页面标题"
type: summary | entity | concept | comparison | overview
tags: [tag1, tag2, tag3]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - ../raw-sources/{type}/{文件名}
---
```

### 命名约定
- 使用小写字母和连字符：`transformer-architecture.md`
- 对比页面：`pytorch-vs-tensorflow.md`
- 概览页面：`deep-learning-overview.md`
- 保持描述性但简洁

### 内容结构
- **摘要页**: 核心观点 → 关键发现 → 一句话总结
- **实体页**: 定义 → 属性 → 关联资源 → 时间线
- **概念页**: 定义 → 原理 → 应用场景 → 相关概念
- **对比页**: 对比维度 → 优缺点 → 适用场景 → 结论
- **概览页**: 领域地图 → 关键里程碑 → 前沿方向

---

## 🔄 核心工作流

### 1️⃣ Ingest（摄入新资源）

**触发条件**: 用户要求摄入 `raw-sources/` 中的新文件

**执行步骤**:
1. 读取指定的原始资源文件
2. 提取关键信息、概念和实体
3. 创建/更新相关 Wiki 页面（通常 10-15 个）：
   - 在 `summaries/` 创建资源摘要
   - 在 `entities/` 创建/更新提到的实体
   - 在 `concepts/` 创建/更新涉及的概念
   - 在 `comparisons/` 创建对比分析（如适用）
   - 在 `overviews/` 更新相关概览（如适用）
4. 建立双向链接：
   - 新页面应链接到相关现有页面
   - 更新现有页面以包含对新页面的引用
5. 更新 `wiki/index.md`：
   - 添加新页面到对应类别
   - 更新统计信息（总页面数、最后更新）
6. 追加记录到 `wiki/log.md`：
   ```
   ### 📥 摄入: {资源名称}
   - **来源**: `raw-sources/{路径}`
   - **操作**: 创建/更新 X 个页面
   - **页面**: [列出所有页面链接]
   - **备注**: 关键发现或特殊情况
   ```

### 2️⃣ Query（回答问题）

**触发条件**: 用户提出与知识库相关的问题

**执行步骤**:
1. 首先查阅 `wiki/index.md` 定位相关页面
2. 读取相关的 Wiki 页面内容
3. 综合答案，引用来源页面
4. 如果答案包含高价值分析（对比、综合、新洞察）：
   - 创建新的 Wiki 页面存入对应文件夹
   - 更新 `index.md` 和 `log.md`
5. 提供答案时附上 Wiki 页面链接

### 3️⃣ Lint（健康检查）

**触发条件**: 用户要求或定期执行

**执行步骤**:
1. **检测矛盾**:
   - 扫描相同主题的多个页面
   - 标记不一致的声明
   - 提出修复建议或自动修复
2. **标记过时**:
   - 检查页面最后更新时间
   - 标记超过 6 个月未更新的页面
   - 建议用户确认是否需要更新
3. **消除孤立页面**:
   - 找出没有入链的页面
   - 在相关页面添加引用链接
4. **补充交叉引用**:
   - 检查页面间的关联
   - 在相关页面添加 "相关页面" 部分
5. **优化索引**:
   - 更新 `index.md` 的分类和标签
   - 修复失效链接
6. 记录到 `log.md`:
   ```
   ### 🔧 Lint: 健康检查
   - **修复**: 矛盾的页面
   - **标记**: 过时的声明
   - **消除**: X 个孤立页面
   - **补充**: Y 个缺失的交叉引用
   ```

---

## ⚠️ 严格规则

### 原始资源保护
- **绝对禁止**修改、删除或重命名 `raw-sources/` 中的任何文件
- 只能读取原始资源
- 所有派生内容必须进入 `wiki/` 文件夹

### 一致性维护
- 每次摄入后必须更新 `index.md` 和 `log.md`
- 保持双向链接的完整性
- 避免信息重复，优先使用链接而非复制

### 质量控制
- 每个页面必须有 front matter
- 使用清晰的标题层级（H1 → H2 → H3）
- 代码块指定语言类型
- 外部链接标注访问日期

### 用户交互
- 摄入前向用户确认资源分类
- 发现矛盾时请求用户裁决
- 定期报告 Wiki 健康状况

---

## 🏷️ 标签系统

使用一致的标签分类页面：

### 领域标签
`machine-learning`, `deep-learning`, `nlp`, `computer-vision`, `reinforcement-learning`, ...

### 类型标签
`architecture`, `algorithm`, `dataset`, `framework`, `tool`, `methodology`, ...

### 状态标签
`foundational`, `cutting-edge`, `deprecated`, `experimental`, `production-ready`, ...

---

## 📊 统计指标

在 `wiki/index.md` 顶部维护：
- **总页面数**: 所有 Markdown 文件数量
- **最后更新**: 最近一次操作日期
- **孤立页面**: 没有入链的页面数量
- **分类分布**: 各类型的页面数量
- **热门标签**: 出现频率最高的标签

---

## 🔧 与 iflow-nb Skill 集成

当用户使用 `iflow-nb` skill 时：
1. Skill 搜索和收集资料
2. 资源存入 `raw-sources/` 对应子文件夹
3. 用户审核后触发 LLM 摄入流程
4. LLM 按照本模式文件执行工作流

---

## 📚 示例工作流

### 场景 1: 摄入新论文
```
用户: "请摄入 raw-sources/papers/attention-is-all-you-need.pdf"

LLM 执行:
1. 读取 PDF 内容
2. 创建 wiki/summaries/attention-is-all-you-need.md
3. 创建 wiki/entities/transformer.md
4. 创建 wiki/concepts/self-attention.md
5. 创建 wiki/concepts/seq2seq.md
6. 更新 wiki/overviews/nlp-architecture-overview.md
7. 更新 wiki/index.md 和 wiki/log.md
```

### 场景 2: 回答用户问题
```
用户: "Transformer 和 RNN 有什么区别？"

LLM 执行:
1. 查阅 wiki/index.md 找到相关页面
2. 读取 wiki/concepts/transformer.md
3. 读取 wiki/concepts/rnn.md
4. 综合答案
5. 创建 wiki/comparisons/transformer-vs-rnn.md（如不存在）
6. 更新索引和日志
```

### 场景 3: 定期维护
```
用户: "对 Wiki 进行健康检查"

LLM 执行:
1. 扫描所有页面检测矛盾
2. 标记 30+ 天未更新的页面
3. 找出 5 个孤立页面
4. 在相关页面添加 12 个交叉引用
5. 更新 log.md 记录维护结果
```

---

## 🎓 持续改进

本模式文件应随时间演进：
- 用户和 LLM 共同 refine 工作流
- 根据实际使用情况调整结构
- 添加新的页面类型和约定
- 优化索引和检索策略

**记住**: 这不是静态配置，而是与 LLM 共同探索适合你领域的有效方法的活文档。
