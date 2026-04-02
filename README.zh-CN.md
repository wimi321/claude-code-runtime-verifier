# Runtime Verifier

[English](./README.md) | 简体中文

Use when a code change must be verified by actually running the app, endpoint, or CLI flow instead of relying only on unit tests.

## 这个技能是做什么的

Runtime Verifier 把 Claude Code 中可复用的一类工作流提取成独立 skill 仓库，方便在不同智能体环境里直接安装、复用和持续维护。

## 核心特点

- 聚焦单一能力边界，适合公开分发
- 仓库根目录就是 skill 根目录
- 内置 `agents/openai.yaml` 元数据
- 保留来源说明，便于追踪提取依据
- 提供中英文双语 README

## 擅长场景

- Verify changes against running software
- 执行 `SKILL.md` 中定义的标准工作流
- 为智能体或操作者提供稳定、可复用的输出

## 示例请求

- Actually run the app and prove this change works.
- Verify this endpoint or CLI flow in a live environment.

## 工作流程

1. Translate the request into a concrete verification plan.
2. Start the needed app, server, or CLI environment.
3. Execute the runtime checks exactly as planned.
4. Report pass/fail per step with evidence.
5. Clean up any processes or sessions you started.

## 输入

- Verification target
- Expected runtime behavior
- Environment startup instructions

## 输出

- Verification plan
- Pass/fail evidence
- Cleanup summary

## 成功标准

- The behavior was exercised in a live runtime.
- Evidence is explicit.
- Started processes were cleaned up.

## 不适用场景

- Stopping at unit tests only
- Vague confidence statements with no evidence

## 安装方式

### 作为独立 skill 使用

克隆本仓库，并将仓库根目录放入兼容的 skill 目录即可。

### 从合集仓库使用

该 skill 也收录在总仓库中：

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## 仓库结构

- `SKILL.md`：技能主定义
- `README.md`：英文说明
- `README.zh-CN.md`：中文说明
- `agents/openai.yaml`：面向智能体 UI 的元数据
- `references/`：来源与补充说明
- `LICENSE`：开源许可证

## 来源说明

Derived from `src/skills/bundled/verify.ts`.

## 相关项目

- 总仓库：[claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- 当前仓库：[runtime-verifier-skill](https://github.com/wimi321/runtime-verifier-skill)
