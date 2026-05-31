# 快捷键参考

所有快捷键使用 `Ctrl+Alt+G` 作为前缀和弦键。先按 `Ctrl+Alt+G`，松开后再按第二个键。

## 完整列表

| 快捷键 | 命令 | 说明 |
|---|---|---|
| `Ctrl+Alt+G L` | 登录洛谷账号 | 打开登录界面 |
| `Ctrl+Alt+G P` | 查看题目 | 输入题目编号查看 |
| `Ctrl+Alt+G S` | 提交代码 | 提交当前文件 |
| `Ctrl+Alt+G F` | 打卡 | 每日签到 |
| `Ctrl+Alt+G B` | 犇犇 | 查看社交动态 |
| `Ctrl+Alt+G U` | 账户信息 | 显示用户名 |
| `Ctrl+Alt+G A` | 关于 | 显示扩展信息 |
| `Ctrl+Alt+G C` | 查看比赛 | 输入比赛编号查看 |
| `Ctrl+Alt+G R` | 随机跳题 | 按条件随机选题 |
| `Ctrl+Alt+G T` | 题单广场 | 浏览题单列表 |
| `Ctrl+Alt+G H` | 传送至 CPH | 发送题目到 CPH（仅题目页面） |

## 上下文限定

| 快捷键 | 条件 | 说明 |
|---|---|---|
| `Ctrl+Alt+G H` | `activeWebviewPanelId == 'problem'` | 仅在题目 Webview 打开时可用 |

## 自定义快捷键

可以在 VS Code 中自定义快捷键：

1. 按 `Ctrl+K Ctrl+S` 打开快捷键设置
2. 搜索 `luogu` 查找所有洛谷相关命令
3. 点击铅笔图标修改快捷键

或直接编辑 `keybindings.json`：

```json
{
  "key": "ctrl+alt+g p",
  "command": "luogu.searchProblem",
  "when": "editorTextFocus"
}
```

## 其他常用操作

虽然没有默认快捷键，但以下操作也很常用，可通过命令面板 (`Ctrl+Shift+P`) 访问：

| 命令 | 说明 |
|---|---|
| `Luogu: 查看题解` | 查看题解 |
| `Luogu: 查看最近一次评测` | 查看最后一次提交结果 |
| `Luogu: 查看题单详情` | 输入题单编号查看详情 |
| `Luogu: 刷新浏览记录` | 刷新所有浏览记录标题 |
| `Luogu: 清空浏览记录` | 清空所有浏览记录 |
| `Luogu: 浏览记录` | 查看评测记录 |
| `Luogu: 在 CPH 中打开当前题目` | 发送到 CPH |
