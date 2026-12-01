# 新增与维护 Skill 指南

本仓库存放中学心理健康教育课程 (中学心理课) 相关的 AI Agent Skills, 采用多 Skill 目录结构 (`skills/<skill-name>/SKILL.md`), 通过 `npx skills` 分发

## 1 规范与最佳实践

编写或修改 Skill 时, 请直接遵循以下官方文档

- [Agent Skills 开放规范 (agentskills.io)](https://agentskills.io/specification): 目录结构、`SKILL.md` frontmatter 字段与约束
- [Agent Skills 编写最佳实践 (agentskills.io)](https://agentskills.io/skill-creation/best-practices): 渐进式披露、内容精炼与组织原则
- [Description 优化指南 (agentskills.io)](https://agentskills.io/skill-creation/optimizing-descriptions): 如何编写高触发准确率的 `description`
- [Skills CLI 文档 (vercel-labs/skills)](https://github.com/vercel-labs/skills): `npx skills` 发现、安装与更新机制

## 2 本仓库约定

### 2.1 目录与命名

- 所有 skill 统一放在 `skills/<skill-name>/` 下, 目录名与 `SKILL.md` 的 `name` 保持一致 (`kebab-case`)
- 协议统一使用仓库根目录的 **GPL-3.0** (如需在 frontmatter 中标注, 填写 `license: GPL-3.0`)

### 2.2 Markdown 编写规范

- 仓库内所有 Markdown 文件 (包括 `README.md`、`CONTRIBUTING.md`、各 `SKILL.md` 及参考文档) 均须遵循以下格式
- 分级标题统一采用 `1`、`1.1`、`1.1.1` 编号, 其中 `##` 对应 `1`、`###` 对应 `1.1`、`####` 对应 `1.1.1`
- 自然段末尾 (包括列表每一项末尾等视觉上的段落末尾) 不带标点
- 文档内容使用中文, 但标点统一使用英文半角标点 (如 `,`、`.`、`:`、`;`、`()` 等), 仅保留顿号 (`、`) 等没有英文对应形式的中文标点

### 2.3 Git 提交规范

- 提交消息采用英文类型前缀 + 中文正文, 格式如 `feat(skills): 新增 <skill-name>`、`docs: 更新说明文档`、`chore: 初始化仓库`

### 2.4 中学心理课内容边界

- 面向学校发展性心理健康教育课程, 避免与临床心理诊断混淆
- 示例与案例素材须脱敏或虚构, 严禁包含真实学生可识别信息

## 3 新增与发布流程

1. 在 `skills/` 目录下初始化并编写 skill

```bash
cd skills
npx skills init <skill-name>
```

2. 在仓库根目录校验 `npx skills` 能否正确识别

```bash
npx skills add . --list
```

3. 更新 [README.md](./README.md) 中的 "Skill 列表", 提交并推送至 `main` 分支

```bash
git add .
git commit -m "feat(skills): 新增 <skill-name>"
git push
```
