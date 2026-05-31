# CPH 集成

## 功能概述

CPH（Competitive Programming Helper）是一个 VS Code 扩展，用于在本地测试竞赛题目。vscode-luogu 可以将题目数据发送给 CPH，自动创建本地测试文件。

## 使用方法

### 前提条件

1. 安装 CPH 扩展
2. CPH 必须正在运行（监听本地端口）

### 方式一：题目页面按钮

在题目查看器中，如果检测到 CPH 运行，会显示「传送至 CPH」按钮。点击即可发送。

### 方式二：快捷键

在题目查看器打开的状态下，按 `Ctrl+Alt+G H`。

### 方式三：命令面板

执行 `Luogu: 在 CPH 中打开当前题目`。

## 文件命名

通过 `luogu.cphStyle` 设置控制 CPH 创建文件时的命名方式：

| 选项 | 文件名示例 |
|---|---|
| ProblemID | `Luogu - P1001` |
| ProblemName | `Luogu - A+B Problem` |
| ProblemIDwithProblemName | `Luogu - P1001 - A+B Problem` |

## 端口配置

默认端口 `27121`（与 CPH 默认一致）。如果 CPH 使用其他端口，修改 `luogu.cphPort` 设置。

## 反向集成：从 CPH 配置识别题目

启用 `luogu.guessProblemID` 后，提交代码时扩展会检查源文件旁的 `.cph/` 目录，读取 `.prob` 配置文件来识别对应的洛谷题目。

### 配置文件格式

CPH 在 `源文件目录/.cph/` 下创建 `.源文件名_md5hash.prob` 文件，其中包含题目 URL。扩展会解析这个 URL 来获取题目编号和比赛编号。

## 发送给 CPH 的数据

发送的数据格式符合 Competitive Companion 协议：

```json
{
  "name": "题目名称",
  "url": "https://www.luogu.com.cn/problem/P1001",
  "memoryLimit": 256,
  "timeLimit": 1000,
  "tests": [
    { "input": "样例输入", "output": "样例输出" }
  ],
  "group": "Luogu",
  "testType": "single",
  "input": { "type": "stdin" },
  "output": { "type": "stdout" },
  "languages": { "java": { "mainClass": "Main" } },
  "batch": { "id": "..." }
}
```

## 相关设置

| 设置 | 默认值 | 说明 |
|---|---|---|
| `luogu.cphStyle` | `"ProblemID"` | 文件命名方式 |
| `luogu.cphPort` | `27121` | CPH 通信端口 (1-65535) |
| `luogu.guessProblemID` | `false` | 从 CPH 配置猜测题目编号 |
