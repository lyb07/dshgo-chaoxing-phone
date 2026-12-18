# 学习通手机技能：故障注入矩阵

| 注入故障 | 检测证据 | 处理 | 继续动作 |
|---|---|---|---|
| 题干截断 | visibleText 不完整或末尾省略 | 单题内先小幅滚动；仍截断则记入 `deferredReview` | 留空继续下一题，最后集中交付 |
| 图片/公式缺失或模糊 | 含图题或 mediaRefs 异常 | 先尝试 `screen(detail=true)`/截图识别；仍不可读则标记 `incomplete` | 记入 `deferredReview` 留空，不猜答案 |
| 已答题目重复命中 | 页面已有清晰选中态或非空文本 | 默认记录到 `skippedAnswered` | 直接跳过，不重复点击 |
| 单题翻页未生效 | 点击“下一题”后题号未递增 | 禁止填写下一题答案，防止覆盖当前题 | 重新 `screen` 后重试翻页或走答题卡 |
| 末题按钮变为提交 | 最后一题原“下一题”位置文案为提交/交卷 | 严禁凭位置惯性点击 | 停止翻页，进入最终核查与 `SUBMIT_CONFIRM` |
| 页面跳题 | 题号与 `QuestionSnapshot` / `ResumeState` 不一致 | 作废当前映射 | 重新 `screen` 校准断点题号 |
| 元素编号变化 | `action.screen != latestScreen.id` | 丢弃动作 | 重新 `screen` 后定位 |
| 网络转圈 | 页面持续 loading 或空白 | 等待后 `screen` 一次 | 仍失败则 `RECOVERING` |
| 登录弹窗 | 出现登录/会话过期/验证码文字 | 立即 `handoff` | 用户完成后按 `ResumeState` 断点续答 |
| 缺少 `type` 工具 | 能力检查显示无 `mcp__phone__type` | 填空/简答记入 `deferredReview` | 留空跳过，最后集中交付 |
| Agent 超时 | 未在超时窗口返回 | 标记 agent failure | 记入 `deferredReview`，不补猜 |
| A/B 冲突 | answer 不一致 | 标记 dissent | 最多复核一轮，仍冲突则记入 `deferredReview` |
| pageHash 漂移 | current hash 与共识 hash 不同 | 作废共识和 `ActionPlan` | 回到 `QUESTION` 重新采集 |
| 题型约束失败 | 单选多答、多选非集合等 | 标记 invalid mapping | 不填写，记入 `deferredReview` |
| 回读/保存失败 | 填写后高亮或文本不匹配，或回扫发现丢失 | 尝试补填一次 | 仍无法保留则停止并 `handoff` |
| 提交结果未知 | 只有按钮变化，没有官方回执 | 标记 unknown | 查记录/成绩页，绝不重复提交 |

## 可执行断言

```text
ASSERT latestScreen exists before each phone action
ASSERT action.screen == latestScreen.id
ASSERT nextScreen captured after action (reused for next-step read)
ASSERT pageHash unchanged between consensus and fill
ASSERT paginated next-button increments questionIndex before answering next item
ASSERT last-question button label != submit/finish before tapping
ASSERT answered items skipped unless user explicitly requests overwrite
ASSERT verifiedCount == count(consensus where needsUserReview == false)
ASSERT fillableCount == count(consensus where needsUserReview == false)
ASSERT Inspect.complete == true before verified
ASSERT question type constraints pass
ASSERT postcondition confirmed after each fill action
ASSERT final review confirms no missed / misaligned / unsaved answers across 1..totalCount
ASSERT destructiveAction => handoffConfirmed
ASSERT postSubmitReceipt exists before success=true
```

## 验收报告

```text
当前页面 / 布局模式：
课程 / 任务：
页面指纹（pageHash）：
进度统计：总题数 / 已填 / 已答跳过 / 疑难留空
最终核查：漏答 / 错位 / 保存状态
当前动作与下一步：
疑难题清单与是否需要用户确认：
```
