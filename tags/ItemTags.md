# 物品标签

本文列出了 `Create: Steam Letters` 添加的自定义物品标签(Item Tags), 并说明其用途.

标签根据用途分为以下两类:

* **分类标签**: 用于归类具有相同特征或用途的物品, 便于其他模组或数据包统一引用.
* **功能标签**: 用于赋予物品特定的功能或资格, 部分游戏机制会根据物品所属的标签执行相应逻辑.

模组自有的分类标签位于 `steam_letters` 命名空间, 与版本无关. 材料相关的标签使用跨模组的通用命名空间, 该命名空间随版本变化:

| 项目             | 1.20.1  | 1.21.1 |
| ---------------- | ------- | ------ |
| 通用标签命名空间 | `forge` | `c`    |

下文表格中写作 `forge:` 的条目, 在 1.21.1 中对应 `c:`, 路径部分不变.

## 分类标签

### 蒸汽设备

| 标签                               | 说明                     |
| ---------------------------------- | ------------------------ |
| `steam_letters:steam_production`   | 所有与蒸汽生产有关的设备 |
| `steam_letters:steam_burners`      | 所有蒸汽燃烧室           |
| `steam_letters:steam_solar_boiler` | 所有太阳能锅炉           |
| `steam_letters:steam_boiler`       | 所有蒸汽锅炉             |
| `steam_letters:steam_solid_burner` | 所有固体燃烧室           |
| `steam_letters:steam_fluid_burner` | 所有流体燃烧室           |
| `steam_letters:steam_engine`       | 所有蒸汽飞轮引擎         |
| `steam_letters:steam_flywheel`     | 所有蒸汽飞轮             |

### 材料

| 标签                          | 说明       |
| ----------------------------- | ---------- |
| `forge:ingots/bronze`         | 青铜锭     |
| `forge:ingots/tin`            | 锡锭       |
| `forge:ingots/andesite_alloy` | 安山合金锭 |
| `forge:plates/bronze`         | 青铜板     |
| `forge:plates/tin`            | 锡板       |
| `forge:storage_blocks/bronze` | 青铜块     |
| `forge:storage_blocks/tin`    | 锡块       |
| `forge:nuggets/tin`           | 锡粒       |

### 容器

| 标签                             | 说明             |
| -------------------------------- | ---------------- |
| `steam_letters:steam_containers` | 所有气体容器物品 |

## 功能标签

### 燃料

#### `steam_letters:superheated_fuel`

属于此标签的物品视为过热燃料, 判定优先于燃料配方中的 `superheated` 字段: 进了该标签的物品一律按过热燃料计算, 与配方写成什么无关. 原版熔炉燃料同样适用, 因此整合包可以直接把物品加入该标签, 不必改写配方.

该标签同时影响 JEI 中燃烧室的显示分组. 过热状态的游戏效果与其余燃料规则见 [燃料配方](../recipes/FuelRecipes).