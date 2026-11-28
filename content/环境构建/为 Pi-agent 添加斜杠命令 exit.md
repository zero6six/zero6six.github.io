---
created: 2026-11-04
---

本指南描述如何为 Pi Agent 添加一个 `/exit` 命令,使其行为与内置 `/quit` 完全一致。适用于任何 Pi 实例,按步骤执行即可。

## 背景

- Pi 没有原生的斜杠命令别名配置项
- `pi.registerCommand()` 的 API 不支持 `aliases` 字段
- 但扩展命令的上下文提供了 `ctx.shutdown()`,它与内置 `/quit` 走**同一条优雅退出路径**(触发 `session_shutdown` 事件、打印 "To resume this session" 恢复提示)

因此,用一个极简扩展注册 `/exit` 命令并调用 `ctx.shutdown()`,即可获得与 `/quit` 完全等价的命令。

## 实施步骤

### 1. 创建扩展文件

将以下内容写入用户级扩展目录下的 `exit-alias.ts`:

- **Windows**:`C:/Users/<你的用户名>/.pi/agent/extensions/exit-alias.ts`
- **macOS / Linux**:`~/.pi/agent/extensions/exit-alias.ts`

如果 `extensions` 目录不存在,直接创建即可(写入文件时自动建目录)。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.registerCommand("exit", {
    description: "Quit pi (alias for /quit)",
    handler: async (args, ctx) => {
      ctx.shutdown();
    },
  });
}
```

### 2. 重载扩展

在 Pi 会话中输入:

```
/reload
```

(或者直接重启 Pi,效果相同。)

### 3. 验证

- 输入 `/` 查看命令菜单,应能看到 `exit — Quit pi (alias for /quit)`
- 输入 `/exit`,Pi 应正常退出,并在退出前显示 `To resume this session: pi ...` 恢复提示

原生的 `/quit`、Ctrl+D、Ctrl+C 不受任何影响。

## 常见问题排查

| 现象 | 原因与处理 |
|---|---|
| 命令菜单里没有 `/exit` | 确认文件位于 `~/.pi/agent/extensions/` 下且扩展名为 `.ts`;重新执行 `/reload` |
| 提示 import 解析失败 | 确认使用的是 `import type`(类型导入会被 jiti 转译时擦除,不需要本地安装该 npm 包) |
| 项目目录被信任提示拦截 | 用户级 `~/.pi/agent/extensions/` 不需要项目信任;不要放进项目的 `.pi/` 目录 |

## 原理说明(为什么行为与 `/quit` 一致)

Pi 源码中,交互模式对内置 `/quit` 的处理就是调用 `this.shutdown()`;扩展 API 的 `ctx.shutdown()` 同样触发该流程。因此两者等价:都会先清理扩展运行时、停止 TUI,再退出进程,并保留会话恢复提示。

## 可选:其他常用别名

同一个文件里可以继续注册更多别名。注意**只有少数内置命令有对应的 ctx 方法可转发**,纯 UI 驱动的命令(如 `/settings`、`/model`、`/tree`)无法通过此方式别名。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  // /exit → /quit
  pi.registerCommand("exit", {
    description: "Quit pi (alias for /quit)",
    handler: async (args, ctx) => {
      ctx.shutdown();
    },
  });

  // 可选:/n → /new(开始新会话)
  pi.registerCommand("n", {
    description: "Start a new session (alias for /new)",
    handler: async (args, ctx) => {
      const { cancelled } = await ctx.newSession();
      if (cancelled) ctx.ui.notify("Cancelled", "warn");
    },
  });
}
```

其余内置命令与 ctx 方法的对应关系:

| 内置命令 | ctx 方法 |
|---|---|
| `/quit` | `ctx.shutdown()` |
| `/new` | `ctx.newSession()` |
| `/reload` | `ctx.reload()` |
| `/fork` | `ctx.fork(entryId)` |

## 参考

- 扩展文档:Pi 安装目录下 `docs/extensions.md`
- 提示模板(另一种命令形式):`docs/prompt-templates.md`
- 内置命令列表:`docs/slash-commands.md`
