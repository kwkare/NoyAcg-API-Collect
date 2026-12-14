# 收藏与收藏分类

收藏页 `/favorites` 相关接口：收藏列表、收藏开关 / 增删 / 移动、收藏分类 CRUD、动画收藏与旧版收藏迁移。

| 项目 | 内容 |
| --- | --- |
| 鉴权 | Cookie `NOY_SESSION` |
| Content-Type | 均为 `application/x-www-form-urlencoded`（无请求体时也为空表单） |
| 校验 | ✅ 2026-12-14 可逆实测（加收藏 → 建分类 → 移动 → 批量移动 → 批量删除 → 删分类，已全部恢复为空） |

## 端点总览

| 用途 | 端点 | 校验 |
| --- | --- | --- |
| 收藏列表 | `POST /api/v4/favorites/get` | ✅ 2026-12-14 |
| 收藏开关（toggle） | `POST /api/v4/favorites/toggle` | ✅ 2026-12-14 |
| 加入收藏（指定分类） | `POST /api/v4/favorites/add` | ✅ 2026-12-14 |
| 删除收藏 | `POST /api/v4/favorites/delete` | ✅ 2026-12-14 |
| 移动收藏分类 | `POST /api/v4/favorites/change` | ✅ 2026-12-14 |
| 批量移动分类 | `POST /api/v4/favorites/change/batch` | ✅ 2026-12-14（单条样本） |
| 批量删除收藏 | `POST /api/v4/favorites/delete/batch` | ✅ 2026-12-14（单条样本） |
| 收藏分类列表 | `POST /api/v4/favorites/class/get` | ✅ 2026-12-14 |
| 新增收藏分类 | `POST /api/v4/favorites/class/add` | ✅ 2026-12-14 |
| 编辑收藏分类 | `POST /api/v4/favorites/class/edit` | ✅ 2026-12-14 |
| 删除收藏分类 | `POST /api/v4/favorites/class/delete` | ✅ 2026-12-14 |
| 动画收藏列表 | `POST /api/v4/favorites/stream/get` | ✅ 2026-12-14（空列表 + 收藏后非空均实测） |
| 从旧版导入收藏 | `POST /api/v4/favorites/migrate` | ⚠️ 未实测（会写入数据） |

> 收藏的章节更新查询 `POST /api/v4/favorites/chapter_updates` 见 [推送与收藏更新](./push.md)。
> 动画收藏的 **切换** 接口不是 `favorites/toggle`，而是 `/api/v3/stream_toggle_fav`，见 [動畫 / 流媒體](../stream.md)。

## 收藏分类：内置伪分类与自定义分类

站内收藏页的 tab 里只有 **自定义分类** 来自服务端；「全部」「動畫」「未分類」三个是前端内置的伪分类，`class/get` 不会返回它们：

| UI tab | `favorites/get` 的 `class` 参数 | 说明 |
| --- | --- | --- |
| 全部 | 省略或空串 `""` | 返回全部收藏（含未分类） |
| 動畫 | — | 不是 `favorites/get` 的参数，改调 `favorites/stream/get` |
| 未分類 | `"default"` | 返回未分类收藏 |
| 自定义分类 | 分类 `id`（UUID 字符串） | 由 `class/get` 返回 |

未分类在 `favorites/add` 里传 `class_id="default"` 也可用；但 **`favorites/get` 的 `class_map` 里未分类对应的是空串 `""`**，不是 `"default"`。

## 收藏列表

