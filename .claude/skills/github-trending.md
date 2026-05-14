---
name: github-trending
description: 当需要采集 GitHub 热门开源项目时使用此技能
allowed-tools:
  - Read
  - Grep
  - Glob
  - WebFetch
---

# GitHub Trending 采集技能

## 使用场景

- 用户请求采集 GitHub 当日/本周热门开源项目
- 需要为知识库补充最新的 GitHub 技术动态
- 需要了解当前开源社区的热门趋势和明星项目

## 执行步骤

### 第 1 步：搜索热门仓库

通过 WebFetch 访问 GitHub API 获取热门仓库数据：

- 访问 `https://api.github.com/search/repositories?q=created:>2025-01-01&sort=stars&order=desc&per_page=100`
- 也可补充抓取 `https://github.com/trending` 页面获取 Trending 数据
- 覆盖多个语言分类：Python、TypeScript、Rust、Go、JavaScript 等

### 第 2 步：提取信息

对每个仓库提取以下字段：

| 字段 | 说明 |
|------|------|
| `name` | 仓库名称（含 owner，如 `user/repo`） |
| `url` | 仓库地址 `https://github.com/user/repo` |
| `summary` | 仓库描述或 README 首段 |
| `stars` | Star 数量（整数） |
| `language` | 主要编程语言 |
| `topics` | 仓库标签/主题列表 |

### 第 3 步：过滤

**纳入**：与以下领域相关的项目

- AI / LLM / Agent
- 开发工具 / 框架 / 库
- 编程语言 / 运行时
- DevOps / 基础设施

**排除**：

- Awesome 列表（名称以 `awesome-` 开头的仓库）
- 纯教程/课程仓库
- 长期不活跃的项目（最近 6 个月无提交）
- 中文资源汇总类仓库

### 第 4 步：去重

- 按仓库 URL 去重，确保同一项目只出现一次
- 检查 `knowledge/raw/` 目录下已有文件，避免与历史采集数据重复
- 若同一项目已有记录，保留 Star 数更高的版本

### 第 5 步：撰写中文摘要

按以下公式为每个项目撰写中文摘要：

```
[项目名] 是一个 [做什么的工具/库/框架]，[为什么值得关注]
```

要求：

- 摘要长度控制在 50-120 字
- 准确概括项目核心功能和价值
- 突出技术亮点或创新之处
- 语言简洁流畅，避免生硬翻译

### 第 6 步：排序取 Top 15

- 按最新 Star 数从高到低排序
- 取前 15 个项目作为最终结果
- 确保语言和领域分布合理，避免单一类别占比过高

### 第 7 步：输出 JSON

将结果写入文件：

```
knowledge/raw/github-trending-YYYY-MM-DD.json
```

其中 `YYYY-MM-DD` 为采集当天的日期。

## 注意事项

- 采集前先检查 `knowledge/raw/` 目录是否已有当日文件，避免重复采集
- GitHub API 有速率限制（60 次/小时 未认证），合理控制请求频率
- 所有摘要必须基于实际项目内容撰写，**禁止编造**功能或特性
- topics 字段保留英文原文，不做翻译
- 如果项目数不足 15 个，按实际数量输出，不凑数

## 输出格式

```json
[
  {
    "title": "original title in English",
    "url": "https://github.com/user/repo",
    "source": "github-trending",
    "popularity": 256,
    "summary": "中文摘要，简洁描述该项目或文章的核心内容和技术亮点"
  },
  {
    "title": "HN Discussion: Some Interesting Topic",
    "url": "https://news.ycombinator.com/item?id=123456",
    "source": "hacker-news",
    "popularity": 320,
    "summary": "中文摘要，概括讨论主题、关键观点和社区反馈"
  }
]
```
