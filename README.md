# Design Audit + Polish

> 一键消除 AI 编程助手的"模板感"设计。先严格校验规范，再做视觉润色。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 概述

**design-audit-polish** 是一个 OpenCode 技能包，它将两个强大的设计工具串联成一个完整的工作流：

1. **[Impeccable](https://github.com/pbakaus/impeccable)**（23 条设计指令 + 44 项检测规则）→ 严格校验布局规范、无障碍标准、性能指标
2. **[Taste Skill](https://github.com/Leonxlnx/taste-skill)**（三拨杆反模板系统）→ 视觉润色，消除 AI 编程助手的特征模板痕迹

搭配使用，既严谨又好看，省去大量手动调样式的时间。

## 工作流

```
/design-audit-polish
```

| 阶段 | 工具 | 做什么 |
|------|------|--------|
| **Phase 1: Critique** | Impeccable 评审 | 设计启发式评分：视觉层级、信息密度、品牌一致性 |
| **Phase 2: Audit** | Impeccable 审计 | 技术检查：无障碍对比度、DOM 性能、响应式布局、代码质量 |
| **Phase 3: Polish** | Taste Skill 润色 | 三拨杆反模板优化：VARIANCE=8（非对称布局）、MOTION=6（适度动感）、DENSITY=4（充裕留白） |

### 效果对比

| 润色前（AI 模板） | 润色后（设计感） |
|------------------|----------------|
| 居中英雄区 + 紫蓝渐变 | 非对称分屏 + 中性底色 |
| Inter 字体 + 三张等大功能卡 | Geist/Satoshi + 卡片按需使用 |
| 每个 section 都有小字标签 | 每 3 个 section 最多 1 个标签 |
| 缺少交互状态（加载/空/错误） | 完整交互状态 + 触觉反馈 |

## 安装

### 前置要求

- [OpenCode](https://opencode.ai) 桌面版或 CLI
- 已安装 `oh-my-openagent@latest` 插件（OpenCode 默认包含）

### 步骤

```bash
# 1. 克隆仓库
git clone https://github.com/你的用户名/design-audit-polish.git

# 2. 复制到 OpenCode skills 目录
# Windows:
cp -Recurse design-audit-polish $env:USERPROFILE\.config\opencode\skills\
# macOS / Linux:
cp -r design-audit-polish ~/.config/opencode/skills/

# 3. 重启 OpenCode（或重载）
```

### 手动安装

直接将 `design-audit-polish/` 整个文件夹复制到：

| 平台 | 路径 |
|------|------|
| Windows | `C:\Users\你的用户名\.config\opencode\skills\` |
| macOS | `~/.config/opencode/skills/` |
| Linux | `~/.config/opencode/skills/` |

## 使用方法

### 全流程运行

```
/design-audit-polish
```

### 指定目标文件

```
/design-audit-polish src/components/Header.tsx
```

### 只跑单个阶段

```
/design-audit-polish critique      # 只评审
/design-audit-polish audit         # 只审计
/design-audit-polish polish        # 只润色
```

### 跳过阶段

```
/design-audit-polish --no-critique
/design-audit-polish --no-audit
/design-audit-polish --polish-only
```

### 调整拨杆（对话式覆盖）

在 Phase 3 执行时，可对话覆盖三个拨杆：

- **VARIANCE** (1-10, 默认 8): 布局不对称度。越高越艺术/不拘一格
- **MOTION** (1-10, 默认 6): 动效强度。越高越电影感
- **DENSITY** (1-10, 默认 4): 内容密度。越高越紧凑

```
"把 VARIANCE 降到 5，我想要更规整的布局"
```

## 技术细节

### Phase 1: Impeccable Critique

Impeccable 的 `critique` 命令执行启发式设计评审，输出带得分的评审报告（含 P0/P1/P2 问题分类）。覆盖：
- 视觉层级与信息架构
- 认知负荷与内容密度
- 审美一致性与品牌遵循
- 交互设计与微交互

### Phase 2: Impeccable Audit

Impeccable 的 `audit` 命令执行技术质量审计：
- 无障碍（WCAG AA 对比度、ARIA 标签、键盘导航）
- 性能（DOM 成本、动画预算、打包影响）
- 响应式（断点、溢出、移动端折叠）
- 代码质量（语义 HTML、z-index 规范）

### Phase 3: Taste Skill Polish

Taste Skill 的防模板系统通过三个拨杆控制输出风格，自动修正常见的 AI 设计特征：
- 视觉层级优化
- 色彩校准（去除 AI 紫/蓝渐变，使用中性底色+单一强调色）
- 布局多样化（打破居中偏执，强制非对称结构）
- 卡片与间距规范
- 排版规范（字体选择、字号层级）
- 英雄区约束（视口适配、文案长度限制）

## 致谢

- **[Impeccable](https://github.com/pbakaus/impeccable)** — Philipp Bakaus 开发的设计审核系统，提供 23 条设计指令和 44 项检测规则
- **[Taste Skill](https://github.com/Leonxlnx/taste-skill)** — Leonxlnx 开发的反模板前端技能，解决 AI 编程助手的模板化设计问题

## 许可证

[MIT](LICENSE)
