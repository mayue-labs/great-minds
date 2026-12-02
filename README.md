# Reading App · Great Minds

人物文章阅读网页，支持中英文切换、人物列表和文章阅读。

GitHub Pages：[在线阅读](https://mayue-labs.github.io/great-minds/)

> 已启用 GitHub Pages，从 `main` 分支根目录自动发布。2026-12-02 已验证首页与头像返回 HTTP 200，并实测文章阅读、中英文切换和返回操作。

## 项目概况

原生 HTML、CSS 和 JavaScript，无需构建，无外部运行依赖；桌面端固定 900px 内容宽度，viewport 为 1024。保留提供的原稿布局与原有文章，新增巴菲特与芒格各五封信件的详细中文主题解读、英文导读及官方全文链接。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| index.html | 网页入口、样式、人物和文章数据、交互逻辑 |
| assets/warren-buffett.jpg | 用户提供的巴菲特头像，1200 × 1600 JPEG |
| assets/charlie-munger.jpg | 芒格头像 A，1200 × 1200 JPEG，Nick Webb / CC BY 2.0 |
| CHANGELOG.md | 改动记录 |

## 使用方式

用浏览器打开 index.html，或将仓库作为静态网站托管。点击人物查看文章，再点击文章阅读；右下角按钮切换中英文，箭头返回。

## 当前关键参数

| 项目 | 当前值 |
| --- | --- |
| 页面标题 | Reading App |
| 默认语言 | 中文 |
| 页面背景 | #f7f9fa |
| 人物头像 | 120 × 120px，圆形，object-fit: cover |
| 巴菲特生卒显示 | 1930.08 - 2026.12.01 |
| 人物及文章 | 巴菲特 6 篇（原有节选 1 篇、中文主题解读 5 篇）、芒格 6 篇（原有文章 1 篇、中文主题解读 5 篇） |

## 页面与维护

- 三个视图：`view-home`、`view-list`、`view-article`。
- 人物和文章在 `db` 数组维护；`currentLang` 控制语言，`switchView` 控制页面切换。
- `renderHome`、`renderList`、`renderArticle` 负责显示；`goToPerson`、`goToArticle` 负责导航。
- 新增文章需同时维护中英文内容、唯一 ID 和来源；改动后更新本说明及 CHANGELOG，并检查导航和语言切换。
- 头像以独立文件跟踪，保持相对路径可用；本仓库不含内嵌 Base64 大图。
- 芒格原有《人类误判心理学》占位节选完整保留；新增 1997、2000、2003、2008、2009 年 Wesco 致股东信独立中文主题解读、原有英文导读及官方全文链接，按年报所属年份命名。
- 已收录 1987、1996、2013、2023 年致股东信及 2025-11-10 致股东信的详细中文主题解读和原有英文导读，每条提供官方英文全文链接。
- 2025 年信件条目与原有《最后的几点感想》独立展示，不合并。
- 导读不冒充全文或完整译文；1987、1996、2013、2023 均按年报所属年份命名。

## 资料来源与版本

- 页面来源：用户提供的 deepseek_html_20261202_bb3301.html。
- 头像来源：用户提供的 dc1698370f3bb204ce56126bb3a7e66b.jpg。
- 去世日期：[伯克希尔 2026-12-01 官方公告](https://www.berkshirehathaway.com/news/dec0126.pdf)，采用美国当地日期。
- 原有《最后的几点感想》为 [2025-11-10 致股东信](https://www.berkshirehathaway.com/news/nov1025.pdf) 中 A Few Final Thoughts 的节选，中译文沿用原稿。
- 2026-12-02：首次同步网页，更新巴菲特头像与去世日期。

- 2026-12-02：经用户确认，新增全部五封候选信件的独立导读，保留原有节选。

- 2026-12-02：加入芒格头像 A 和五封 Wesco 信件导读，保留所有原有文章。

## 芒格头像来源与许可

[Charlie Munger 2 (cropped).jpg](https://commons.wikimedia.org/wiki/File:Charlie_Munger_2_(cropped).jpg)，摄影 Nick Webb，2010-05-05，通过 Wikimedia Commons 获取，采用 [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) 许可。使用的是来源页面已裁切版本，本仓库保留图片文件原样，并通过 CSS 显示为圆形。首页提供署名、来源、许可与裁切说明。

- 2026-12-02：十封信扩写为站内详细中文主题解读，默认中文显示。每篇包含信件切入点、编辑分析、明确标注的虚构例子和阅读问题；保留英文导读、两个原有文章及全部官方链接。中文解读不逐段翻译或复刻信件全文。
