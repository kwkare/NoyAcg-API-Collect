# 积分商店

用户页 `/user/points-store`：用积分兑换流媒体权限、额外注册名额、徽章等商品。购买会**真实扣除积分且不可逆**。

| 项目 | 内容 |
| --- | --- |
| 鉴权 | Cookie `NOY_SESSION` |
| Content-Type | `application/x-www-form-urlencoded` |
| 校验 | ✅ 2026-12-14 实测（列表 + 购买成功 / 余额不足 / 商品不存在分支） |

## 端点总览

| 用途 | 端点 | 校验 |
| --- | --- | --- |
| 商店商品列表 | `POST /api/v3/store_list` | ✅ 2026-12-14 |
| 购买商品 | `POST /api/v3/buy_store` | ✅ 2026-12-14 |

## 一、商品列表：`POST /api/v3/store_list`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `page` | int | 是 | 页码，从 `1` 开始；Web 每页 40 条（当前商店共 5 件商品，第 2 页为空） |

响应：

```json
{
  "buy": [],
  "data": [
    {
      "id": 1,
      "name": "Noy 流媒體",
      "des": "(測試專案，資源較少) 購買後可以獲得一個月的流媒體權限，内含番劇的在綫觀看",
      "image": "/file/store/stream.webp",
      "price": 1500,
      "amount": 12914,
      "sort": 0
    }
  ],
  "len": 5,
  "status": "ok",
  "time": { "uid": 12345, "1": 0, "2": 0 }
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `StoreItem[]` | 商品列表 |
| `data[].id` | int | 商品 id（购买时传给 `buy_store`） |
| `data[].name` / `des` | string | 名称 / 说明 |
| `data[].image` | string | 商品图路径（相对图床根地址；若以 `http` 开头则直接用） |
| `data[].price` | int | 价格，**单位是 1/100 积分**：`1500` = `15.00` 积分（与积分流水 `value` 同一单位）。Web 展示时 `price / 100` |
| `data[].amount` | int | 库存 / 剩余数量；`-1` 表示不限量（Web 在 `amount >= 0` 时显示「剩餘 N」） |
| `data[].sort` | int | 排序值（实测 0、1） |
| `len` | int | 商品总数（实测 5） |
| `buy` | int[] | 实测为空数组（包括购买后仍为空），语义未确认 ⚠️ |
| `time` | object | 账号已拥有商品的状态映射：`uid` 是用户 ID（Web 忽略，fixture 已占位），`"1"` = 流媒体到期时间戳（unix 秒，`0` 表示未拥有），`"2"` = 额外注册名额数量（`0` 表示没有） |
| `status` | string | `ok` |

> `time` 里除了 `"1"` / `"2"` 还混入了一个 `"uid"` 字段（数字），解析成 `Map<商品id, 拥有值>` 时记得跳过非数字键 ⚠️。

脱敏样例：[`fixtures/store-list-sample.json`](../../fixtures/store-list-sample.json)。

## 二、购买：`POST /api/v3/buy_store`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | int | 是 | 商品 id |

实测三种响应（HTTP 都是 200，看 `status`）：

| 场景 | 响应 |
| --- | --- |
| 成功 | `{"status":"ok"}`，随后 `userinfo.Integral` 扣除 `price/100` 积分；`store_list.time` 对应项更新 |
| 商品不存在 | `{"status":"not_found"}` |
| 积分不足 | `{"status":"amount"}`（余额不足时不会扣款） |
| 未登录 | `{"status":"login"}` |

实测例子：购买 `id=1`（Noy 流媒體，`price=1500`）后积分从 `55` 变为 `40`（扣 15.00），`store_list.time["1"]` 变为到期时间（购买时刻 + 1 个月），`stream_list` / `stream_info` 随即可以正常访问（此前返回 `noAccess`）。

> ⚠️ 积分商店的 `status` 是接口特有枚举：`ok` / `not_found` / `amount` / `login`，不是通用的 `error`。购买前先用 `store_list` 确认价格与是否已拥有该权限；购买成功没有撤销接口。

## 示例

```bash
BASE=https://noymanga.com

# 看商品列表和已拥有状态
curl -s -X POST "$BASE/api/v3/store_list" -b "NOY_SESSION=xxxx" -d "page=1"

# 购买 id=1（价格 1500 = 15.00 积分；不可逆）
curl -s -X POST "$BASE/api/v3/buy_store" -b "NOY_SESSION=xxxx" -d "id=1"
```
