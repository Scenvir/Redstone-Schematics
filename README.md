# Scenvir 的红石投影库

## 传送锚点 v1

Minecraft Java 版 26.4 · Litematica

在中转站用发射端呼叫目的地的接收端。五位地址选站，三位信道选择站内的珠位。每站有十个珠位，换站时可以沿用自己的信道。

[打包下载 v1（ZIP）](https://github.com/Scenvir/Redstone-Schematics/archive/refs/tags/anchor-v1.zip) · [浏览三个投影](schematics/26.4/teleport-anchor/v1)

| 组件 | 尺寸（X × Y × Z） | 投影方块数 | 单独下载 |
| --- | --- | ---: | --- |
| Flash 接收端 | 16 × 7 × 16 | 971 | [下载 Flash](https://raw.githubusercontent.com/Scenvir/Redstone-Schematics/main/schematics/26.4/teleport-anchor/v1/%E4%BC%A0%E9%80%81%E9%94%9A%E7%82%B9v1-flash.litematic) |
| Pro 接收端 | 16 × 7 × 16 | 1062 | [下载 Pro](https://raw.githubusercontent.com/Scenvir/Redstone-Schematics/main/schematics/26.4/teleport-anchor/v1/%E4%BC%A0%E9%80%81%E9%94%9A%E7%82%B9v1-pro.litematic) |
| 发射端 | 7 × 5 × 11 | 189 | [下载 发射端](https://raw.githubusercontent.com/Scenvir/Redstone-Schematics/main/schematics/26.4/teleport-anchor/v1/%E4%BC%A0%E9%80%81%E9%94%9A%E7%82%B9%E5%8F%91%E5%B0%84%E7%AB%AFv1.litematic) |

下载发射端，再选一种接收端即可。Flash 用料较少，Pro 增加了辅助电路，改善多人同时呼叫时的漏收问题。四人同拍仍可能漏收。重新进入存档后，建议检查参考列的红石粉是否正常回收。

### 导入和搭建

1. 将解压得到的 `.litematic` 文件放进当前游戏实例的 `schematics` 文件夹，在 Litematica 中加载。三个投影的内部名称都是 `Unnamed`，请按文件名区分。
2. 按 F3 + G 显示区块边界。接收端要完整放在一个区块内。检查中继器方向及档位，按投影补齐容器内的循环物品。表中方块数不含这些物品。
3. 发射端依赖三个区块的加载状态。返程珠、盔甲架和鱼钩需要分处三个区块。确认投影中的盔甲架已放置，避免其他玩家或加载器持续加载发射端附近的区块。

### 首次试用

先在测试存档里试跑，留好从下界返回的路线。目的地没存好珍珠时，玩家可能停在下界。

1. 在目的地找到自己信道的告示牌，站上蜂蜜块，潜行贴住栅栏，向正下方扔一颗末影珍珠。确认珍珠浮回气泡柱。每位玩家都要亲自存珠。
2. 在发射端拨好地址和信道，将鱼钩抛到木压力板上，把钓竿换到副手，再存一颗返程珠。等两秒，持竿进入下界传送门，过门后先别收竿。
3. 到站后等约三秒，确认活板门停稳再补珠。鱼钩和返程珠都还在时，收竿会触发返程。
