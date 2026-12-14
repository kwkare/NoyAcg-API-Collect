# 阅读进度与浏览历史

阅读器同步阅读进度，以及用户页 `/user/history` 的浏览历史。

| 用途 | 端点 | 方法 |
| --- | --- | --- |
| 读取阅读进度 | `/api/v4/sync/reading/<bid>` | `GET` |
| 上传阅读进度 | `/api/v4/sync/reading` | `POST`（表单） |
| 浏览历史列表 | `/api/v3/history` | `POST`（表单） |
| 清空浏览历史 | `/api/v3/history/clear` | `POST`（无请求体） |

| 项目 | 内容 |
| --- | --- |
| 鉴权 | Cookie `NOY_SESSION` |
| 校验 | ✅ 2026-12-14（GET 进度 / 历史列表 / 清空历史实测；POST 进度未实测 ⚠️） |

## 一、读取阅读进度

```http
GET /api/v4/sync/reading/66377
```

无请求体。当前账号这本书没有云端进度时，实测返回：

```json
{
  "data": null,
  "has_data": false,
  "msg": "No reading progress on server",
  "status": "ok",
  "sync_time": 1797260124
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `status` | string | `ok`；未登录为 `login` |
| `has_data` | bool | 服务端是否有这本书的阅读进度；无进度时为 `false` |
| `data` | object \| null | 有进度时为 `{bid, chapter_id, uid, updated_at}`；`chapter_id` 是章节 ID，`updated_at` 是秒级时间戳。**注**：`has_data=true` 的数据体未在本次测试账号上观察到，字段名来自 Web 读取代码 `r.chapter_id` / `r.updated_at` 与 App 的 `ReadingProgress` 模型 ⚠️ |
| `msg` | string | 无进度时英文提示 `No reading progress on server`；其它情况未确认 |
| `sync_time` | int | 服务端同步时间（unix 秒），实测接近当前时间 |

> 响应字段是 **snake_case**（`has_data`、`sync_time`、`chapter_id`、`updated_at`）；App 内部模型是 camelCase，容易误写成 camelCase 字段 ⚠️。

脱敏样例：[`fixtures/reading-progress-none.json`](../../fixtures/reading-progress-none.json)。

## 二、上传阅读进度

```http
POST /api/v4/sync/reading
bid=66377&chapter_id=123456
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `bid` | int | 是 | 书籍 ID |
| `chapter_id` | int | 是 | 章节 ID（来自 `/api/v4/book/<bid>` 的 `chapters.data`） |

响应模型来自 App 接口定义：

```json
{
  "accepted": true,
  "data": { "bid": 66377, "chapter_id": 123456, "uid": 12345, "updated_at": 1797260124 },
  "has_data": true,
  "msg": "",
  "status": "ok",
  "sync_time": 1797260124
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `accepted` | bool | 服务端是否接受本次同步（App 模型字段） |
| `data` / `has_data` / `msg` / `status` / `sync_time` | — | 与 GET 同名字段一致；`sync_time` 为同步后的服务端时间（unix 秒） |

⚠️ **未实测**：写进度会改动账号云端的阅读进度，本次只按 App 接口模型记录结构和参数；`accepted` 的真实返回形态、错误分支、是否立即出现在 `/api/v3/history` 均未确认。Web 端在同一本书存在「本地记录更新」时会提示进度冲突，让用户选择保留本地还是使用云端（`updated_at` 比较）。

## 三、浏览历史

```http
POST /api/v3/history
start=0
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `start` | int | 是 | 偏移量（已加载条数），第一页传 `0`；Web 每次累加已加载数量（每页 20 条） |

响应：

```json
{
  "data": [
    { "Bid": 66377, "Bookname": "真白老師一點都不温柔", "…": "…" }
  ],
  "status": "ok"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `Book[]` | 浏览过的书籍，结构与首页 `Book` 相同（见 [home.md](../home.md#book)）；**没有 `len` / `over` / `count`**，Web 用「本页不足 20 条」判断到底 |
| `status` | string | `ok` |

实测行为：

- 新账号为空时返回 `{"data":[],"status":"ok"}`；
- 实测调用 `GET /api/v4/book/66377` 打开一次书籍详情后，再调 `history` 立即出现该书一条记录（说明浏览书籍详情会产生历史记录）；
- 页面去重按 `Bid`；按时间倒序（最新在前，见 Web 列表逻辑）；
- 每页 20 条来自 Web 常量与翻页逻辑（`data.length < 20` 即到底）🟡。

脱敏样例：[`fixtures/history-sample.json`](../../fixtures/history-sample.json)。

## 四、清空浏览历史

```http
POST /api/v3/history/clear
```

无请求体。成功返回 `{"status":"ok"}`。Web 的确认框明确说明「此操作無法復原，將刪除你帳戶下的全部瀏覽紀錄」。✅ 2026-12-14 在空历史账号上实测返回 `ok`，随后 `history` 仍为空；**未在非空历史下验证** ⚠️。

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 未登录 / Cookie 失效 | `{"status":"login"}`（见 [unauthorized.json](../../fixtures/unauthorized.json)） |
| 读取不存在的书籍 ID | 未整理 ⚠️ |

## 示例

```bash
BASE=https://noymanga.com

# 读取某本书的云端阅读进度
curl -s "$BASE/api/v4/sync/reading/66377" -b "NOY_SESSION=xxxx"

# 浏览历史第一页（偏移 0）
curl -s -X POST "$BASE/api/v3/history" -b "NOY_SESSION=xxxx" -d "start=0"

# 清空全部浏览历史（不可恢复）
curl -s -X POST "$BASE/api/v3/history/clear" -b "NOY_SESSION=xxxx"
```
