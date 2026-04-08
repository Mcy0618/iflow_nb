# 知识库系统 (Knowledge Base)

> 基于 Karpathy "Compile, don't retrieve" 理念构建的三层知识管理系统。

---

## 📖 关于本项目

**iflow_nb** 是一个由 iFlow 团队（[iflow.cn](https://iflow.cn)）支持的知识管理项目，旨在通过 AI Agent 技术帮助用户高效地收集、整理和利用知识。

本项目基于开源社区的力量构建，特别感谢 **iFlow 团队** 提供的 API 平台和技术支持，让知识管理变得更加智能和便捷。

---

## 🏗️ 架构概览

```
knowledge-base/
├── raw-sources/          # 📚 原始资源库（用户管理，LLM 只读）
│   ├── articles/         #    文章、博客
│   ├── papers/           #    学术论文
│   ├── books/            #    电子书
│   ├── data/             #    数据集
│   ├── images/           #    图像
│   ├── videos/           #    视频
│   ├── code/             #    代码
│   └── misc/             #    其他
├── wiki/                 # 🧠 Wiki 知识库（LLM 自动维护）
│   ├── index.md          #    内容索引
│   ├── log.md            #    操作日志
│   ├── summaries/        #    资源摘要
│   ├── entities/         #    实体页面
│   ├── concepts/         #    概念页面
│   ├── comparisons/      #    对比分析
│   └── overviews/        #    综合概述
└── AGENTS.md             # ⚙️ 模式文件（LLM 工作流配置）
```

---

## 📖 三层模型说明

### 1️⃣ 原始资源层 (Raw Sources)
- **定位**: 你的真实来源（Source of Truth）
- **管理**: 用户完全控制
- **规则**: **绝对不可变** - LLM 只能读取
- **内容**: 文章、论文、图像、数据文件等

### 2️⃣ Wiki 层 (Wiki)
- **定位**: LLM 自动生成的知识库
- **管理**: LLM 完全拥有和维护
- **规则**: 自动创建、更新、维护一致性
- **内容**: 摘要、实体页、概念页、对比、概览

### 3️⃣ 模式层 (AGENTS.md)
- **定位**: LLM 的核心配置文件
- **作用**: 定义结构、约定、工作流
- **目标**: 使 LLM 成为规范的 Wiki 维护者

---

## 🔄 核心工作流

### 📥 Ingest（摄入）
```
用户添加资源 → raw-sources/
    ↓
LLM 读取内容
    ↓
创建/更新 Wiki 页面 → wiki/
    ↓
更新索引和日志 → index.md + log.md
```

### ❓ Query（查询）
```
用户提问
    ↓
LLM 查阅 index.md 定位
    ↓
读取相关 Wiki 页面
    ↓
综合答案（可能创建新页面）
```

### 🔧 Lint（维护）
```
定期健康检查
    ↓
检测矛盾、标记过时
    ↓
消除孤立页面、补充引用
    ↓
记录到 log.md
```

---

## 💡 使用示例

### 示例 1: 使用 iflow-nb Skill 收集资源
```bash
# 1. 使用 skill 搜索和收集
/iflow-nb 搜索 transformer 架构相关论文

# 2. 资源存入 raw-sources/papers/

# 3. 触发 LLM 摄入
"请摄入 raw-sources/papers/attention-is-all-you-need.pdf"
```

### 示例 2: 查询知识库
```
"Transformer 和 CNN 有什么区别？"

LLM 会：
- 查阅 wiki/index.md
- 读取相关概念页面
- 综合答案
- 可能创建 wiki/comparisons/transformer-vs-cnn.md
```

### 示例 3: 维护 Wiki
```
"对 Wiki 进行健康检查"

LLM 会：
- 检测页面矛盾
- 标记过时内容
- 消除孤立页面
- 补充交叉引用
```

---

## 🚀 快速开始

### 1. 添加第一个资源
将文件放入 `raw-sources/` 对应子文件夹，例如：
```
raw-sources/papers/my-first-paper.pdf
```

### 2. 触发摄入
告诉 LLM：
```
"请摄入 raw-sources/papers/my-first-paper.pdf"
```

### 3. 查看结果
- 检查 `wiki/` 生成的页面
- 查看 `wiki/index.md` 索引
- 查看 `wiki/log.md` 操作记录

### 4. 提出问题
开始查询你的知识库：
```
"这个资源的核心观点是什么？"
"它与已有哪些概念相关？"
```

---

## 🎯 与项目 Skills 集成

### iflow-nb Skill 工作流
1. **搜索**: 使用 skill 在线搜索相关资料
2. **收集**: 自动下载并整理到 `raw-sources/`
3. **审核**: 用户确认是否纳入知识库
4. **摄入**: LLM 按照 `AGENTS.md` 执行工作流
5. **维护**: 自动更新 Wiki 和索引

### 与其他工具集成
- **Qwen Code**: 直接读取和分析代码资源
- **浏览器插件**: 保存网页文章到 `raw-sources/articles/`
- **PDF 工具**: 提取论文内容供 LLM 分析

---

## 📊 知识库统计

查看 `wiki/index.md` 了解：
- 总页面数
- 分类分布
- 最后更新时间
- 孤立页面数量

---

## 🔮 持续改进

这个系统是**活的文档**，会随时间演进：
- 你和 LLM 共同 refine `AGENTS.md`
- 根据实际使用调整文件夹结构
- 添加新的页面类型和约定
- 优化工作流以适应你的领域

---

## 📚 灵感来源

基于 Andrej Karpathy 的 Gist:
> "Compile, don't retrieve" - 构建持久型知识库的最佳实践

核心理念：让 LLM **编译**知识为结构化 Wiki，而不是每次**检索**原始文档。

---

## 🙏 致谢

本项目得以实现，离不开 **iFlow 团队**（[iflow.cn](https://iflow.cn)）的鼎力支持。感谢他们提供的强大 AI Agent 平台和开放的 API 服务，让知识管理工作flows得以自动化和智能化。

特别感谢 iFlow 团队对开源社区的贡献，让知识管理工具更加普及和易用。
