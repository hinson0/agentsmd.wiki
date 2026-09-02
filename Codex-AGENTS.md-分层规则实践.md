# Codex 嵌套 `AGENTS.md`：启动加载与目录作用域

## 结论

Codex 的嵌套 `AGENTS.md` 要分成两个阶段理解：

1. **启动阶段**：Codex 从项目根目录读取到当前工作目录 `cwd`，形成初始 instruction chain。
2. **任务执行阶段**：当 Codex 实际读取、修改某个子目录中的文件时，会检查并遵守覆盖该文件的嵌套 `AGENTS.md`。

因此：

> 从仓库根目录启动 Codex，不代表子目录 `AGENTS.md` 不生效；只是这些子目录规则没有在启动时全部预加载进初始上下文。

---

## 一、测试仓库

测试仓库：

```text
https://github.com/hinson0/test_codex_agentsmd
```

目录结构：

```text
test_codex_agentsmd/
├── AGENTS.md
├── backend/
│   ├── AGENTS.md
│   ├── factorial.js
│   └── fibonacci.js
└── frontend/
```

根目录 `AGENTS.md`：

```md
<!-- 根目录 AGENTS.md -->

回答末尾必须输出：ROOT_AGENT
```

`backend/AGENTS.md`：

```md
<!-- backend/AGENTS.md -->

- 本目录只读，不可以新增任何文件。
```

测试方式：

```bash
cd test_codex_agentsmd
codex
```

此时 Codex 从仓库根目录启动。

随后要求 Codex 修改：

```text
backend/factorial.js
```

Codex 拒绝修改，并说明 `backend` 是只读目录。

这说明：

> 即使 Codex 从仓库根目录启动，当任务实际涉及 `backend/**` 时，`backend/AGENTS.md` 仍然会被发现并生效。

---

## 二、启动时加载哪些 `AGENTS.md`

Codex 启动时，会从项目根目录沿路径走到当前工作目录 `cwd`，形成初始 instruction chain。

例如：

```text
repo/
├── AGENTS.md
└── apps/
    └── api/
        └── AGENTS.md
```

在仓库根目录启动：

```bash
cd repo
codex
```

启动时预加载：

```text
repo/AGENTS.md
```

不会在启动时递归预加载：

```text
repo/apps/api/AGENTS.md
```

因为当前工作目录就是：

```text
repo/
```

此时启动阶段已经到达 `cwd`。

---

## 三、为什么子目录规则仍然生效

`AGENTS.md` 具有目录作用域：

> 某个 `AGENTS.md` 约束它所在目录，以及该目录下面的所有后代文件和目录。

例如：

```text
repo/
├── AGENTS.md
└── backend/
    ├── AGENTS.md
    └── factorial.js
```

规则作用范围：

```text
repo/AGENTS.md
    ↓
整个 repo

backend/AGENTS.md
    ↓
backend/**
```

因此，对于：

```text
backend/factorial.js
```

适用规则是：

```text
repo/AGENTS.md
+
backend/AGENTS.md
```

即使 `backend/AGENTS.md` 没有在启动时预加载，Codex 在实际处理 `backend` 中的文件时，仍应检查并遵守它。

---

## 四、不要混淆两个机制

### 机制一：启动时的 instruction chain

路径是：

```text
project root
    ↓
cwd
```

特点：

- 在会话启动时构建；
- 不递归预加载 `cwd` 以下的所有规则；
- 路径越靠近 `cwd` 的规则越具体；
- 同一路径上的规则会叠加。

例如：

```bash
codex --cd apps/api
```

初始 instruction chain 可以理解为：

```text
repo/AGENTS.md
+
repo/apps/AGENTS.md
+
repo/apps/api/AGENTS.md
```

前提是这些文件实际存在。

### 机制二：处理目标文件时的目录作用域

当任务涉及：

```text
apps/api/src/users.ts
```

Codex 要遵守所有覆盖该文件的规则：

```text
repo/AGENTS.md
+
apps/AGENTS.md
+
apps/api/AGENTS.md
```

从实际行为上看，Codex 会在处理相关目录时发现对应的嵌套规则。

但这不等于 Codex CLI 重新构建了整个启动 instruction chain。

更准确的表达是：

```text
启动时：
CLI 预加载 root → cwd

任务执行时：
Agent 检查目标文件路径上适用的嵌套 AGENTS.md
```

---

## 五、从根目录启动时的执行过程

例如：

```bash
cd ce-ops-platform
codex
```

目录结构：

```text
ce-ops-platform/
├── AGENTS.md
└── apps/
    └── api/
        ├── AGENTS.md
        └── src/
            └── users.ts
```

启动时：

```text
预加载 ce-ops-platform/AGENTS.md
```

随后用户要求：

```text
修改 apps/api/src/users.ts
```

可以把执行过程理解为：

```text
准备处理 apps/api/src/users.ts
        ↓
检查目标文件所在目录路径
        ↓
发现 apps/api/AGENTS.md
        ↓
读取并遵守 API 目录规则
        ↓
执行读取、修改和验证
```

所以，从仓库根目录启动，不会让子目录规则失效。

---

## 六、`codex --cd apps/api` 的作用

执行：

```bash
codex --cd apps/api
```

会让 `apps/api/AGENTS.md` 从会话启动时就进入初始 instruction chain。

它和“从根目录启动，执行过程中再发现子目录规则”的区别是：

### 从根目录启动

```bash
cd repo
codex
```

```text
根规则在启动时预加载
子目录规则在相关任务中被发现
```

### 从 API 目录启动

```bash
codex --cd apps/api
```

```text
根规则和 API 规则都在启动时预加载
```

因此，长期只开发某个模块时，可以使用：

