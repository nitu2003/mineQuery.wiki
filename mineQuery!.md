# mineQuery

## Features

### HarvestX `harvestx`

作物收割检测。

| 配置ID | 包含方块 | 说明 | 指令 | 支持 ReSeeding | commit |
| --- | --- | --- | --- | --- | --- |
| / | / | 作物检测全局开关 | `/minequery features harvestx {true/false}` | / | / |
| crops | 小麦，马铃薯，胡萝卜，甜菜根 | 避免破坏不成熟的作物 | `/minequery features harvestx.crops {true/false}` | ⭕ |  [066836e](https://github.com/nitu2003/mineQuery/commit/066836ecacb48db36d218929e5a1aff0250c9dde) |
| netherwart | 地狱疣 | 避免破坏不成熟的作物 | `/minequery features harvestx.netherwart {true/false}` | ⭕ |  [ebf6d36](https://github.com/nitu2003/mineQuery/commit/ebf6d36276fd2dcbc827a9f6388f58b711186b4b) |
| cactus | 仙人掌 | 避免破坏最底部仙人掌 | `/minequery features harvestx.cactus {true/false}` | ❌ | [066836e](https://github.com/nitu2003/mineQuery/commit/066836ecacb48db36d218929e5a1aff0250c9dde) |
| sugarcane | 甘蔗 | 避免破坏最底部甘蔗 | `/minequery features harvestx.sugarcane {true/false}` | ❌ | [066836e](https://github.com/nitu2003/mineQuery/commit/066836ecacb48db36d218929e5a1aff0250c9dde) |
| stems | 南瓜梗，西瓜梗 | 避免破坏瓜类作物的梗 | `/minequery features harvestx.stems {true/false}` | ⭕ |  [066836e](https://github.com/nitu2003/mineQuery/commit/066836ecacb48db36d218929e5a1aff0250c9dde) |

### ReSeeding `reseeding`

自动重新播种。__需要手上拿着需要补种的种子。__

[c8b3c33](https://github.com/nitu2003/mineQuery/commit/c8b3c332d08dd65c041ba85d1f042af3636ac791)

_支持情况详见 HarvestX 表格。_

| 指令 |
| --- |
| `/minequery features reseeding {true/false}` |

### Autorevive `autorevive`

自动重生。

[066836e](https://github.com/nitu2003/mineQuery/commit/066836ecacb48db36d218929e5a1aff0250c9dde)

| 指令 |
| --- |
| `/minequery features autorevive {true/false}` |

### 坐标计算器 `/calc`

[066836e](https://github.com/nitu2003/mineQuery/commit/066836ecacb48db36d218929e5a1aff0250c9dde)

| 指令 | 说明 | 举例 |
| --- | --- | --- |
| `/calc toNether <x> <z>` | 将主世界坐标转换为地狱坐标 | `/calc toNether 2562 3419` |
| `/calc toOverworld <x> <z>` | 将地狱坐标转换为主世界坐标 | `/calc toOverworld 252 319` |

### 不打村民 `NotHitVillagers`

启动时将无法打到村民。

[c5ad223](https://github.com/nitu2003/mineQuery/commit/c5ad22328b396105cd4caa52f71e2f2aa99b6355)

| 指令 |
| --- |
| `/minequery features not-hit-villagers {true/false}` |

### 不打铁傀儡 `NotHitIronGolem`

启动时将选择性打到铁傀儡。

[c5ad223](https://github.com/nitu2003/mineQuery/commit/f2e208cc6ac48d2f8e426d2c9390b3abe3a6d7a5)

| Level | 说明 | 指令 |
| --- | --- | --- |
| 0 | 任何铁傀儡都可以打 | `/minequery features not-hit-iron-golem 0` |
| 1 | 只能打村庄召唤的铁傀儡 | `/minequery features not-hit-iron-golem 1` |
| 2 | 只能打玩家召唤的铁傀儡 | `/minequery features not-hit-iron-golem 2` |
| 3 | 任何铁傀儡都不能打 | `/minequery features not-hit-iron-golem 3` |

### 不放这个面 `NotPlaceOnFace`

阻止放置方块到错误的面。

[735bc75](https://github.com/nitu2003/mineQuery/commit/735bc757cd6a1d0338d1ddbddb7cfe923f1849e7)

| 指令 | 备注 |
| --- | --- |
| `/minequery features not-place-on-face {true/false}` | |
| `/notplace {direction} {true/false}` | `direction` 为设置的方向，有[up(u), down(d), north(n), south(s), east(e), west(w)]；`true` 为阻止放置 |