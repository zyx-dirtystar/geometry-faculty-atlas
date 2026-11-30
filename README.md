# 几何学者索引

[打开在线学者目录](https://zyx-dirtystar.github.io/geometry-faculty-atlas/)。每次更新 `main` 分支时，GitHub Pages 会重新部署 `dist/` 中的网页。

打开 `dist/index.html` 可浏览目录。用 Node.js 执行 `node build-offline.mjs` 可生成便于转发的单文件网页 `geometry-faculty-atlas.html`。外部来源链接需要联网。协作和提交流程见 [贡献说明](CONTRIBUTING.md)。

学校池合并 QS 2026 数学前 200 与软科 GRAS 2026 数学前百，去重为 222 所。QS 151–200 区间全部正式纳入，保留榜单发布的并列名次和区间。

- [采集进度](collector/PROGRESS.md) 汇总可解析名录、已确认学者和字段覆盖率。
- [逐校名录复核表](collector/school-review.csv) 记录各校实际查过的名录、访问结果、核对日期和仍待确认的范围。
- [人员与任职复核表](collector/review-queue.csv) 记录纳入、荣休、联合或其他任职，以及待核的原因和来源。
- [已收录学者字段表](collector/field-review.csv) 记录个人主页、CV、发表列表、计量与代表作的来源及缺口。

## 继续运行

在这个项目的 Codex 会话中发送「执行 `dist/research-prompt.md`，从 GitHub 当前版本续跑，完成逐校核心概览、推送和线上验收。」即可启动下一轮。执行流程和验收标准见 [逐校概览提示词](dist/research-prompt.md)。

可以在 Codex 桌面、终端或 VS Code 终端操作同一个项目。仓库中的 `collector/checkpoint.json` 保存可共享的结构化进度。新的检出从该文件恢复本地 SQLite。原始网页缓存与本地数据库在协作者自己的工作目录生成。打开项目的新会话先读 `AGENTS.md` 和 `collector/PROGRESS.md`。

```powershell
python -m pip install -r requirements.txt
python -X utf8 collector/run.py --offline
python -X utf8 collector/run.py --school pku --profiles
```

`--offline` 用已有快照重建网页，带 `--school` 的联网命令读取所选学校已登记的公开站点。运行环境需要带 `lxml` 的 Python 和 Node.js。确认 OpenAlex 作者身份后，把学者 ID 与 OpenAlex ID 写入 `collector/metric-review.json` 的 `accepted` 项，重建时才会将数字写入网站。

查实主要数学目录和相关研究组后，将所用来源与核对日期记入 `collector/cohort-review.json`，网站显示「核心概览已核」。完整校级名册已有对账证据的学校显示「目录已对账」。源页面故障和任职疑点记录在进度表和 `collector/review-queue.csv`。

逐人复核后的主页、CV、任职和研究方向可补入 `collector/verified-profiles.json`，并附官方任职及研究来源。进度表的「主页 / CV / 指标」统计的是网页已收录且该字段有来源的学者。个人主页、CV、论文数及引用量的空缺在复核表里标为「待核」。

## 采集与导入

1. 用「管理数据 → 导出目录 JSON」取得现有学校 ID 和样本字段。
2. 按提示词核对主要名录、现任职务和研究方向。新批次使用相同学校 ID。导入文件可只含本批修改过的学校和学者。
3. 在「管理数据」中导入批次可检查当前浏览器中的合并结果。相同学者 ID 会更新，已保存的计量快照按数据源、作者 ID、日期合并。发布时把经核对的数据写入仓库并重建 `dist/collection.js`、`collector/catalog-batch.json` 和覆盖记录，再推送 GitHub。

导入文件要求顶层 `schemaVersion: 1`、`schools: []` 和 `people: []`。如提供 `ranking`，其来源、年份和学科须与现有数据一致。

- `schools[].id` 对应学校池。可更新 `rosterLinks`（每项是 `[名称, URL]`）、`checkedAt` 与 `coverage`（`pending`、`sample`、`overview`、`verified`、`limited`）。目录对账记录可用 `coverageNote` 描述，并附目录来源。
- `people[].id` 为稳定的小写英文标识。新记录包含 `name`、`affiliations`（每项至少有 `schoolId` 与公开任职 `url`）、`fields`（`complex`、`differential`、`algebraic`）。可添加 `nameZh`、`aliases`、`homepage`、`cvUrl`、`tags`、`checkedAt`、`identityNote`、`papers`、`opportunities`。
- `papers[]` 保存 `title`、`url` 和可选的 `year`。`opportunities[]` 至少含 `label` 与官方 `url`，可附 `type`、`status`、`deadline`、`checkedAt`。
- `metrics[]` 需要 `source`、`authorId`、`url`、`checkedAt`。数字字段为 `articles`、`works`、`citations`、`hIndex`。可排序的 OpenAlex 快照使用 `articleScope: "OpenAlex type:article"` 与 `citationScope: "OpenAlex 作者档案累计引用"`。

目录 JSON 和筛选结果 CSV 只包含公开学术记录。站内「导出收藏与备注」单独备份私人记录。导入和收藏的数据保存在当前浏览器，同一链接在其他浏览器打开时从站点随附的数据开始。
