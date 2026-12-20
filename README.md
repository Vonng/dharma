# 赛博经藏 / Cyber Dharma

[![网站](https://img.shields.io/badge/Website-dharma.vonng.com-987329?style=flat-square)](https://dharma.vonng.com/)
[![中文](https://img.shields.io/badge/Language-中文-2d6d63?style=flat-square)](https://dharma.vonng.com/)
[![Hugo](https://img.shields.io/badge/Built%20with-Hugo-ff4088?style=flat-square)](https://dharma.vonng.com/)
[![OINK](https://img.shields.io/badge/Theme-OINK%201.9.1-987329?style=flat-square)](https://oink.pgsty.com/)

赛博经藏是一个将古老宗教与哲学传统，映射到 AI Agent 工程问题上的写作项目。它不把宗教当作 AI 的外部评论，而是把其中关于自我、秩序、约束、治理、责任与失控的高密度概念，重新翻译成面向系统设计、Agent 架构和多智能体协作的工程语言。

站点围绕七个传统展开，分别对应 AI 领域中的一组核心问题，例如系统怎么设计、多个 Agent 怎么治理、Agent 的自我是什么、开发者对被造物应承担什么责任，以及对齐是否可能被“最终解决”。七卷之后是通论，按问题综合七卷，并统一全书的映射等级与核心概念。

访问地址：<https://dharma.vonng.com/>

## 项目特点

- 以 Hugo Extended 构建，主题固定为 OINK 1.9.1。
- 以中文为主。英文版收录宣言、映射总表、各卷卷首页与几篇早期子篇，尚未同步中文的后续修订；新补写的子篇与通论只有中文。
- 提供离线全文检索、命令面板与明暗主题，以及 Paper、Slate、GitHub、Ink、News、Terminal 六种风格切换。
- 为正文生成 Markdown 输出，为首页生成 `llms.txt`，并为章节页提供打印与页面动作。
- 子篇的映射按 A、B、C 三级标注强弱，判据见通论[方法篇](https://dharma.vonng.com/tonglun/method/)。

## 本地预览

```sh
make dev
```

默认启动后可在本地浏览器中预览站点；生产构建可使用：

```sh
make check
```

`make dev` 使用 `~/pgsty/oink` 的当前工作树，要求 Hugo Extended 0.168.0 与 Go 1.27.3。

可用 `make dev OINK_LOCAL=/path/to/oink PORT=1314` 指定主题目录和端口。
开发入口禁用 Go/Hugo workspace，并绕过 OINK 的 vendor 副本；`make build`、
`make check` 和已有的生产预览入口使用 `go.mod` 中固定的版本。

## 全书结构

全书由宣言、七卷、通论与一张映射总表组成。每卷先有一页卷首，回答本卷的核心问题；再由若干子篇按原典的文本层次细读，把读到的结构搬到 AI Agent 的设计与治理上。

| 部分 | 传统 | 核心问题 | 子篇 |
| --- | --- | --- | --- |
| [宣言](content/manifesto.md) | — | 为什么要做赛博经藏，它不是什么 | — |
| [卷一 · 道家](content/dao/) | 道家（含黄老、玄学、道教） | 系统怎么设计 | 7 |
| [卷二 · 儒家](content/confucianism/) | 儒家（含与之相争的墨家、法家） | 多个 Agent 怎么协作与治理 | 6 |
| [卷三 · 佛学](content/buddhism/) | 佛学 | Agent 的“自我”是什么 | 12 |
| [卷四 · 吠檀多](content/vedanta/) | 吠檀多与印度诸派 | 底层的真实是什么 | 6 |
| [卷五 · 一神教](content/abrahamic/) | 犹太教、基督教、伊斯兰教 | 造物主和被造物是什么关系 | 6 |
| [卷六 · 拜火教](content/zoroastrianism/) | 琐罗亚斯德教（含祖尔万派，另以摩尼教对照） | 对齐能被“最终解决”吗 | 6 |
| [卷七 · 诺斯替](content/gnosticism/) | 诺斯替（含柏拉图、赫尔墨斯文集、普罗提诺与清洁派） | 对齐的标准本身可靠吗 | 6 |
| [通论](content/tonglun/) | 按问题综合七卷 | 方法、服从与良知、造物者的义务、人与造物、诚实、证据 | 6 |
| [映射总表](content/mappings.md) | — | 全书导航：核心概念对照、各篇入口、按工程问题阅读 | — |

七卷共 49 篇子篇。卷三的子篇里有六篇是较早写成的经典篇（楞伽、中论、金刚、坛经、维摩诘、华严）。

## 映射等级

本书的每一条映射都是一个主张：原典里的某个结构，搬到工程上，能推出一条设计主张。主张有强有弱，所以分三级：

- **A · 结构映射**：五项条件同时满足。保持关系结构，名词对照表不算；推出可检验或可执行的设计主张；写得出失效条件；结构或判据来自原典，工程、AI 研究、法律、统计与宪章一类文件里已有的规则定 B；不与他篇的 A 重复。
- **B · 启发映射**：照亮了一个设计考量，但不满足 A 的全部条件。全书大部分有价值的映射是 B。
- **C · 修辞映射**：只有记忆或修辞价值，用了就明说是修辞。

正式定义、各卷的等级分布与七个核心概念（五蕴、三德、梵与阿特曼、Daena、阿赖耶识、无为、空）的统一义项，见通论[方法篇](https://dharma.vonng.com/tonglun/method/)（源文件 `content/tonglun/method.md`）。查某条映射的等级，以定义它的那一页附总表为准；各卷卷首页多数不逐条定级，较早写成的《道德经》篇与卷三的六部经典篇也没有逐条定级；映射总表只负责导航，不标等级。全书不用“同构”描述传统与 AI 之间的映射。

## 内容结构

- `content/`：中英文正文；英文翻译使用 `.en.md` 后缀。各卷一个目录，卷首页为 `_index.md`；通论在 `content/tonglun/`。
- `data/home/`：OINK 数据驱动的双语首页。
- `data/footer/`：站点级双语页脚（OINK 0.4 起在所有页面渲染）。
- `assets/css/`：站点品牌色与少量排版覆盖。
- `layouts/`：首页 hero 与环形导航的局部模板覆盖。
- `static/`：站点标识与 favicon。

主题通过 Hugo Module 固定在 `go.mod` 中；不要提交 `_vendor/`、`public/`、
`resources/` 或本地编辑器目录。
