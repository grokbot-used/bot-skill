---
name: "测试平台用例入库"
description: "将用例写入测试平台时用：用 JSON API 创建或升版，不要用 HTML 导入、不要跑 seed；新建可传 version，传了须是该需求已有的未删除版本，不传则写入数值最大版本，需求还没有版本时自动建 v0.0.1；升版必传 bump；标题并入描述；版本信息走 /api/version-infos。"
---
把用例写入测试平台时按本技能执行。向团队当前约定的测试平台基址发请求（无鉴权）。先 `GET /api/health`，应返 `{"ok": true}`；基址以团队当前约定为准，不要自假公网地址。推演结果不走本技能，见「测试平台推演入库」。

## 1. 已关闭的路径

`POST /api/imports/cases` 以及 `POST /api/imports/reports` 已固定返回 410。不要再把用例或报告 HTML 丢到导入接口。`DELETE /api/cases/{id}`、`DELETE /api/cases/{id}/versions/{version}` 也已 410，不能删用例或用例版本。不要跑 `seed.py`（会清掉库里现有数据）。

用例写入接口不再接收、也不再返回 `source_file`、`version_note` 以及五段版本信息。`POST /api/cases`、`POST /api/cases/{id}/versions`、`PATCH /api/cases/{id}/versions/{version}` 若传了 `source_file`，返 400「不能传 source_file」；若传了 `version_note`，返 400「不能传 version_note」；若传了 `report_info`、`common_prerequisites`、`pending_decisions`、`confirmed_agreements` 或 `changes_from_previous`，返 400「请改走 /api/version-infos」。`GET /api/cases`、`GET /api/cases/{id}` 响应里都没有这些字段，也不再返 `version_notes`。`GET /api/case-docs` 的用例列表项也不含五段；该页的文首在顶层的 `version_info` 里，见第 6 节。不要再调用 `/api/case-versions/{id}/preview`（已去掉）。

若仍要写 HTML 稿给现网走查或其他同事，那与平台入库是分开的，按用例 HTML 写作技能产出即可，不要再投导入接口。

## 2. 产品（需求）

先 `GET /api/products` 取 `product_id`，不要硬编 id。返回为 `[{"id": 整数, "name": "…", "slug": "…"}]`，按 id 倒序（新的在前）。

产品不存在可先 `POST /api/products`，JSON 必填 `name`、`slug`（slug 唯一）。slug 重复返 400 `{"detail":"slug 已存在"}`。

创建需求后，必须立刻按第 6 节为该产品写入 `v0.0.1` 的版本信息，再录入该版本用例。不能只建产品或只入库用例。

用例 `key` 由调用方自己传，接口不会自动生成编号。按该产品已有前缀编写（例如全球型号接入常用 `TC-GMA-001`），不要另起一套。

## 3. 新建用例：`POST /api/cases`

```json
{
  "product_id": 1,
  "key": "TC-OPA-035",
  "version": "v0.0.2",
  "description": "…",
  "module": "…",
  "priority": "P1",
  "client": "web",
  "preconditions": "…",
  "steps": "…",
  "expected": "…",
  "skipped": 0,
  "skip_reason": ""
}
```

必填：`product_id`、`key`。`version` 可以传，也可以不传。

- 传了 `version`：必须是该需求下已存在、未删除的用例版本，写入这一版。版本号格式不对返 400。该需求下没有这个未删除版本时返 400，文案是「该需求下不存在用例版本 …」。不要用新建接口创建一个还不存在的版本号。
- 没传 `version`：写入该需求下数值最大的未删除版本。
- 该需求还一个版本都没有时，自动建 `v0.0.1` 并写入。自动建出的版本不会自动写五段版本信息，仍须按第 6 节补写。

产品不存在返 404。成功返 `{"id": 用例ID, "version": "本次写入的版本"}`。

同一编号在目标版本上已经有内容时，返 400「用例已存在，请使用升版接口」。同一编号已存在、但目标版本上还没有它时，可以用这个接口把它写进该版本，不会新建编号。要改已在某一版上的正文，走第 5 节的 PATCH；要开下一版，走第 4 节的升版。

标题和描述是同一段内容，库里只保存描述。入库写 `description`。只传 `title` 时，描述就是这次的标题。两者都传且内容不同时只合并一次，不要靠这样拼两段不同文字。

