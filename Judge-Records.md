# 评测记录

## 查看评测记录

提交代码后，扩展会自动打开评测记录面板。也可以通过以下方式查看：

- **最近一次评测：** 命令面板执行 `Luogu: 查看最近一次评测`
- **指定记录：** 在洛谷网页上查看记录时复制 URL 中的记录 ID

## 实时更新

当评测状态为「等待中」或「评测中」时，扩展会通过 WebSocket 连接洛谷服务器，实时推送状态更新，无需手动刷新。

- 等待中 → 评测中 → 最终结果，每一步都会实时显示
- WebSocket 连接断开时会显示错误提示和重试按钮

## 评测状态

| 状态 | 缩写 | 颜色 | 说明 |
|---|---|---|---|
| Waiting | Waiting | 🔵 蓝色 | 等待评测 |
| Judging | Judging | 🔵 浅蓝 | 正在评测 |
| Accepted | AC | 🟢 绿色 | 通过 |
| Wrong Answer | WA | 🟠 橙色 | 答案错误 |
| Time Limit Exceeded | TLE | 🔵 深蓝 | 超时 |
| Memory Limit Exceeded | MLE | 🔵 深蓝 | 超内存 |
| Runtime Error | RE | 🟣 紫色 | 运行时错误 |
| Compile Error | CE | 🟡 黄色 | 编译错误 |
| Output Limit Exceeded | OLE | 🔵 深蓝 | 输出超限 |
| Unknown Error | UKE | 🔵 深蓝 | 未知错误 |
| Unaccepted | Unaccepted | 🔴 红色 | 未通过 |
| Hack Success | Hack Success | 🟢 绿色 | Hack 成功 |
| Hack Failure | Hack Failure | 🔴 红色 | Hack 失败 |
| Hack Skipped | Hack Skipped | 🔵 深蓝 | Hack 跳过 |
| Unshown | Unshown | ⚫ 深灰 | 未显示 |

## 面板内容

### 记录信息

- **记录 ID** — R{id}，带洛谷链接
- **题目名称** — 可点击，在题目查看器中打开
- **状态** — 彩色文字显示
- **分数** — 彩色显示：< 30 红色，30-79 橙色，≥ 80 绿色
- **提交时间**
- **语言** — 语言名称 + O2 标记
- **代码长度** — 字节/KiB
- **运行时间**
- **内存占用**

### 操作按钮

- **在 vscode 中查看** — 在新编辑器中打开提交的源代码（自动设置语言高亮）
- **重试** — WebSocket 断开时显示，重新连接获取结果

### 子任务/测试点

每个测试点显示：

- 子任务编号
- 测试点编号
- 状态徽章（彩色）
- 运行时间
- 内存占用
- 描述
- 信号（如 SIGSEGV）
- 分数
- 退出码

### 编译信息

如果编译失败（CE），显示编译器输出的错误信息。

## 相关设置

| 设置 | 默认值 | 说明 |
|---|---|---|
| `luogu.showRecordPanel` | `true` | 提交后是否自动打开记录面板 |
