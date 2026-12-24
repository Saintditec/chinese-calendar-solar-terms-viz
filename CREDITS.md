# 第三方素材与授权清单

本仓库的自有代码见 `LICENSE`（MIT）。以下是随包分发的第三方内容，逐条注明来源与状态。

## 库

| 文件 | 项目 | 许可 | 状态 |
|---|---|---|---|
| `assets/js/echarts.min.js` | ECharts 5.5.0 | Apache-2.0 | ✅ 文件头部自带 `echarts.min.js.LICENSE.txt` 声明 |
| `assets/js/echarts-wordcloud.min.js` | echarts-wordcloud 2.1.0（内含 wordcloud2.js） | ISC（上游包）／MIT（内含 wordcloud2.js） | ✅ 正文见同目录 `echarts-wordcloud.min.js.LICENSE.txt`，即文件头注释所指向的那份 |

## 字体

| 文件 | 来源 | 许可 | 状态 |
|---|---|---|---|
| `assets/fonts/*.woff2`（13 个 unicode-range 切片） | Noto Serif SC Bold，经 Google Fonts 分发；上游 [notofonts/noto-cjk](https://github.com/notofonts/noto-cjk)（Source Han Serif） | SIL Open Font License 1.1 | ✅ 正文见同目录 `OFL.txt`。SIL OFL 要求随字体副本分发授权声明，且不得单独售卖字体本身 |

## 图片

| 文件 | 说明 | 许可 |
|---|---|---|
| `assets/img/starmap.jpg` | 南宋苏州石刻天文图（公有领域古图的低清翻拍），用作首页底纹 | 公有领域 |
| `assets/img/farm.jpg` | **AI 生成**农耕授时示意图，仅作低透明度氛围层与里程碑配图，不承担数据表达 | 生成内容，随仓库 MIT |
| `assets/img/northsouth.jpg` | **AI 生成**南北差异示意图，同上 | 生成内容，随仓库 MIT |

已**主动移除**的两项：

- `assets/img/palace.jpg` —— 清代院画风格图，**出处尚未核实**，不公开分发。移除后科普页少一层背景图，CSS 渐变层仍在，不会出现破图。
- `assets/img/starmap.png` —— 1.7 MB，无任何页面引用。

## 音频

`assets/audio/bgm.mp3` **未随本仓库分发**：曲目授权情况未确认，公开分发风险不必要。
页面右下角的 ♪ 按钮在文件缺失时会静默失败，并把原因写进按钮 `title`（见 `index.html` 中对 `audio.play()` 的 `catch` 分支），不影响其余功能。如需背景音乐，自行放置同名文件到该路径即可。

## 两份上游授权正文的出处

- `assets/fonts/OFL.txt` —— 取自 [google/fonts](https://github.com/google/fonts) 仓库 `ofl/notoserifsc/OFL.txt`（Google Fonts 随该字族分发的原文，4,350 字节）。
- `assets/js/echarts-wordcloud.min.js.LICENSE.txt` —— 取自 [ecomfe/echarts-wordcloud](https://github.com/ecomfe/echarts-wordcloud) 仓库 `dist/echarts-wordcloud.min.js.LICENSE.txt`，与本仓库所带 `min.js` 头部注释指向的是同一份构建产物。
  注：echarts-wordcloud 仓库根目录**没有** `LICENSE` 文件，其包许可声明在 npm 的 `package.json` 里（`ISC`）；`dist` 下那份正文记录的是内含依赖 wordcloud2.js 的 MIT。

## 数据出处

历代历法回归年常数、编订者、行用年限：二十四史律（历）志——《汉书》《晋书》《宋书》《隋书》《新唐书》《金史》《元史》《明史》，参陈久金《中国历法科技史话》的统计。节气名称与次序：《淮南子·天文训》。现代回归年真值：365.24219 日（J2000 历元）。

其中 3 项（大业历、戊寅元历、宣明历）仍标"约"，未回原典复核；雷达评分、河流图方法强度、词云字号为本人定性赋值，性质见 `README.md` 的「数据与局限」。
