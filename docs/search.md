# 搜索（书籍 / 动画）

站内搜索页 `/search` 调用的接口，搜索范围是 **漫画书籍与動畫**，不搜社区帖子（搜帖子用 [`community_list` 的 `filter`](./community/community_list.md#搜索帖子filter)）。

| 项目 | 内容 |
| --- | --- |
| Endpoint | `POST https://noymanga.com/api/v4/search/fetch` |
| Content-Type | `application/x-www-form-urlencoded` |
| 鉴权 | Cookie `NOY_SESSION` |
| 分级 | 请求头 `allow-adult`；本仓库实测带 `false`，是否直接影响搜索内容池 ⚠️ 未对比 |
| 校验 | ✅ 2026-12-14 实测（默认 / tag / author 模式，排序、类型、完结筛选，翻页） |

## 请求参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | string | 是 | 搜索关键词 |
| `mode` | string | 否 | 搜索模式：`default`（综合）、`tag`（标签）、`author`（作者）；空串 / `default` 均为综合 |
| `sort` | string | 否 | 排序：`default`（默认）、`views`（浏览数）、`favorites`（收藏数）、`rating`（评分）；空串 / `default` 为默认 |
| `type` | string | 否 | 类型：`all`（全部）、`book`（漫画）、`stream`（动画）；空串 / `all` 为全部 |
| `finished` | string | 否 | 状态：`all`（全部）、`false`（連載中）、`true`（已完結）；空串 / `all` 为全部 |
| `page` | int | 否 | 页码，从 `1` 开始，默认 `1`；每页实测 20 条 |

### 搜索模式（`mode`）

App 里的搜索说明：

- **`default`（預設 / 综合）**：模糊搜索，可以检索所有内容；需要按内容对应语言搜索（不支持简体中文搜繁体内容）；
- **`tag`（標籤）**：支持一次搜索多个标签（空格分隔），支持用标签别名搜索；
- **`author`（作者）**：仅按作者名搜索；作者名可能是罗马音，搜不到时建议改用默认模式。

### 参数取值细节

- Web 在请求前会把默认选项归一成空串：`mode=""`、`sort=""`、`type=""`、`finished=""`；实测服务端同时接受字面量 `default` / `all`（`mode=default&sort=default&type=all&finished=all` 与空串结果一致，都是 232 条）；
- 实测 `mode=tag&value=戀愛` 命中 12574 条、`mode=author&value=雨隐ギド` 命中 16 条；
- 实测 `sort=favorites&type=book&finished=true` 命中 198 条；
- `type=stream` 时，账号没有动画内容/权限的查询返回 `count: 0, data: []`（本仓库账号无观看权限，未取得 stream 条目样本 ⚠️）。

## 响应

```json
{
  "count": 232,
  "data": [
    {
      "id": 30020,
      "name": "迷迷糊糊狐狸Q",
      "description": "在不久的以前…",
      "author": "雨隐ギド",
      "tags": ["耽美"],
      "pname": ["未知"],
      "otag": ["原創"],
      "time": 1797231666,
      "views": 40,
      "favorites": 4,
      "F": false,
      "source": "book",
      "mode": 1,
      "adult": 0,
      "status": 1,
      "publish_year": "2019",
      "rating_sum": 10
    }
  ],
  "status": "ok"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `count` | int64 | 命中总数（用于算分页，不是本页条数） |
| `data[].id` | int64 | 作品 ID；`source=book` 时是 `Bid`；`source=stream` 时为**负数**（Web 用 `-id` 作为 `sid` 拼封面 URL 与详情链接）⚠️ stream 条目未实测 |
| `data[].name` | string | 标题 |
| `data[].description` | string | 简介 |
| `data[].author` | string | 作者（动画条目的展示值由前端改写） |
| `data[].tags` | string[] | 标签数组（这里是数组，注意与 `Book.Ptag` 的空格字符串不同） |
| `data[].pname` | string[] | 角色/人名标签数组（常见占位符 `未知`） |
| `data[].otag` | string[] | 来源/原作标签数组 |
| `data[].time` | int | unix 秒 |
| `data[].views` | int | 浏览量 |
| `data[].favorites` | int | 收藏数 |
| `data[].F` | bool | 当前用户是否已收藏 |
| `data[].source` | string | `book` / `stream` |
| `data[].mode` | int | 与 `Book.Mode` 同义，语义待确认 ⚠️ |
| `data[].adult` | int | 0 全年龄 / 1 R18 |
| `data[].status` | int | 0 連載 / 1 完結（与 `Book.Status` 同义） |
| `data[].publish_year` | string | 发布年份，可能为空串 |
| `data[].rating_sum` | number | 评分（10 分制，与 `Book.RatingSUM` 同类；样例 10 分制） |

> 评分字段在搜索结果里叫小写 `rating_sum`，在 `Book` 里叫 `RatingSUM`；两者都是服务端原样返回，别混用。

脱敏样例：[`fixtures/search-book-sample.json`](../fixtures/search-book-sample.json)。

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 未登录 / Cookie 失效 | `{"status":"login"}`（见 [unauthorized.json](../fixtures/unauthorized.json)） |
| 关键词为空 | 未实测（Web 端在输入为空时不发请求）⚠️ |
| 无结果 | `{"count":0,"data":[],"status":"ok"}` |

## 示例

```bash
BASE=https://noymanga.com

# 综合搜索「狐」
curl -s -X POST "$BASE/api/v4/search/fetch" \
  -b "NOY_SESSION=xxxx" -H "allow-adult: false" \
  --data-urlencode "value=狐" --data-urlencode "mode=default" \
  --data-urlencode "sort=" --data-urlencode "type=" \
  --data-urlencode "finished=" --data-urlencode "page=1"

# 标签搜索「戀愛」按收藏数排序
curl -s -X POST "$BASE/api/v4/search/fetch" \
  -b "NOY_SESSION=xxxx" \
  --data-urlencode "value=戀愛" --data-urlencode "mode=tag" \
  --data-urlencode "sort=favorites" --data-urlencode "page=1"
```
