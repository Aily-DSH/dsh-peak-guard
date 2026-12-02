# 更新记录

## 0.3.3

- 修复 `tick()` 误传 `current.phase` 字符串给 `runTransition` 导致自动预警、自动停启与宽限计时器全部失效的问题
- 为 `/state`、`/action`、`/config` 路由补充环回/CSRF 护栏、`Content-Type: application/json` 校验及 `readBody` 流分块与 400/413 错误处理
- 修复设置页节假日覆盖 `days` 无法删除条目、数值配置空值被转为 `0`、长假期间 4 天扫描上限过短的问题
- 修复英文界面下因误判 `ctx.locale.t` 导致导航标题无法本地化的问题

## 0.3.2

- 新增 `~/.dsh/dsh-peak-guard/state.json` 阶段快照（每次 tick 与启动时写入）：`phase`、`nextChangeAt`、`nextPeakStartAt`、`nextOffpeakStartAt`、`workday`、`lastAction`
- 目的是让其它插件读到同一个月历判断，而不必各自重算：`dsh-approval-inbox` 用它把待批的批准压到谷时边界再投递，从而在峰时几乎不产生算力花费
- 快照只是投影，不是真相：写入失败会被吞掉，本插件的行为完全不依赖它；超过 5 分钟未更新的快照会被消费方视为不存在
- 本改动对既有功能无行为影响，可安全回滚（删除 `publishState` 调用即可）

## 0.3.1

- 修复 Super Agent 项目会话被误判为 Harness 内部会话而隐藏：位于 `~/.dsh/state/superagent-<name>/repos/<repo>` 的克隆目录现在按项目显示，并在工作区行加「Super Agent」标签
- 内部会话判定收窄：只隐藏 `orchestrator-*` 会话、Super Agent 状态目录自身以及未注册的 `.dsh` 路径
- 会话列表提示语补充 Super Agent 说明


## 0.3.0

- 设置页布局重排：总开关与时间改为并排卡片；提示语、节假日覆盖收进可折叠的「高级设置 · 提示语与节假日覆盖」
- 新增排序模式：工作区顺序（跟随侧边栏）、最近运行、会话数量、会话名称；选择记在 `localStorage`
- 会话排序按最后活动时间：宿主读取投影缓存的文件时间与 `lastPromptAt`，实时会话取当前时间
- 选择文案修正：未选只显示会话数，全选显示「N 个会话已全选」，部分选中才显示「已选 P / N 个会话」；工作区行同理，仅在部分选中时显示已选数
- 新增「展开全部 / 折叠全部」
- 会话元信息显示相对时间（刚刚 / x 分钟前 / x 小时前），会话 id 去掉 `session-` 前缀
- 工作区行显示项目名 + 完整路径，便于区分同名项目

## 0.2.2

- 隐藏 Harness 内部会话（`orchestrator-*` 与 `.dsh/state/` 下的会话）
- 插件状态目录按 `DSH_HOME` 隔离

## 0.2.1

- 批量勾选拆成停止、恢复各自独立的开与关

## 0.2.0

- 峰谷价自动停启面板：高峰预告、到点停止、低谷恢复、节假日与调休覆盖
