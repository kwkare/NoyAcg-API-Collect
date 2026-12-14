# 動畫 / 流媒體（列表、详情、hash 与收藏）

番剧 / 流媒体相关的浏览与收藏接口。首页聚合里的 `stream` 条目见 [home.md](./home.md#stream)；收藏页的動畫 tab 列表接口是 `/api/v4/favorites/stream/get`（见 [favorites.md](./user/favorites.md)）。

| 项目 | 内容 |
| --- | --- |
| Content-Type | `application/x-www-form-urlencoded` |
| 鉴权 | Cookie `NOY_SESSION`；请求头 `allow-adult` |
| 权限 | 观看 / 播放需要**流媒體观看权限**（积分商店 `id=1`「Noy 流媒體」，价格 `1500` = 15.00 积分/月）；无权限时接口返回 `{"status":"noAccess"}`（HTTP 仍是 200） |
| 校验 | ✅ 2026-12-14 实测（购买流媒体权限后：列表 / 详情 / hash / 收藏 toggle / 收藏列表均成功，toggle 已恢复） |

## 端点总览

| 用途 | 端点 | 方法 |
| --- | --- | --- |
| 動畫列表（最新-動畫 tab） | `POST /api/v3/stream_list` | `page`、`stream_all` |
| 動畫详情 | `POST /api/v3/stream_info` | `sid`、`stream_all`、`version`（可选） |
| 播放列表 hash | `POST /api/v3/get_stream_hash` | `sid`、`page` |
| 收藏 / 取消收藏動畫 | `POST /api/v3/stream_toggle_fav` | `sid` |
| 動畫收藏列表 | `POST /api/v4/favorites/stream/get` | `page`、`stream_all`（可选） |

## 列表：`POST /api/v3/stream_list`

```http
POST /api/v3/stream_list
page=1&stream_all=1
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `page` | int | 是 | 页码，从 `1` 开始；实测每页 20 部 |
| `stream_all` | string | 否 | Web 固定传 `1`（App 参数类型也是 string） |

成功响应：

```json
{
  "data": [
    {
      "sid": 105,
      "version": 1,
      "name": "一覺醒來就有了最強裝備…",
      "des": "…",
      "tags": "冒險,異世界,科幻,轉生",
      "pages": "",
      "type": 0,
      "count": 11,
      "time": 1794475077,
      "up_time": 1797239515,
      "f": false,
      "views": 370,
      "favorites": 7
    }
  ],
  "len": 96,
  "status": "ok"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `Stream[]` | 当前页動畫，实测每页 20 部 |
| `len` | int | 動畫总数（实测 96），Web 用它算总页数 |
| `status` | string | `ok`；无权限为 `noAccess` |

> 最新页的 `sort=stream` 不是 `/api/b1/booklist` 的参数，Web 是改调本端点。无权限时实测只返回 `{"status":"noAccess"}`（没有 `data`/`len`）。

## 详情：`POST /api/v3/stream_info`

```http
POST /api/v3/stream_info
sid=105&stream_all=1
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `sid` | int64 | 是 | 動畫 ID |
| `stream_all` | string | 否 | Web 传 `1` |
| `version` | int | 否 | 可选；Web 只在已定义时附带（来自列表/上次详情） |

成功响应：`{status: "ok", data: Stream}`。详情比列表多出 `domain` / `series` 等字段（实测 `version=1`）：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `sid` / `name` / `des` / `tags` / `pages` / `type` / `count` / `time` / `up_time` / `f` / `views` / `favorites` | — | 与列表的 Stream 字段一致（`f` = 当前账号是否收藏，`favorites` = 收藏总数） |
| `version` | int | 版本号，可回传给 `stream_info` |
| `domain` | string | 媒体域名（实测 `https://stream-box.noyteam.online`） |
| `series` | object[] | 分集列表，每项 `{id, sid, path, sort, created_at}`；`path` 是带集名的相对文件路径（实测 11 项） |

完整脱敏样例：[`fixtures/stream-info-sample.json`](../fixtures/stream-info-sample.json)。

无权限时实测：`{"status":"noAccess"}`。

## 播放列表 hash：`POST /api/v3/get_stream_hash`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `sid` | int64 | 是 | 動畫 ID |
| `page` | int | 是 | 集 / 页（Web 传当前集号） |

成功响应：`{"status":"ok","hash":"<hex hash>"}`（实测返回一长串十六进制字符串）；无权限时为 `{"status":"noAccess"}`。`hash` 的具体拼接算法未整理 ⚠️（前端拿它拼播放列表地址）。

## 收藏 / 取消收藏：`POST /api/v3/stream_toggle_fav`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `sid` | int64 | 是 | 動畫 ID |

Web 详情页的「收藏 / 已收藏」按钮调用它（toggle，响应只有 `{"status":"ok"}`，没有 `added` 字段）。✅ 2026-12-14 实测：`toggle` 后 `favorites/stream/get` 的 `count` 从 0 变 1、`f` 变 true，再 toggle 恢复为空，同时 `stream_info.f` 同步变化。无权限时返回 `{"status":"noAccess"}`。

## 收藏列表：`POST /api/v4/favorites/stream/get`

见 [favorites.md](./user/favorites.md#动画收藏列表post-apiv4favoritesstreamget)。请求参数 `page`，`stream_all` 可选；成功响应 `{status:"ok", count, data: Stream[]}`。非空样例：[`fixtures/favorites-stream-sample.json`](../fixtures/favorites-stream-sample.json)（1 部，随后已取消收藏）。

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 账号无流媒体权限 | `{"status":"noAccess"}`（`stream_list` / `stream_info` / `get_stream_hash` / `stream_toggle_fav` 均实测） |
| 未登录 / Cookie 失效 | 推测 `{"status":"login"}`（未在 stream 端点单独实测 ⚠️） |

## 示例

```bash
BASE=https://noymanga.com

# 動畫列表第一页
curl -s -X POST "$BASE/api/v3/stream_list" -b "NOY_SESSION=xxxx" \
  -d "page=1&stream_all=1"

# 動畫详情（sid 来自列表）
curl -s -X POST "$BASE/api/v3/stream_info" -b "NOY_SESSION=xxxx" \
  -d "sid=105&stream_all=1"

# 某一集的 hash
curl -s -X POST "$BASE/api/v3/get_stream_hash" -b "NOY_SESSION=xxxx" \
  -d "sid=105&page=1"

# 收藏 / 取消收藏動畫
curl -s -X POST "$BASE/api/v3/stream_toggle_fav" -b "NOY_SESSION=xxxx" \
  -d "sid=105"
```