```http
POST /api/v4/favorites/get
page=1&class=&filter=
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `page` | int | 是 | 页码，从 `1` 开始；Web 收藏页每页 20 条 |
| `class` | string | 否 | `""` = 全部；`"default"` = 未分类；自定义分类 `id` |
| `filter` | string | 否 | 关键词，仅筛选收藏列表。实测 `真白` 命中、不匹配的字符串返回 `count=0`；匹配字段范围未完全确认 ⚠️ |

响应：

```json
{
  "class_map": { "66377": "b1f4c2d0-5a6e-4f7b-9c8d-1e2f3a4b5c6d" },
  "count": 1,
  "data": [
    {
      "Bid": 66377,
      "Bookname": "真白老師一點都不温柔",
      "F": true
    }
  ],
  "status": "ok"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `Book[]` | 收藏的书籍，字段与首页 `Book` 相同（见 [home.md](../home.md#book)）；`F=true` 表示当前账号已收藏 |
| `count` | int | 当前筛选条件下的收藏总数（Web 用它除以每页 20 算总页数） |
| `class_map` | object | `Bid` 字符串 → 自定义分类 `id` 字符串；未分类的值为 `""` |
| `status` | string | `ok` |

脱敏样例：[`fixtures/favorites-sample.json`](../../fixtures/favorites-sample.json)。

## 收藏操作

### 开关：`POST /api/v4/favorites/toggle`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `bid` | int | 是 | 书籍 ID |

响应只有 `{"status":"ok"}`，**不返回是否加了还是删了**；需要回读 `favorites/get` 或 `Book.F` 判断结果。新加的收藏默认进「未分类」。

### 加入：`POST /api/v4/favorites/add`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `bid` | int | 是 | 书籍 ID |
| `class_id` | string | 是 | 自定义分类 `id`，或 `"default"` 表示未分类；**空串 `""` 会返回 `{"status":"class_id_err"}`** |

响应：`{"status":"ok","added":true}`。已收藏时再调用返回 `{"status":"ok","added":false}`（幂等，不重复加）。

### 删除：`POST /api/v4/favorites/delete`

`bid`（int，必填）→ `{"status":"ok"}`。是否实际删掉需回读确认。

### 移动分类：`POST /api/v4/favorites/change`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `bid` | int | 是 | 书籍 ID |
| `class` | string | 是 | 目标分类：自定义分类 `id` 或 `"default"`（实测两者均可） |

→ `{"status":"ok"}`。

### 批量接口

两个批量接口的 `book_ids` 都是 **重复同名表单字段**（Retrofit 的 `@Field List<Long>` 行为）：

```text
book_ids=66377&book_ids=66378&class=<分类 id>
```

| 端点 | 参数 | 响应 |
| --- | --- | --- |
| `POST /api/v4/favorites/change/batch` | `book_ids`（必填，可重复）、`class`（目标分类） | `{"status":"ok"}` |
| `POST /api/v4/favorites/delete/batch` | `book_ids`（必填，可重复）、`type`（App 默认 `book`） | `{"status":"ok"}` |

已实测单条 `book_ids=66377`：`change/batch` 可移到自定义分类，`delete/batch` 搭配 `type=book` 可删除。多条的字段编码方式按重复字段传递（Retrofit `@Field List` 的标准序列化）⚠️ 多条未逐一验证。

## 收藏分类 CRUD

### 分类列表：`POST /api/v4/favorites/class/get`

无请求体。响应：

```json
{
  "data": [
    { "id": "b1f4c2d0-5a6e-4f7b-9c8d-1e2f3a4b5c6d", "name": "待看" }
  ],
  "status": "ok"
}
```

- `id`：字符串，实测为 UUID 格式
- `name`：分类名
- 只返回用户自定义分类；`all` / `stream` / `default` 不在其中
- 脱敏样例：[`fixtures/favorites-class-sample.json`](../../fixtures/favorites-class-sample.json)

### 新增分类：`POST /api/v4/favorites/class/add`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `name` | string | 是 | 分类名 |

响应只有 `{"status":"ok"}`，**不返回新分类 id**；需要再调 `class/get` 反查。

### 编辑分类：`POST /api/v4/favorites/class/edit`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `class_id` | string | 是 | 分类 id |
| `name` | string | 是 | 新分类名 |

→ `{"status":"ok"}`。

### 删除分类：`POST /api/v4/favorites/class/delete`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `class_id` | string | 是 | 分类 id |

→ `{"status":"ok"}`。删除后分类里的收藏会怎样（回到未分类 / 保留无效 id）未实测 ⚠️；本仓库只实测了空分类的删除。

## 旧版收藏迁移：`POST /api/v4/favorites/migrate`

无请求体。Web 收藏页的「從舊版轉移」按钮调用它（页面文案说明从旧版 `noy1.top` 导入时**不保留旧收藏分类**）。

响应模型来自 App 接口定义：`{"status":"ok","count":N}`（`count` 为导入数量）。

⚠️ **未实测**：这是会写入收藏数据的迁移接口，本仓库没有触发它；字段与 `count` 含义按 App 模型记录。

## 动画收藏列表：`POST /api/v4/favorites/stream/get`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `page` | int | 是 | 页码，从 `1` 开始 |
| `stream_all` | string | 否 | App 会传；Web 只传 `page`（未带 `stream_all` 也能返回 `ok`） |

响应：`{"status":"ok","count":1,"data":[Stream]}`，`data[]` 是 `Stream` 对象（字段见 [home.md](../home.md#stream)，详情额外字段见 [stream.md](../stream.md)）。✅ 2026-12-14 实测：用 `/api/v3/stream_toggle_fav` 收藏 1 部動畫后本接口返回 `count=1` + 该 Stream，取消收藏后恢复 `count=0`。非空样例：[`fixtures/favorites-stream-sample.json`](../../fixtures/favorites-stream-sample.json)。切换收藏请用 `/api/v3/stream_toggle_fav`（不是 `favorites/toggle`）。

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 未登录 / Cookie 失效 | `{"status":"login"}`（见 [unauthorized.json](../../fixtures/unauthorized.json)） |
| `favorites/add` 的 `class_id` 为空 | `{"status":"class_id_err"}` |
| 成功写操作 | 多数只有 `{"status":"ok"}`，没有 `added` / 回读结果等额外字段，必须回读确认 |

## 示例

```bash
BASE=https://noymanga.com

# 收藏列表（全部）
curl -s -X POST "$BASE/api/v4/favorites/get" \
  -b "NOY_SESSION=xxxx" -d "page=1&class=&filter="

# 加入未分类收藏
curl -s -X POST "$BASE/api/v4/favorites/add" \
  -b "NOY_SESSION=xxxx" --data-urlencode "bid=66377" --data-urlencode "class_id=default"

# 建分类 → 查 id
curl -s -X POST "$BASE/api/v4/favorites/class/add" \
  -b "NOY_SESSION=xxxx" --data-urlencode "name=待看"
curl -s -X POST "$BASE/api/v4/favorites/class/get" -b "NOY_SESSION=xxxx"

# 删除收藏
curl -s -X POST "$BASE/api/v4/favorites/delete" \
  -b "NOY_SESSION=xxxx" --data-urlencode "bid=66377"
```
