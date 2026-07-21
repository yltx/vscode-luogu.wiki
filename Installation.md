# 安装与入门

## 安装

### 方式一：VS Code 扩展市场

1. 打开 VS Code
2. 按 `Ctrl+Shift+X` 打开扩展面板
3. 搜索 `vscode-luogu`
4. 点击 **Install**

### 方式二：命令行

```bash
code --install-extension yltx.vscode-luogu
```

### 方式三：手动安装 .vsix

从 [GitHub Releases](https://github.com/yltx/vscode-luogu/releases) 下载 `.vsix` 文件，然后：

```bash
code --install-extension vscode-luogu.vsix
```

## 系统要求

- VS Code 1.25.0 或更高版本
- 网络连接（访问 luogu.com.cn）

建议使用扩展市场或 GitHub Releases 中的最新版本。洛谷接口发生变化时，旧版本可能出现登录、比赛、题单或专栏功能异常。

## 首次使用

安装完成后：

1. VS Code 侧边栏会出现 **洛谷** 图标（活动栏）
2. 点击图标，展开侧边栏
3. 在「未登录」视图中点击 **登录** 链接
4. 或按 `Ctrl+Alt+G L` 直接登录

详细登录方式请参阅 [登录账号](Login)。

## 界面概览

### 活动栏

扩展在 VS Code 左侧活动栏添加一个洛谷图标，点击后展开侧边栏，包含以下视图：

| 视图 | 条件 | 说明 |
|---|---|---|
| 未登录 | 未登录时显示 | 提示登录 |
| 最近浏览 | 已登录时显示 | 最近查看的题目、比赛、题单 |
| 我的专栏 | 已登录时显示 | 文章管理 |

### 命令面板

按 `Ctrl+Shift+P` 输入 `Luogu` 可查看所有可用命令。

### 快捷键

所有快捷键以 `Ctrl+Alt+G` 为前缀，详见 [快捷键参考](Keyboard-Shortcuts)。
