# Codex：`AGENTS.override.md` vs `AGENTS.md`

> 注意：Codex 官方文件名是 **`AGENTS.md`** 和 **`AGENTS.override.md`**，不是 `agent.md`。

## 结论

一句话：

> **同一目录：取代。不同目录：叠加。**

例如：

```text
repo/
├── AGENTS.md
└── AGENTS.override.md
```

Codex 只读取：

```text
AGENTS.override.md
```

这个目录中的：

```text
AGENTS.md
```

会被忽略。

但如果是：

```text
repo/
├── AGENTS.md
└── apps/
    └── api/
        └── AGENTS.override.md
```

那么在 `apps/api` 目录启动 Codex 时，最终规则是：

```text
repo/AGENTS.md
        +
apps/api/AGENTS.override.md
```

父目录规则仍然存在。

---

# 1. Codex 查找规则的顺序

在每一级目录中，Codex 按下面顺序查找：

```text
AGENTS.override.md
↓
AGENTS.md
↓
自定义 fallback 文件
```

每个目录最多加载一个 instruction 文件。

所以：

```text
repo/
├── AGENTS.md
└── AGENTS.override.md
```

不会变成：

```text
AGENTS.md
+
AGENTS.override.md
```

而是：

```text
AGENTS.override.md
```

---

# 2. `AGENTS.override.md` 不是追加文件

这是最容易误解的地方。

假设原来：

```text
apps/api/AGENTS.md
```

内容：

```md
- Controller 不能直接访问数据库。
- 修改后必须执行 typecheck。
- 必须运行相关测试。
```

现在创建：

```text
apps/api/AGENTS.override.md
```

只写：

```md
- 禁止 git commit。
- 禁止 git push。
```

最终 Codex 在这个目录看到的不是：

```text
Controller 不能直接访问数据库
必须 typecheck
必须测试
禁止 commit
禁止 push
```

而只有：

```text
禁止 commit
禁止 push
```

因为：

```text
apps/api/AGENTS.md
```

已经被：

```text
apps/api/AGENTS.override.md
```

完全替代。

所以不要把 `AGENTS.override.md` 理解成：

```text
patch
```

更准确的理解是：

```text
replacement
```

---

# 3. 不同目录之间仍然会叠加

例如：

```text
repo/
├── AGENTS.md
└── apps/
    └── api/
        ├── AGENTS.md
        └── src/
```

从：

```text
repo/apps/api
```

启动 Codex：

```bash
codex --cd apps/api
```

规则链是：

```text
repo/AGENTS.md
        +
apps/api/AGENTS.md
```

如果改成：

```text
repo/
├── AGENTS.md
└── apps/
    └── api/
        ├── AGENTS.md
        └── AGENTS.override.md
```

规则链变成：

```text
repo/AGENTS.md
        +
apps/api/AGENTS.override.md
```

其中：

```text
apps/api/AGENTS.md
```

不会加载。

但：

```text
repo/AGENTS.md
```

仍然存在。

---

# 4. 可以这样理解

目录：

```text
repo/
├── AGENTS.md                    A
│
└── apps/
    └── api/
        ├── AGENTS.md            B
        └── AGENTS.override.md   C
```

最终：

```text
A + C
```

不是：

```text
A + B + C
```

也不是：

```text
C
```

因为：

```text
C
```

只取代**同目录**的：

```text
B
```

不会把父目录：

```text
A
```

删除。

---

# 5. 冲突时谁优先？

Codex 从项目根目录向当前工作目录依次拼接规则。

例如：

```text
repo/AGENTS.md
        ↓
apps/AGENTS.md
        ↓
apps/api/AGENTS.md
```

越靠近当前工作目录的规则越晚进入 instruction chain。

因此如果发生冲突：

```text
repo/AGENTS.md
```

写：

```md
运行 npm test。
```

而：

```text
apps/api/AGENTS.md
```

写：

```md
API 测试统一运行 pnpm test:api。
```

那么 API 目录下应遵守：

```text
pnpm test:api
```

可以理解成：

