# regex-tester — 项目约定（给 AI 协作时参考）

纯前端、单文件的正则表达式测试工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../json-viewer`、`../xml-viewer` 保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器（Vite/Webpack 等）、框架（React/Vue 等）、npm 依赖或构建步骤。新增能力用原生 JS 实现。
- **纯前端、无后端**：所有解析与渲染在浏览器本地完成，不上传任何数据。
- 主题用根元素 `html.dark` 类切换，配色全部走 `:root` / `html.dark` 里的 CSS 变量。新增颜色请复用已有变量，不要硬编码。
- **禁止 `innerHTML` 注入用户文本**：渲染匹配高亮、匹配列表、替换结果等包含用户输入的区域，必须使用 `createElement` + `textContent`，防止 XSS。

## 文件结构

- `index.html` — 全部代码（结构 + 样式 + 脚本）。
- `favicon.svg` — 蓝紫渐变圆角方块 + 白色 `.*` logo。
- `.github/workflows/deploy.yml` — GitHub Pages 部署：仓库根即站点根，push 到 `main` 自动部署。
- `README.md` — 面向用户的功能说明与在线访问地址。

## 解析与渲染约定

- 正则输入拆分为「模式输入框」+「flags 复选框组」（g/i/m/s/u/y）。`g` 默认开启，但复选框可取消勾选。
- 非法正则在输入框下方红字实时提示错误信息。
- 匹配使用 `RegExp.prototype.exec` 循环收集，捕获结果包含编号分组与命名分组。
- 大文本（>100KB）截断到前 100KB 后再匹配，并在界面提示。
- 替换模板展开支持 `$1` `$<name>` `$&` `$`` `$'` `$$`，不依赖 `String.prototype.replace` 的内置展开。

## UI 约定

- **按钮文案保持极简**：每个按钮都带 SVG 图标，图标已承担表意，文字尽量短（如「示例」「复制正则」「清空」）。改按钮时沿用这个风格，不要写长句子。
- 工具栏按钮（示例 / 复制正则 / 清空 / 语法速查）+ 右侧统计 `N 个匹配 · M 个分组`。
- 「语法速查」打开弹窗式速查表（字符类、量词、分组、断言等分区），`Esc` 或点击遮罩关闭，无障碍属性 `aria-expanded` / `aria-hidden` 随开合更新。
- 页头右侧两个图标按钮：GitHub 源码链接（仓库 `https://github.com/wangruofeng/regex-tester`，新标签页打开）、深浅色主题切换。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/regex-tester/
