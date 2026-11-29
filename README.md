# 冬前田管的换机接续与实际交工

## 数据约定

片区时段以 Asia/Shanghai 当日分钟计，block 是农户标出的地块，作业面积按平方米取整。行驶较远的地块不能重叠编入，distanceMin 是相邻地点的单程分钟。定位条目每段面积按地块内连续条带编号关联，不用真实地理坐标。

资料为本地合成记录。表与表通过各自辖域的标识关联，缺失值用 JSON `null` 表示。字段字典里的 `int` 表示整数，`text` 表示字符串，`@表名` 表示引用对应表的一条记录。

- `blocks` 包含 `id`, `farm`, `district`, `size`, `distanceMin`。
- `resources` 包含 `id`, `machine`, `driver`, `qualified`, `from`, `to`。
- `orders` 包含 `id`, `block`, `operation`, `required`, `startFee`, `sharedFee`, `requested`。
- `weather_windows` 包含 `id`, `district`, `operation`, `at`, `from`, `to`, `mode`。
- `field_notes` 包含 `id`, `order`, `resource`, `band`, `area`, `at`, `received`, `kind`。
- `dispatch_commitments` 包含 `id`, `order`, `resource`, `from`, `to`, `stage`。

## 使用资料

使用 Node.js 22.23.4。读取资料及检查关联只用 Node.js 自带模块。

```sh
npm ci --offline --ignore-scripts
npm test
npm run sample
```

`npm run sample -- blocks` 只输出指定表。读取程序输出原始资料，可用于本地重放，记录的出现顺序以各来源说明为准。
