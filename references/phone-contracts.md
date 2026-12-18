# 学习通手机 Skill：可执行合同

## PhoneAction 断言

```text
ASSERT latestScreen exists before each phone action
ASSERT action.screen == latestScreen.id
ASSERT action.target is identified by current text/element evidence
EXECUTE at most one tap/scroll/type action
ASSERT nextScreen is captured immediately after the action
ASSERT old screen and element ids are discarded
```

动作契约固定为：`screen → 识别 → 单次动作 → screen（一屏两用：验证后置条件 + 读取下一题）`。常规页面优先 `detail=false`，仅在题干截断、图片/公式识别或异常时使用 `detail=true` 或截图。

## PageSnapshot

```json
{
  "type": "object",
  "required": ["screen", "title", "visibleText", "elements", "lists", "capturedAt", "pageHash"],
  "properties": {
    "screen": {"type": "string"},
    "title": {"type": "string"},
    "visibleText": {"type": "string"},
    "elements": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "label", "kind"],
        "properties": {
          "id": {"type": "integer"},
          "label": {"type": "string"},
          "kind": {"type": "string", "enum": ["text", "button", "input", "list"]}
        }
      }
    },
    "lists": {"type": "array", "items": {"type": "integer"}},
    "capturedAt": {"type": "string"},
    "pageHash": {"type": "string"}
  }
}
```

## QuestionSnapshot

```json
{
  "type": "object",
  "required": ["sessionId", "pageHash", "course", "task", "index", "type", "stem", "options", "mediaRefs", "sourceScreen", "capturedAt", "complete"],
  "properties": {
    "sessionId": {"type": "string"},
    "pageHash": {"type": "string"},
    "course": {"type": "string"},
    "task": {"type": "string"},
    "index": {"type": "integer", "minimum": 1},
    "type": {"type": "string", "enum": ["single", "multiple", "true_false", "blank", "subjective", "unknown"]},
    "stem": {"type": "string"},
    "options": {"type": "array"},
    "mediaRefs": {"type": "array"},
    "selected": {},
    "sourceScreen": {"type": "string"},
    "capturedAt": {"type": "string"},
    "complete": {"type": "boolean"}
  }
}
```

## ResumeState（断点续答状态）

```json
{
  "type": "object",
  "required": ["course", "task", "layoutMode", "totalCount", "nextIndex", "filledMap", "skippedAnswered", "deferredReview"],
  "properties": {
    "course": {"type": "string"},
    "task": {"type": "string"},
    "layoutMode": {"type": "string", "enum": ["scrollable", "paginated"]},
    "totalCount": {"type": "integer", "minimum": 0},
    "nextIndex": {"type": "integer", "minimum": 1},
    "filledMap": {"type": "object"},
    "skippedAnswered": {"type": "array", "items": {"type": "integer"}},
    "deferredReview": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["index", "reason"],
        "properties": {
          "index": {"type": "integer"},
          "reason": {"type": "string"}
        }
      }
    }
  }
}
```

恢复断言：中断后先 `screen` 核对仍在同一 `course` / `task` 且最近已答题状态未丢失，再从 `nextIndex` 继续；不因已存在选中态而重复点击 `skippedAnswered` 中的题目。

## AgentResult

```json
{
  "type": "object",
  "required": ["agent", "questionId", "answer", "confidence", "evidence", "issues", "pageHash", "independent", "model"],
  "properties": {
    "agent": {"type": "string"},
    "questionId": {"type": "string"},
    "answer": {},
    "confidence": {"type": "number", "minimum": 0, "maximum": 1},
    "evidence": {"type": "array", "items": {"type": "string"}},
    "issues": {"type": "array", "items": {"type": "string"}},
    "pageHash": {"type": "string"},
    "independent": {"type": "boolean"},
    "model": {"type": "string"}
  }
}
```

断言：`independent == true`；解题代理不能读取其他代理答案；`pageHash` 必须等于题目快照指纹。

## Consensus

```json
{
  "type": "object",
  "required": ["questionId", "answer", "agreement", "confidence", "dissent", "needsUserReview", "pageHash", "verifiedCount", "fillableCount"],
  "properties": {
    "questionId": {"type": "string"},
    "answer": {},
    "agreement": {"type": "string"},
    "confidence": {"type": "number", "minimum": 0, "maximum": 1},
    "dissent": {"type": "array"},
    "needsUserReview": {"type": "boolean"},
    "pageHash": {"type": "string"},
    "verifiedCount": {"type": "integer", "minimum": 0},
    "fillableCount": {"type": "integer", "minimum": 0}
  }
}
```

多代理共识通过条件：

```text
ASSERT pageHash == currentPageHash
ASSERT at least two independent solver results agree
ASSERT Inspect.complete == true
ASSERT PageState.valid == true
ASSERT confidence >= 0.85
ASSERT verifiedCount == count(consensus where needsUserReview == false)
ASSERT fillableCount == count(consensus where needsUserReview == false) before fill stage
```

单代理降级条件（仅在运行时不支持独立子代理时适用）：

```text
ASSERT pageHash == currentPageHash
ASSERT Inspect.complete == true
ASSERT PageState.valid == true
ASSERT question.type in ["single", "multiple", "true_false", "blank"]
ASSERT confidence >= 0.90 AND issues is empty
```

任一断言失败，`needsUserReview=true`，记入 `deferredReview` 留空后置，不进入填写阶段。

## ActionPlan

```json
{
  "type": "object",
  "required": ["pageHash", "preconditions", "actions", "postconditions", "destructive"],
  "properties": {
    "pageHash": {"type": "string"},
    "preconditions": {"type": "array"},
    "actions": {"type": "array"},
    "postconditions": {"type": "array"},
    "destructive": {"type": "boolean"}
  }
}
```

执行前：`ASSERT pageHash == currentPageHash`。执行后：`ASSERT postconditions` 全部满足。`destructive == true` 时：`ASSERT handoffConfirmed == true`。

## pageHash 算法与降级指纹

```text
# 优先（宿主支持哈希计算时）
pageHash = sha256(title + "\n" + visibleText + "\n" + join("\n", sort(elements[].label))).slice(0, 12)

# 降级（纯 Prompt 运行时无哈希工具时）
pageFingerprint = course + "|" + task + "|" + questionIndex + "|" + stemHead20 + "|" + optionCount
```

排除 `capturedAt`、坐标、电量、网络图标等瞬时字段；同一会话内所有核验角色必须使用同一口径。

## 最终核查与成功断言

```text
ASSERT all indices 1..totalCount accounted for in (filledMap ∪ skippedAnswered ∪ deferredReview)
ASSERT no option/text misalignment against filledMap
ASSERT selected highlight / typed text persists on final review screen
ASSERT postSubmitReceipt exists before success=true
ASSERT button-clicked alone != submission-success
ASSERT unknown result -> RECOVERING, never repeat submit
```
