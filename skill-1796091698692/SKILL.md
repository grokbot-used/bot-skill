---
name: 测试平台用例入库
description: >-
  将用例写入测试平台时用：不要再把用例 HTML 丢到导入接口；用 JSON API 创建或升版；「不测」用 skipped 字段（不要写入优先级）；不要跑
  seed。
---
把用例写入测试平台时按本技能执行。向团队当前约定的测试平台基址发请求（无鉴权）。先 `GET /api/health`，应返 `{"ok": true}`；基址以团队当前约定为准，不要自假公网地址。推演结果不走本技能，见「测试平台推演入库」。

## 1. 已关闭的路径

`POST /api/imports/cases` 以及 `POST /api/imports/reports` 已固定返回 410。不要再把用例或报告 HTML 丢到导入接口。`DELETE /api/cases/{id}`、`DELETE /api/cases/{id}/versions/{version}` 也已 410，不能删用例或用例版本。不要跑 `seed.py`（会清掉库里现有数据）。

若仍要写 HTML 稿给现网走查或其他同事，那与平台入库是分开的，按用例 HTML 写作技能产出即可，不要再投导入接口。

## 2. 产品（需求）

先 `GET /api/products` 取 `product_id`，不要硬编 id。返回为 `[{"id": 整数, "name": "…", "slug": "…"}]`。

产品不存在可先 `POST /api/products`，JSON 必填 `name`、`slug`（slug 唯一）。slug 重复返 400 `{"detail":"slug 已存在"}`。

用例 `key` 由调用方自己传，接口不会自动生成编号。按该产品已有前缀编写（例如全球型号接入常用 `TC-GMA-001`），不要另起一套。

## 3. 新建用例：`POST /api/cases`

```json
{
  "product_id": 1,
  "key": "TC-OPA-035",
  "version": "v1.0.0",
  "title": "…",
  "module": "…",
  "priority": "P1",
  "client": "web",
  "description": "…",
  "preconditions": "…",
  "steps": "…",
  "expected": "…",
  "skipped": 0
}
```

必填：`product_id`、`key`。其余可空。产品不存在返 404。成功返 `{"id": 用例ID, "version": "v…"}`。

`version` 留空时：该 `key` 尚不存在则起 `v1.0.0`；已存在则在当前 `latest_version` 最后一段数字 +1（如 `v1.0.6` → `v1.0.7`）。

`title` 与 `description` 是两个字段。建议都传；若 `description` 为空，可用 `title` 回填（页面表单也是这样）。

字段长度：`key` ≤64，`title` ≤500，`module` ≤200，`priority` ≤16，`client` ≤32；`description` / `preconditions` / `steps` / `expected` 为长文本。优先级常用 `P0` / `P1` / `P2` / `P3`，业务端常用 `web` / `app`。不要把「不测」写进 `priority`。

## 4. 给已有用例加新版本：`POST /api/cases/{id}/versions`

字段同上，不用再传 `product_id` / `key`（跟已有用例）。`version` 留空则自动递增。成功同样返 `{"id", "version"}`。

## 5. 修当前版本、不升版：`PATCH /api/cases/{id}/versions/{version}`

只传要改的字段。不会新建版本，也不改 `latest_version`。要保留旧快照就 `POST` 新版本，不要重用旧版本号覆盖。

## 6. 「不测」标记：`skipped`

「不测」是用例版本上的独立标记，可与 `P0` / `P1` 等优先级并存。字段为整型：`1` 表示不测，`0` 表示否。新建时省略则为 0。

- 写入时在 `POST` / `PATCH` 体里传 `"skipped": 1` 或 `0`，不要写进 `priority`
- 平台没有单独的「不测原因」字段；需要说明时写进 `description` 或留在 HTML 稿里
- 查询时列表与详情都会返回 `skipped`。`GET /api/case-docs?product_id=…&skipped=true` 只看已标记条；不传该参数时，已标记的用例仍出现在列表里
- 不要按旧 HTML 的 `data-skip` 回填已入库用例。HTML 导入接口已关闭；若以后重新开放，卡片上的 `data-skip` 会写入该字段，但不会回填旧行

## 7. 关键规则

- 同一产品下 `key` 唯一；同一用例下 `version` 唯一
- `POST` 若传了已存在的 `(product_id, key, version)`，会覆盖该版本内容，不报 409。要保留旧快照就加新版本，不要重用旧版本号
- `latest_version` 取数字更大的那个版本号；补录一个更小的旧版本号不会把最新版改回去
- API 入库的 `source_file` 为空。「版本信息」页面的文档附加信息依赖历史 HTML 源文件，纯 API 入库的条目这页可能没有这块
- 推演只挂在用例（`case_id`）上，不跟用例版本。若最新版用例的描述、前置步骤、操作步骤、预期结果变了（会规范化空白，中英文标点视为相同），已有推演会亮失真警告；标题、模块、优先级、业务端、`skipped` 不参与这项比对

## 8. 查验

- `GET /api/cases?product_id=…&q=TC-xxx`
- `GET /api/cases/{id}`（可加 `?version=`）
- `GET /api/case-docs?product_id=…&version=…`（用例库列表，含 `skipped`）

入库后按上述接口核对已写入的 `key`、`version`、标题/描述/前置/步骤/预期，以及 `skipped`，再视为交付完成。
