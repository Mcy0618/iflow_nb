# Wiki 知识库 (Wiki)

## 📌 定位
这里是 LLM **完全拥有和维护** 的知识库，由自动生成的 Markdown 文件组成。

## 📂 文件夹结构
```
wiki/
├── index.md              # 内容索引（LLM 维护）
├── log.md                # 操作日志（LLM 维护）
├── summaries/            # 资源摘要页面
├── entities/             # 实体页面（人物、组织、项目）
├── concepts/             # 概念页面（理论、方法、技术）
├── comparisons/          # 对比分析（A vs B、多方案比较）
└── overviews/            # 综合概述（领域概览、主题综述）
```

## 🔄 LLM 维护操作

### Ingest（摄入新资源）
当 `raw-sources/` 添加新文件时：
1. 读取原始资源内容
2. 提取关键信息和概念
3. 创建/更新 10-15 个相关 Wiki 页面
4. 更新 `index.md` 和 `log.md`
5. 维护交叉引用和链接一致性

### Query（回答问题）
当用户提问时：
1. 先查阅 `index.md` 定位相关页面
2. 读取相关 Wiki 页面
3. 综合答案
4. 如有高价值分析，创建新页面存入 Wiki

### Lint（定期维护）
定期检查 Wiki 健康：
1. 修复页面矛盾
2. 标记过时声明
3. 消除孤立页面（无入链）
4. 补充缺失的交叉引用
5. 优化索引结构

## 📝 页面类型规范

### 摘要页 (summaries/)
- 文件名：`{原始资源名}.md`
- 内容：核心观点、关键发现、一句话总结

### 实体页 (entities/)
- 文件名：`{实体名}.md`
- 内容：定义、属性、关联资源、时间线

### 概念页 (concepts/)
- 文件名：`{概念名}.md`
- 内容：定义、原理、应用场景、相关概念

### 对比页 (comparisons/)
- 文件名：`{A}-vs-{B}.md`
- 内容：对比维度、优缺点、适用场景

### 概览页 (overviews/)
- 文件名：`{主题}-overview.md`
- 内容：领域地图、关键里程碑、前沿方向

## 🎯 链接约定
- 使用相对路径：`[页面名](concepts/transformer.md)`
- 双向链接：A 引用 B 时，B 也应有反向链接
- 外部引用：标注来源 URL 和访问日期

## 🏷️ 标签系统
在每个页面顶部添加 YAML front matter：
```yaml
---
title: "页面标题"
type: summary | entity | concept | comparison | overview
tags: [tag1, tag2, tag3]
created: 2024-01-01
updated: 2024-01-15
sources:
  - ../raw-sources/papers/attention-is-all-you-need.md
---
```
