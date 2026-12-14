# 收藏更新提醒与推送

App 用来提示「收藏的漫画有新章节」的一组接口：先批量查收藏的 `bid` 是否有更新，再展示推送列表并标记已读。早先待整理里的「订阅」在本仓库语境下对应的就是这套更新提醒（站内没有名为 `subscribe` 的独立端点）。

| 项目 | 内容 |
| --- | --- |
| 鉴权 | Cookie `NOY_SESSION` |
| 校验 | ✅ 2026-12-14（`chapter_updates` 成功 + 空数组错误分支；`push` / `push/unread` 实测空列表）；其余为 App 模型 🟡/⚠️ |

## 端点总览

| 用途 | 端点 | 方法 | 校验 |
| --- | --- | --- | --- |
| 批量查收藏章节更新 | `/api/v4/favorites/chapter_updates` | `POST`（**JSON 请求体**） | ✅ 2026-12-14 |
| 推送 / 更新列表 | `/api/v4/push` | `GET` | 🟡 空列表实测，条目字段来自 App 模型 |
| 未读推送 | `/api/v4/push/unread` | `GET` | 🟡 空列表实测，条目字段来自 App 模型 |
| 标记某部作品已读 | `/api/v4/push/set/read` | `POST`（表单） | ⚠️ 未实测 |

## 一、批量查询收藏章节更新

```http
POST /api/v4/favorites/chapter_updates
Content-Type: application/json

{"bids": [66377]}
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `bids` | int64[] | 是 | 书籍 `Bid` 列表，**1~20 项**（服务端校验） |

> 注意这是该组接口里唯一用 **JSON 请求体** 的端点（App 用 Retrofit `@Body` 发送），不是表单 urlencoded。

成功响应：

```json
{
  "data": [
    { "bid": 66377, "has_update": false }
  ],
  "status": "ok"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data[].bid` | int64 | 书籍 ID |
| `data[].has_update` | bool | 这本书是否有新章节更新 |
| `status` | string | `ok` |

失败分支（已实测空数组）：

```json
{ "msg": "bids must contain 1 to 20 items", "status": "bid_err" }
```

| 场景 | 响应 |
| --- | --- |
| `bids` 为空 / 超过 20 项 | `{"status":"bid_err","msg":"bids must contain 1 to 20 items"}`，HTTP 仍是 200 |
| 未登录 | `{"status":"login"}` |

脱敏样例：[`fixtures/chapter-updates-sample.json`](../../fixtures/chapter-updates-sample.json)。

## 二、推送列表与未读

```http
GET /api/v4/push
GET /api/v4/push/unread
```

两个都是 **GET**，没有查询参数。当前测试账号没有推送数据，实测均为：

```json
{ "data": [], "status": "ok" }
```

条目结构（`PushType`）来自 App 模型，未取得非空真实样本 🟡：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data[].bid` | int64 | 有更新的书籍 ID |
| `data[].create_time` | int64 | 推送创建时间（unix 秒） |
| `data[].name` | string | 书名 |
| `data[].update_id` | int64 | 更新 ID（语义未确认 ⚠️） |

`/api/v4/push/unread` 与 `/api/v4/push` 的语义差别（是「只返回未读」还是「返回未读计数 / 列表」）没有真实数据可验证 ⚠️；两者空列表响应结构一致。

## 三、标记已读

```http
POST /api/v4/push/set/read
comic_id=66377
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `comic_id` | int64 | 是 | 作品 ID（App 中打开某本书的阅读页时调用，用来消除该作品的更新提醒） |

响应为通用状态模型（预期 `{"status":"ok"}`）。⚠️ 未实测：没有非空推送数据可验证，且需避免修改账号状态；参数名来自 App Retrofit `@Field("comic_id")` 定义。

## 示例

```bash
BASE=https://noymanga.com

# 批量查 1~20 本书是否有章节更新（JSON 请求体）
curl -s -X POST "$BASE/api/v4/favorites/chapter_updates" \
  -b "NOY_SESSION=xxxx" \
  -H "content-type: application/json" \
  --data '{"bids":[66377]}'

# 推送列表 / 未读
curl -s "$BASE/api/v4/push" -b "NOY_SESSION=xxxx"
curl -s "$BASE/api/v4/push/unread" -b "NOY_SESSION=xxxx"

# 标记某作品已读
curl -s -X POST "$BASE/api/v4/push/set/read" \
  -b "NOY_SESSION=xxxx" --data-urlencode "comic_id=66377"
```
