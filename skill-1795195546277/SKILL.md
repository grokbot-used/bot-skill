---
name: 测试平台推演入库
description: >-
  将静态推演结果写入测试平台时用：推演结果只入库、不再另出 HTML 报告；按用例 case_id 用 POST /api/reviews 入库；仓库必须用
  repositories 数组（每项 repo、branch、commit，repo 不能为空）；推演链路必须用 link_steps
  数组（每项一步正文、不要自带序号），不通过原因必须用 fail_reason.implemented / unimplemented 分开传；不要再把推演
  HTML 丢到导入接口或跑 seed；android 与 ios 必须分条且不可写 app；result 只能用规定枚举；改已有记录用 PATCH。
---
把静态推演结果写入测试平台时按本技能执行。向团队当前约定的测试平台基址发请求（无鉴权）。推演结果只写入测试平台，不再另出 HTML 报告。

## 1. 已关闭的路径

`POST /api/imports/reports` 以及 `POST /api/imports/cases` 已固定返回 410。不要再把推演 HTML 丢到导入接口，也不要跑 `seed.py`。

## 2. 挂靠关系

推演只挂在用例（`case_id`）上，不跟用例版本。POST body 里可写 `case_version`，但平台不会按它绑定，也不会写 `case_version_id`。用例库切换用例版本不会换各端入口上的推演。`GET /api/reviews` 的 `case_version` 参数同样不过滤，返回该用例该端的全部推演。

## 3. 现行入库：JSON API

先用 `GET /api/cases?product_id=…&q=TC-xxx` 查 `case_id`（或 `GET /api/cases/{id}`）。

新建一条推演：`POST /api/reviews`

```json
{
  "case_id": 123,
  "endpoint": "web",
  "result": "fail",
  "version": "v0.0.1",
  "heading": "…",
  "link_steps": [
    "第一步正文，不要自带序号",
    "第二步正文"
  ],
  "fail_reason": {
    "implemented": "已实现部分的说明",
    "unimplemented": "未实现部分的说明"
  },
  "fields": [{"label": "备注", "value": "…"}],
  "repositories": [
    {"repo": "swdcloud", "branch": "test", "commit": ""}
  ],
  "participants": "…"
}
```

必填：`case_id`、`endpoint`、`repositories`。平台只认四端：`backend` / `web` / `android` / `ios`（全小写）。没有 `app` / `desktop` 这种端，写了会 400「未知端」。Android 用 `android`，iOS 用 `ios`；两端要各 POST 一条，不能合并成一条记录。

`result` 只能是：`pass`、`fail`、`skip`、`blocked`、`untested`，或空字符串。对应展示：通过 / 失败 / 跳过 / 阻塞 / 未测 / 未记录。写错返 400。推演结论映射：通过→`pass`，失败→`fail`，跳过→`skip`。

`version` 留空则自动取该用例+该端已有最大版本最后一段 +1；这端还没有记录时从 `v0.0.1` 起。各端独立计数，android 的 `v0.0.1` 和 ios 的 `v0.0.1` 互不干扰。若手写了已存在的 `(case_id, endpoint, version)`，返 409，不会覆盖；要改已有记录请用 `PATCH /api/reviews/{id}`。

这里的 `version` 是「该用例该端的推演记录版本」。

`PATCH` 只改内容（`result` / `heading` / `html` / `text` / `fields` / `repositories` / `participants` / `style_css` / `link_steps` / `fail_reason`），不升推演版本，也不重写指纹。要留历史快照就 POST 一条新记录（留空 `version` 让它自动递增）。`DELETE /api/reviews/{id}` 仍可用。

`PATCH` 不带 `link_steps` / `fail_reason`，且 `fields` / `html` / `text` 里也不写这两类标签时，原链路和不通过原因保持不变。传 `link_steps: []` 会把链路清空为「—」。`fail_reason` 两侧都空视为省略，不清空已有原因。`PATCH` 带 `repositories` 会整份替换该推演的仓库列表；不传则保持原列表。

## 4. 仓库：`repositories`（必须按结构化入参）

仓库只认 `repositories` 数组。不要传顶层 `repo` / `branch`，也不要写进 `html` / `text` / `fields`。多仓库就传多项。查询时接口同样返回 `repositories`。

```json
{
  "repositories": [
    {"repo": "swdcloud", "branch": "test", "commit": ""}
  ]
}
```