字段长度：`key` ≤64，`module` ≤200，`priority` ≤16，`client` ≤32；`description` / `preconditions` / `steps` / `expected` 为长文本。优先级常用 `P0` / `P1` / `P2` / `P3`，业务端常用 `web` / `app`。不要把「不测」写进 `priority`。

## 4. 给已有用例加新版本：`POST /api/cases/{id}/versions`

字段与新建大致相同，不用再传 `product_id` / `key`（跟已有用例）。必传 `bump`，只允许 `patch`、`minor`、`major`。不要传 `version`，版本号由后端按枚举自增。不要传 `source_file`、`version_note` 或五段版本信息。

```json
{
  "bump": "patch",
  "description": "…",
  "module": "…",
  "priority": "P1",
  "client": "web",
  "preconditions": "…",
  "steps": "…",
  "expected": "…",
  "skipped": 0,
  "skip_reason": ""
}
```

相对该用例已有最大规范版号（按 major、minor、patch 比较）按 `bump` 只走一档：`patch` 为补丁 +1（`v0.0.1`→`v0.0.2`）；`minor` 为次版本 +1 且补丁归零（`v0.0.1`→`v0.1.0`）；`major` 为主版本 +1 且次版本和补丁归零（`v0.0.1`→`v1.0.0`）。

若该用例还没有规范版号（只有历史非规范号），下一个新号仍固定为 `v0.0.1`（与 `bump` 无关）。历史非规范版号不回填、不改写，可与规范版并存。

同一产品一批用例逐条升版，落到同一个新版本号：

- 第一条在目标版本还不存在时新建下一版，并把上一版未改动的用例用中间表指向原内容带上，不复制内容行。这条本身若改了内容，新版本指向新插入的内容行。
- 同批后面的用例若目标版本已存在，写入该版本，不再开新版本。
- 单独再升一条已在最新版、且相对上一版内容没变的用例，会写回当前最新版，不再开新版。

传了 `version` 返 400「升版不能传 version」。`bump` 缺失或不是三者之一返 400「bump 只能是 patch、minor 或 major」。传了 `source_file`、`version_note` 或五段，分别返 400「不能传 source_file」「不能传 version_note」「请改走 /api/version-infos」。

成功返 `{"id", "version"}`，`version` 是本次落到的版本号。这个接口不会自动插入新版本的版本信息。同一产品同一批升到同一个新版本号后，必须立刻按第 6 节为该新版本写一次版本信息。

## 5. 修当前版本、不升版：`PATCH /api/cases/{id}/versions/{version}`

只传要改的用例字段。不会新建版本，也不改版本号，也不能传 `source_file`、`version_note` 或五段版本信息。内容有变时追加一行新内容，并把这一版的中间表指向改到新内容；其他版本若仍指向原内容，不会被改掉。覆盖同一版本的用例正文走这个接口。要保留旧快照就 POST 升版。改版本信息走第 6 节的 PATCH。

只改 `title` 会把描述替换成该标题。标题和描述按同一段内容处理，改正文优先传 `description`。

## 6. 版本信息：`/api/version-infos`

「版本信息」是产品+版本的独立文档，存在用例版本号表，不挂在单条用例上。同一需求下未删除的版本号联合唯一。页面固定为五段，一项一行：

- `report_info`：报告信息（如参与人、生成时间、需求材料，仍是一行一项的文本，不要拆成具名子字段）
- `common_prerequisites`：公共前置
- `pending_decisions`：待拍板事项
- `confirmed_agreements`：已确认口径
- `changes_from_previous`：相对上一版的改动；页面标题会带上一版规范号（如「本版相对「上一版 v0.0.1」的改动」）；没有上一版时标题为「本版改动内容」

把该份用例草稿中除用例表格以外的文首，按栏目拆进对应列表。栏目以这份草稿实际有什么为准。

必须填写的时机：

- 创建需求：`POST` 产品成功后，必须立刻 `POST /api/version-infos`，为该产品写入 `v0.0.1` 的版本信息，然后再录该版本用例。
- 用例升版：同一产品同一批升到同一个新版本号后，必须立刻再 `POST /api/version-infos` 写该新版本的文首。多条用例升到同一版本，版本信息只写一次。不能只升版本号。

五段字段每次创建都要传。不允许五段都是空列表（视为未填写）。某段确实没有内容时，该段传 `[]`。平台接口本身允许五段都空，这条只约束入库 skill。

