# loon-rules

自研 Loon 规则集。由 Muse 每日学习整理、逐类维护，目标是逐步替代配置里引用的第三方远程规则订阅（机场节点订阅不在此列，照旧）。

## 订阅方式

在 Loon 配置的 [Remote Rule] 里引用 raw 链接：

```
https://raw.githubusercontent.com/IlIIlIlIll/loon-rules/main/rules/<文件名>, policy=<策略组>, tag=<名称>, enabled=true
```

## 规则文件

| 文件 | 用途 | 状态 |
| --- | --- | --- |
| rules/Speedtest.list | 测速网站（speedtest.net / fast.com / Cloudflare 测速等） | 种子版 |
| rules/DomesticDirect.list | 国内直连：微信 / 腾讯 / 微博 / 百度 / 阿里巴巴 / 京东 / B站 / 网易 / 抖音系 / 小红书 / 知乎 / 美团 / 滴滴 / 拼多多 / 快手 / 12306 / 银联 / 高德 / 国内视频平台 / 国内生活出行 / 国内房产快递运营商 / 国内银行金融 / 新闻门户政务 / 国内汽车平台 / 国内招聘教育 / 国内工具社区财经 / 国内阅读音乐游戏 / 国内购物二手生鲜 / 国内医疗出行租车 / 国内品牌官网 / 国内云服务 / 国内开发者协作 / 新能源汽车品牌 / 家电智能家居 / 字节系国内 CDN / 传统车企 / 航空出行 / 票务本地生活旅游住宿 / 房产门户快递剩余 / 家居装修 / 母婴宠物 / 运动户外 / 美妆个护 / 食品饮料 / 服装时尚 / 商超零售 / 珠宝钟表 / 酒茶（449 条 DOMAIN-SUFFIX） | v2.8 |
| rules/AdBlock.list | 去广告 / 隐私拦截：国际广告平台、统计归因、国内广告平台与埋点、Apple 遥测、京东/腾讯视频开屏与广告通道、应用净化补入（410 条，DOMAIN-SUFFIX 183 + DOMAIN 227） | v1.5 |
| rules/AIServices.list | AI 服务：OpenAI / ChatGPT、Claude、Google Gemini / AI Studio、Microsoft Copilot / GitHub Copilot、xAI / Grok（80 条，DOMAIN-SUFFIX 50 + DOMAIN 30） | v1.2 |
| rules/GoogleServices.list | 谷歌服务：搜索、Gmail、Drive / Docs、Meet、地图、Play / Android、开发者与云（109 条，DOMAIN-SUFFIX 108 + DOMAIN 1） | v1.2 |
| rules/YouTube.list | YouTube：主站、短链、视频分发、Kids / Gaming / 教育版（50 条 DOMAIN-SUFFIX） | v1.0 |
| rules/StreamingServices.list | 流媒体：Netflix、Spotify、Twitch、HBO / Max、Amazon Prime Video、TikTok（118 条，DOMAIN-SUFFIX 85 + DOMAIN 33） | v1.1 |
| rules/SocialMedia.list | 社交媒体：X / Twitter、Facebook / Meta、Threads、Instagram、WhatsApp、Messenger、Meta AI / Muse、Oculus / Meta Quest、Workplace、Discord、Reddit、LINE、Pinterest、Wikipedia（158 条，DOMAIN-SUFFIX 156 + DOMAIN 1 + IP-ASN 1） | v1.3 |
| rules/Telegram.list | Telegram：核心域名、网页版、桌面客户端、Telegraph、Telescope、Fragment 等（18 条 DOMAIN-SUFFIX） | v1.0 |
| rules/AppleServices.list | 苹果服务：Apple 核心、iCloud、App Store / 内容分发、音乐 / 新闻 / Siri、历史域名、开发者资源、Private Cloud Compute 与证书验证精确主机（43 条，DOMAIN-SUFFIX 33 + DOMAIN 10） | v1.0 |
| rules/MicrosoftServices.list | 微软服务：M365 统一域名、Microsoft 账号、Office 365、Exchange / Outlook、SharePoint / OneDrive、Teams / Skype、Windows、Azure、Bing / MSN、开发者工具、Viva Engage（104 条，DOMAIN-SUFFIX 100 + DOMAIN 4） | v1.1 |
| rules/GamingServices.list | 游戏服务：Steam / Valve、Xbox、Epic Games、PlayStation、Nintendo、Battle.net / Blizzard、Riot、EA、Ubisoft、Rockstar（91 条，DOMAIN-SUFFIX 77 + DOMAIN 14） | v1.0 |
| rules/ForeignServices.list | 国外兜底：GitHub、Notion、Dropbox、LinkedIn、PayPal、AliExpress、Amazon 购物（101 条，DOMAIN-SUFFIX 96 + DOMAIN 5） | v1.1 |

其余分类（DNS / Host / MITM 配合、QuantumultX 语法差异等）随学习进度逐个补上，本表会同步更新。
