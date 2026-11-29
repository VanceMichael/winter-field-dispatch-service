# 冬前田管的换机接续与实际交工

## 数据约定

全部时刻为同一作业日 Asia/Shanghai 当日分钟。条带在一块地内单独编号，平方数以 field_bands 为准。field_notes 的 band 两端都包含，area 是驾驶员此次上报面积。journeys 记录实发班次及合并行驶费，两个资源编号相同 machine 表示同一机具，qualified 为逗号分隔的作业类型。travel_minutes 为两地间同一作业日的单程分钟。

资料为本地合成记录。JSON 中的 null 表示该来源未给出字段值。字段字典中的 `int` 是整数，`text` 是字符串，`@表名` 是对相应表记录号的引用。

- `blocks` 包含 `id`, `farm`, `district`, `size`, `distanceMin`。
- `resources` 包含 `id`, `machine`, `driver`, `qualified`, `from`, `to`。
- `orders` 包含 `id`, `block`, `operation`, `required`, `startFee`, `sharedFee`, `requested`, `ratePerSquareMetre`。
- `weather_windows` 包含 `id`, `district`, `operation`, `at`, `from`, `to`, `mode`。
- `field_notes` 包含 `id`, `order`, `resource`, `band`, `area`, `at`, `received`, `kind`, `journey`。
- `dispatch_commitments` 包含 `id`, `order`, `resource`, `from`, `to`, `stage`, `journey`。
- `field_bands` 包含 `id`, `block`, `squareMetres`。
- `travel_minutes` 包含 `id`, `prior`, `next`, `minutes`。
- `journeys` 包含 `id`, `resource`, `started`, `ended`, `commonCents`。
- `settlement_lines` 包含 `id`, `statement`, `order`, `journey`, `kind`, `cents`, `closedAt`。

settlement_lines 来自历史账单，按费用项目实记，closedAt 是该账单锁定时刻。金额为整数分，ratePerSquareMetre 是每平方米分价。

## 使用资料

使用 Node.js 22.23.4。读取资料及检查关联只用 Node.js 自带模块。

```sh
npm ci --offline --ignore-scripts
npm test
npm run sample
```

`npm run sample -- blocks` 只输出指定表。读取程序输出原始资料，可用于本地重放，记录的出现顺序以各来源说明为准。
