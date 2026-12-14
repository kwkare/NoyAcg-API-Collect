# 最新、榜单与随机推荐（分页）

除首页聚合（`/api/home`）外，这些接口用于「最新」页、各类排行榜页、高质榜和收藏推荐页的分页列表。除特别注明外都返回 `Book[]`（结构见 [home.md](./home.md#book)）。

| 项目 | 内容 |
| --- | --- |
| Content-Type | `application/x-www-form-urlencoded` |
| 鉴权 | Cookie `NOY_SESSION`；分级看 `allow-adult` |
| 校验 | ✅ 2026-12-14 实测（`/api/b1/booklist`、`/api/v4/book/random`、`/api/readLeaderboard`、`/api/favLeaderboard`、`/api/proportion`、`/api/favoritesrecommend`） |

## 端点总览

| 页面 / 用途 | 端点 | 关键参数 | 响应 |
| --- | --- | --- | --- |
| 最新 / 书籍列表 | `POST /api/b1/booklist` | `page`、`sort`、`finished` | `{status, info: Book[], len}` |
| 随机推荐 | `POST /api/v4/book/random` | — | `{status, data: Book[]}` |
| 阅读排行榜 | `POST /api/readLeaderboard` | `page`、`type` | `{status, info: Book[], len}` |
| 收藏排行榜 | `POST /api/favLeaderboard` | `page`、`type` | `{status, info: Book[], len}` |
| 高质排行榜 | `POST /api/proportion` | `page` | `{status, info: Book[], len}` |
| 收藏推荐 | `POST /api/favoritesrecommend` | `page` | `{status, info: Book[], len}` |
| 動畫列表（最新-動畫 tab） | `POST /api/v3/stream_list` | `page`、`stream_all` | 见 [stream.md](./stream.md) |

> Web「最新」页的排序 tab 实际由多个接口拼成：
> `new` / `views` / `favorites` / `rating` 走 `POST /api/b1/booklist`；
> `random` 走 `POST /api/v4/book/random`；
> `stream` 走 `POST /api/v3/stream_list`。
> **`/api/b1/booklist` 没有 `sort=random` 或 `sort=stream`**，别把 UI tab 值当服务端枚举。

## 最新 / 书籍列表：`POST /api/b1/booklist`

注意路径是 **`/api/b1/booklist`**（不是 `/v3` / `/v4`）。

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `page` | int | 是 | 页码，从 `1` 开始；每页 20 条 |
| `sort` | string | 否 | `new`（最新，默认）/ `views`（最多瀏覽）/ `favorites`（最多收藏）/ `rating`（最高評分） |
| `finished` | string | 否 | `""` 全部 / `false` 連載中 / `true` 已完結（仅对 new/views/favorites/rating 有效） |

响应字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `info` | `Book[]` | 当前页书籍，实测每页 20 条 |
| `len` | int64 | 当前筛选下的总数（用于分页）；实测 Unfiltered 46108、`finished=true` 38178 |
| `status` | string | `ok` |

脱敏样例：[`fixtures/booklist-sample.json`](../fixtures/booklist-sample.json)。

## 随机推荐：`POST /api/v4/book/random`

无请求参数。响应 `{"status":"ok","data":Book[]}`，实测一次返回 20 本书；**没有 `len` 和 `page`**，不支持翻页。

## 阅读排行榜 / 收藏排行榜

```http
POST /api/readLeaderboard
page=1&type=week

POST /api/favLeaderboard
page=1&type=week
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `page` | int | 是 | 页码，从 `1` 开始；Web 每页 20 条 |
| `type` | string | 是 | `day`（日榜）/ `week`（週榜）/ `moon`（月榜）。**是 `moon` 不是 `month`**，传错会退回默认榜或报错 ⚠️ |

响应：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `info` | `Book[]` | 当前页榜单书籍，每页 20 条 |
| `len` | int64 | Web 用它算总页数（`ceil(len / 20)`）；实测阅读榜 `len` 与全站书籍数相同（46108），收藏榜实测 19180，语义偏向「可排行总量」⚠️ |
| `status` | string | `ok` |

## 高质排行榜与收藏推荐

```http
POST /api/proportion
page=1

POST /api/favoritesrecommend
page=1
```

| 端点 | 页面 | 参数 | 响应 |
| --- | --- | --- | --- |
| `/api/proportion` | 高質排行榜 | `page`（1 起，每页 20） | `{status, info: Book[], len}`，实测 `len=18737` |
| `/api/favoritesrecommend` | 收藏推薦 | `page`（1 起，每页 20） | `{status, info: Book[], len}`，实测 `len=46108` |

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 未登录 / Cookie 失效 | `{"status":"login"}`（见 [unauthorized.json](../fixtures/unauthorized.json)） |
| 请求超过末页 | 推断返回 `info: []`（未实测 ⚠️） |

## 示例

```bash
BASE=https://noymanga.com

# 最新（第 1 页）
curl -s -X POST "$BASE/api/b1/booklist" -b "NOY_SESSION=xxxx" \
  -d "page=1&sort=new&finished="

# 最多收藏且已完结
curl -s -X POST "$BASE/api/b1/booklist" -b "NOY_SESSION=xxxx" \
  -d "page=1&sort=favorites&finished=true"

# 随机 20 本
curl -s -X POST "$BASE/api/v4/book/random" -b "NOY_SESSION=xxxx"

# 月收藏榜
curl -s -X POST "$BASE/api/favLeaderboard" -b "NOY_SESSION=xxxx" \
  -d "page=1&type=moon"
```
