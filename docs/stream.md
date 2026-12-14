# 動畫 / 流媒體（列表、详情、收藏）

番剧 / 流媒体相关的浏览与收藏接口。首页聚合里的 `stream` 条目见 [home.md](./home.md#stream)；收藏页的動畫 tab 列表接口是 `/api/v4/favorites/stream/get`（见 [favorites.md](./user/favorites.md)）。

| 项目 | 内容 |
| --- | --- |
| Content-Type | `application/x-www-form-urlencoded` |
| 鉴权 | Cookie `NOY_SESSION`；请求头 `allow-adult` |
| 权限 | 观看 / 播放需要**流媒體观看权限**（积分商店兑换，页面提示「流媒體需要授權」）；无权限时相关接口返回 `{"status":"noAccess"}`（HTTP 仍是 200） |
| 校验 | 🟡 2026-12-14：当前测试账号无观看权限，`stream_list` / `stream_info` / `get_stream_hash` 只实测到 `noAccess`；成功结构与 `stream_toggle_fav` 来自 App 接口/模型和 Web 代码 ⚠️ |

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
| `page` | int | 是 | 页码，从 `1` 开始 |
| `stream_all` | string | 否 | Web 固定传 `1`（App 参数类型也是 string） |

成功响应模型（`StreamListResponse`）：`{"status":"ok","data":Stream[],"len":N}`，`len` 为 int 总数；Web 每页 20 条用于算页数。无权限时实测：

```json
{ "status": "noAccess" }
```

> 最新页的 `sort=stream` 不是 `/api/b1/booklist` 的参数，Web 是改调本端点。

## 详情：`POST /api/v3/stream_info`

```http
POST /api/v3/stream_info
sid=100&stream_all=1
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `sid` | int64 | 是 | 動畫 ID |
| `stream_all` | string | 否 | Web 传 `1` |
| `version` | int | 否 | 可选；Web 只在已定义时附带，App 参数类型为 `Integer` |

成功响应（`StreamInfoResponse`）：`{"status":"ok","data":Stream}`；无权限实测 `{"status":"noAccess"}`（测试时 `sid=1`）。

## 播放列表 hash：`POST /api/v3/get_stream_hash`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `sid` | int64 | 是 | 動畫 ID |
| `page` | int | 是 | 集 / 页（Web 传当前集号） |

成功响应（`StreamHashResponse`）：`{"status":"ok","hash":"<hash>"}`；无权限实测 `{"status":"noAccess"}`。`hash` 用于拼接播放地址，具体算法未整理 ⚠️。

## 收藏 / 取消收藏：`POST /api/v3/stream_toggle_fav`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `sid` | int64 | 是 | 動畫 ID |

Web 详情页的「收藏 / 已收藏」按钮调用它（toggle，没有 `added` 字段）；成功以 `status: ok` 表示（Web 仅检查 `status !== 'ok'` 判失败）。⚠️ 本仓库未实测（无观看权限，避免误操作），参数来自 App 接口与 Web 调用代码。

## 收藏列表：`POST /api/v4/favorites/stream/get`

见 [favorites.md](./user/favorites.md#动画收藏列表post-apiv4favoritesstreamget)：`page`、`stream_all` 可选，返回 `{status, count, data: Stream[]}`（当前测试账号为空）。

## Stream 对象字段补充

首页样本里的 `Stream` 字段（`sid`、`name`、`des`、`tags`、`pages`、`type`、`count`、`time`、`up_time`、`f`、`views`、`favorites`）见 [home.md](./home.md#stream)。App 的 `streamType` 模型还包含以下字段，可能在详情接口中出现（无成功样本 ⚠️）：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `domain` | string | 媒体域名 / 播放域名（语义未确认） |
| `version` | int | 版本号，对应 `stream_info` 的 `version` 参数 |
| `series` | object[] | 季 / 系列列表：`{sid, id, path, sort, created_at}`（`path` / `sort` 语义未确认） |
| `favorites` | int64 | 收藏数（类型可能比首页样本的 int 更宽） |

首页现有样例：[`fixtures/home-stream-sample.json`](../fixtures/home-stream-sample.json)。

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 账号无流媒体权限 | `{"status":"noAccess"}`（已知 `stream_list` / `stream_info` / `get_stream_hash` 会返回，HTTP 200） |
| 未登录 / Cookie 失效 | 推测 `{"status":"login"}`（未在 stream 端点单独实测 ⚠️） |

## 示例

```bash
BASE=https://noymanga.com

# 動畫列表第一页
curl -s -X POST "$BASE/api/v3/stream_list" -b "NOY_SESSION=xxxx" \
  -d "page=1&stream_all=1"

# 動畫详情（sid 来自首页 stream 条目）
curl -s -X POST "$BASE/api/v3/stream_info" -b "NOY_SESSION=xxxx" \
  -d "sid=100&stream_all=1"

# 某一集的 hash
curl -s -X POST "$BASE/api/v3/get_stream_hash" -b "NOY_SESSION=xxxx" \
  -d "sid=100&page=1"

# 收藏 / 取消收藏動畫
curl -s -X POST "$BASE/api/v3/stream_toggle_fav" -b "NOY_SESSION=xxxx" \
  -d "sid=100"
```
