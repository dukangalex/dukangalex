# dukangalex

独立开发者。自有化、隐私优先的工具软件：自己维护代码与数据，不接遥测，不依赖他人服务。

主要方向：代理客户端与配套基础设施、订阅转换、本地 AI 桥与界面技能库。所有项目均为公开发行版，任何人可自部署使用。

## 旗舰项目

| 项目 | 说明 | 别名 | 平台 / 语言 |
|---|---|---|---|
| [AngelaMihomo](https://github.com/dukangalex/AngelaMihomo) | 基于 Mihomo 内核的跨平台代理客户端：真链式代理、本地订阅转换、十二套星座主题 | 羲和（《山海经》御日之神，为太阳运行定轨；此为全平台的代理客户端，取其司行定轨之意） | Android / Windows / macOS / Linux · Dart |
| [AngelaBox](https://github.com/dukangalex/AngelaBox) | 基于 sing-box 内核的代理客户端，开箱即用，支持 Mihomo 与 V2Ray 订阅导入 | — | Android · Kotlin |
| [AngelaClash](https://github.com/dukangalex/AngelaClash) | 基于官方 Mihomo 的 Android 客户端（概念车）：新设计与新交互先在此验证，再下放量产项目 | — | Android · Kotlin |
| [HiClash](https://github.com/dukangalex/HiClash) | Mihomo 覆写脚本与配置：无 DNS 泄露、多项分流与地区策略、节点倍率自动识别 | — | JavaScript |

## 配套基础设施

| 项目 | 说明 | 别名 | 平台 / 语言 |
|---|---|---|---|
| [subscription-chain-converter-cf](https://github.com/dukangalex/subscription-chain-converter-cf) | 链式代理订阅转换器，Cloudflare Workers 版，自部署 | 歧舌（《山海经》歧舌国之人舌反向、言语需转译；此为订阅格式转换，取其转译之意） | Cloudflare Workers · JavaScript |
| [subscription-chain-converter](https://github.com/dukangalex/subscription-chain-converter) | 同上的本地 / 自托管实现规格版 | 歧舌（同上） | JavaScript |
| [edgetunnel-ipfilter](https://github.com/dukangalex/edgetunnel-ipfilter) | edgetunnel 与按国家筛选 Cloudflare IP 的合一 Worker | 开明（《山海经》开明兽守昆仑门户；此为边缘网关与准入筛选，取其守门之意） | Cloudflare Workers · JavaScript |
| [angelamihomo-geo](https://github.com/dukangalex/angelamihomo-geo) | AngelaMihomo 自有城市级 IP 地理数据仓，本地解析、零外发查询 | 五藏（《山海经》主体即《五藏山经》，为地理总录；此为地理数据仓，取其总录之意） | Go |
| [angelamihomo-icons](https://github.com/dukangalex/angelamihomo-icons) | AngelaMihomo 内置图标集的自有分发仓 | 五藏（同上） | 数据仓 |
| [angeleai](https://github.com/dukangalex/angeleai) | AngelaMihomo 项目落地页 | 招摇（《山海经》南山经首山招摇山，为全书门面；此为项目落地页，取其门面之意） | HTML |

## 工具与技能

| 项目 | 说明 | 别名 | 平台 / 语言 |
|---|---|---|---|
| [angela-link](https://github.com/dukangalex/angela-link) | 通用本地 AI 桥（Windows）：授权目录文件访问、受限命令执行、本机审批与审计 | 番禺（《山海经》南海番禺为通达之埠；此为连接 AI 与本机的桥，取其通达之意） | Windows · Rust |
| [angela-jianmu](https://github.com/dukangalex/angela-jianmu) | sing-box 全家桶一键多协议脚本（Reality、Hysteria2、TUIC 等） | 建木（《山海经》建木为沟通天地的巨树；此为多协议服务的支柱脚本，取其擎天通联之意） | Shell |
| [angela-onu](https://github.com/dukangalex/angela-onu) | UNG220Z 等多厂商光猫的一键凭据提取工具，仅限在自己的设备上找回管理密码 | 陆吾（《山海经》陆吾守昆仑之苑、司门户；此为守护自家设备的凭据工具，取其守门之意） | Python |
| [AngelaCam](https://github.com/dukangalex/AngelaCam) | Android 相机应用（自有开发） | — | Android · Kotlin |
| [angela-uxui](https://github.com/dukangalex/angela-uxui) | 480 个零依赖的 HTML/CSS/JS 交互组件库，自有维护 | 倕（《山海经》倕为始作器用之巧匠；此为组件工坊，取其巧匠之意） | HTML / CSS / JS |
| [angela-interface-skills](https://github.com/dukangalex/angela-interface-skills) | 产品界面构建的 Agent 技能集（自有版） | 精卫（《山海经》精卫衔石填海、逐件不辍；此为逐项打磨界面的技能集，取其不辍之意） | Markdown |
| [angela-video-prompt](https://github.com/dukangalex/angela-video-prompt) | AI 视频生成提示词工作流：模板、生成、拼接、抽帧验证、案例沉淀 | 帝江（《山海经》帝江善歌舞、无面而灵动；此为视频生成工作流，取其歌舞灵动之意） | Python |
| [angela-cinematic](https://github.com/dukangalex/angela-cinematic) | 纯代码绘制的解说纪录片引擎：逐词对齐旁白、证据墙排版、风格预设 | 烛龙（《山海经》烛龙睁眼为昼、掌光影时序；此为影像叙事引擎，取其光影之意） | Python |

## 原则

- 隐私与数据安全高于性能与效果：不接遥测组件，不用来历不明的数据。
- 本地优先：能在本机完成的处理不经过他人服务器；需要服务的由使用者自备、自部署。
- 自有化维护：吸收的外部方案一律落进自有代码与配置，保留许可证与致谢，过自家基线复测才算收编。

## 渠道

- X：[@dukangalex](https://x.com/dukangalex)
- 博客：[Angela的小树洞](https://angelanexus.blogspot.com)
- AngelaMihomo 用户群：[Telegram](https://t.me/AngelaMihomoGroup)

---

## About (English)

Independent developer building self-owned, privacy-first tools: proxy clients and their infrastructure, subscription converters, a local AI bridge, and interface skill libraries. All projects are public releases, designed for self-hosting: no telemetry, no third-party service dependency, data stays on the user's own devices.

Flagship: [AngelaMihomo](https://github.com/dukangalex/AngelaMihomo), a cross-platform Mihomo client with true chained proxying and local subscription conversion.
