# Unity Pipeline 2022 Compat

面向 Unity 2022.3 工程的 Unity CLI 接入指南。有可用的适配包时直接嵌入工程，遇到兼容问题时由 AI 根据目标工程完成适配。

## 给 AI 安装接入 Skill

将本仓库的 `skills/unity-cli-2022-setup/` 目录复制到目标 Unity 工程的 `.agents/skills/`。在 Codex 中打开目标工程，说「帮我给这个 Unity 2022 工程接入 Unity CLI」，或显式调用 `$unity-cli-2022-setup`。[查看接入 Skill](skills/unity-cli-2022-setup/SKILL.md)

Skill 会先检查并复用可用的连接。需要接入时，按目标工程的授权使用现成适配包或适配官方包，并确认 CLI 连接到了目标 Editor。

## 准备 Unity CLI

按 Unity 的官方说明安装 CLI，从终端运行 `unity --version` 查看版本。[Unity CLI 安装说明](https://docs.unity.com/en-us/unity-cli/use-unity-cli#install-the-unity-cli)

## 已验收的版本

| 平台 | Unity Editor | Pipeline | Unity CLI | 验收结果 |
| --- | --- | --- | --- | --- |
| Windows x64 | `2022.3.20f1c1` | `1.0.1` 本地适配 | `1.0.0` | Editor 连通，能够列出命令 |

运行时程序集依赖 Input System，上述环境使用 `1.7.0`。

## 使用现成适配包

选择与目标环境匹配的适配包，把包内容放进工程的 `Packages/com.unity.pipeline`。这个目录在接入时创建，包的 `package.json` 直接位于 `Packages/com.unity.pipeline/package.json`，并随包保留原有的 `.meta` 文件。回到 Unity Editor，等待导入完成。[Unity 嵌入包文档](https://docs.unity3d.com/2022.3/Documentation/Manual/upm-embed.html)

本仓库提供接入指南、接入 Skill 和验收记录。可分发的适配产物发布后，会在 Releases 中标明支持的版本组合及许可。

## 让 AI 适配

如果手头没有现成适配包，或者现成包在目标工程中出现兼容问题，可以把下面这段说明交给 AI。

> 请为当前 Unity 2022 工程接入 Unity CLI。先核对工程版本、已有包依赖和适用的 `AGENTS.md`，在适用授权范围内从 Unity Registry 获取 `com.unity.pipeline` 官方包，嵌入 `Packages/com.unity.pipeline`。根据目标工程版本和实际导入结果修复兼容性问题，并按工程规则完成验证。

## 验证连接

打开目标工程的 Unity Editor。导入完成后，从工程根目录运行以下 PowerShell 命令。

```powershell
$unityProjectPath = (Resolve-Path .).Path
unity command --project-path $unityProjectPath
```

Unity 完成导入且 CLI 能列出目标 Editor 提供的命令，即完成接入验收。

## 参考与许可

- 接入思路参考 [rocwood/unity-cli-2022-mod](https://github.com/rocwood/unity-cli-2022-mod)。
- Unity CLI 和 Pipeline 的使用、修改及分发遵循各自适用的授权。[Unity 服务条款](https://unity.com/legal/terms-of-service)
