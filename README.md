# DSH-Tips · 便笺

贴在 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 里的便签墙：**平时只显示标题，点开看 Markdown 详情**；可新建、编辑、删除，六种背景色；可在主面板、better-sidebar 右侧栏与底栏中显示。

![DSH-Tips 界面示意图](design/界面示意图.png)

> 设计稿与可交互原型在 `design/`；界面示意为 v2（4 列小卡、底栏 `+` 菜单选择、better-sidebar 注册）。

## 功能

- **便笺墙**：4 列小卡（窄容器自动 2 列），只显示标题、颜色、时间；点击进入详情。
- **Markdown 详情**：标题、列表、任务清单、引用、代码块、加粗/斜体/行内代码、http(s) 链接；原始 HTML 会被转义，不执行。
- **新建 / 编辑 / 删除**：编辑页支持 Markdown 工具栏；删除前二次确认；删完显示空态。
- **六种背景色**：靛紫、暖黄、薄荷、樱粉、天蓝、石墨；详情页可快捷换色，编辑页有完整色板。
- **三处入口，同一份数据**：
  - 左上角导航「便笺」→ 全屏主面板；
  - better-sidebar 右侧栏 `+` →「便笺」，在侧边栏内显示（窄栏 2 列）；
  - better-sidebar 底栏 `+` →「便笺」，作为底栏标签显示（宽栏 4 列紧凑卡）。
- **持久化**：Host 写入 `$DSH_HOME/dsh-tips/notes.json`（原子写入、串行化），跨 DSH 重启保留。

## 安装

### 作为 DSH-Scher 子插件

默认已包含在 [DSH-Scher](https://github.com/abuluoshuai/DSH-scher) 中，安装 Scher 时默认开启。

### 单独安装

```bash
dsh plugin add abuluoshuai/DSH-Tips
```

或把本目录作为 profile 依赖/本地插件行加载；`cordis.patch.yml` 已包含 `dsh-tips` 行（`config.home` 可覆盖数据目录）。

## 使用

- 点击左上角「便笺」打开全屏便笺墙；右上角「新建便笺」。
- 点击卡片 → 详情；右上角色点直接换色、「编辑」「删除」；`Esc` 或「全部便笺」返回。
- 编辑页：标题、Markdown 工具栏、正文、背景色；`Ctrl/Cmd + Enter` 保存；顶部「删除便笺」。
- better-sidebar：右侧栏或底栏标签栏点 `+`，选择「便笺」；关闭标签后可从 `+` 再次打开。

## 本地预览

不启动 DSH 也可以看界面与交互：

```bash
# 用浏览器直接打开 preview.html（使用 localStorage 的示例便笺）
# 或起一个静态服务器
python -m http.server 8080
# http://127.0.0.1:8080/preview.html
# 窄侧栏：preview.html?variant=tab
# 宽底栏：preview.html?variant=tab&width=wide
```

`design/` 目录保留了界面示意图、可交互原型与单页 PNG。

## 开发与测试

```bash
npm test
```

覆盖：Host 存储（校验、排序、并发、持久化、损坏文件）、HTTP API（CRUD、状态码、跨站拒绝、围栏）、Markdown 安全与时间格式、Client 模块挂载/注册接缝。

## 结构

```
lib/index.js     Host 插件入口
lib/store.js     笔记模型 + JSON 原子持久化
lib/routes.js    /api/dsh-tips HTTP API + 同源/回环守卫
client.js        Client 单文件：store / HTTP / Markdown / UI / DSH 挂载与注册
preview.html     本地预览
design/          已确认的界面示意图与原型
docs/DESIGN.md   设计与实现规格
tests/           Node 内置测试
```

## 许可

MIT
