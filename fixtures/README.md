# fixtures

真实响应的脱敏快照，用途只有两个：给人对照字段、给测试当基准。

| 文件 | 接口 | 抓取时间 | 说明 |
| --- | --- | --- | --- |
| `home.json` | `POST /api/home` | 2026-03 | 全量快照：79 本书（`favDay` 20 + `readDay` 20 + `fs` 20 + `proportion` 19）、10 部番剧、9 个标签。**含已下线的 `stream` 字段**，是唯一能还原「当年有番剧推荐」的证据 |
| `home-2026-10-sample.json` | `POST /api/home` | 2026-10-26 | 精简快照（每榜 1 条，`allow-adult: false`）：用于展示当前的字段集——新增 `alias`、没有 `stream`、`Len` 的取值 |
| `userinfo.json` | `POST /api/v3/userinfo` | 2026-10-26 | 邮箱 / Uid / Uhash / 昵称 / 头图路径全部打码。**保留 `Badge[].Id` 全为 `0` 的真实形态**，这正是要记录的坑 |
| `badge.json` | `POST /api/badge` | 2026-10-26 | 5 枚徽章（`Id` 8–12），`show` 保留「字符串数组」的真实形态 |
| `ads.json` | `POST /api/v3/ads` | 2026-10-26 | 广告位。`img` 文件名与 `url` 全部替换为占位符，避免转发第三方推广链接 |
| `signin-record.json` | `POST /api/v4/signin/record` | 2026-10-27 | 签到记录（今天已签，2 条）。`uid` / `ip` 已打码；保留 `status` 是**数字** `200` 的形态 |
| `signin-record-pending.json` | 同上 | 2026-10-27 | 今天**没签**时的形态：`today: false`、顶层 `continuous: -1` |
| `signin-success.json` | `POST /api/v4/signin/sign` | 2026-10-27 | 签到成功：`{continuous, msg:"success", status:200}` |
| `signin-too-frequent.json` | 同上 | 2026-10-27 | 同日重复签到：`{msg:"Please do not sign in too frequently", status:500}`（HTTP 仍是 200） |
| `community-list-sample.json` | `POST /api/v3/community_list` | 2026-10-27 | 列表精简样例（1 条帖子），含 `spoiler` / `expired` / `len` 等易误用字段 |
| `post-detail-sample.json` | `POST /api/v4/community/post/<id>` | 2026-10-27 | 帖子详情 + 1 条评论。作者 uid / 头像 / 图床文件名已打码 |
| `comment-replies-sample.json` | `POST /api/v4/community/post/<id>/comment/<rid>/replies` | 2026-10-27 | 楼中楼列表，保留 `root_id` / `reply_id` 的真实关系（`reply_id` ≠ `root_id`） |
| `msg-count.json` | `POST /api/v4/msg/count` | 2026-10-27 | 未读计数（实测全 0） |
| `like-result.json` | `POST /api/v3/community_like` | 2026-10-27 | 点赞 toggle 的返回形态（`is_like` 表示操作后的状态） |
| `home-stream-sample.json` | `POST /api/home`（带 `v=3`） | 2026-10-27 | 番剧条目 `Stream` 的形态；不带 `v=3` 时响应里没有 `stream` |
| `msg-comment-reply-sample.json` | `POST /api/v3/get_msg`（`type=reply`） | 2026-10-27 | 评论回覆：`book` 字典 + `comment` 列表的结构 |
| `msg-community-reply-sample.json` | `POST /api/v3/get_msg`（`type=community_reply`） | 2026-10-27 | 社區回覆：`community` 字典 + 80 条/页的列表结构 |
| `unauthorized.json` | 任意需要鉴权的接口 | 2026-10-26 | 会话失效时的统一响应 `{"status":"login"}` |
| `book-detail-sample.json` | `GET /api/v4/book/<bid>` | 2026-10-27 | 书籍详情：`info` + `recommend` + 章节字典（每类截断到 2 条）+ 首屏评论 + 售价。用户/评论内容已打码 |
| `book-comments-sample.json` | `GET /api/v4/comment/book/<bid>/comments` | 2026-10-27 | 评论分页形态：主键是 `cid`（不是 `rid`），`top_count` 语义未确认 |
| `favorites-sample.json` | `POST /api/v4/favorites/get` | 2026-12-14 | 收藏列表样本（1 本书），保留 `class_map` 的 `Bid → 分类 id` 映射；分类 id 已替换为占位 UUID |
| `favorites-class-sample.json` | `POST /api/v4/favorites/class/get` | 2026-12-14 | 收藏分类样本：`{id, name}`，`id` 为 UUID 字符串（样例已占位） |
| `chapter-updates-sample.json` | `POST /api/v4/favorites/chapter_updates` | 2026-12-14 | 收藏章节更新查询成功响应；请求是 JSON 体 `{"bids":[...]}` |
| `point-record-sample.json` | `POST /api/v3/point_record` | 2026-12-14 | 积分流水前 3 条；`value` 单位为 1/100 积分，`comment` 实测为英文 `Sign In` / `Active` |
| `reading-progress-none.json` | `GET /api/v4/sync/reading/<bid>` | 2026-12-14 | 云端无阅读进度时的真实响应（`has_data: false`）；无 `has_data: true` 样本 |
| `history-sample.json` | `POST /api/v3/history` | 2026-12-14 | 浏览历史样本（打开 1 本书详情后产生，1 条 Book） |
| `search-book-sample.json` | `POST /api/v4/search/fetch` | 2026-12-14 | 综合搜索「狐」的 1 条结果（`source=book`）；搜索条目是 Union 结构 |
| `bigtaglist-sample.json` | `POST /api/bigtaglist` | 2026-12-14 | 分类卡片全量快照（15 项，`allow-adult: false`）：`tag` / `search[]` / `cover` |
| `booklist-sample.json` | `POST /api/b1/booklist` | 2026-12-14 | 最新列表（`sort=new`）截取的 1 条 Book + `len`（当时 46108） |
| `store-list-sample.json` | `POST /api/v3/store_list` | 2026-12-14 | 积分商店 5 件商品全量快照；`time.uid` 已替换为占位符 12345 |
| `stream-info-sample.json` | `POST /api/v3/stream_info` | 2026-12-14 | 有流媒体权限时的真实详情（含 `domain` / `version` / `series` 11 项）；公开内容，无账号信息 |
| `favorites-stream-sample.json` | `POST /api/v4/favorites/stream/get` | 2026-12-14 | 動畫收藏非空样本（1 部，收藏后抓取；随后已取消收藏） |

## 约定

- **不要**往这里放带 Cookie、邮箱、Uid、Uhash、IP 的数据。加新快照前先按上面的规则脱敏。
- 结构变了就新建一份带日期的文件（如 `home-2026-10-sample.json`），**别覆盖旧快照**——`home.json`（2026-03）和 `home-2026-10-sample.json` 的差异本身就是这次整理最有价值的结论之一。
- 快照代表**结构**，不代表内容：书名、榜单顺序、广告素材都会变。
- 大快照请保持「一条记录一行」的格式，git diff 才看得懂。
