# Love Essence Wiki - Schema

---
type: schema
created: 2026-05-18
version: 1.0
---

## 知识库概述

本知识库为 **Love-Essence Skill** 提供科学基础，基于 Karpathy LLM Wiki 架构构建。

**核心命题**：爱不是单一物质，而是不同神经递质的组合配方。理解爱的本质配比（本能/责任/选择），能让我们更理智地看待关系；将爱显化为具体行动，能提升幸福感。

---

## 三层架构

### Raw Sources（原始资料层）
- **位置**：`raw/sources/`
- **内容**：原始研究资料（论文、书籍、演讲）
- **特性**：不可变，只读
- **作用**：知识库的源数据

### Wiki（知识库层）
- **位置**：`wiki/`
- **内容**：LLM生成的结构化知识页面
- **特性**：可读写，持续更新
- **作用**：知识的结构化呈现

### Schema（配置层）
- **位置**：`SCHEMA.md`（本文件）
- **内容**：知识库的结构、约定、工作流程
- **特性**：指导LLM如何维护知识库

---

## 目录结构

```
love-essence-wiki/
├── SCHEMA.md                    # 本文件：知识库配置
├── raw/
│   └── sources/                 # 原始研究资料
│       ├── 01-helen-fisher-three-stages-of-love.md
│       ├── 02-romanian-orphanage-study.md
│       ├── 03-avpr1a-gene-pair-bonding.md
│       ├── 04-drd4-gene-infidelity.md
│       └── 05-oxytocin-release-threshold.md
└── wiki/
    ├── index.md                 # 知识库索引
    ├── log.md                   # 操作日志
    ├── concepts/                # 概念页面
    │   ├── 浪漫爱.md
    │   ├── 依恋.md
    │   ├── 多巴胺.md
    │   ├── 催产素.md
    │   ├── 血管加压素.md
    │   └── 早期依恋.md
    ├── entities/                # 实体页面
    │   ├── Helen-Fisher.md
    │   ├── Charles-Nelson.md
    │   └── Gottman.md
    ├── themes/                  # 主题页面
    │   ├── 爱的本质配比.md
    │   └── 爱的神经科学.md
    └── synthesis/               # 综合页面（待创建）
```

---

## 页面类型与约定

### 概念页面 (Concepts)

**位置**：`wiki/concepts/`

**YAML Frontmatter**：
```yaml
---
type: concept
tags: [标签1, 标签2]
sources: [来源文件编号]
created: YYYY-MM-DD
---
```

**内容结构**：
1. 定义
2. 神经机制/生物学基础
3. 特征/表现
4. 对 Love-Essence 的启示
5. 相关概念（双向链接）
6. 参考文献

**命名约定**：使用中文名称，如 `浪漫爱.md`、`依恋.md`

---

### 实体页面 (Entities)

**位置**：`wiki/entities/`

**YAML Frontmatter**：
```yaml
---
type: entity
category: researcher
tags: [标签1, 标签2]
sources: [来源文件编号]
created: YYYY-MM-DD
---
```

**内容结构**：
1. 基本信息
2. 主要贡献
3. 核心发现
4. 对 Love-Essence 的贡献
5. 相关概念
6. 外部链接

**命名约定**：使用英文名称，如 `Helen-Fisher.md`

---

### 主题页面 (Themes)

**位置**：`wiki/themes/`

**YAML Frontmatter**：
```yaml
---
type: theme
tags: [标签1, 标签2]
sources: [来源文件编号列表]
created: YYYY-MM-DD
---
```

**内容结构**：
1. 核心命题
2. 分层分析
3. 综合洞察
4. 对 Love-Essence 的启示
5. 相关概念
6. 参考文献

**命名约定**：使用中文名称，如 `爱的本质配比.md`

---

## 双向链接约定

### 内部链接格式
- 使用 `[[概念名]]` 格式
- 例如：`[[浪漫爱]]`、`[[催产素]]`

### 链接到原始资料
- 使用相对路径：`../raw/sources/01-helen-fisher-three-stages-of-love.md`

### 链接到其他wiki页面
- 使用相对路径：`./concepts/浪漫爱.md`

---

## 工作流程

### Ingest（摄入新资料）

**触发**：用户添加新的研究资料到 `raw/sources/`

**流程**：
1. 读取新资料
2. 提取关键概念和实体
3. 创建或更新概念页面
4. 创建或更新实体页面
5. 更新主题页面
6. 更新索引
7. 追加日志

**输出**：
- 新的概念/实体/主题页面
- 更新的现有页面
- 更新的索引
- 新的日志条目

---

### Query（查询）

**触发**：用户提问或访谈过程中需要引用知识

**流程**：
1. 读取索引页面
2. 根据关键词找到相关页面
3. 读取相关页面内容
4. 综合回答并引用来源

**输出**：
- 基于知识库的回答
- 引用相关概念和原始资料

---

### Lint（健康检查）

**触发**：定期维护

**检查项**：
- 孤立页面（无入链）
- 缺失的概念页面（被引用但未创建）
- 过时的信息（与原始资料矛盾）
- 缺失的交叉引用

**输出**：
- 健康检查报告
- 建议的改进措施

---

## 与 Love-Essence Skill 的整合

### 知识库路径
```
C:\Users\wcsjtu\.qianfan\workspace\6d02d1be99bc48839c5b7c9865c722ec\love-essence-wiki\
```

### 访问方式
1. **Phase 1（爱的地图绘制）**：引用 `wiki/concepts/早期依恋.md`
2. **Phase 2（本质配比分析）**：引用 `wiki/themes/爱的本质配比.md`
3. **Phase 3（爱的显化）**：引用 `wiki/concepts/催产素.md`
4. **Phase 4（配方总结）**：综合所有相关概念

### 索引入口
```
wiki/index.md
```

---

## 扩展指南

### 添加新概念
1. 在 `wiki/concepts/` 创建新页面
2. 添加 YAML frontmatter
3. 填写内容结构
4. 添加双向链接到相关概念
5. 更新索引

### 添加新实体
1. 在 `wiki/entities/` 创建新页面
2. 添加 YAML frontmatter
3. 填写内容结构
4. 添加双向链接到相关概念
5. 更新索引

### 添加新主题
1. 在 `wiki/themes/` 创建新页面
2. 添加 YAML frontmatter
3. 综合多个概念和实体
4. 添加双向链接
5. 更新索引

---

## 注意事项

1. **保持原始资料不可变**：不要修改 `raw/sources/` 中的文件
2. **维护双向链接**：确保概念之间的链接是双向的
3. **更新索引**：每次添加新页面后更新 `wiki/index.md`
4. **记录日志**：每次操作后追加到 `wiki/log.md`
5. **引用来源**：每个概念/实体/主题页面必须引用原始资料

---

*最后更新: 2026-05-18*
