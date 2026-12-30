# 断肢 · Wayrest 0.2.62.71 测试版

Wayrest 含虚构暴力场景与肢体分离效果。

## 卫月自定义插件仓库

在卫月设置中打开「实验性功能」，把下方地址加入自定义插件仓库，启用后保存。在插件安装器中搜索 Severance、FaceLight、OrbitPose 或 MapSky，按需安装。

```text
https://raw.githubusercontent.com/hinanaiiiii/Wayrest-Dalamud/main/repo.json
```

## 摄影插件

三个插件均适用于国服卫月 API 15，可分别安装，使用同一个仓库地址。已安装开发版时，请先停用同名开发插件，避免重复加载。

| 插件 | 版本 | 用途 | 打开面板 | 安装包 |
| --- | --- | --- | --- | --- |
| 拾光 · FaceLight | 1.5.0.0 | 人像补光、环境光与地图灯 | `/facelight` | [下载 FaceLight.zip](https://raw.githubusercontent.com/hinanaiiiii/Wayrest-Dalamud/main/plugins/FaceLight/1.5.0.0/FaceLight.zip) |
| 环影 · OrbitPose | 1.4.0.0 | 骨骼跟拍、自动环绕与自定义 A/B 镜头 | `/orbitpose` | [下载 OrbitPose.zip](https://raw.githubusercontent.com/hinanaiiiii/Wayrest-Dalamud/main/plugins/OrbitPose/1.4.0.0/OrbitPose.zip) |
| 定景 · MapSky | 1.1.0.0 | 按地图保存天气和时间，支持 Brio 手动锁定优先 | `/mapsky` | [下载 MapSky.zip](https://raw.githubusercontent.com/hinanaiiiii/Wayrest-Dalamud/main/plugins/MapSky/1.1.0.0/MapSky.zip) |

MapSky 可独立使用。安装 Brio 后，手动锁定的时间或天气优先。FaceLight 和 MapSky 只改变本机画面。

## Wayrest 使用说明

### 语言 / Language

在插件窗口顶部选择「简体中文」或「English」，也可输入 `/severance lang en` 或 `/severance lang zh`。默认中文，保存到本机配置。场景可以用编号、中文或英文搜索。已有角色名称和自定义预设保留原文。

Open `/severance` and choose English in the Language menu, or enter `/severance lang en`. Use `/severance lang zh` to switch back. The plugin remembers your choice. Search for a scene by number or name in either language. User-defined names and game data retain their original language.


### 安装与更新

国服卫月 API 15，支持 FFXIVClientStructs 7.58.1.9792、7.58.1.9794 和 7.58.1.9870。需要启用 Penumbra。集体动作中的临时演员需要 Brio。使用外观预设时需启用 Glamourer。
同一时间只加载一份 Severance。更新前请先点击「恢复全部」，更新后重新准备场景。

0.2.62.71 修复了敖龙族角色穿着共用上衣时，低头或弯腰导致颈肩提前出现缝隙的问题。原有的颈部切面下移设置可以继续使用。

### 使用

- 输入 `/severance` 打开面板。到「场景」选择编号及演员，点击「直接执行」。内置 40 个场景，编号 01–36 与 38–41。17 可单独选择后方助手。插件会按需提取并校验动作和道具。
- 普通模式使用自己作为目标，移动或转向会停止。集体动作模式请先选中人形角色。停止时点「停止并回收」或输入 `/severance wayrest stop`。也可以用 `/severance wayrest scene 01` 启动指定场景。
- 「手动」可组合部位。保留游戏行动默认开启，连接骨盆的部分继续使用游戏动作。`/severance clear` 恢复效果。
- 颈部切面跟随生成颈口的网格，保持胸骨绑定。服装、项圈和发丝不参与重建。高领装备仍可能自然遮住局部切面。
- 仅主动启动场景时接管内置动作和相关道具。普通表情不会启动场景。原有个人配置及贴图目录保持不变。

### 发布文件

[下载 Severance.zip](https://github.com/hinanaiiiii/Wayrest-Dalamud/releases/download/v0.2.62.71/Severance.zip) · [发布记录](https://github.com/hinanaiiiii/Wayrest-Dalamud/releases/tag/v0.2.62.71)

SHA-256 为 `4e792c9c109b52de72c5a135039b96b0aa1b5b517f830f4a649cdf3c6f40f35f`。

Wayrest 插件测试版基于 Severance 国服版，场景资源来自 Pama Deadly Furniture、Interactive Gallows 及配套动画。感谢原作者和移植贡献者。
