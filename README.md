# Scenvir 的红石投影库

## 传送锚点 · Minecraft Java 26.4

五位地址选目的地，三位信道选站内珠位。想持竿进下界门、收竿返回，选**锚点发射端**。想用音符盒选珠位、按按钮发信，选**通用发射端**。两种发射端都能呼叫 Flash 和 Pro。

**[v1.2 四件套与选路表](schematics/26.4/teleport-anchor/v1.2/)** · [钓竿往返安装教程](SETUP.md) · [如何改地址](SETUP.md#address) · [逐容器装填表](schematics/26.4/teleport-anchor/v1.2/inventory.csv)

### v1.2 家族

| 投影 | 用途 | 尺寸 X × Y × Z | 非空气方块 |
| --- | --- | --- | ---: |
| [锚点发射端](schematics/26.4/teleport-anchor/v1.2/锚点发射端-v1.2.litematic) | 钓竿往返，带返程珠位和下界门 | 7 × 5 × 11 | 187 |
| [通用发射端](schematics/26.4/teleport-anchor/v1.2/通用发射端-v1.2.litematic) | 十个音符盒选路，按钮发信 | 7 × 6 × 13 | 355 |
| [Flash 接收站](schematics/26.4/teleport-anchor/v1.2/Flash接收站-v1.2.litematic) | 用料较少，待机时十路数据链停钟 | 16 × 7 × 16 | 971 |
| [Pro 接收站](schematics/26.4/teleport-anchor/v1.2/Pro接收站-v1.2.litematic) | 增加辅助列，改善多人同时呼叫时的漏收 | 16 × 7 × 16 | 1,062 |

先搭一台发射端和一台接收站。**四件出厂地址均为 11111。** 第二站要先改址再启用。两款接收站的告示牌第一行是珠位编号，第二行是信道，例如 1 号对应 124，10 号对应 412。

### 想先体验一次往返

**[下载双站演示存档 ZIP（32.6 KiB）](https://raw.githubusercontent.com/Scenvir/Redstone-Schematics/main/demo/Wireless_Flash_Pro_26_4.zip)** · [导入与演示路线](SETUP.md#demo)

解压到 26.4 实例的 `saves`。两台接收站均已启动。先去 Pro 的 412 珠位存珠，再到紫色实传台，默认已选 Pro。演示世界保留 Flash **14111** 和 Pro **41111** 两个地址，近景台用于观察。导航和应急返回使用命令方块。

### 旧版 v1.1 单独下载

下载 v1.1 发射端和一个接收端。**出厂站址都是 11111，发射端默认信道 412。** 两站一起用时，先给第二站改址。Flash 用料较少，Pro 通过辅助电路改善多人同时呼叫时的漏收问题。

| 单独下载 | 尺寸 X × Y × Z | 方块数 | 启动后的拉杆 |
| --- | --- | ---: | --- |
| [Flash 接收端 v1.1](https://raw.githubusercontent.com/Scenvir/Redstone-Schematics/main/schematics/26.4/teleport-anchor/v1.1/%E4%BC%A0%E9%80%81%E9%94%9A%E7%82%B9v1.1-flash.litematic) | 16 × 7 × 16 | 971 | 断电 |
| [Pro 接收端 v1.1](https://raw.githubusercontent.com/Scenvir/Redstone-Schematics/main/schematics/26.4/teleport-anchor/v1.1/%E4%BC%A0%E9%80%81%E9%94%9A%E7%82%B9v1.1-pro.litematic) | 16 × 7 × 16 | 1062 | 断电 |
| [发射端 v1.1](https://raw.githubusercontent.com/Scenvir/Redstone-Schematics/main/schematics/26.4/teleport-anchor/v1.1/%E4%BC%A0%E9%80%81%E9%94%9A%E7%82%B9%E5%8F%91%E5%B0%84%E7%AB%AFv1.1.litematic) | 7 × 5 × 11 | 189 | 通电 |

**接收端两侧必须使用不同种类的物品。** [v1.1 装填表](schematics/26.4/teleport-anchor/v1.1/inventory.csv)以红石粉和红石火把为例。替换时选可堆叠到 64 的物品，保持每侧用料一致，按表保留数量和槽位。此规则只适用于容器里的循环物品。

投影需要正确的区块位置、容器库存、盔甲架、下界出口和玩家本人存珠。先在存档副本里完成一次往返。详见[从放置到验收](SETUP.md)。

### 历史版本

[v1 原始投影](schematics/26.4/teleport-anchor/v1) · [v1 发布页](https://github.com/Scenvir/Redstone-Schematics/releases/tag/anchor-v1)

v1 保留 Flash 14111、Pro 41111，发射端默认 41111 / 412。v1.1 统一出厂站址，更新两面告示牌和投影内部名称，保留原有信道和循环物品。
