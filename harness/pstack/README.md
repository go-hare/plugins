# pstack 宿主目录

Cursor 直接使用 `pstack/`。轻量规则只在 `pstack/AGENTS.md` 中维护。生成脚本按宿主替换完整流程的手动入口，将相同的规则写入 `pstack/<规则文件>` 和 `harness/pstack/<宿主目录>/<规则文件>`。

按需将对应的轻量模板合入客户端指令。只安装技能不会自动改写个人配置。需要完整流程时，手动输入对应的命令。

| 宿主 | 宿主目录 | 规则文件 | 手动启用完整流程 |
| --- | --- | --- | --- |
| Claude Code | `claude-code` | `AGENTS.claude.md` | `/pstack:poteto-mode` |
| Codex | `codex` | `AGENTS.codex.md` | `$poteto-mode` |
| Antigravity | `antigravity` | `AGENTS.antigravity.md` | `/poteto-mode` |
| Pi CLI | `pi-cli` | `AGENTS.pi-cli.md` | `/skill:poteto-mode` |
| OpenCode | `opencode` | `AGENTS.opencode.md` | `@poteto-mode` |

Antigravity 的 `rules/AGENTS.md` 使用同一份轻量规则。Codex 仅禁止隐式调用 `poteto-mode`，其他专项技能保留原有设置。

脚本还从 `pstack/` 复制 `skills/`、`agents/`、`docs/guide/`、`docs/harness/` 下的适配文档、`README.md`、`LICENSE` 和适用的插件清单。指向未打包文件的相对链接改为指向 GitHub 的 `main` 分支。

请勿手改生成文件。修改源文件后，在仓库根目录运行 `node scripts/generate-pstack-harness-trees.mjs` 并提交生成结果。运行 `node scripts/generate-pstack-harness-trees.mjs --check` 可只读检查两处文件是否同步。
