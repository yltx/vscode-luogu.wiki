# CPH 集成

## 功能概述

CPH（Competitive Programming Helper）是一个 VS Code 扩展，用于在本地测试竞赛题目。vscode-luogu 可以将题目数据发送给 CPH，自动创建本地测试文件。

## 使用方法

### 前提条件

1. 安装 CPH 扩展
2. CPH 必须正在运行（监听本地端口）

### 方式一：题目页面按钮

在题目查看器中，如果检测到 CPH 运行，会显示「传送至 CPH」按钮。扩展会尝试连接 `127.0.0.1` 和 `localhost`，点击后将题目与样例发送到 CPH。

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

## 常见问题

### 页面没有显示「传送至 CPH」

1. 确认已安装并启动 Competitive Programming Helper
2. 在 CPH 中确认 Companion/监听服务已经启动
3. 检查 `luogu.cphPort` 是否与 CPH 监听端口一致，默认是 `27121`
4. 重开题目页面，让扩展重新探测服务

### 点击后没有创建文件

- 扩展会在连接超时、连接被拒绝、HTTP 状态异常或返回内容无效时显示明确错误
- 检查防火墙或安全软件是否阻止 VS Code 访问本机端口
- 若 CPH 使用了非默认端口，请同时修改 VS Code 设置
- 确认没有其他程序占用该端口

### 只能通过 localhost 或 127.0.0.1 访问

扩展会依次尝试两个本机地址，因此两种绑定方式都受支持。若两者都失败，通常是 CPH 服务未启动或端口配置不一致。
