# Create: Letter's in Steam

以蒸汽驱动的 Create 附属模组. 锅炉消耗水与燃料产出蒸汽, 蒸汽驱动引擎与飞轮输出旋转动力, 并提供多种蒸汽驱动的加工设备.

## 文档

- [KubeJS 集成](./kubejs/KubeJS.md) -- 以脚本注册蒸汽设备, 含操作步骤与完整示例
- [KubeJS API 参考](./kubejs/KubeJS-API.md) -- 类型, 方法, 参数, 贴图与标签清单
- [Java 集成](./java/Java.md) -- 以 Java 接入蒸汽存储, 并行加工与热源, 含接口契约与示例
- [模组说明](https://github.com/Qi-Month/Create-Steam-Letters/blob/main/README.md) -- 内容概览, 安装, 配置项, Java 侧开发
- [物品标签说明](./tags/ItemTags.md) -- 物品标签说明
- [方块标签说明](./tags/BlockTags.md) -- 方块标签说明
- [流体标签说明](./tags/FluidTags.md) -- 流体标签说明

## 入门

1. 放置锅炉, 通过 Create 的流体管道输入水
2. 在锅炉相邻位置放置燃烧室, 或改用太阳能锅炉
3. 向燃烧室投入燃料
4. 用传动轴连接引擎与飞轮

关于设备无法启动, 贴图缺失, 配方不生效等问题, 见 [KubeJS 集成](./kubejs/KubeJS.md) 第 7 节; 其余问题见模组说明.