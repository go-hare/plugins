# pstack 宿主目录

六份系统提示词在 `pstack/` 下独立维护。Cursor 直接使用 `pstack/AGENTS.md`。生成脚本从 `pstack/` 读取下表中各端自己的规则文件，复制到对应的宿主目录，不替换命令，也不回写源文件。

只安装技能不会自动改写个人配置。下表列出各端显式调用完整流程的命令。

| 宿主 | 宿主目录 | 规则文件 | 手动启用完整流程 |
| --- | --- | --- | --- |
| Claude Code | `claude-code` | `AGENTS.claude.md` | `/pstack:poteto-mode` |
| Codex | `codex` | `AGENTS.codex.md` | `$poteto-mode` |
| Antigravity | `antigravity` | `AGENTS.antigravity.md` | `/poteto-mode` |
| Pi CLI | `pi-cli` | `AGENTS.pi-cli.md` | `/skill:poteto-mode` |
| OpenCode | `opencode` | `AGENTS.opencode.md` | `@poteto-mode` |

Antigravity 还将 `AGENTS.antigravity.md` 复制到插件的 `rules/AGENTS.md`。Codex 仅禁止隐式调用 `poteto-mode`，其他专项技能保留原有设置。

脚本还从 `pstack/` 复制 `skills/`、`agents/`、`docs/guide/`、`docs/harness/` 下的适配文档、`README.md`、`LICENSE` 和适用的插件清单。指向未打包文件的相对链接改为指向 GitHub 的 `main` 分支。

请勿手改生成文件。修改源文件后，在仓库根目录运行 `node scripts/generate-pstack-harness-trees.mjs` 并提交生成结果。运行 `node scripts/generate-pstack-harness-trees.mjs --check` 可只读检查两处文件是否同步。
