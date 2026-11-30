# 公开研究工作簿索引

> 归档日期：2026-11-29。此目录保留 PR #5 提交的三个原始文件名和文件内容；本索引于 2026-11-30 补充。文件性质不同，使用时须分别引用。

| 文件 | 数据性质与用途 | 记录数 | SHA-256 |
| --- | --- | ---: | --- |
| [report research100.xlsx](report%20research100.xlsx) | 问卷逐条回答；提交者确认是真实回答，且已取得逐条公开同意。包含提交时间、年龄段及自述文化背景。 | 100 条回答 | `ce60c90cc490de6486c591a81c896a65f8c672d9c8a9e0802f748f212257ac91` |
| [review.xlsx](review.xlsx) | **非真实数据**：v1.0 与 v1.1 的模拟设计反馈；用于追踪设计讨论，不是用户测试证据。 | 25 + 25 条评论 | `6d2ee92ffbae31f0fe8c57e3a7658ef11aff20051b9fd14222b4f483f48c5950` |
| [last-feedback.xlsx](last-feedback.xlsx) | **非真实数据**：v1.2 的模拟设计反馈；用途同上。 | 40 条评论 | `11ed84e2adda420d43fdc30eb841b17105ca4f73dbc67e7a7a28c2e671702cae` |

## 来源与使用边界

- 三个文件由项目成员在 [PR #5](https://github.com/SurpassHR/HCI-Design-Challenge/pull/5) 提交。问卷的真实来源和逐条公开同意来自提交者在归档过程中的确认；仓库中尚无可独立核验的招募、采集方法或同意记录。不要仅凭该文件推断样本具有代表性，也不要把它与 [V3 模拟问卷结果](../processed/questionnaire-v3/README.md) 混为一组。
- 两份反馈表共 90 条评论；[PR #4](https://github.com/SurpassHR/HCI-Design-Challenge/pull/4) 的复核记录指出，它们与明确标为 fictional / simulated 的源工作簿逐条一致。因此不得写成真实参与者反馈或已完成的可用性测试。
- 本目录保留 PR #5 的历史路径。它同时包含真实问卷原表与模拟反馈，不符合当前 [AGENTS.md 第 5 节](../../AGENTS.md) 对不同数据性质分目录归档的约定；后续若调整路径，应在单独 PR 中同步更新所有链接，避免产生第二份副本。

## 完整性校验

在本目录执行 `shasum -a 256 -c checksums.sha256`。校验和记录于 [checksums.sha256](checksums.sha256)；三个 Git blob 与归档前的本地原件一致。
