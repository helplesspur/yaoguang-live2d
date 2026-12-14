# 爻光 Live2D 模型

**Caikitty** 制作的《崩坏：星穹铁道》爻光同人模型，适用于 LangCore Live2D Studio。当前版本为 **2.0.1**，含 53 张透明 RGBA 部件、1152 × 1536 画布，以及 8 套姿势。模型支持眨眼、视线、口型、星星眼和发丝、飘带、裙摆物理。

![爻光 2.0.1 的八种姿势预览](docs/poses.jpg)

## 下载与使用

1. 前往 [v2.0.1 发布页](../../releases/tag/v2.0.1) 下载 `Yaoguang-Live2D-v2.0.1.zip`。
2. 解压并备份已有模型，把 `public/characters/qingluan` 和 `src/characters/qingluan` 放入 LangCore Live2D Studio 工程中的对应目录。
3. 重新启动 Studio 的开发服务，或重新构建你的部署。工作台选择「爻光」，也可在 Studio 地址后加上 `?char=qingluan`。OBS 透明源可使用 `?obs=1&char=qingluan`。

发布包提供默认 `rig.json` 和 7 个独立姿势文件。使用支持姿势菜单的 Studio 构建时，可以直接切换；使用暂未集成姿势菜单的构建时，可以在 `src/characters/qingluan/pack.json` 内将 `rig` 改为以下文件名，再刷新或重新构建。

| 姿势 | Rig 文件 |
| --- | --- |
| 举杯（默认） | `rig.json` |
| 双手垂放 | `rig-pose-idle.json` |
| 持扇 | `rig-pose-fan.json` |
| 占卜 | `rig-pose-divine.json` |
| 比耶 | `rig-pose-peace.json` |
| 抱玩偶 | `rig-pose-doll.json` |
| 托腮 | `rig-pose-chin.json` |
| 提裙行礼 | `rig-pose-curtsy.json` |

这是 LangCore Live2D Studio 的 RGBA 模型包，使用 rigkit schema 2。包的兼容 ID 为 `qingluan`。

## 署名与许可

同人模型署名 **Caikitty**，制作流程含 AI 辅助拆件。原作角色出自《崩坏：星穹铁道》，相关权利归各自权利人所有。模型文件采用包内声明的 [保留所有权利条款](LICENSE.md)。
