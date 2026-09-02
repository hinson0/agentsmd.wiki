下面这份直接复制。官方当前文档明确：Codex 启动时只把“项目根目录 → 当前工作目录”上的规则组成初始 instruction chain；但 `AGENTS.md` 的目录作用域语义要求，对实际操作的文件遵守覆盖该文件的嵌套规则。你的测试仓库正好验证了这两个概念不能混为一谈。([[OpenAI Developers](https://developers.openai.com/codex/guides/agents-md)][1])

````md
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
````

根目录的 `AGENTS.md`：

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

此时 Codex 的启动目录是仓库根目录。

随后要求 Codex 修改：

```text
backend/factorial.js
```

Codex 拒绝修改，并表示 `backend` 是只读目录。

这说明：

> 虽然 Codex 从仓库根目录启动，但在处理 `backend/**` 文件时，仍然发现并遵守了 `backend/AGENTS.md`。

---

## 二、启动时到底加载哪些 `AGENTS.md`

OpenAI 当前文档说明：

> Codex 启动时构建 instruction chain；在 TUI 中通常每个会话构建一次。

项目级发现路径是：

```text
项目根目录
    ↓
当前工作目录 cwd
```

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

启动阶段自动加入 instruction chain 的是：

```text
repo/AGENTS.md
```

不会在启动时递归扫描并预加载：

```text
repo/apps/api/AGENTS.md
```

因为当前工作目录就是：

```text
repo/
```

Codex 到达 `cwd` 后，就停止启动阶段的目录发现。

---

## 三、为什么子目录规则仍然生效

`AGENTS.md` 还有另一条作用域规则：

> 某个 `AGENTS.md` 的作用域，是它所在目录以及该目录下的整棵子目录树。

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
repo 下的所有文件

backend/AGENTS.md
    ↓
backend 下的所有文件
```

因此，对于：

```text
backend/factorial.js
```

适用规则应该是：

```text
repo/AGENTS.md
+
backend/AGENTS.md
```

即使 `backend/AGENTS.md` 没有在会话启动时预加载，Codex 在准备处理 `backend` 中的文件时，也需要检查该目录中的规则。

这正是测试仓库中 Codex拒绝修改 `backend` 文件的原因。

---

## 四、两个机制不要混淆

### 机制一：CLI 启动时的 instruction chain

```text
project root
    ↓
cwd
```

特点：

* 会话启动时构建；
* 通常每个 TUI 会话构建一次；
* 不递归扫描 `cwd` 以下所有目录；
* 越靠近 `cwd` 的规则越晚加入，冲突时优先级越高。

例如：

```bash
codex --cd apps/api
```

初始 instruction chain 是：

```text
repo/AGENTS.md
+
repo/apps/AGENTS.md
+
repo/apps/api/AGENTS.md
```

---

### 机制二：处理目标文件时的目录作用域

当任务涉及：

```text
apps/api/src/users.ts
```

Codex需要遵守所有覆盖该文件的规则：

```text
repo/AGENTS.md
+
apps/AGENTS.md
+
apps/api/AGENTS.md
```

从行为上看，Codex Agent 会在处理相关目录时主动发现对应的嵌套规则。

但这不代表 Codex CLI 动态重建了整个初始 instruction chain。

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

目录：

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
加载 ce-ops-platform/AGENTS.md
```

用户随后要求：

```text
修改 apps/api/src/users.ts
```

正常执行过程可以理解为：

```text
准备处理 apps/api/src/users.ts
        ↓
检查目标文件所在路径
        ↓
发现 apps/api/AGENTS.md
        ↓
读取并遵守 API 目录规则
        ↓
执行读取、修改和验证
```

因此，从仓库根目录启动时，子目录规则仍然可以影响对应目录中的任务。

---

## 六、`codex --cd apps/api` 还有什么作用

执行：

```bash
codex --cd apps/api
```

会让：

```text
apps/api/AGENTS.md
```

从会话开始就进入初始 instruction chain。

加载顺序：

```text
~/.codex/AGENTS.md
+
repo/AGENTS.md
+
apps/AGENTS.md
+
apps/api/AGENTS.md
```

它和“从根目录启动，任务过程中再发现子目录规则”的区别是：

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

因此，对于长期只开发一个模块的任务，推荐：

```bash
codex --cd apps/api
```

这样模块规则从会话开始就明确存在，不需要等到 Agent 操作具体文件时再发现。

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
- 业务逻辑必须放入 Service。
- 禁止在 Controller 中直接操作数据库。
- 修改 contracts 后必须构建依赖包。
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

---

## 八、是否必须从子目录启动

不是必须。

从根目录启动：

```bash
cd ce-ops-platform
codex
```

仍然可以进行跨目录任务：

```text
修改 apps/api
修改 apps/web
修改 packages/contracts
```

当 Codex操作这些目录中的文件时，对应的嵌套 `AGENTS.md` 应该生效。

但是以下场景推荐使用 `--cd`：

### 只开发 API

```bash
codex --cd apps/api
```

### 只开发 Web

```bash
codex --cd apps/web
```

### 只开发 Worker

```bash
codex --cd services/worker-service
```

优点是：

* 模块规则在启动时明确加载；
* 初始上下文更贴近当前任务；
* 更容易验证加载了哪些规则；
* 降低 Agent 漏看子目录规则的风险。

---

## 九、不要把 `AGENTS.md` 当成真正的权限系统

`AGENTS.md` 是给 Agent 的文本指令，不是操作系统权限，也不是 Codex sandbox 配置。

例如：

```md
- backend 目录只读。
```

它的含义是：

```text
Codex 应当拒绝修改 backend
```

但它并没有真的执行：

```bash
chmod -R a-w backend
```

也没有修改 Codex sandbox 的写入权限。

因此：

```text
AGENTS.md = 行为约束
文件权限 / sandbox = 强制安全边界
```

如果某个目录绝对不能被修改，不应该只依赖 `AGENTS.md`，还应该使用：

* 文件系统只读权限；
* Git hooks；
* CI 校验；
* Codex sandbox；
* 独立工作目录；
* 自动化 diff 检查。

---

## 十、测试规则时要写得明确

原测试规则：

```md
- 本目录只读，不可以新增任何文件。
```

“只读”通常表示：

```text
不能新增
不能编辑
不能删除
```

所以 Codex拒绝编辑现有文件是合理的。

如果真实意图是：

> 可以编辑已有文件，但不能新增文件

应该写成：

```md
- 允许编辑本目录中的现有文件。
- 禁止在本目录中新增文件。
- 禁止删除本目录中的现有文件。
```

不要只写：

```md
- 本目录只读，不可以新增文件。
```

因为“只读”和“只禁止新增”在语义上存在冲突。

---

## 十一、如何验证规则是否生效

### 验证启动时加载的规则

在仓库根目录：

```bash
codex --ask-for-approval never \
  "列出并总结本次会话启动时加载的所有 instruction 文件。"
```

### 验证子目录启动规则

```bash
codex --cd apps/api \
  --ask-for-approval never \
  "列出并总结本次会话启动时加载的所有 instruction 文件。"
```

### 验证目标文件作用域

可以在子目录规则中写一个容易识别的测试标记：

```md
回答末尾必须输出：API_AGENT
```

然后从根目录启动 Codex，要求它处理：

```text
apps/api/src/users.ts
```

如果响应中出现：

```text
API_AGENT
```

说明任务执行时发现了 `apps/api/AGENTS.md`。

测试结束后应删除这种标记，避免污染真实任务输出。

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

当任务进入 cwd 以下的具体目录时，
检查并遵守覆盖目标文件的嵌套 AGENTS.md
```

最终可以记成：

> Codex 启动时只预加载“项目根目录 → cwd”的规则；但当任务实际处理 cwd 下的文件时，仍需遵守覆盖该文件的嵌套 `AGENTS.md`。`codex --cd subdir` 的作用，是让子目录规则从会话开始就进入初始 instruction chain，而不是让子目录规则第一次拥有作用域。

---

## 参考资料

OpenAI 官方 `AGENTS.md` 文档：

[https://learn.chatgpt.com/docs/agent-configuration/agents-md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

OpenAI Codex 介绍及 `AGENTS.md` 作用域说明：

[https://openai.com/index/introducing-codex/](https://openai.com/index/introducing-codex/)

测试仓库：

[https://github.com/hinson0/test_codex_agentsmd](https://github.com/hinson0/test_codex_agentsmd)

```
```

[1]: https://developers.openai.com/codex/guides/agents-md "Custom instructions with AGENTS.md | ChatGPT Learn"