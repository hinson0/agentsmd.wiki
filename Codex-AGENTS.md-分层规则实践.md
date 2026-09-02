# Codex AGENTS.md 分层规则实践

Codex 支持通过 `AGENTS.md` 给项目增加长期约束。

对于 Monorepo，推荐使用：

```text
ce-ops-platform/
├── AGENTS.md
├── apps/
│   ├── api/
│   │   └── AGENTS.md
│   └── web/
│       └── AGENTS.md
├── services/
│   └── worker-service/
│       └── AGENTS.md
└── packages/
    └── contracts/
        └── AGENTS.md
```

核心思想：

> 根目录放全局规则，子目录放模块专属规则。

---

## 1. Codex 支持子目录 AGENTS.md 吗？

支持。

例如：

```text
ce-ops-platform/
├── AGENTS.md
└── apps/
    └── api/
        ├── AGENTS.md
        └── src/
            └── users.ts
```

当 Codex 操作：

```text
apps/api/src/users.ts
```

这个文件会受到两层规则约束：

```text
ce-ops-platform/AGENTS.md

+

ce-ops-platform/apps/api/AGENTS.md
```

---

## 2. 从项目根目录启动 Codex，能识别子目录 AGENTS.md 吗？

可以。

例如：

```bash
cd ~/ce_repos/ce-ops-platform
codex
```

即使 Codex 是从项目根目录启动，当任务涉及：

```text
apps/api/**
```

时，`apps/api/AGENTS.md` 仍然会对这些文件生效。

不需要：

```bash
cd apps/api
codex
```

才能使用子目录规则。

---

## 3. AGENTS.md 的作用域

可以理解成目录继承。

例如：

```text
repo/
├── AGENTS.md
└── apps/
    ├── api/
    │   └── AGENTS.md
    └── web/
        └── AGENTS.md
```

规则作用范围：

```text
repo/AGENTS.md
    ↓
整个 repo

apps/api/AGENTS.md
    ↓
apps/api/**

apps/web/AGENTS.md
    ↓
apps/web/**
```

所以：

```text
apps/api/src/foo.ts
```

会受到：

```text
repo/AGENTS.md
apps/api/AGENTS.md
```

约束。

而：

```text
apps/web/src/foo.tsx
```

会受到：

```text
repo/AGENTS.md
apps/web/AGENTS.md
```

约束。

---

## 4. 规则冲突时谁优先？

越接近目标文件的 `AGENTS.md` 优先级越高。

例如根目录：

```md
# AGENTS.md

所有 TypeScript 文件使用 2 空格缩进。
```

而：

```text
apps/api/AGENTS.md
```

写：

```md
API 目录使用 4 空格缩进。
```

那么修改：

```text
apps/api/src/foo.ts
```

时，应使用：

```text
4 空格
```

可以理解为：

```text
全局规则
    ↓
模块规则
    ↓
更具体的模块规则
```

越具体越优先。

---

## 5. 推荐怎么拆 AGENTS.md

### 根 AGENTS.md

只放整个仓库都必须遵守的规则。

例如：

```md
# Repository Rules

## Git

- 禁止执行 git commit。
- 禁止执行 git push。
- 禁止覆盖用户已有未提交修改。
- 修改前检查 git status。
- 完成后运行 git diff --check。

## 修改原则

- 优先最小修改。
- 禁止顺手重构无关代码。
- 修改前先定位根因。
- 不确定时先检查代码，不要猜。

## 验证

- 修改 TypeScript 后运行相关 typecheck。
- 修改已有测试覆盖逻辑时运行相关测试。
```

---

### API AGENTS.md

例如：

```text
apps/api/AGENTS.md
```

可以写：

```md
# API Rules

- Controller 只负责 HTTP 层。
- 业务逻辑放入 Service。
- 禁止在 Controller 中直接访问数据库。
- 修改 contracts 后必须重新构建相关 package。
- API 构建必须通过 Turbo 执行依赖构建。
```

---

### Web AGENTS.md

例如：

```text
apps/web/AGENTS.md
```

可以写：

```md
# Web Rules

- 优先复用现有组件。
- 禁止重复实现已有 UI Component。
- API 调用统一经过已有 client 层。
- 修改页面后执行相关 typecheck。
- 不要顺手修改无关页面样式。
```

---

## 6. AGENTS.md 和 Skill 怎么分工？

这是最重要的实践之一。

### AGENTS.md

适合放：

> 必须一直遵守的规则。

例如：

```text
禁止 commit
禁止 push
目录架构要求
代码规范
测试要求
安全约束
```

特点：

```text
长期
稳定
约束性强
```

---

### Skill

适合放：

> 遇到某类任务时，应该怎么做。

例如：

```text
diagnosing-bugs
resolving-merge-conflicts
code-review
database-migration
mastra-development
release-process
```

Skill 更像：

```text
工作流程 / SOP
```

而 `AGENTS.md` 更像：

```text
项目法律
```

推荐：

```text
硬规则 → AGENTS.md

操作流程 → Skill
```

---

## 7. 不建议把所有东西都塞进根 AGENTS.md

错误方式：

```text
AGENTS.md

5000 行
```

包含：

```text
Git
React
NestJS
PostgreSQL
Docker
Mastra
测试
部署
故障排查
代码 Review
...
```

这样会导致：

```text
规则太多
上下文污染
无关规则参与任务
维护困难
```

更好的方式是：

```text
repo/AGENTS.md
        ↓
apps/api/AGENTS.md
        ↓
packages/contracts/AGENTS.md
        ↓
Skills
```

只让当前任务接触真正相关的规则。

---

## 8. 推荐的 Monorepo 结构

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
├── services/
│   └── worker-service/
│       └── AGENTS.md
│
├── packages/
│   ├── contracts/
│   │   └── AGENTS.md
│   │
│   └── database/
│       └── AGENTS.md
│
└── .agents/
    └── skills/
```

最终形成：

```text
全局约束
   ↓
模块约束
   ↓
任务工作流
```

也就是：

```text
AGENTS.md
   +
子目录 AGENTS.md
   +
Skills
```

---

## 9. 推荐原则

一句话：

> 不要把 `AGENTS.md` 当 Prompt 文件，而要把它当项目规则文件。

推荐保持：

```text
根 AGENTS.md
    ↓
只放所有任务都必须遵守的规则

子目录 AGENTS.md
    ↓
只放这个模块特有的规则

Skill
    ↓
描述解决某类问题的具体步骤
```

对于大型 Monorepo，这种方式比维护一个巨大的全局规则文件更清晰，也更容易长期维护。
