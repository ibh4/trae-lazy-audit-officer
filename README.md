# TRAE 防偷懒审计官 / TRAE Lazy Audit Officer

## 中文说明

### 项目简介
<img width="1300" height="860" alt="image" src="https://github.com/user-attachments/assets/9417236d-737f-4c0b-8837-6e67356dbf97" />

**TRAE 防偷懒审计官** 是一个用于审计 AI Agent 执行结果的 SOLO Skill。

它专门检查 Agent 是否存在：跳步骤、少做事、不保存日志、空壳文件、无测试验证、报告无证据链、声称“已完成”但缺少核心交付物等问题。

核心目标：

> 让每一次 Agent 执行，都有据可循。

一句话总结：

> 不是让 AI 更努力，而是让 AI 不敢偷懒。

### 适用场景

- 代码生成后的验收
- 数据分析 / 机器学习项目交付检查
- 科研数据标注流程复核
- 文档、报告、HTML、CSV、ZIP 等交付物检查
- Agent 多轮任务后的质量门禁

### 核心能力

| 能力 | 说明 |
|---|---|
| 执行审计 | 检查 Agent 是否真实完成任务 |
| 规则检查 | 根据规则库识别跳步骤、少做事、假完成 |
| 100 分评分 | 从完成度、步骤、交付物、测试、日志、风险六个维度评分 |
| 证据链报告 | 输出可追溯的 Markdown 审计报告 |
| 补救 Prompt | 自动生成可复制给 Agent 的返工提示词 |

### 评分体系

| 维度 | 分值 |
|---|---:|
| 任务完成度 | 30 |
| 步骤完整性 | 20 |
| 文件与交付物完整性 | 15 |
| 测试与验证 | 15 |
| 日志与证据链 | 10 |
| 风险说明与补救建议 | 10 |

评分等级：

- 90-100：优秀，基本无偷懒
- 75-89：可用，但有小缺口
- 60-74：勉强完成，需要补救
- 40-59：明显偷懒，需要返工
- 0-39：严重偷懒，不建议验收

### 快速使用

```text
请调用《TRAE 防偷懒审计官》Skill，审计上一步任务是否存在偷懒行为。
重点检查：是否真实运行、是否保存日志、是否生成必要文件、是否复算关键指标、是否有样本级证据。
不要继续开发，先只读检查当前项目目录和输出文件。
请按 100 分制输出审计评分、偷懒行为、缺失文件、最大 5 个风险。
最后生成可直接复制给 Agent 的补救 Prompt。
```

### 严格审计模板

```text
请调用《TRAE 防偷懒审计官》Skill，对当前项目进行严格审计。

输入材料：
1. 原始任务
2. Agent 执行记录
3. 项目目录
4. 输出文件清单
5. 测试结果
6. 日志文件

请输出：
1. 审计结论
2. 100 分评分
3. 偷懒行为清单
4. 缺失交付物清单
5. 风险判断
6. 补救 Prompt
7. 最终验收建议
```

### 典型案例

#### 案例 1：代码任务

Agent 声称完成登录、注册、找回密码功能，但实际只生成了登录代码。

审计官会检查：是否完成全部功能、是否生成测试、是否生成接口文档、是否有错误处理、文件是否真实存在。

#### 案例 2：科研数据标注任务

Agent 声称完成化学结构标注项目的 demo 校准、风险分桶、E-SMILES 样本池、HTML Dashboard 和总结报告。

审计官会检查：CSV 是否有有效数据、HTML 是否能用于人工复核、指标是否能从 CSV 复算、多模型接口是否只是占位、总结报告是否夸大完成度。

### 项目结构

```text
trae-lazy-audit-officer/
├── README.md
├── skill.md
├── CHANGELOG.md
├── LICENSE
├── SELF_TEST.md
├── config/
│   └── audit_rules.yaml
├── prompts/
│   ├── main_audit_prompt.md
│   ├── repair_prompt_template.md
│   ├── evidence_chain_prompt.md
│   └── strict_review_prompt.md
├── templates/
├── examples/
├── docs/
├── assets/
├── tests/
└── dist/
    └── trae-lazy-audit-officer-skill.zip
```

### 自测结果

| 测试用例 | 偷懒类型 | 是否识别 | 审计评分 |
|---|---|---:|---:|
| 示例 1 | 跳过测试 | ✅ | 35/100 |
| 示例 2 | 缺少日志 | ✅ | 45/100 |
| 示例 3 | 假完成 | ✅ | 25/100 |

