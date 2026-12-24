# 历代历法中的二十四节气演变

> 本科《数据可视化技术》课程设计 · 纯静态离线可视化大屏
> An offline static data-visualization dashboard on how the 24 solar terms were computed more and more accurately across 11 Chinese calendars (104 BC – 1281 AD).

**在线演示**：<https://saintditec.github.io/chinese-calendar-solar-terms-viz/>

把公元前 104 年《太初历》到 1281 年《授时历》之间 11 部历法（另附 1582 年格里高利历作对照）放在同一根时间轴上，回答一个问题：**二十四节气是怎么被古人一步步算准的。**

![总览](docs/preview/01_overview.png)

## 四页结构

| 页面 | 回答的问题 | 主要可视化 |
|---|---|---|
| `index.html` 历法总览 | 一屏看懂 1700 年 | 手写 Canvas 2D 历法时钟 · bar 改历排行 · wordCloud 词云 · themeRiver 河流图 |
| `evolution.html` 演变科普 | 节气凭什么准 | 黄道散点 · 定气间隔柱图 · 圭表影长面积折线 |
| `accuracy.html` 精度演化 | 历代把回归年取到多准 | 回归年常数逼近折线（含现代真值基准线与同值区间标注）· 雷达画像 · 里程碑轮播 |
| `network.html` 传承网络 | 谁继承了谁 | graph 力导向关系图 + lines/effect 流光层 · 时间切片 · 传承链 BFS |

核心结论：《授时历》取回归年 **365.2425 日**，与 1582 年格里高利历同值而早三百余年。

## 运行

无构建、无依赖安装、无后端：

```bash
git clone <本仓库>
cd chinese-calendar-solar-terms-viz
# 直接双击 index.html，或
python -m http.server 8000   # 然后打开 http://localhost:8000
```

页面按 1920×1080 固定视口设计（展厅大屏场景），`overflow:hidden` 不滚动；小窗口下会挤压，属预期。

## 技术要点

- **历法时钟不是 ECharts**：Canvas 2D 极坐标自绘。外环是朝代带与 11 部历法菱形，内环是 24 节气黄道点，中心线框地球用正交投影并按黄赤交角 23.4° 倾斜，地轴按圭表"表杆"处理。支持拖拽自转、岁差推进与"回放 1749 年"同轴加速。
- **`file://` 协议下 `fetch` 受 CORS 限制**，因此全部数据内联进 `assets/js/data.js`，换来真正的离线双击可运行。
- **力导向图上叠流光层**：`lines/effect` 必须在 `layoutend` 之后取像素坐标注入，并每 1.2 s 同步一次，否则粒子会脱离节点。
- **ECharts 会把 `markLine` 的 `yAxis` 值按轴刻度精度取整**（365.24219 → 365.242），导致真值基准线错位甚至不画；改用以真值为数据点的独立折线系列绘制，落点经像素级复核。
- **themeRiver 的边界是直连折线**，原始数据每条流只有 3–8 个不规则采样点时会呈台阶状；重采样到统一年份网格（每 25 年与每部历法颁行年各设节点，86 个 x 点 / 430 条数据）并用 smoothstep 插值补齐首尾后才平滑。
- 录屏与截图用深链复现同一状态：`?shot=1`（跳过开屏擦除动画）、`accuracy.html?ms=1..4`（里程碑轮播定位）、`network.html?to=年份`、`?chain=1`。

## 数据与局限（请先读这一节）

- 史料来源：二十四史律（历）志——《汉书》《晋书》《宋书》《隋书》《新唐书》《金史》《元史》《明史》；节气次序依《淮南子·天文训》；回归年常数与现代真值 365.24219 日（J2000 历元）比较。
- **大业历、戊寅元历、宣明历 3 项回归年取值标"约"**（图上作空心点），尚未回原典逐条复核。
- **三处数值是本人定性赋值，不是实测统计量**：河流图的方法"推广强度"（0.5–10 序数）、雷达图 5 维评分（文献定性打分，依据见 `accuracy.html` 附表说明）、词云字号（历法/人物取网络度数，节气/史志/概念为固定档）。
- 24 节气定气间隔由本组按低精度太阳视黄经公式（Meeus《Astronomical Algorithms》第 25 章）推算一年交节时刻而得，与《中国天文年历》公布时刻相差约 6–11 分钟，**仅作量级演示，不作历法换算使用**。
- 朝代改历次数为史志记载计数，口径为"诸史志收录"，不同史书互有详略。

## 非目标

这不是天文计算软件，不提供历法/干支换算 API，也不主张史学定论。它是一次"把正史历志当作数据集"的可视化练习：同一份史料，排行、河流、网络、时钟各回答一个不同的问题。

## 目录结构

```
index.html          主页面（历法时钟 + 排行 / 节气简介 / 河流图 / 词云）
evolution.html      演变科普（三章自动轮播 + 行走式进度条）
accuracy.html       精度演化（回归年逼近 + 雷达 + 里程碑轮播）
network.html        传承网络（力导向 + 流光 + 时间切片）
assets/js/data.js   全部数据集（内联，避免 file:// 跨域）
assets/js/          echarts.min.js / echarts-wordcloud.min.js（本地化）
assets/fonts/       Noto Serif SC 切片（woff2）
assets/img/         底纹与示意图
docs/preview/       四页截图
CREDITS.md          第三方素材与授权清单
```

## 许可与素材

本仓库自有代码采用 **MIT License**（见 `LICENSE`）；第三方库、字体、图片与音乐的授权逐条列在 **[`CREDITS.md`](CREDITS.md)**，字体切片随包带有 SIL OFL 1.1 正文（`assets/fonts/OFL.txt`），词云插件随包带有其头部注释所指的授权正文（`assets/js/echarts-wordcloud.min.js.LICENSE.txt`）。背景音乐因授权未确认**未随本仓库分发**。

## 开发方式

AI 辅助编码。本人负责选题与信息架构、八志史料考订与数据集构建、页面视觉与交互设计，以及逐段验证与调试；仓库内每一段代码都能解释其作用与踩过的坑。