- POST 必填，至少一项，且每项 `repo` 不能为空；`branch`、`commit` 可为空字符串
- 必须是对象数组，只接受 `repo`、`branch`、`commit`
- 不是对象数组→ 400：`repositories 必须是对象数组，每项包含 repo、branch、commit`
- 某项不是对象或 `repo` 为空→ 400：`repositories 每一项须为对象，且 repo 不能为空`
- POST 未传或空数组→ 400：`请传入 repositories，至少包含一个仓库，且每项的 repo 不能为空`
- 多出未知键→ 400：`repositories 只接受 repo、branch、commit`
- `branch` / `commit` 不是字符串→ 400：`repositories 的 branch 和 commit 必须是字符串`
- `fields` / `html` / `text` 里出现「仓库」「分支」「commit」「提交」却未传 `repositories` → 400：`仓库、分支、commit 请用 repositories 数组传入，不要只写在 html、text 或 fields 里`

## 5. 推演链路与不通过原因（必须按结构化入参）

不要把整段链路或「已实现 / 未实现」写进 `html` / `text` / `fields` 让平台去解析。这两项只认结构化字段，平台负责编号与排版。

### 推演链路：`link_steps`

必须是字符串数组，每项是一步正文，**不要自带序号**（不要写 `1.`、`1、`、`（1）`、`(1)`、`1)` 等前缀）。平台会自动编为 `1.` `2.` `3.`，并按悬挂缩进展示（序号在左，换行与正文对齐）。

- 不是字符串数组→ 400：`link_steps 必须是字符串数组`
- 某项以序号前缀开头→ 400：`link_steps 各项不要自带序号，平台会自动编号`
- 以 `1.0.8 …` 这类版本号开头可以（点后紧跟数字不视为序号）
- `fields` / `html` / `text` 里出现「推演链路」（含前端/后端/APP/安卓/iOS/链路推演等别名）却未传 `link_steps` → 400：`推演链路请用 link_steps 数组传入，每项为一步正文，不要自带序号`

### 不通过原因：`fail_reason`

必须是对象，把「已实现」和「未实现」分开传，不要写成一段混杂文本。平台会分成两个段落展示。

```json
{
  "fail_reason": {
    "implemented": "倒计时归零前不会伪造收到位置。",
    "unimplemented": "标题和副文案不是「验证失败」。"
  }
}
```

也可用中文键，平台会规范成英文：`{"已实现":"…","未实现":"…"}`。任一侧可省略；都为空视为未传。

- 传字符串或非对象→ 400：`不通过原因请用 fail_reason.implemented / fail_reason.unimplemented 分别传入`
- 未知键→ 400：`fail_reason 只接受 implemented / unimplemented（或 已实现 / 未实现）`
- 值不是字符串→ 400：`fail_reason.implemented / fail_reason.unimplemented 必须是字符串`
- `fields` / `html` / `text` 里出现「不通过原因」（含不通过/跳过原因、跳过原因）却未传 `fail_reason` → 同上第一条 400

POST 省略这两项时，新写入的「推演链路 / 不通过原因」为「—」，不再从 html/text/fields 抽取。

## 6. 其他内容字段

接口仍接受 `html`、`text`、`style_css`，但不要为了填写这些字段而另写一份 HTML 报告。不要再用它们传推演链路、不通过原因或仓库（见第 4、5 节）。`fields` 须是数组，项为 `{"label","value"}`。抽屉里只保留这四个展示字段：推演链路、推演结果、不通过原因、备注。推演结果和备注仍可通过 `fields` 传入；备注也可用标签「备注/证据」。

## 7. 失真警告

POST 时会把「当时最新版用例」的描述、前置步骤、操作步骤、预期结果算成指纹存进这条推演（会规范化空白，中英文标点视为相同；标题、模块、优先级、业务端不参与）。之后若最新版用例这四项变了，入口和抽屉标题会亮浅黄警告。`PATCH` 不改旧指纹；要针对当前用例重新推演，请 POST 新记录。

## 8. 查验

- `GET /api/reviews?case_id=…&endpoint=android`
- `GET /api/reviews?case_id=…&endpoint=ios`
- `GET /api/reviews/{id}`

创建时间按 UTC 存、按 Asia/Shanghai（UTC+8）返回，带 `+08:00`。入库后按上述接口核对已写入的 `result`、`endpoint`、`repositories`、`link_steps` 与 `fail_reason`，再视为交付完成。
