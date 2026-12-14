# 分类浏览（标签）

分类页 `/tags` 的标签卡片列表。点击某个分类后不是另有接口，而是跳到搜索页用 [`/api/v4/search/fetch`](./search.md) 的 `mode=tag` 搜索。

| 项目 | 内容 |
| --- | --- |
| Endpoint | `POST https://noymanga.com/api/bigtaglist` |
| Content-Type | `application/x-www-form-urlencoded`（无请求体） |
| 鉴权 | Cookie `NOY_SESSION` |
| 校验 | ✅ 2026-12-14 实测（`allow-adult: false`，返回 15 个分类） |

## 响应

```json
{
  "data": [
    {
      "tag": "奇幻",
      "search": ["奇幻"],
      "cover": 14465
    }
  ],
  "status": "ok"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `ClassType[]` | 分类卡片列表，实测 15 项（数量可能随分级/内容池变化 ⚠️） |
| `data[].tag` | string | 卡片显示名 |
| `data[].search` | string[] | 该分类对应的搜索词列表（别名）；Web 会把它们用空格拼起来作为搜索 `value`，空数组时退回用 `tag` |
| `data[].cover` | int | 用作分类封面的书籍 `Bid`（0 表示无封面），封面 URL 拼法：`https://img.noymanga.com/<cover>/m1.webp` |
| `status` | string | `ok` |

> 请求头和 `/api/home` 一样受 `allow-adult` 内容分级影响的可能性未对比 ⚠️（本仓库只实测了 `false`）。

完整脱敏样例：[`fixtures/bigtaglist-sample.json`](../fixtures/bigtaglist-sample.json)。

## 点进分类后怎么查

Web 端把 `search` 数组拼成空格字符串（没有 `search` 时用 `tag`），调用搜索接口并带 `mode=tag`：

```text
POST /api/v4/search/fetch
value=奇幻&mode=tag&sort=&type=&finished=&page=1
```

`mode=tag` 支持一次传多个标签（空格分隔），也支持用标签别名搜索；详见 [search.md](./search.md)。

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 未登录 / Cookie 失效 | `{"status":"login"}`（推断；本仓库未单独测此处未登录分支 ⚠️） |
| 无分类数据 | 推断为 `{"data":[],"status":"ok"}`（未实测） |

## 示例

```bash
BASE=https://noymanga.com

# 拿分类卡片
curl -s -X POST "$BASE/api/bigtaglist" \
  -b "NOY_SESSION=xxxx" -H "allow-adult: false"

# 点进「奇幻」后的搜索（mode=tag）
curl -s -X POST "$BASE/api/v4/search/fetch" \
  -b "NOY_SESSION=xxxx" \
  --data-urlencode "value=奇幻" --data-urlencode "mode=tag" \
  --data-urlencode "page=1"
```
