<div align="center">

# Awesome HaloDeck Plugins [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Curated list of plugins, themes, third-party feeds & AI authoring resources for [HaloDeck](https://github.com/Lokilankaaa/HaloDeck)**
*HaloDeck Windows 掌机插件大全 · 官方纯净插件 · 社区第三方生态 · AI 3 分钟造插件工具包*

[![HaloDeck](https://img.shields.io/github/v/release/Lokilankaaa/HaloDeck?label=HaloDeck&style=flat-square&color=0A84FF)](https://github.com/Lokilankaaa/HaloDeck/releases)
[![Validate Stores](https://img.shields.io/github/actions/workflow/status/Lokilankaaa/awesome-halodeck-plugins/validate-stores.yml?label=Store%20Feed%20CI&style=flat-square)](https://github.com/Lokilankaaa/awesome-halodeck-plugins/actions)
[![License](https://img.shields.io/badge/License-MIT-30D158?style=flat-square)](LICENSE)

</div>

> **HaloDeck** is an all-in-one control center, `440px` in-game Quick Access Menu (QAM), zero-driver gyroscope hub, OptiScaler manager, and Decky-style plugin platform for AMD Windows handhelds (GPD Win 5 Strix Halo flagship & generic AMD handhelds).
>
> **两种安装方式 / How to Install Plugins:**
> 1. **官方纯净插件（默认内置）**：打开 HaloDeck → **「插件扩展 → 插件商店」** 直接一键安装；
> 2. **社区第三方插件（非官方 · 可选开启）**：在 HaloDeck `v0.6.5.1+` 的 **「插件商店」** 顶栏打开 **「包含社区第三方源（非官方）」** 开关即可免填链接直接检索安装（或在底部手动订阅单个 `store.json`）。

---

## 目录 / Contents

- [官方纯净精选插件 / Official Clean Store Plugins](#官方纯净精选插件--official-clean-store-plugins)
- [社区第三方插件与源 / Community Third-Party Plugins (Unverified)](#社区第三方插件与源--community-third-party-plugins-unverified)
- [社区插件许愿池 / Plugin Wishlist](#社区插件许愿池--plugin-wishlist)
- [用 AI 3 分钟开发插件 / Build a Plugin with AI Skill](#用-ai-3-分钟开发插件--build-a-plugin-with-ai-skill)
- [投稿与收录规范 / Contributing](#投稿与收录规范--contributing)

---

## 官方纯净精选插件 / Official Clean Store Plugins

以下插件全部遵循 **Decky 开源审核模式**（开源仓库 + 锁定 40 位 Commit SHA + 零预编译黑盒二进制 + GitHub Actions 洁净室编译 + SHA-256 校验），默认收录于 [HaloDeck 官方纯净商店](https://github.com/Lokilankaaa/HaloDeck/blob/main/plugins/store.json)。

### 实用工具 / Utilities

| 插件 / Plugin | ID | 后端形态 | 简介 / Description | 源码 / Source |
| :--- | :--- | :---: | :--- | :--- |
| **扫码双向闪传 · LAN Drop** | `halodeck.lan-drop` | `.NET 8` C# (`68 KB`) | 手机免装 App 扫码双向互传原图截图、2GB 流式 Mod 包与剪贴板；支持 **同局域网** 与 **Switch 同款外出离线 Wi-Fi Direct 热点双码直连**。 | [Source](https://github.com/Lokilankaaa/HaloDeck/tree/main/examples/plugins/halodeck.lan-drop) |
| **小黄鸭侧栏快控 · Lossless Scaling** | `halodeck.lossless-scaling` | `.NET 8` C# (`35 KB`) | 440px QAM 侧栏一键触发小黄鸭补帧，无损读写 **LSFG 3.1 / 2.3** `Settings.xml`（倍率、自适应目标帧率、缩放算法、性能模式与单游配置）。 | [Source](https://github.com/Lokilankaaa/HaloDeck/tree/main/examples/plugins/halodeck.lossless-scaling) |
| **掌机游玩计时与游戏备忘 · Game Notes** | `halodeck.game-notes` | 纯前端沙箱 | 自动记录每款游戏累计游玩时长与启动次数，按游戏保存键位提醒、TDP/超分推荐与攻略备忘。 | [Source](https://github.com/Lokilankaaa/HaloDeck/tree/main/examples/plugins/halodeck.game-notes) |

### 主题皮肤 / Themes

| 插件 / Plugin | ID | 后端形态 | 简介 / Description | 源码 / Source |
| :--- | :--- | :---: | :--- | :--- |
| **视觉主题工坊 · Skin Studio** | `halodeck.skin-studio` | 纯前端沙箱 | Decky CSS Loader 风格全局换肤：6 套掌机配色、圆角风格与自定义强调色调色板，停用自动还原原生界面。 | [Source](https://github.com/Lokilankaaa/HaloDeck/tree/main/examples/plugins/halodeck.skin-studio) |

### 开发者与监控 / Developer & Monitoring

| 插件 / Plugin | ID | 后端形态 | 简介 / Description | 源码 / Source |
| :--- | :--- | :---: | :--- | :--- |
| **硬件曲线与一键诊断 · Backend Demo** | `halodeck.backend-demo` | PowerShell | 实时绘制 APU 功耗与温度曲线，一键导出硬件/游戏库脱敏诊断报告（同时作为轻量后端参考范例）。 | [Source](https://github.com/Lokilankaaa/HaloDeck/tree/main/examples/plugins/halodeck.backend-demo) |

---

## 社区第三方插件与源 / Community Third-Party Plugins (Unverified)

> [!WARNING]
> **免责声明 / Disclaimer**
>
> 以下插件及 `store.json` 源均由**第三方社区作者独立维护与分发**，**不代表 HaloDeck 官方背书、安全审计或纯净性保证**，可能包含单机修改器等不在官方纯净商店收录范围内的工具。
> - 请在安装前自行审查开源仓库代码与权限声明；
> - **切勿在含反作弊保护的联机/网游环境中使用修改器类工具**，一切风险由使用者与插件作者自行承担。

| 插件 / 源名称 | 作者 / Author | 分类 / Category | 风险提示 / Notice | 简介 / Description | 第三方 `store.json` | 源码 / Repo |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **单机修改器中心 (`community.trainer-hub`)** | [@daxiwow](https://github.com/daxiwow) | Trainer | ⚠️ 仅限单机游玩，切勿用于联机/反作弊游戏 | 搜索、下载与侧栏一键启停 FLiNG 单机修改器，支持中文游戏名反查与反作弊二次确认。 | [store.json (`dc6253f`)](https://cdn.jsdelivr.net/gh/daxiwow/halodeck-trainer-hub@dc6253f46b7dd5952d58261d9dcd98b9f26de1f2/store/store.json) | [halodeck-trainer-hub](https://github.com/daxiwow/halodeck-trainer-hub) |

*💡 **防事后投毒机制**：`community-stores.json` 中每条社区源均强制锁定 **不可变 40 位 Commit SHA**（禁止 `@main` 浮动分支），且 CI 会实际下载 `.zip` 校验 64 位 **SHA-256** 与零黑盒二进制扫描；作者更新版本需提 1 行 PR 升级 Commit SHA。在 HaloDeck `v0.6.5.1+` 的 **「插件商店」** 中打开 **「包含社区第三方源（非官方）」** 开关即可免填链接直接检索，对应机器索引见 [`community-stores.json`](community-stores.json) 与主仓 [`plugins/community-stores.json`](https://github.com/Lokilankaaa/HaloDeck/blob/main/plugins/community-stores.json)。*

---

## 社区插件许愿池 / Plugin Wishlist

欢迎社区开发者（或直接用 AI Agent Skill！）认领下面这些掌机高频刚需插件，提交 PR 即可上榜：

- [ ] **AMD 真·DLSS 4 超分实验管理器 (`d4r-lab`)**：外部组件管理器模式对接 [countervolts/d4r](https://github.com/countervolts/d4r)（仅外链引导下载官方 Release 与本机模型缓存 `%LOCALAPPDATA%\d4r`，不二次打包 GPL/NVIDIA 文件），在 RDNA 3 / 3.5 (`8060S`) / 4 上按游戏一键部署、切换 DLSS 4 / 4.5 Transformer (`Preset K / M / L`) 与无损还原。
- [ ] **DLSS 5 神经渲染 & OpenRR 光线重建助手 (`dlss-nr-openrr`)**：外部组件管理器模式对接 [TheAutomatic/dlss-5-amd-project](https://github.com/TheAutomatic/dlss-5-amd-project)（严守 PolyForm Noncommercial 许可与完整上游署名 `TheAutomatic` / `mochizuki0323` / `OpenRR`，不内嵌二进制），一键挂载 `dlssnr-amd.asi` + `openrr-amd.asi` 至 OptiScaler `plugins/`，管理 `MZ5` 画风码与快捷键防冲突（避开 `End` 插帧热键）。
- [ ] **游戏内一键截屏翻译 (`ai-translate`)**：Win11 原生离线 OCR + OpenAI 兼容视觉 API，440px 侧栏一键翻译日/英文剧情对话与道具说明。
- [ ] **反幻觉 AI 游戏攻略助手 (`ai-guide`)**：侧栏按当前运行游戏查支线/谜题/配装，可选外接本地 Agent 内核（如 `dsh`）联网查证攻略 Wiki，不塞重资产。
- [ ] **单机云存档备份同步 (`save-sync`)**：自动扫描本地存档路径，支持 WebDAV / OneDrive / 局域网 NAS 一键备份与多设备同步。
- [ ] **单游戏独立音量与蓝牙快捷切换 (`audio-mixer`)**：在 440px QAM 侧栏按进程独立调节游戏/语音/音乐音量，一键重连常用蓝牙耳机。
- [ ] **手柄连发与自定义快捷宏 (`gamepad-macro`)**：掌机侧栏轻量配置连发（Turbo）与常用快捷键组合。
- [ ] **手柄按键与摇杆漂移检测器 (`gamepad-tester`)**：可视化实时显示双摇杆死区、扳机线性度、陀螺仪姿态与按键响应。
- [ ] **SteamGridDB 封面与启动图一键美化 (`artwork-picker`)**：直接在 HaloDeck 游戏库中检索替换高清竖版海报与 Hero 背景图。

---

## 用 AI 3 分钟开发插件 / Build a Plugin with AI Skill

HaloDeck 官方内置了跨 Agent 标准 Skill 与零依赖 C# `.NET 8` 运行时（`HaloDeck.exe --plugin-worker <dll>`）：

- **跨 Agent 标准 Skill**：[`.agents/skills/halodeck-plugin-dev/SKILL.md`](https://github.com/Lokilankaaa/HaloDeck/blob/main/.agents/skills/halodeck-plugin-dev/SKILL.md)（兼容 Antigravity / Claude Code / Codex / Cursor / `dsh` 与 `npx skills add`）
- **一页式 AI 开发规范与 Prompt**：[`docs/AI_PLUGIN_GUIDE.md`](https://github.com/Lokilankaaa/HaloDeck/blob/main/docs/AI_PLUGIN_GUIDE.md)
- **完整 SDK API 文档**：[`docs/PLUGIN_SDK.md`](https://github.com/Lokilankaaa/HaloDeck/blob/main/docs/PLUGIN_SDK.md)
- **极简脚手架模板**：[`plugins/template/`](https://github.com/Lokilankaaa/HaloDeck/tree/main/plugins/template)
- **本地合规审计与一键打包脚本**：[`scripts/pack-plugin.ps1`](https://github.com/Lokilankaaa/HaloDeck/blob/main/scripts/pack-plugin.ps1)

---

## 投稿与收录规范 / Contributing

详见 [**CONTRIBUTING.md**](CONTRIBUTING.md)：
- **通用工具 / 主题 / 监控插件（推荐）**：直接向 [HaloDeck 主仓 `plugins/submissions/`](https://github.com/Lokilankaaa/HaloDeck/blob/main/plugins/submissions/README.md) 提 PR，通过 Decky CI 洁净室审核后自动上架官方纯净商店，并同步列入本仓库「官方纯净精选」；
- **非官方纯净商店范围的开源插件（如单机修改器等）** 或 **独立维护的多插件源**：向本仓库提交 PR 更新 `README.md` 与 `community-stores.json`（CI 会自动校验 JSON 格式、HTTPS 协议与 `store.json` 线上可达性）。
