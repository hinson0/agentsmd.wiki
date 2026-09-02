# Codex 嵌套 `AGENTS.md`：启动加载与目录作用域

## 结论

Codex 的嵌套 `AGENTS.md` 需要分成两个阶段理解：

1. **启动阶段**：Codex CLI 从项目根目录读取到当前工作目录 `cwd`。
2. **任务执行阶段**：当 Codex 准备读取或修改某个子目录中的文件时，需要检查覆盖该文件的嵌套 `AGENTS.md`。

因此：

> 从仓库根目录启动 Codex，不代表子目录 `AGENTS.md` 永远无效；它只是没有在启动时预先加入初始 instruction chain。

---

## 一、测试仓库

测试仓库：

https://github.com/hinson0/test_codex_agentsmd

目录结构：

```text
test_codex_agentsmd/
├── AGENTS.md
├── backend/
│   ├── AGENTS.md
│   ├── factorial.js
│   └── fibonacci.js
└── frontend/