# karpathy-claude-md-zh

> Andrej Karpathy 的 `CLAUDE.md` 中文翻译 — 一份用于减少 LLM 常见编码错误的行为准则。

## 关于

- **原作者**：[Andrej Karpathy](https://github.com/karpathy)
- **原文**：详见原作者公开发布渠道（X / gist），译文与原文保持同步更新
- **译者**：[Tristan Dong](https://github.com/tristandongdong)
- **License**：MIT（仅针对翻译部分；原文版权归原作者所有）

## 用途

把本仓库的 [`CLAUDE.md`](./CLAUDE.md) 拷贝到任一以下位置，即可让 Claude Code、Codex、OpenCode 等 Agent 在编码时遵循这些准则：

- 项目根目录：`<your-project>/CLAUDE.md`
- 全局配置：`~/.claude/CLAUDE.md`（与已有内容合并）

也可以与项目自身的 `CLAUDE.md` 拼接使用。

## 四条核心准则

1. **先思考，再编码** — 不假设、不掩饰困惑、把权衡摆上台面
2. **简洁优先** — 用最少的代码解决问题，不做投机性的事
3. **外科手术式修改** — 只动必须动的地方，不顺手优化无关代码
4. **目标驱动的执行** — 定义可验证的成功标准，循环直到通过

## 起作用的标志

- diff 里多余的改动变少
- 因过度复杂而被推倒重来的次数变少
- 澄清类问题出现在动手之前，而不是出错之后

---

## English

Chinese translation of Andrej Karpathy's `CLAUDE.md` — behavioral guidelines to reduce common LLM coding mistakes.

Drop [`CLAUDE.md`](./CLAUDE.md) into your project root, or merge into your global `~/.claude/CLAUDE.md`. Works with Claude Code, Codex, OpenCode, and other coding agents.

Translation licensed under MIT. Original content © Andrej Karpathy.
