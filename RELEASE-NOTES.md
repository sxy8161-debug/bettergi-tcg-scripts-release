[我不是牌神]

# 七圣召唤全自动打牌（实时计算临场变招）

六套七圣召唤PVE牌组，自动完成换牌、选人、重投、出牌、元素调和、技能、角色接力和回合推进。

当前版本 **2.1.4**。在启动配置中选择牌手，每次运行处理一局。

[查看六套牌手源码](https://github.com/sxy8161-debug/bettergi-tcg-scripts/tree/main/src)

## 牌手特色、牌表与分享码

| 牌手 | 特色 | 牌表 | 分享码 | 攻略与来源 |
| --- | --- | --- | --- | --- |
| 雷柯刻 | 充能连爆 | [查看](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#raiden) | [复制](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#share-raiden) | [来源说明](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#attribution) |
| 伊嘉早 | 全能速通 | [查看](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#iansan) | [复制](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#share-iansan) | [派大星攻略](https://news.17173.com/content/02262026/233102589.shtml) |
| 月绽放 | 赚骰爆发 | [查看](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#moonbloom) | [复制](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#share-moonbloom) | [派大星攻略](https://www.miyoushe.com/ys/article/78355185) |
| 莫早卢 | 扩散清场 | [查看](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#mozailu) | [复制](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#share-mozailu) | [派大星攻略](https://www.miyoushe.com/ys/article/62002873) |
| 爱林水 | 反应快攻 | [查看](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#ailin) | [复制](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#share-ailin) | [派大星攻略](https://www.miyoushe.com/ys/article/73568256) |
| 圣骸兽 | 对单核爆 | [查看](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#consecrated) | [复制](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#share-consecrated) | [派大星攻略](https://www.miyoushe.com/ys/article/73568256) |

## 本次更新

- 修复重投后进入行动过渡页面时异常停止的问题。
- 月绽放支持「水仙十字大冒险」五地点选择（补充「千柱之殿」），并减少选完地点后的重复读牌。
- 月绽放按牌桌实际支援空位出牌，避免支援区已满时触发替换报错；更新月绽放分享码以匹配「菈乌玛 → 哥伦比娅 → 奈芙尔」站位。
- 兼容手牌标题中 `·` 识别为 `・` 的情况，减少反复读牌。

## 使用

1. 从上表复制分享码导入牌组，按牌表核对角色从左到右的顺序。
2. 在配置的「使用牌手」中选择对应牌手，手动进入挑战，停在初始手牌、首次选人或首次掷骰页面。
3. 启动脚本，胜负后本次运行结束；下一局由你手动进入。

使用 **BetterGI 0.66.0 或更新版本、简体中文**；支持 **1920×1080、2560×1440、2560×1600**。需要比较高的画质，**渲染精度至少 0.8，建议 1.0 或更高**。

手动安装：下载下方 **「自动牌手v2.1.4.zip」**，将其中的 `TCGPlayerSuite` 文件夹解压到 BetterGI 的 `User/JsScript/`。

## 遇到问题时

请提供**本局日志及问题发生时的完整截图**，方便定位问题，并附上启动摘要和对局摘要。可到[发布仓库 Issues](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/issues)反馈。

## 使用说明、来源与署名

| 资料 | 链接 |
| --- | --- |
| 完整使用说明 | [查看 README](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md) |
| 攻略来源、作者署名与许可 | [查看来源与许可](https://github.com/sxy8161-debug/bettergi-tcg-scripts-release/blob/release/README.md#attribution) |
| 源码 | [查看源码仓库](https://github.com/sxy8161-debug/bettergi-tcg-scripts) |
