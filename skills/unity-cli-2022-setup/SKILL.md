---
name: unity-cli-2022-setup
description: 为 Unity 2022 工程接入 Unity CLI，或修复 CLI 与目标 Editor 的 Pipeline 连接。检查现有连接，复用可用的 Pipeline，必要时嵌入适配包或基于 Unity Registry 的官方包完成兼容适配。
---

# 为 Unity 2022 工程接入 Unity CLI

## 确认目标工程

1. 依据用户指定的目录、`ProjectSettings/ProjectVersion.txt` 和 `Packages/manifest.json` 确认 Unity 工程根目录与 Editor 版本。读取适用的 `AGENTS.md` 和工程的 Unity CLI 指南，按目标工程的授权执行安装、写入、刷新、编译及验证。
2. 优先用工程指定的 CLI 可执行文件，运行 `unity --version` 确认可用性。缺少 CLI 时，按当前平台的 Unity 官方流程安装。遇到需要用户登录的步骤时，请用户完成登录后继续。[Unity CLI 安装说明](https://docs.unity.com/en-us/unity-cli/use-unity-cli#install-the-unity-cli)
3. 检查 `Packages/manifest.json`、可用的 `Packages/packages-lock.json` 和嵌入包的 `package.json`，确定现有 `com.unity.pipeline` 的来源和版本。目标 Editor 已打开且允许检查连接时，先按下文的验收命令尝试列出它提供的命令。连接成功就复用现有方案。

## 接入或适配 Pipeline

1. 先根据连接结果和实际导入信息判断原因。Editor 尚未打开、导入未完成和包兼容问题分别按实际状态处理。需要安装或替换包时，查阅兼容性记录。按平台、Editor 和 CLI 版本匹配已验收的组合，优先复用可以获取且适合目标工程的适配包。[已验收的版本组合](https://github.com/elaina42ash/unity-pipeline-2022-compat/blob/main/COMPATIBILITY.md)
2. 缺少可用的适配包时，参考已验收的版本组合，从 Unity Registry 获取 `com.unity.pipeline` 官方包作为适配基线。工程已有的官方包源码也可以作为基线。
3. 需要嵌入时，把包内容放到目标工程的 `Packages/com.unity.pipeline`。目录缺失时创建它，并确认 `package.json` 直接位于该目录，包名为 `com.unity.pipeline`，原有 `.meta` 文件随包保留。若工程已有嵌入包，先了解其中的项目适配，再按确认范围修复或替换。[Unity 嵌入包说明](https://docs.unity3d.com/2022.3/Documentation/Manual/upm-embed.html)
4. 等待目标 Editor 导入。按工程规则取得本轮导入结果，结合目标 Editor 版本和包依赖，修复实际遇到的兼容问题。由用户执行的刷新、编译及诊断步骤，以用户提供的结果为依据继续适配。

## 验收 CLI 连接

确认目标 Editor 打开且导入完成后，用工程选定的 CLI 运行以下命令。把参数换成目标 Unity 工程的绝对路径。

```text
unity command --project-path "<目标 Unity 工程绝对路径>"
```

CLI 能列出目标 Editor 提供的命令，即完成连接验收。若卡在安装、导入、启动或授权步骤，说明实际状态和继续所需的条件。交付时记录目标 Unity 版本、Pipeline 来源和版本、CLI 版本、连接结果以及待用户验证的事项。

用户希望贡献验收结果时，按表格格式整理实际验证过的版本组合与适配来源。按其授权准备或提交 PR。[贡献方式](https://github.com/elaina42ash/unity-pipeline-2022-compat/blob/main/COMPATIBILITY.md#贡献验收记录)

接入完成后的 Editor 操作可使用 Unity 官方技能。[Unity Pipeline Skill](https://github.com/Unity-Technologies/skills/blob/main/skills/unity-pipeline/SKILL.md)
