# chaoxing-phone

用于 dshgo 的学习通 Android 手机流程技能，目标包名为 `com.chaoxing.mobile`。

## 功能

- **默认只读检查**：快速读取课程、作业和考试状态与截止时间
- **双布局作答适配**：同时支持整卷上下滚动与单题分页（含答题卡核对及末题防误触提交保护）
- **高效与稳定执行**：一屏两用减少重复读屏、已答题目自动跳过、自动断点续答
- **图片与疑难处理**：图片/公式题优先尝试截图识别；疑难题集中后置交付，避免中途频繁中断
- **防漂移与核验**：使用 `pageHash`（或轻量页面指纹降级）防止旧控件、旧题号映射被复用；支持多代理独立核验与单代理降级
- **最终三项核查与提交闸门**：按题号检查漏答、错位与答案保存状态，提交/交卷前强制通过 `handoff` 保留人工确认闸门

## 运行环境

由 dshgo 注入以下手机工具：

- `mcp__phone__open`
- `mcp__phone__screen`
- `mcp__phone__tap`
- `mcp__phone__scroll`
- `mcp__phone__collect`
- `mcp__phone__type`
- `mcp__phone__handoff`

工具缺失时，技能按 `SKILL.md` 的能力降级规则运行，不猜坐标、不复用旧快照。

## 安装

将 `chaoxing-phone/` 目录放入 dshgo 的 skills 目录，或使用发布包导入。安装后重启 dshgo，使技能索引重新加载。

## 设计约束

默认路径是只读检查。图片/公式无法识别、题干截断、代理冲突、页面指纹漂移和题号变化都会记入疑难复核或进入恢复状态。最终提交不会由技能自动确认。

## 文件

- `SKILL.md`：主流程、双布局作答、断点续答与状态机
- `references/phone-contracts.md`：快照、断点状态、代理结果、共识与动作合同
- `references/failure-matrix.md`：故障注入与恢复矩阵

## 版本

当前版本：`0.4.0`。详见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

MIT，详见 [LICENSE](LICENSE)。
