# wang-tiled

[English](README.md) | 简体中文

纯 Wang 实现的 Tiled JSON 地图加载器，面向 2D 引擎和编辑器。

- 读取地图元数据（`width`、`height`、`tilewidth`、`tileheight`、`orientation`、`infinite`）。
- 将 `tilelayer` 数据数组解析为 `List<int32>` GID，将 `objectgroup` 对象解析为对象字段（`id`、`name`、Tiled 1.9 的 `type` 或 `class`、`x`、`y`、`width`、`height`、`point`）。
- `TileGid` 对 tile 坐标和缺失数据做边界检查，返回 `-1` 而不是崩溃；缺失字段使用安全默认值。

限制：仅支持 JSON tile 数组（不支持 TMX/XML、外部 `.tsx` tileset、分块无限地图，以及动画/地形元数据）。

Canonical Pascal entry `src/Tiled.wang`, current strict stock0 compiler 19f2689062bb ownership0 and focused VM/native 2/2 each. Prior source pins/receipts historical.
