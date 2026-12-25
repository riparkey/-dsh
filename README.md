# 蝰蛇的插件清单

最后备份：2026-12-25（从 `C:\Users\Administrator\.dsh\profiles\desktop` 刷新）

| 插件 | 版本/来源 |
| --- | --- |
| `@2jumpsina/dsh-context-guard` | 0.7.7 |
| `@liustack/modsearch` | 5.10.17 |
| `@modusensus/dsh-mneme` | 0.18.3 |
| `@noob-stupid/dsh-plugin-console` | 0.5.136 |
| `@surfishs/dsh-prompt-enhance` | 0.2.3 |
| `@wxg-prc-cpg/browser-skill-dsh-plugin` | 0.7.1 |
| `@xiaoso/dsh-workflow-lite` | 0.15.0 |
| `agent-crop-dsh` | 0.8.4 |
| `billion-context` | 0.1.219 |
| `dsh-baton-host` | 0.7.1 |
| `dsh-better-sidebar` | 0.36.0 |
| `dsh-caveman` | file:E:/Users/Administrator/Desktop/DSH/work/caveman.tgz |
| `dsh-cli-anything` | 0.2.6 |
| `dsh-computer-use-win` | 0.7.2 |
| `dsh-context` | 0.99.1 |
| `dsh-docx-redline` | 0.2.14 |
| `dsh-free-search` | 1.4.4 |
| `dsh-game-mode` | file:E:/Users/Administrator/Desktop/DSH/packages/dsh-game... |
| `dsh-guizang-design` | 0.1.4 |
| `dsh-image-hub` | github:tianfangliu98-cpu/dsh-image-hub#6469f718d1fb6655ee... |
| `dsh-map-tools` | 0.7.4 |
| `dsh-minimax-api` | 0.4.0 |
| `dsh-mobile-plugin` | https://registry.npmjs.org/dsh-mobile-plugin/-/dsh-mobile... |
| `dsh-notify-me` | 1.28.16 |
| `dsh-ops` | 0.5.11 |
| `dsh-perf-freeze` | 0.3.0 |
| `dsh-persona-dafeiyu` | 0.9.0 |
| `dsh-plugin-save-token` | 2.4.1 |
| `dsh-plugin-wallpaper-engine` | 1.5.4 |
| `dsh-purge` | https://github.com/LanJinGod/dsh-purge/releases/latest/do... |
| `dsh-spirit` | 0.13.136 |
| `dsh-startup-screen` | github:6shenhonghong9/dsh-startup-screen#872ae017ff2183d1... |
| `dsh-subagent-models` | 0.1.5 |
| `dsh-univer-office` | 0.8.2 |
| `dsh-unlag` | 1.17.20 |
| `dsh-vision-router` | 3.7.0 |
| `dsh-voice-mode` | 0.7.57 |
| `dsh-whale-widget` | 0.4.3 |
| `dshmarket` | 1.88.8 |

共 39 个插件，47 个 bundle 条目。

## 仓库内容

- `package.json` / `pnpm-lock.yaml` / `pnpm-workspace.yaml` / `cordis.yml` / `cordis.patch.yml`：profile 配置原件。
- `local-plugins/`：两个本地 tgz（`dsh-caveman`、`dsh-game-mode`）；`package.json` 用 `file:` 绝对路径引用它们，还原时放回 `work/caveman.tgz` 与 `packages/dsh-game-mode-1.0.0.tgz`（或改 package.json 里的路径）。
- `docs/蝰蛇记忆.md`、`docs/语言体系协议.md`、`docs/学习资料融合总纲.md`：人设与记忆文档。
- 未包含 `dsh-mneme` 的 `memory.db`：约 358 MB 且是全部个人记忆，不适合放公开仓库。

## 还原方式

把这个目录里的 `package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml`、`cordis.yml`、`cordis.patch.yml` 放回 `C:\Users\Administrator\.dsh\profiles\desktop\`（先把 local-plugins 里的 tgz 放回对应路径），再在该目录 `pnpm install`。

