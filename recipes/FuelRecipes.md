# 燃料配方

燃烧室不维护硬编码的燃料表, 燃料全部来自配方. 两种配方类型各对应一类燃烧室:

| 配方类型                   | 输入           | 读取设备   |
| -------------------------- | -------------- | ---------- |
| `steam_letters:solid_fuel` | 物品或物品标签 | 固体燃烧室 |
| `steam_letters:fluid_fuel` | 流体或流体标签 | 流体燃烧室 |

两者均为机械动力的加工配方格式, 因此同样携带 `ingredients` 与 `results` 数组, 并可写入配方条件, 见 [配方条件](RecipeConditions).

## JSON 结构

```json
{
	"type": "steam_letters:solid_fuel",
	"ingredients": [
		{
			"item": "minecraft:coal"
		}
	],
	"results": [],
	"processingTime": 200
}
```

输入为物品标签时把 `item` 换成 `tag`, 值不带 `#`:

```json
{
	"type": "steam_letters:solid_fuel",
	"ingredients": [
		{
			"tag": "forge:gems/diamond"
		}
	],
	"results": [],
	"processingTime": 3000
}
```

流体燃料的 `ingredients` 项由流体与用量组成, 标签写作 `fluidTag`:

```json
{
	"type": "steam_letters:fluid_fuel",
	"ingredients": [
		{
			"fluid": "minecraft:lava",
			"amount": 1000
		}
	],
	"results": [],
	"processingTime": 600
}
```

`results` 固定为空数组: 燃料配方不产出物品, 燃烧产物由燃烧室决定.

时长的键名随版本变化, 见 [Home](../Home) 的版本差异表.

## 燃烧时长

固体的时长表示单个物品能烧多少 tick.

流体的 `amount` 固定为 `FluidFuelRecipe.FUEL_AMOUNT`, 缺省 1000 mB, 由代码写入, 不读取配方中的数值. 因此流体配方的时长表示 1000 mB 能烧多少 tick, 与实际储存的流体量无关.

同一种物品或流体命中多条配方时取时长最大的一条, 不叠加.

## 过热标记

配方写入 `superheated: true` 时, 该燃料视为过热燃料. 字段只在为真时出现, 缺省即不标记, 因此不标记过热的配方与旧版本一致.

物品另有一条独立通道: 属于 `steam_letters:superheated_fuel` 标签的物品一律按过热燃料处理, 与配方字段无关. 该标签同时作用于原版熔炉燃料, 因此整合包可以直接把物品标签加到该标签上而不改写配方. 流体没有对应的标签.

过热燃料点燃后, 燃烧室的热量上限提高并在到达原上限之前升得更快, 该状态即烈焰人燃烧室的超级燃烧. 锅炉只统计正下方一层的燃烧室, 超级燃烧的台数决定锅炉等级; 控制器装入过热蒸汽组件后, 只要存在至少一台超级燃烧的燃烧室便改产过热蒸汽.

## 蒸汽输出

每份燃料对应的蒸汽量由 `IBurnerFuelRecipe#getSteamAmount` 给出, 缺省 1000 mB, 与流体的 `amount` 无关.

产出的流体 id 由配置项指向, 不读取标签. 改动配置后需保证新流体同时位于对应的流体标签, 否则按标签受理的设备与容器会拒绝它, 见 [流体标签](../tags/FluidTags).

## 在 JEI 中

燃烧室条目把蒸汽与蒸汽容器作为不可见输出登记, 因此在 JEI 里查询蒸汽或蒸汽桶的用途即可跳到燃烧室.

燃料槽的提示框显示配方 id, 文案取自 JEI 自带的 `jei.tooltip.recipe.id`. 原版熔炉燃料按燃烧时长分组后派生出条目, 这些条目的 id 形如 `steam_letters:solid_fuel/derived/<时长>`, 过热燃料加后缀 `_superheated`. 派生条目没有对应的配方文件, 只在 JEI 中存在.

## 内置燃料

内置的燃料配方由数据生成器写出, 定义在 `datagen/recipe/type` 下的两个生成器中. 引用其它模组流体的条目带配方条件, 流体不存在时该条目不加载. 新增燃料应写在这两个生成器里, 不要直接改生成后的 JSON.