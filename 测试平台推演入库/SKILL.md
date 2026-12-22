---
name: "测试平台推演入库"
description: "将静态推演结果写入测试平台时用：推演结果只入库、不再另出 HTML 报告；按用例 case_id 用 POST /api/reviews 入库；仓库必须用 repositories 数组；推演链路必须用 link_steps 数组；不通过原因必须用 fail_reason.implemented / unimplemented 分开传；写入仍用 backend/web/android/ios 和 pass/fail/skip；接口响应的 endpoint、result 返回中文；android 与 ios 必须分条。"
---
把静态推演结果写入测试平台时按本技能执行。向团队当前约定的测试平台基址发请求（无鉴权）。推演结果只写入测试平台，不再另出 HTML 报告。

## 1. 已关闭的路径

`POST /api/imports/reports` 以及 `POST /api/imports/cases` 已固定返回 410。不要再把推演 HTML 丢到导入接口，也不要跑 `seed.py`。

## 2. 挂靠关系

推演挂在用例编号（`case_id`）上。写入时平台把当时最新版用例记到这条推演上，响应里的 `case_version` 是这个用例版本。查询不按用例版本切换推演：`GET /api/reviews` 的 `case_version` 参数不过滤，返回该用例该端的全部未删除推演。POST body 里的 `case_version` 不用来指定绑定版本。

## 3. 现行入库：JSON API

先用 `GET /api/cases?product_id=…&q=TC-xxx` 查 `case_id`（或 `GET /api/cases/{id}`）。

新建一条推演：`POST /api/reviews`

```json
{
  "case_id": 123,
  "endpoint": "web",
  "result": "fail",
  "version": "v0.0.1",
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
  ]
}
```

必填：`case_id`、`endpoint`、`repositories`。写入时端侧用 `backend` / `web` / `android` / `ios`（全小写），也接受对应中文或数字：1 后端、2 web、3 安卓、4 ios。没有 `app` / `desktop` 这种端，写了会 400「未知端」。Android 用 `android`，iOS 用 `ios`；两端要各 POST 一条。

写入时 `result` 用 `pass`、`fail`、`skip`、`blocked`、`untested`，或空字符串；也接受中文和数字：1 通过、2 失败、3 跳过、4 阻塞、5 未测。推演结论映射：通过→`pass`，失败→`fail`，跳过→`skip`。写错返 400。

查询响应里的 `endpoint`、`label`、`result`、`result_label` 返回中文，例如「后端」「web」「安卓」「ios」「通过」「失败」「跳过」。核对时按中文对，不要因为响应不是 `backend` / `pass` 就判未写入。

`version` 留空则自动取该用例+该端已有最大版本最后一段 +1；这端还没有记录时从 `v0.0.1` 起。各端独立计数。若手写了已存在的 `(case_id, endpoint, version)`，返 409，不会覆盖；要改已有记录请用 `PATCH /api/reviews/{id}`。

这里的 `version` 是「该用例该端的推演记录版本」。

`participants` 不再保存，响应里为空，不要靠它核对。

`PATCH` 只改内容，不升推演版本，也不重写指纹。要留历史快照就 POST 一条新记录。`DELETE /api/reviews/{id}` 是软删除：这条推演和它的明细标成已删除，查询不再返回。

`PATCH` 不带 `link_steps` / `fail_reason`，且 `fields` / `html` / `text` 里也不写这两类标签时，原链路和不通过原因保持不变。传 `link_steps: []` 会把链路清空为「—」。`fail_reason` 两侧都空视为省略，不清空已有原因。`PATCH` 带 `repositories` 会整份替换该推演的仓库列表；不传则保持原列表。

## 4. 仓库：`repositories`（必须按结构化入参）

仓库只认 `repositories` 数组。不要传顶层 `repo` / `branch`，也不要写进 `html` / `text` / `fields`。多仓库就传多项。查询时接口同样返回 `repositories`。

- POST 必填，至少一项，且每项 `repo` 不能为空；`branch`、`commit` 可为空字符串
- 必须是对象数组，只接受 `repo`、`branch`、`commit`
- 不是对象数组→ 400：`repositories 必须是对象数组，每项包含 repo、branch、commit`
- 某项不是对象或 `repo` 为空→ 400：`repositories 每一项须为对象，且 repo 不能为空`
- POST 未传或空数组→ 400：`请传入 repositories，至少包含一个仓库，且每项的 repo 不能为空`
- 多出未知键→ 400：`repositories 只接受 repo、branch、commit`
- `branch` / `commit` 不是字符串→ 400：`repositories 的 branch 和 commit 必须是字符串`
- `fields` / `html` / `text` 里出现「仓库」「分支」「commit」「提交」却未传 `repositories` → 400：`仓库、分支、commit 请用 repositories 数组传入，不要只写在 html、text 或 fields 里`

## 5. 推演链路与不通过原因

不要把整段链路或「已实现 / 未实现」写进 `html` / `text` / `fields`。

### 推演链路：`link_steps`

必须是字符串数组，每项是一步正文，**不要自带序号**。

- 不是字符串数组→ 400：`link_steps 必须是字符串数组`
- 某项以序号前缀开头→ 400：`link_steps 各项不要自带序号，平台会自动编号`
- `fields` / `html` / `text` 里出现「推演链路」却未传 `link_steps` → 400：`推演链路请用 link_steps 数组传入，每项为一步正文，不要自带序号`

### 不通过原因：`fail_reason`

必须是对象，把「已实现」和「未实现」分开传。

```json
{
  "fail_reason": {
    "implemented": "倒计时归零前不会伪造收到位置。",
    "unimplemented": "标题和副文案不是「验证失败」。"
  }
}
```

也可用中文键：`{"已实现":"…","未实现":"…"}`。

## 6. 其他内容字段

接口仍接受 `html`、`text`，但不要为了填写这些字段而另写一份 HTML 报告。不要再用它们传推演链路、不通过原因或仓库。`fields` 须是数组，项为 `{"label","value"}`。

## 7. 失真警告

POST 时会把「当时最新版用例」的描述、前置步骤、操作步骤、预期结果算成指纹存进这条推演。之后若最新版用例这四项变了，入口和抽屉标题会亮浅黄警告。`PATCH` 不改旧指纹。

## 8. 查验

- `GET /api/reviews?case_id=…&endpoint=android`
- `GET /api/reviews?case_id=…&endpoint=ios`
- `GET /api/reviews/{id}`

查询参数里的端侧仍可用 `backend` / `web` / `android` / `ios`。创建时间按 UTC 存、按 Asia/Shanghai（UTC+8）返回，带 `+08:00`。入库后按上述接口核对已写入的 `result`、`endpoint`、`repositories`、`link_steps` 与 `fail_reason`。响应里的 `result`、`endpoint` 是中文，按中文核对后再视为交付完成。