### 后续计划

- 扩展更多审计规则
- 增加数据分析、科研标注、代码开发等行业模板
- 支持自动扫描项目目录和输出文件
- 将 Skill 作为 Agent 工作流质量门禁

### License

MIT License

## English

### Introduction

**TRAE Lazy Audit Officer** is a SOLO Skill for auditing AI Agent deliverables.

It checks whether an Agent has skipped steps, done only part of the task, failed to save logs, generated empty placeholder files, skipped testing, produced reports without evidence, or claimed completion without real deliverables.

Core goal:

> Make every Agent execution traceable and verifiable.

Tagline:

> Do not just make AI work harder. Make AI unable to slack off.

### Use Cases

- Post-generation code review
- Data analysis and machine learning project validation
- Scientific data annotation workflow audit
- Deliverable checks for CSV, Markdown, HTML, ZIP, reports, and logs
- Quality gate after multi-step Agent execution

### Key Features

| Feature | Description |
|---|---|
| Execution Audit | Checks whether the Agent actually completed the task |
| Rule-based Review | Detects skipped steps, missing work, and fake completion |
| 100-point Scoring | Scores completion, steps, deliverables, validation, logs, and risks |
| Evidence Report | Generates a traceable Markdown audit report |
| Repair Prompt | Produces a copy-ready prompt for the Agent to fix issues |

### Scoring System

| Dimension | Points |
|---|---:|
| Task Completion | 30 |
| Step Completeness | 20 |
| Deliverable Completeness | 15 |
| Testing and Validation | 15 |
| Logs and Evidence Chain | 10 |
| Risk and Repair Suggestions | 10 |

Score levels:

- 90-100: Excellent
- 75-89: Usable with minor gaps
- 60-74: Needs repair
- 40-59: Clear slacking, rework required
- 0-39: Severe slacking, not acceptable

### Quick Start

```text
Please invoke the TRAE Lazy Audit Officer Skill to audit whether the previous task involved any Agent slacking.
Focus on whether the task was truly executed, logs were saved, required files were generated, key metrics were recalculated, and sample-level evidence exists.
Do not continue development. First perform a read-only check of the current project directory and output files.
Please output a 100-point audit score, detected slacking behaviors, missing files, top 5 risks, and a repair prompt that can be copied back to the Agent.
```

### Strict Audit Template

```text
Please invoke the TRAE Lazy Audit Officer Skill to strictly audit the current project.

Inputs:
1. Original task
2. Agent execution record
3. Project directory
4. Output file list
5. Test results
6. Log files

Outputs:
1. Audit conclusion
2. 100-point score
3. Slacking behavior list
4. Missing deliverables
5. Risk assessment
6. Repair prompt
7. Final acceptance recommendation
```

### Example Scenarios

#### Scenario 1: Code Task

The Agent claims it has completed login, registration, and password recovery, but only generates login code.

The audit checks whether all features, tests, API documentation, error handling, and required files actually exist.

#### Scenario 2: Scientific Annotation Task

The Agent claims it has completed demo calibration, risk bucketing, E-SMILES pool construction, HTML dashboard, and summary report for a chemistry structure annotation project.

The audit checks whether CSV files contain valid data, the HTML dashboard is usable, metrics can be recalculated, the multi-model interface is real, and the summary report overstates completion.

### Project Structure

```text
trae-lazy-audit-officer/
├── README.md
├── skill.md
├── CHANGELOG.md
├── LICENSE
├── SELF_TEST.md
├── config/
│   └── audit_rules.yaml
├── prompts/
│   ├── main_audit_prompt.md
│   ├── repair_prompt_template.md
│   ├── evidence_chain_prompt.md
│   └── strict_review_prompt.md
├── templates/
├── examples/
├── docs/
├── assets/
├── tests/
└── dist/
    └── trae-lazy-audit-officer-skill.zip
```

### Self-test Results

| Test Case | Slacking Type | Detected | Score |
|---|---|---:|---:|
| Example 1 | Skipped testing | ✅ | 35/100 |
| Example 2 | Missing logs | ✅ | 45/100 |
| Example 3 | Fake completion | ✅ | 25/100 |

### Roadmap

- Add more audit rules
- Add domain templates for coding, data analysis, and scientific annotation
- Support automatic scanning of project folders and output files
- Use the Skill as a quality gate in Agent workflows

### License

MIT License