```text
全局规则
    ↓
项目规则
    ↓
模块规则
    ↓
更具体的规则
```

越具体的规则优先。

---

# 6. 全局 `AGENTS.override.md`

Codex Home 默认是：

```text
~/.codex/
```

这里同样支持：

```text
~/.codex/AGENTS.md
~/.codex/AGENTS.override.md
```

如果两个同时存在：

```text
~/.codex/
├── AGENTS.md
└── AGENTS.override.md
```

Codex 只使用：

```text
~/.codex/AGENTS.override.md
```

作为全局规则。

项目规则仍然可以继续叠加：

```text
~/.codex/AGENTS.override.md
        +
repo/AGENTS.md
        +
repo/apps/api/AGENTS.md
```

---

# 7. `AGENTS.override.md` 适合干什么？

它最适合：

> 临时替换某一层规则。

例如团队仓库：

```text
repo/AGENTS.md
```

是正常团队开发规则：

```md
- 完成修改后创建 commit。
- 必须运行完整测试。
- 使用正式数据库迁移流程。
```

但是你本地正在调试，不希望 Codex commit。

可以临时建立：

```text
repo/AGENTS.override.md
```

内容：

```md
# Local Development Rules

- 禁止执行 git commit。
- 禁止执行 git push。
- 只允许本地修改。
- 不修改用户已有未提交内容。
- 优先运行局部测试。
```

此时：

```text
repo/AGENTS.md
```

会暂时失效。

删除：

```text
repo/AGENTS.override.md
```

以后又恢复使用：

```text
repo/AGENTS.md
```

---

# 8. 一个重要风险

假设团队的：

```text
AGENTS.md
```

有 50 条重要规则。

你为了加：

```text
禁止 commit
```

创建：

```text
AGENTS.override.md
```

只写这一条。

结果不是：

```text
原来 50 条
+
禁止 commit
```

而是：

```text
只剩禁止 commit
```

因此，如果你希望：

> 保留原规则，只增加几条规则

不要在**同一个目录**创建一个只有几行内容的 `AGENTS.override.md`。

更适合：

### 方案一：直接修改 `AGENTS.md`

```md
## Git

- 禁止 commit。
- 禁止 push。
```

### 方案二：放到更深的目录

例如：

```text
repo/
├── AGENTS.md
└── apps/
    └── api/
        └── AGENTS.md
```

这样自然形成：

```text
root rules
+
api rules
```

---

# 9. Monorepo 示例

例如：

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
└── services/
    └── worker-service/
        └── AGENTS.md
```

正常情况下：

```text
apps/api
```

对应：

```text
根 AGENTS.md
+
apps/api/AGENTS.md
```

如果临时创建：

```text
apps/api/AGENTS.override.md
```

则：

```text
根 AGENTS.md
+
apps/api/AGENTS.override.md
```

而：

```text
apps/api/AGENTS.md
```

被忽略。

图示：

```text
ce-ops-platform/AGENTS.md
             │
             ▼
       apps/api/
         │
         ├── AGENTS.md          ✗
         │
         └── AGENTS.override.md ✓
             │
             ▼
最终 = 根 AGENTS.md + API override
```

---

# 10. 如何确认 Codex 到底加载了哪些文件？

可以直接让 Codex 输出当前规则来源。

例如：

```bash
codex --ask-for-approval never \
  "Summarize the current instructions."
```

检查子目录：

```bash
codex --cd apps/api \
  --ask-for-approval never \
  "Show which instruction files are active."
```

这比自己猜规则有没有生效可靠。

---

# 11. 最终记忆口诀

```text
同目录：

AGENTS.override.md
        >
AGENTS.md
```

也就是：

```text
override 取代普通 AGENTS
```

而不同目录：

```text
根目录规则
+
子目录规则
+
更深目录规则
```

也就是：

```text
跨目录叠加
```

最终可以记成一句话：

> **`AGENTS.override.md` 只替换同目录的 `AGENTS.md`，不会删除父级规则；父子目录之间仍然按照 root → cwd 组成规则链。**
