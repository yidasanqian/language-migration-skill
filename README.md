# Language Migration Skill

**简体中文** | [English](README.en.md)

面向编码 Agent 的通用编程语言迁移技能。用于给现有服务、库、CLI 或批处理任务做迁移方案、实施跨语言移植，或验收新旧实现的行为一致性。

## 安装

在目标项目中执行以下命令，将技能安装到 Codex。

```sh
npx skills add yidasanqian/language-migration-skill --skill language-migration -a codex
```

添加 `-g` 可安装到用户级目录。用以下命令查看仓库可安装的技能。

```sh
npx skills add yidasanqian/language-migration-skill --list
```

## 使用示例

> 用 `$language-migration` 评估如何把这个 Python 批处理迁移到 Go。现有输入、输出文件和失败退出码需要保持兼容。先给方案和验收条件。

> 用 `$language-migration` 验收这个 Java 到 Rust 的 API 移植。重点检查 SSE 事件顺序、错误结构和计费是否只执行一次，给出可以复现的差异。

技能入口包含迁移边界、共享契约测试、差异修复和切换验收流程。[查看 `SKILL.md`](skills/language-migration/SKILL.md)

参考资料涵盖检查点、确定性重放、影子副作用隔离和差异分层统计。[查看验证模式](skills/language-migration/references/verification-patterns.md)

验证方法来自 Anthropic 对 Messages API 从 Python 迁移至 Rust 的工程复盘，并针对不同语言与应用类型做了泛化。[阅读原文](https://www.anthropic.com/research/migrating-api-to-rust)