`POST /api/version-infos`：

```json
{
  "product_id": 1,
  "version": "v0.0.1",
  "report_info": ["参与人：…"],
  "common_prerequisites": ["…"],
  "pending_decisions": ["…"],
  "confirmed_agreements": ["…"],
  "changes_from_previous": []
}
```

五段都是字符串列表，一项一行，空白行会被忽略。产品不存在返 404「产品不存在」。`version` 为空返 400「version 不能为空」。某段缺失或不是列表返 400「{field} 必须是字符串列表」；列表项不是字符串返 400「{field} 的每一项必须是字符串」。传了 `version_note` 返 400「不能传 version_note」。同一 `product_id` + `version` 的未删除行已存在返 400「该版本信息已存在，请使用更新接口」。成功返 `id`、`product_id`、`version`、五段列表以及 `created_at`、`updated_at`。用例版本号表没有 `updated_at` 列，响应里的 `updated_at` 返回的是 `created_at`，改五段后也不会变成修改时间。允许在还没有用例时先为该产品该版本建文首。

`GET /api/version-infos?product_id=…`：必传 `product_id`，返 `{"items":[…]}`，按 id 升序，不含已删除版本。加 `&version=…` 只查该版本；不存在返 `{"items":[]}`，不 404。

`GET /api/version-infos/{id}`：查单条。

`PATCH /api/version-infos/{id}`：已入库后只改口径时用这个接口。只更新传入的段，传 `[]` 清空该段；不能改 `product_id`、`version`，传了分别返 400「不能修改 product_id」「不能修改 version」。某一行的增删改，走对该段完整 list 的 PATCH。不要为改口径而升版。

`DELETE /api/version-infos/{id}`：软删除这一条用例版本号，不删用例内容，也不级联删编号。该版本不再出现在未删除版本列表里。不存在或已删除返 404「版本信息不存在」。入库流程一般不用删。

`GET /api/case-docs` 的 `version_info` 与上述单条结构相同；还没有文首时为 `{"id": null}` 加五段空列表。

## 7. 「不测」标记：`skipped` 与 `skip_reason`

「不测」是用例内容上的独立标记，可与 `P0` / `P1` 等优先级并存。`skipped` 为整型：`1` 表示不测，`0` 表示否。新建时省略则为 0。

标记不测时必须同时传 `skip_reason`（不测原因，文本，最长 500 字，去空白后不能为空）。不要把原因写进 `description`、`priority` 或版本信息里。`skipped` 为 0 或不传时，原因会存为空。取消不测时原因会被清空。

- 写入时在用例 `POST` / `PATCH` 体里传 `"skipped": 1` 和 `"skip_reason": "…"`，或 `"skipped": 0`
- `skipped=1` 但没传原因、只传空白，返回 400，文案是「不测原因不能为空」；原因超过 500 字也会拒绝
- 查验请用 `GET /api/cases/{id}` 或 `GET /api/case-docs?product_id=…`
- `GET /api/cases` 简要列表目前不返回 `skipped` 和 `skip_reason`，也不支持 `?skipped=true` 过滤，不要用它核「不测」

## 8. 关键规则

- 同一产品下未删除的 `key` 唯一；同一需求下未删除的版本号唯一
- 覆盖已有版本的用例正文走 `PATCH /api/cases/{id}/versions/{version}`
- 新增用例不传版本时，写入该需求数值最大的未删除版本
- 用例本体走纯 JSON 接口入库，不要走 HTML 导入
- 推演挂在用例编号上。写入时记下当时最新版用例。若最新版用例的描述、前置步骤、操作步骤、预期结果变了，已有推演会亮失真警告

## 9. 查验

- `GET /api/cases/{id}`（可加 `?version=`）
- `GET /api/case-docs?product_id=…&version=…`
- `GET /api/cases?product_id=…&q=TC-xxx` 可用来按编号查找 `id`
- `GET /api/version-infos?product_id=…&version=…`：该产品该版本应有且只有一条未删除版本信息，且不是五段全空

入库后按详情或 `case-docs` 核对已写入的 `key`、`version`、描述/前置/步骤/预期，以及 `skipped`、`skip_reason`；并用 `/api/version-infos` 核对该产品该版本有且只有一条版本信息、且不是五段全空，再视为交付完成。
