# ElectricSpawners · 天工开物维护版

本仓库 fork 自 [SlimefunGuguProject/ElectricSpawners](https://github.com/SlimefunGuguProject/ElectricSpawners)（原作者项目：[Slimefun-Addon-Community/ElectricSpawners](https://github.com/Slimefun-Addon-Community/ElectricSpawners)），基于上游 `914c80b`。`tiangong` 分支是 MiaoMC「天工开物」服务器使用的版本，下方保留上游原有说明。

## 相对上游的改动

### 修复
- **刷怪节奏被全服共用的计数器打乱**：静态计数器 `lifetime` 被所有刷怪笼类型共同递增，已加载区块中的类型数为 3 的倍数时，`lifetime % 3` 不再变化，全服电力刷怪笼要么每个 Slimefun tick 都刷怪（3 倍速），要么完全停止，直到区块加载变化。现在每种刷怪笼类型使用自己的计数器。
- **缺少方块数据时每 tick 抛 NPE**：未经玩家放置的刷怪笼（迁移数据、其他附属放置）没有 `enabled`、`owner` 数据，ticker 每 tick 报错直至被 Slimefun 停用，右键也会报错。现在缺少 `enabled` 视为未启用，缺少 `owner` 视为非主人。
- **储电说明与实际容量不符**：说明写「512 J 可储存」，实际容量为 2048 J；现在说明与容量共用同一常量。

### 调整
- 电力刷怪笼生成的实体带有记分板标签 `electricspawners`，便于实体上限、堆叠和清理插件识别。不改变任何玩法数值。

## 验证
本版未附自动化测试。

## 构建
使用 Maven 执行 `mvn clean package`（编译目标 Java 8）。依赖 `com.github.TheBusyBiscuit:Slimefun4:RC-30`（provided）。

## 许可证
沿用上游 GPL-3.0，见 LICENSE。

---

> 以下为上游原 README。

# ElectricSpawners 电力刷怪笼

ElectricSpawners 是一个 Slimefun4 附属插件。
你需要安装 Slimefun4 才能让此插件运行。

ElectricSpawners 让你可以将已修复的刷怪笼制作成电力刷怪笼。
电力刷怪笼与普通刷怪笼功能类似，但其依赖电力工作，且不需要有玩家在附近。

[了解更多...](https://slimefun.guizhanss.wiki/Addons)

## 下载 ElectricSpawners

[下载 ElectricSpawners](https://resources.guizhanss.com/plugin/ElectricSpawners)

## Discord

你可以在Discord上找到Slimefun社区!
点击下方的图片即可加入我们的服务器。你可以讨论本插件、提问题或给出宝贵的建议。

<p align="center">
  <a href="https://discord.gg/fsD4Bkh">
    <img src="https://img.shields.io/discord/565557184348422174?color=7289DA&label=Discord&style=for-the-badge" alt="Discord Invite"/>
  </a>
</p>

## 开源
本项目以[GPL-3.0协议](/LICENSE)开源。
