# 积分流水

用户页 `/user/points-record` 的积分变动记录。

| 项目 | 内容 |
| --- | --- |
| Endpoint | `POST https://noymanga.com/api/v3/point_record` |
| Content-Type | `application/x-www-form-urlencoded` |
| 鉴权 | Cookie `NOY_SESSION`（未登录返回 `status: login`） |
| 校验 | ✅ 2026-12-14 实测（第 1 页 40 条、第 2 页 12 条） |

## 请求参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `page` | int | 是 | 页码，从 `1` 开始；实测每页 40 条 |

## 响应

```json
{
  "data": [
    {
      "id": 24214128,
      "value": 100,
      "time": 1797257724,
      "comment": "Sign In"
    }
  ],
  "status": "ok"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `PointRecord[]` | 当前页记录，按时间倒序；**没有 `count` / `len` / `over`**，Web 用「本页不足 40 条」判断到底 |
| `data[].id` | int | 记录 ID（前端列表 key） |
| `data[].value` | int | 积分变动值，单位是 **1/100 积分**：`100` = `+1.00`，`-100` = `-1.00`。Web 展示时除以 100 并带正负号；实测账号只有正数（`100` / `200`），负数消耗分支未在样本中观察到 ⚠️ |
| `data[].time` | int | unix 秒 |
| `data[].comment` | string | 变动的说明文案，直接展示；实测为英文 `Sign In`（签到）和 `Active`，不是固定动作枚举字段 |

> 关于「动作枚举」：早期在 Web bundle 里能看到 `daily_signin` / `store_purchase` 等内部枚举名，但该接口返回的是已经渲染好的 `comment` 文本（如 `Sign In` / `Active`），文档化时不要把 `comment` 当成稳定枚举值使用 ⚠️。积分余额在 `POST /api/v3/userinfo` 的 `userinfo.Integral`（可能是小数）。

脱敏样例：[`fixtures/point-record-sample.json`](../../fixtures/point-record-sample.json)。

## 失败分支

| 场景 | 响应 |
| --- | --- |
| 未登录 / Cookie 失效 | `{"status":"login"}`（见 [unauthorized.json](../../fixtures/unauthorized.json)） |
| 无记录账号 | `{"data":[],"status":"ok"}` |
| 页码超过末页 | 推断为空 `data`（未实测 ⚠️） |

## 示例

```bash
BASE=https://noymanga.com

# 第一页（最多 40 条）
curl -s -X POST "$BASE/api/v3/point_record" -b "NOY_SESSION=xxxx" -d "page=1" |
  python3 -c "
import json, sys
d = json.load(sys.stdin)
print('本页', len(d['data']), '条')
for r in d['data'][:5]:
    print(r['time'], r['comment'], r['value'] / 100)
"
```
