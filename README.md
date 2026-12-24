# Rex 聚合实时榜单

Rex 播放器模块：聚合实时榜单 + 瓜子影视播放源。

[![Stars](https://img.shields.io/github/stars/ZenmoFeiShi/Forward?style=flat-square)](https://github.com/ZenmoFeiShi/Forward/stargazers)

## 文件

| 文件 | 说明 |
|---|---|
| `forward_rank.js` | Rex 模块（榜单聚合 / 播放源） |

## 功能

- Netflix / Disney+ / Apple TV+ / HBO Max / Prime Video 新片榜
- 本周国剧 / 美剧 / 韩剧 / 英剧 / 日剧 / 泰剧 / 动漫 / 电影 / 综艺 / 纪录片排行
- 瓜子影视搜索与播放源

### 连续浏览（1.5.0）

15 个板块均支持下滑翻页，不设影片总数。原榜按上游顺序展示，当前每榜仅有 10 部。榜单结束后，标有「同类推荐 · TMDB」的影片来自 Rex 内置 TMDB，不是原榜名次。原榜暂时不可用时可单独浏览推荐。

剧集按出品地区筛选，动漫、综艺和纪录片按类型筛选，平台新片按该平台美区订阅片库筛选。优先展示近期首播或上映的作品，再向前翻阅。可浏览数量取决于数据源，推荐不代表一定有可用播放源。

## 使用方式

在 Rex 中添加远程模块。已订阅的用户更新模块后，重新打开任一榜单向下滑动即可。仓库名和文件路径保持不变，原订阅链接仍可用。

```text
https://raw.githubusercontent.com/ZenmoFeiShi/Forward/main/forward_rank.js
```

## 信息

- Author: TG [@ZenMoFiShi](https://t.me/Nzmgs)
- Version: 见脚本内 `WidgetMetadata.version`

## 相关仓库

- [Qx](https://github.com/ZenmoFeiShi/Qx) — Quantumult X 脚本合集

## License

个人学习自用，转载请注明来源。
