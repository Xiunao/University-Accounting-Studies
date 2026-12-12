# 中财笔记 · 单文件阅读器

![License](https://img.shields.io/badge/License-MIT-green)
![Build](https://img.shields.io/badge/build-single%20file-brightgreen)
![Dependencies](https://img.shields.io/badge/dependencies-0-blue)

把一份 1.7 万字的中财会计笔记 Word 文档转成可在手机与桌面浏览器翻页阅读的电子书。单个 HTML 文件，无构建、无依赖、无网络请求。

---

## 特性

- **单文件交付**：`index.html`，约 230 KB，CSS 与 JS 全部内联
- **离线可用**：不引用 CDN、字体服务或第三方脚本
- **一面一个知识点**：55 面正文，长知识点保留在同一面内滚动
- **例题折叠**：11 个例题挂在所属知识点下，按需展开，不进入翻页序列
- **四级目录**：章 → 节 → 知识点 → 例题
- **全文搜索**：命中片段高亮，结果可直达对应页面
- **科目双链**：37 个术语自动互链，页尾提供关联与反向链接
- **知识地图**：SVG 树状图，支持折叠、缩放、拖拽与跳转
- **阅读状态**：字号三档、阅读位置本地记忆
- **纸感排版**：米黄底色、低透明度纸纹、中文衬线正文

---

## 快速开始

在线访问：<https://xiunao.github.io/University-Accounting-Studies/>

```bash
git clone https://github.com/<user>/<repo>.git
cd <repo>
```

用浏览器打开 `index.html`。无需安装，无需启动本地服务。

---

## 使用说明

### 翻页

- 点击屏幕左侧 22% 区域或右侧 22% 区域
- 左右滑动
- 底部 `‹` `›` 按钮
- 键盘 `←` `→`、`PageUp` `PageDown`、`Space`

### 面板

- 左上「目录」：目录、知识地图、双链说明、字号
- 右上「搜索」：顶部下拉搜索面板，点左上「返回」或遮罩关闭
- `Esc`：关闭所有面板与覆盖层

### 跳转与返回

从搜索、目录、双链或例题跳转后，顶栏显示返回入口，文案为来源页面名称。点击回到原页面并恢复滚动位置，最多保留 8 层。

---

## 内容结构

全书 67 个节点：55 面正文、11 个例题、1 个分部页。

- 现金
- 存货
- 交易性金融资产
- 应收账款
- 金融资产减值（建议放弃）
- 固定资产
- 负债
- 收入和利润

---

## 项目结构

```
.
├── index.html   # 阅读器，单文件
└── README.md
```

---

## 实现要点

- 渲染：内嵌 JSON 数据直接生成 DOM，无框架
- 分页：解析 docx 的段落、表格与缩进，按知识点边界划分
- 纸感：多层低透明度 `radial-gradient` 噪点叠加柔光遮罩
- 外壳：`position: fixed` + `100dvh`，`overscroll-behavior: contain` 阻断滚动链
- 缩放：viewport 限制配合 `touch-action: pan-y`，禁用双指与双击缩放
- 长短页：比较 `scrollHeight` 与 `clientHeight`，短页加 `.fit` 取消滚动
- 双链：术语词典加目标页打分（章名 > 标题 > 分录出现 > 频次），反向索引生成回链
- 地图：运行时 SVG 布局，贝塞尔曲线连线
- 状态：`localStorage` 保存阅读位置与字号

---

## 数据格式

书籍数据以 JSON 内嵌在 `<script type="application/json">` 中。

节点字段：

- `ch`：章名
- `sec`：节名
- `title`：页标题
- `kind`：类型，取值 `page`、`example`、`divider`
- `html`：正文片段
- `text`：纯文本，用于搜索
- `num`：页码，例题与分部页为 `null`
- `attach`：例题所属页面 id
- `demos`：该页挂载的例题 id

正文类名：

- `.p`：段落
- `.p.entry.debit`：借方分录
- `.p.entry.credit`：贷方分录
- `.p.entry.cont`：分录续行
- `.p.sub`：知识点小标题
- `.p.h3`：小节标题
- `.p.note`：说明
- `.entries`：分录块容器

---

## 自定义

主题变量集中在 `:root`：

```css
:root{
  --paper:#f8f3e4;    /* 纸色 */
  --ink:#33302b;      /* 正文色 */
  --ink-3:#8c8273;    /* 次要文字 */
  --accent:#8b6a34;   /* 强调色 */
  --fs:17px;          /* 正文字号 */
  --lh:1.95;          /* 行高 */
}
```

纸纹强度在 `.paper-tex` 的各层 `radial-gradient` 中调整。术语表与页面内容均在文件内的 JSON 数据段中修改。

---

## 兼容性

- Chrome / Edge 90+
- Safari 15.4+（iOS 与 macOS）
- Firefox 94+
- 不支持 `dvh` 的浏览器回退为 `100vh`

---

## 已知限制

- 分页按当前文档结构划分，替换文档需重新解析
- 双链为词典自动匹配，未做人工标注
- 不支持批注、划线、笔记导出
- 未提供构建脚本，内容更新需手动编辑内嵌 JSON

---

## 贡献

提交 issue 或 pull request 即可。修改正文前请确认内容来源与授权。

---

## 许可

代码部分采用 MIT License。

笔记正文版权归原作者所有，公开或分发前请确认内容可对外发布。