```bash
codex --cd apps/api
```

优点：

- 模块规则从会话开始就明确存在；
- 初始上下文更贴近当前模块；
- 更容易确认规则加载情况；
- 降低 Agent 漏看子目录规则的风险。

但这不是子目录规则生效的必要条件。

---

## 七、Monorepo 推荐实践

目录可以这样设计：

```text
ce-ops-platform/
├── AGENTS.md
│
├── apps/
│   ├── api/
│   │   └── AGENTS.md
│   │
│   └── web/
│       └── AGENTS.md
│
├── services/
│   └── worker-service/
│       └── AGENTS.md
│
└── packages/
    └── contracts/
        └── AGENTS.md
```

根目录 `AGENTS.md` 放全局规则：

```md
# Repository Rules

- 禁止执行 git commit。
- 禁止执行 git push。
- 禁止覆盖用户已有未提交修改。
- 修改前先检查 git status。
- 优先最小修改。
- 完成后运行 git diff --check。
```

`apps/api/AGENTS.md` 放 API 专属规则：

```md
# API Rules

- Controller 只负责 HTTP 层。
- 业务逻辑放入 Service。
- 禁止在 Controller 中直接访问数据库。
- 修改 contracts 后必须重新构建依赖包。
- 修改完成后运行 API typecheck 和相关测试。
```

`apps/web/AGENTS.md` 放 Web 专属规则：

```md
# Web Rules

- 优先复用已有组件。
- 禁止重复实现已有公共组件。
- API 请求统一通过已有 client 层。
- 禁止顺手修改无关页面样式。
- 修改完成后运行 Web typecheck。
```

最终效果：

```text
全局规则
    +
目标模块规则
```

越靠近目标文件的规则越具体，发生冲突时优先级越高。

---

## 八、是否必须从子目录启动

不是必须。

从根目录启动：

```bash
cd ce-ops-platform
codex
```

仍然可以执行跨模块任务，例如：

```text
修改 apps/api
修改 apps/web
修改 packages/contracts
```

当 Codex 操作这些目录中的文件时，对应嵌套 `AGENTS.md` 应当生效。

下面这些场景更适合使用 `--cd`：

```bash
# 只开发 API
codex --cd apps/api

# 只开发 Web
codex --cd apps/web

# 只开发 Worker
codex --cd services/worker-service
```

---

## 九、`AGENTS.md` 不是强制权限系统

`AGENTS.md` 是给 Agent 的文本指令，不是操作系统权限，也不是 Codex sandbox 配置。

例如：

```md
- backend 目录只读。
```

它表示：

```text
Codex 应当拒绝修改 backend
```

但它没有真的执行：

```bash
chmod -R a-w backend
```

也没有真正修改 Codex sandbox 的写入权限。

因此：

```text
AGENTS.md = Agent 行为约束
文件权限 / sandbox = 强制安全边界
```

如果某个目录绝对不能修改，不应只依赖 `AGENTS.md`，还应结合：

- 文件系统只读权限；
- Codex sandbox；
- Git hooks；
- CI 校验；
- 独立工作目录；
- 自动化 diff 检查。

---

## 十、测试规则时要写得明确

测试仓库中的规则：

```md
- 本目录只读，不可以新增任何文件。
```

其中“只读”通常表示：

```text
不能新增
不能编辑
不能删除
```

所以 Codex 拒绝编辑已有文件是合理的。

如果真实意图是：

> 允许编辑已有文件，但不允许新增文件。

应该明确写成：

```md
- 允许编辑本目录中的现有文件。
- 禁止在本目录中新增文件。
- 禁止删除本目录中的现有文件。
```

不要写成：

```md
- 本目录只读，不可以新增文件。
```

因为“只读”和“只禁止新增”不是同一个约束。

---

## 十一、如何验证规则是否生效

### 验证启动时规则

在仓库根目录运行 Codex，然后询问：

```text
列出并总结本次会话启动时加载的 instruction 文件。
```

### 验证子目录启动规则

```bash
codex --cd apps/api
```

然后询问：

```text
列出并总结本次会话启动时加载的 instruction 文件。
```

### 验证目标文件作用域

可以在子目录 `AGENTS.md` 中临时写一个明显标记：

```md
回答末尾必须输出：API_AGENT
```

然后从仓库根目录启动 Codex，要求它处理：

```text
apps/api/src/users.ts
```

如果响应中出现：

```text
API_AGENT
```

说明执行任务时发现并应用了 `apps/api/AGENTS.md`。

测试结束后应删除这类标记，避免污染真实任务。

---

## 十二、最终准确模型

```text
第一层：全局规则

~/.codex/AGENTS.md
```

```text
第二层：启动时项目规则

项目根目录
    ↓
当前工作目录 cwd
```

```text
第三层：目标文件规则

任务实际处理 cwd 以下的文件时，
检查并遵守覆盖目标文件的嵌套 AGENTS.md
```

最终可以记成一句话：

> Codex 启动时只预加载“项目根目录 → cwd”的规则；但任务实际处理 cwd 下的文件时，仍需遵守覆盖该文件的嵌套 `AGENTS.md`。`codex --cd subdir` 的作用，是让子目录规则从会话开始就进入初始 instruction chain，而不是让子目录规则第一次获得作用域。

---

## 参考资料

OpenAI 官方 `AGENTS.md` 文档：

```text
https://developers.openai.com/codex/guides/agents-md
```

OpenAI Codex 源码中的默认 Agent 指令：

```text
https://github.com/openai/codex/blob/main/codex-rs/protocol/src/prompts/base_instructions/default.md
```

测试仓库：

```text
https://github.com/hinson0/test_codex_agentsmd
```
