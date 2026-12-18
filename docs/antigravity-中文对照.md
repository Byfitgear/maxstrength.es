# Antigravity IDE 中英对照

记录 Antigravity IDE 里**没有被汉化**的部分，方便对照使用。

## 为什么只有部分中文

- IDE 主体基于 VS Code，安装微软「Chinese (Simplified) Language Pack」后可显示中文
- 中文由启动参数 `--locale=zh-cn` 决定（`%APPDATA%\Antigravity IDE\argv.json` 里的 `locale` 对该版本不生效）
- Antigravity 自研界面（设置页、Agent 面板、对话区）由 Google 单独实现，未提供中文资源，任何语言包都无法翻译

## 设置页（Antigravity Settings）

顶部标签：`Antigravity Settings` = Antigravity 设置

### 左侧导航

| 英文 | 中文 | 说明 |
|---|---|---|
| PREFERENCES | 偏好 | 分组标题 |
| General | 通用 | 基础选项 |
| Appearance | 外观 | 主题、布局 |
| Notifications | 通知 | 完成/失败提醒 |
| AGENT | 智能体 | 分组标题 |
| Models & Usage | 模型与用量 | 选模型、看配额消耗 |
| Permissions | 权限 | 命令执行、文件访问是否需要确认 |
| Browser | 浏览器 | 智能体能否自己打开网页操作 |
| PROJECTS | 项目 | 分组标题 |
| （项目名，如「网站」） | — | 各工作区独立设置 |
| NOT IN PROJECT | 不属于项目 | 全局设置 |
| Conversations | 对话 | 项目外会话的规则、技能、插件 |
| Give Feedback | 提交反馈 | 向 Google 反馈 |

### Conversations / 对话 页内容

| 英文 | 中文 | 说明 |
|---|---|---|
| Settings for conversations outside of projects | 项目外对话的设置 | 页面说明 |
| Plugins | 插件 | MCP 与插件管理 |
| Rules | 规则 | 全局规则文件，如 `~/.gemini/AGENTS.md` |
| Other Customizations | 其他自定义项 | 规则 + 技能合计 |
| 265 / 20,000 tokens (1.3%) | 规则占用 265 / 上下文预算 20,000 令牌 | 超出会被降级为指针 |
| Show 1 breakdown | 展开明细 | 看每一项占多少 |
| Skills (41) | 技能（41 个） | 内置技能清单，`Global` = 全局可用 |
| Give Feedback | 提交反馈 | 左下角 |

## 常用操作对照

| 英文 | 中文 |
|---|---|
| Command Palette / Quick Open | 命令面板 / 快速打开 |
| Toggle Sidebar (Ctrl+B) | 切换主侧栏 |
| Toggle Panel (Ctrl+J) | 切换面板 |
| Toggle Terminal | 切换终端 |
| New Conversation | 新建对话 |
| Search Conversations | 搜索对话 |
| Configure Display Language | 配置显示语言 |
| Extensions | 扩展 |

## 语言设置备忘

- 中文启动：给快捷方式加参数 `--locale=zh-cn`，或双击安装目录下 `启动-中文界面.cmd`
- 恢复英文：去掉该参数即可
- 语言包扩展 ID：`MS-CEINTL.vscode-language-pack-zh-hans`