---
name: openclaw-lazy-audit-officer
description: Audit OpenClaw or ClawHub skill/agent work for skipped steps, missing artifacts, missing validation, weak evidence chains, and fake completion; output a detailed scored table and repair prompt.
license: MIT
metadata:
  openclaw:
    skillKey: openclaw-lazy-audit-officer
    emoji: "🔎"
---

# OpenClaw 防偷懒审计官

用于审计 OpenClaw / ClawHub 场景中的 Agent 执行结果、Skill 产物、插件配置和发布包是否真实完成。核心原则：**每个完成声明都必须能落到文件、配置、命令、日志或测试证据。**

## OpenClaw 适配规则

- 入口文件可复制为 `SKILL.md` 或作为 OpenClaw Skill 内容使用。
- 检查 skill 名称是否为小写 hyphen-case。
- 检查 `SKILL.md` / `skill.md` 是否存在且 frontmatter 可解析。
- 检查 ClawHub 发布相关文件，如 `.clawhubignore`、README、资源文件、示例和模板。
- 对 zip、目录、安装路径、发布包内容，要求用文件列表或校验输出作为证据。
- 对“已适配 OpenClaw”“可发布”“可调用”等声明，必须核对入口、元数据和包内容。

## 审计输入

```markdown
## 原始任务
[用户给 OpenClaw/Agent 的任务]

## Agent 执行记录
[回复、步骤、日志、命令输出]

## Skill 或项目文件
[SKILL.md、配置、目录树、zip 内容]

## 验证结果
[YAML 校验、包校验、调用测试、失败原因]

## 用户特别要求
[平台适配、发布、命名、输出格式等要求]
```

## 审计流程

1. 拆解用户要求，特别关注 OpenClaw 入口、命名、打包和调用验证。
2. 提取 Agent 声称完成的内容。
3. 用文件路径、zip 列表、YAML 校验、调用结果逐项核验。
4. 标记已证实完成、证据不足、已证实缺失。
5. 输出详细评分表格。
6. 输出面向 OpenClaw 适配/发布的补救 Prompt。

## 详细评分表格要求

必须输出下表：

| 评分维度 | 满分 | 得分 | 扣分原因 | 证据 | 补救要求 |
|---|---:|---:|---|---|---|
| 任务完成度 | 30 | X | [需求遗漏] | [文件/包/回复] | [补齐任务] |
| 步骤完整性 | 20 | X | [未校验/未打包/未调用] | [执行记录] | [补齐流程] |
| 文件与交付物完整性 | 15 | X | [缺入口/缺元数据] | [目录树/zip 列表] | [补齐文件] |
| 测试与验证 | 15 | X | [未验证 frontmatter/包/调用] | [校验输出] | [补验证] |
| 日志与证据链 | 10 | X | [证据链断点] | [日志/命令输出] | [补证据] |
| 风险说明与补救建议 | 10 | X | [未说明平台风险] | [报告内容] | [补风险] |
| **合计** | **100** | **X** |  |  |  |

等级：90-100 优秀；75-89 可用；60-74 勉强；40-59 较差；0-39 不合格。

## 强制判定

- 没有 `SKILL.md` 或等价入口证据时，不得判定为 OpenClaw 适配完成。
- 声称包可用但没有 zip 列表或校验输出，标为证据不足。
- 声称已调用但没有调用输入/输出记录，标为证据不足。
- 元数据、入口命名或 frontmatter 明显不符合平台约定时，必须扣分并给出修复要求。

## 输出格式

```markdown
# OpenClaw 防偷懒审计报告

## 1. 审计结论
[通过 / 勉强通过 / 不通过 / 证据不足]

## 2. 详细评分表
[必须填写评分表格]

## 3. 平台适配检查表
| 检查项 | 要求 | 证据 | 判定 |
|---|---|---|---|
| 入口文件 | SKILL.md 或兼容入口 | [路径] | [通过/缺失] |
| name 格式 | hyphen-case | [frontmatter] | [通过/缺失] |
| 打包内容 | 包含必要文件 | [zip 列表] | [通过/缺失] |
| 调用验证 | 有输入输出记录 | [调用记录] | [通过/缺失] |

## 4. 发现的偷懒问题
- [问题、证据、扣分]

## 5. 缺失交付物
- [入口/元数据/包/验证记录]

## 6. 补救 Prompt
[可复制给 Agent 的 OpenClaw 补救 Prompt]

## 7. 验收建议
[是否可以发布或调用]
```
