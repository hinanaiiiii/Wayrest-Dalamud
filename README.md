# 断肢 · Wayrest 0.2.62.68 测试版

本插件含虚构暴力场景与肢体分离效果。仅供本机使用。

## 卫月自定义插件仓库

在卫月设置中打开「实验性功能」，把下方地址加入自定义插件仓库，启用后保存。在插件安装器中搜索 Severance 并安装。

```text
https://raw.githubusercontent.com/hinanaiiiii/Wayrest-Dalamud/main/repo.json
```

## 0.2.62.68 更新

同时选择斩首和双腿时，每条腿的切面、折边和皮肤接缝跟随同侧腿部活动。衣领和项圈继续留在身体一侧。腿部切面改用从中心向外铺开的三角形，内置贴图按整个切面统一缩放。自定义贴图保留原有的透明轮廓适配。

更新后请先清除旧效果，再触发一次切割。无需改变「切割后保留游戏行动」的设置。

## 语言 / Language

在插件窗口顶部选择「简体中文」或「English」，也可输入 `/severance lang en` 或 `/severance lang zh`。默认中文，保存到本机配置。场景可以用编号、中文或英文搜索。已有角色名称和自定义预设保留原文。

Open `/severance` and choose English in the Language menu, or enter `/severance lang en`. Use `/severance lang zh` to switch back. The plugin remembers your choice. Search for a scene by number or name in either language. User-defined names and game data retain their original language.

## 0.2.62.67 手动切割表情与头部跟随

- 在「手动」页关闭「切割后保留游戏行动」，勾选「手动切割也使用这些设置」。同一个开关也在「场景」的「表情与落地」中，默认关闭。
- 表情、双眼上翻、张嘴和滚动随机幅度由两页共用。开启开关后，手动触发或划切会按生成时的设置固定脸部，滚动随机幅度只调整分离头部的初始旋转。旧效果请先恢复再触发，预先准备的模型需重新准备。
- 「平常」使用自然表情。「关闭」保留捕获时的表情。眼睛和张嘴角度单独控制，想保持自然眼嘴时都设为 0°。关闭整个开关可保留触发瞬间的脸部状态。
- 关闭保留行动后，未切颈时头、颈和胸部保持连接，切颈时头发、帽子和耳环随分离的头部移动。手动模式固定脸部形状，内置场景仍使用游戏表情动画，二者可能略有不同。

## 0.2.62.66 颈部切面下移

- 输入 /severance，打开「场景」或「手动」页。两页共用同一滑块，松开后保存。默认沿颈部向躯干方向下移 1 厘米，范围 0–2 厘米，0 恢复 065 版高度。
- 头发、头饰、帽子和耳环保留在头部。项圈、项链、衣领和上衣留在躯干。按装备槽位和模型分组识别，独立装备不会成为颈部封口。模组若把饰品和脸或头发合并在同一网格，可能仍会一起移动。
- 调整后请先停止场景或清除旧效果，再重新触发。已准备好的模型保留生成时的设置。自由划切仍按手绘位置计算。
- 为避开颈根，短颈模型会限制最大下移量。若无法闭合，先回升 0.1 毫米再尝试，必要时逐步回到原高度。高领装备仍可能遮挡切面。

In the Scene or Manual tab, set Neck cut drop from 0 to 2 cm. Both tabs share the saved value. The default is 1 cm. Set it to 0 for the original height. Clear the current effect and trigger it again to apply the change.

## 0.2.62.65 更新

- 敖龙族一号脸等双层颈口按实际轮廓配对。仅在完整匹配后采用同一圈顶点，避免衣服面积影响封口选择。
- 血迹落地改用多点检测。遇到台阶边缘时选择有支撑的面并限制范围，连续斜坡保留坡度。
- 新增英文界面。场景编号、外观预设和贴图设置沿用原值。

## 安装与更新

国服卫月 API 15，支持 FFXIVClientStructs 7.58.1.9792 和 7.58.1.9794。需要启用 Penumbra。集体动作中的临时演员需要 Brio。使用外观预设时需启用 Glamourer。
同一时间只加载一份 Severance。更新后先恢复旧效果并重新触发。已生成的模型不会自动重建。

## 使用

- 输入 `/severance` 打开面板。到「场景」选择编号及演员，点击「直接执行」。内置 40 个场景，编号 01–36 与 38–41。17 可单独选择后方助手。插件会按需提取并校验动作和道具。
- 普通模式使用自己作为目标，移动或转向会停止。集体动作模式请先选中人形角色。停止时点「停止并回收」或输入 `/severance wayrest stop`。也可以用 `/severance wayrest scene 01` 启动指定场景。
- 「手动」可组合部位。保留游戏行动默认开启，连接骨盆的部分继续使用游戏动作。`/severance clear` 恢复效果。
- 颈部切面跟随生成颈口的网格，保持胸骨绑定。服装、项圈和发丝不参与重建。高领装备仍可能自然遮住局部切面。
- 仅主动启动场景时接管内置动作和相关道具。普通表情不会启动场景。原有个人配置及贴图目录保持不变。

## 发布文件

[下载 Severance.zip](https://github.com/hinanaiiiii/Wayrest-Dalamud/releases/download/v0.2.62.68/Severance.zip) · [发布记录](https://github.com/hinanaiiiii/Wayrest-Dalamud/releases/tag/v0.2.62.68)

SHA-256 为 `0e958aad1418a83d1f8c0c8b25b5a7a7837debcac1a776abf491e4bfe38b93a7`。

本仓库用于分发 Wayrest 插件测试版。插件基于 Severance 国服版，场景资源来自 Pama Deadly Furniture、Interactive Gallows 及配套动画。感谢原作者和移植贡献者。
