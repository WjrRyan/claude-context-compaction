# Claude 会话记忆与上下文压缩 · 从理论到 Claude Code 实战

> 一份把 **Anthropic 两份官方 Cookbook** 与 **Claude Code 真实仓库** 融合的中文详解。
> 理论篇讲「应该怎么做」，实战篇讲「实际怎么做」，串联篇讲两者如何映射。

单页 HTML，开箱即看：直接在浏览器打开 [`index.html`](./index.html) 即可。

---

## 📖 内容结构

整份文档分为三个 Part，带顶部固定导航：

### Part 1 · 理论篇 — Cookbook 教的「应该怎么做」
基于 Anthropic 两份官方 Cookbook：

| 来源 | 模式 | 解决的问题 |
|------|------|-----------|
| [Session Memory Compaction](https://platform.claude.com/cookbook/misc-session-memory-compaction) | 手动即时压缩 | **体验** —— 消除撞墙等待，后台线程预生成 + 瞬时替换 |
| [Automatic Context Compaction](https://github.com/anthropics/claude-cookbooks/blob/main/tool_use/automatic-context-compaction.ipynb) | SDK 自动压缩 | **规模** —— `compaction_control` 一行配置，token 省 58.6% |

涵盖：问题背景 → 两种方案对比 → 即时压缩四机制 → session memory 结构模板 → prompt caching 降本 ~80% → SDK 实测数据 → 阈值选型。

### Part 2 · 实战篇 — Claude Code 实际「怎么做」
基于 [`anthropics/claude-code`](https://github.com/anthropics/claude-code) 仓库真实材料：

- **385KB 的 CHANGELOG.md** —— 逐版本记录 session/memory/compaction 每个实现细节
- **`session_state.py`** —— 仓库内唯一与 session 直接相关的真实 Python 源码
- **examples/hooks、examples/settings** —— hook 协议与权限沙箱真实样例
- **plugins/** —— 14 个官方插件

涵盖：三层 ID（session_id / remote_id / title）→ jsonl 转写 + parentUuid fork 链 → auto-compact + reactive + circuit breaker → CLAUDE.md 层级 + auto-memory → 八种 Hooks 事件 → `session_state.py` 逐行解读。

### Part 3 · 串联篇 — 理论与实战如何映射
Cookbook 概念 → Claude Code 落地的完整对照表，以及 Claude Code 比理论多做的 6 件事（熔断 / fork 树 / 压缩 hook / 大结果落盘 / auto-memory / 多模型 fallback）。

---

## 🧠 核心结论

> **三层防线 + 可分叉树 + 事件 Hooks，把 200K/1M 硬墙变成带减压阀的弹性容器。**

| 层 | 职责 | 口诀 |
|----|------|------|
| **Memory** | 跨会话持久化 | 「我是谁」—— CLAUDE.md + auto-memory |
| **Session** | 单会话可分叉 | 「刚才发生了什么」—— jsonl + parentUuid |
| **Compaction** | 上下文溢出止损 | 「怎么不中断地继续」—— auto-compact + reactive |
| **Hooks** | 贯穿三层的胶水 | 八个事件介入每一步 |

---

## ⚠️ 关于源码的说明

**Claude Code 的核心源码并未开源** —— 它是编译后通过 npm 闭源分发的 CLI。
公开仓库里没有编译前的 TS/JS 源码。

本仓库实战篇的架构还原基于：
- CHANGELOG 条目的逐字实证（文中用 📜 标注）
- 仓库内的真实 Python 源码（`session_state.py`）
- 公开的 hooks / settings / plugins 示例

涉及「内部推断」的部分均已明确标注，不把猜测当事实。

---

## 🚀 本地查看

```bash
# 直接浏览器打开
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

纯静态单页，无依赖、无构建步骤。

---

## 🔗 参考来源

- [Session Memory Compaction (Cookbook)](https://platform.claude.com/cookbook/misc-session-memory-compaction)
- [Automatic Context Compaction (Cookbook)](https://github.com/anthropics/claude-cookbooks/blob/main/tool_use/automatic-context-compaction.ipynb)
- [anthropics/claude-code](https://github.com/anthropics/claude-code)
- [Claude Code Memory 文档](https://code.claude.com/docs/en/memory)
- [Claude Code Hooks 文档](https://docs.claude.com/en/docs/claude-code/hooks)

---

*用于学习交流。Anthropic、Claude 为 Anthropic PBC 商标。*
