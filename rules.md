# 徽章包 · 统一版 — 匹配规则

共 21 组 / 561 条。每条徽章按 `pattern`（正则）匹配片名/简介文字，命中就显示对应图标。

## 国内平台（platform-cn）· 22 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 爱奇艺 | `p-cn-iqiyi` | `(?i)(爱奇艺\|iQIYI\|iqiyi)` |
| 优酷 | `p-cn-youku` | `(?i)(优酷\|YOUKU\|youku)` |
| 腾讯视频 | `p-cn-tencent` | `(?i)(腾讯视频\|Tencent[\s._-]*Video\|极光TV)` |
| 芒果TV | `p-cn-mgtv` | `(?i)(芒果TV\|芒果tv\|Mango[\s._-]*TV\|Mgtv)` |
| 哔哩哔哩 | `p-cn-bilibili` | `(?i)(哔哩哔哩\|B站\|bilibili)` |
| 抖音 | `p-cn-douyin` | `(?i)(抖音\|douyin)` |
| 快手 | `p-cn-kuaishou` | `(?i)(快手\|kuaishou)` |
| 西瓜视频 | `p-cn-xigua` | `(?i)(西瓜视频\|Xigua)` |
| 搜狐视频 | `p-cn-sohu` | `(?i)(搜狐视频\|搜狐\|SOHU)` |
| 咪咕视频 | `p-cn-migu` | `(?i)(咪咕视频\|咪咕\|Migu)` |
| 央视频 | `p-cn-cctv` | `(?i)(央视频\|央视\|CCTV)` |
| PPTV | `p-cn-pptv` | `(?i)\bPPTV\b` |
| 乐视视频 | `p-cn-letv` | `(?i)(乐视视频\|乐视\|LeTV)` |
| 1905电影网 | `p-cn-1905` | `(?i)(1905电影网\|1905)` |
| 虎牙直播 | `p-cn-huya` | `(?i)(虎牙直播\|虎牙\|HUYA)` |
| 斗鱼直播 | `p-cn-douyu` | `(?i)(斗鱼直播\|斗鱼\|Douyu)` |
| 小红书 | `p-cn-xhs` | `(?i)(小红书\|xiaohongshu)` |
| 微博 | `p-cn-weibo` | `(?i)(微博\|weibo)` |
| 网易云音乐 | `p-cn-netease` | `(?i)(网易云音乐\|网易云)` |
| QQ音乐 | `p-cn-qqmusic` | `(?i)(QQ音乐\|QQ[\s._-]*Music)` |
| 酷我音乐 | `p-cn-kuwo` | `(?i)(酷我音乐\|酷我\|Kuwo)` |
| 知乎 | `p-cn-zhihu` | `(?i)(知乎\|zhihu)` |

## 海外流媒体（platform-intl）· 44 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| Netflix | `p-intl-netflix` | `(?i)\bnetflix\b\|奈飞\|网飞` |
| Disney+ | `p-intl-disneyplus` | `(?i)disney\s*\+\|迪士尼\+` |
| HBO | `p-intl-hbo` | `(?i)\bHBO\b(?!\s*max)` |
| HBO Max | `p-intl-hbomax` | `(?i)HBO\s*Max` |
| Max | `p-intl-max` | `(?i)\bMax\b` |
| Prime Video | `p-intl-primevideo` | `(?i)(prime[\s._-]*video\|amazon[\s._-]*prime)` |
| Apple TV+ | `p-intl-appletv` | `(?i)(apple\s*tv\s*\+?\|apple\s*tv\+)` |
| Hulu | `p-intl-hulu` | `(?i)\bhulu\b` |
| Paramount+ | `p-intl-paramountplus` | `(?i)paramount\s*\+\|派拉蒙\+` |
| Peacock | `p-intl-peacock` | `(?i)\bpeacock\b` |
| Crunchyroll | `p-intl-crunchyroll` | `(?i)crunchyroll` |
| YouTube | `p-intl-youtube` | `(?i)youtube` |
| Vimeo | `p-intl-vimeo` | `(?i)vimeo` |
| Twitch | `p-intl-twitch` | `(?i)twitch` |
| Dailymotion | `p-intl-dailymotion` | `(?i)dailymotion` |
| Roku | `p-intl-roku` | `(?i)\broku\b` |
| Plex | `p-intl-plex` | `(?i)\bplex\b` |
| Jellyfin | `p-intl-jellyfin` | `(?i)jellyfin` |
| Emby | `p-intl-emby` | `(?i)\bemby\b` |
| Kodi | `p-intl-kodi` | `(?i)\bkodi\b` |
| IMDb | `p-intl-imdb` | `(?i)\bimdb\b` |
| Letterboxd | `p-intl-letterboxd` | `(?i)letterboxd` |
| MUBI | `p-intl-mubi` | `(?i)\bmubi\b` |
| Starz | `p-intl-starz` | `(?i)\bstarz\b` |
| Showtime | `p-intl-showtime` | `(?i)showtime` |
| SkyShowtime | `p-intl-skyshowtime` | `(?i)skyshowtime` |
| ITVX | `p-intl-itvx` | `(?i)\bitvx\b` |
| BBC iPlayer | `p-intl-bbc` | `(?i)(bbc\s*iplayer\|\bBBC\b)` |
| Sky | `p-intl-sky` | `(?i)\bsky\b` |
| NOW | `p-intl-nowtv` | `(?i)now\s*tv` |
| ABEMA | `p-intl-abema` | `(?i)abema` |
| DMM | `p-intl-dmm` | `(?i)\bdmm\b` |
| U-NEXT | `p-intl-unext` | `(?i)u[\s._-]?next` |
| WeTV | `p-intl-wetv` | `(?i)wetv` |
| Viu | `p-intl-viu` | `(?i)\bviu\b` |
| Viki | `p-intl-viki` | `(?i)\bviki\b` |
| ZEE5 | `p-intl-zee5` | `(?i)zee\s*5` |
| JioHotstar | `p-intl-hotstar` | `(?i)hotstar` |
| ESPN | `p-intl-espn` | `(?i)espn` |
| Discovery+ | `p-intl-discoveryplus` | `(?i)discovery\s*\+` |
| Spotify | `p-intl-spotify` | `(?i)spotify` |
| Apple Music | `p-intl-applemusic` | `(?i)apple\s*music` |
| YouTube Music | `p-intl-youtubemusic` | `(?i)youtube\s*music` |
| TV Time | `p-intl-tvtime` | `(?i)tv\s*time` |

## 好莱坞影业（studio-hollywood）· 25 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| Walt Disney | `s-hw-disney` | `(?i)(walt\s*disney\|迪士尼影业\|迪士尼电影)` |
| Pixar | `s-hw-pixar` | `(?i)pixar\|皮克斯` |
| Marvel Studios | `s-hw-marvel` | `(?i)marvel\s*studios\|漫威影业` |
| Warner Bros. | `s-hw-warner` | `(?i)warner[\s._-]*bros\|华纳兄弟` |
| Paramount | `s-hw-paramount` | `(?i)paramount\s*pictures\|派拉蒙` |
| DreamWorks | `s-hw-dreamworks` | `(?i)dreamworks\|梦工厂` |
| Nickelodeon | `s-hw-nickelodeon` | `(?i)nickelodeon` |
| Sony Pictures | `s-hw-sony` | `(?i)sony\s*pictures\|索尼影业\|哥伦比亚影业` |
| Lucasfilm | `s-hw-lucasfilm` | `(?i)lucasfilm\|卢卡斯` |
| 20th Century | `s-hw-20th` | `(?i)20th\s*century\|二十世纪影业\|二十世纪福斯` |
| Universal | `s-hw-universal` | `(?i)universal\s*pictures\|环球影业\|环球影片` |
| MGM | `s-hw-mgm` | `(?i)\bMGM\b\|米高梅` |
| A24 | `s-hw-a24` | `(?i)\bA24\b` |
| Lionsgate | `s-hw-lionsgate` | `(?i)lions\s*gate\|狮门` |
| New Line | `s-hw-newline` | `(?i)new\s*line\s*cinema\|新线` |
| Miramax | `s-hw-miramax` | `(?i)miramax\|米拉麦克斯` |
| Searchlight | `s-hw-searchlight` | `(?i)searchlight\|探照灯` |
| Legendary | `s-hw-legendary` | `(?i)legendary\s*pictures\|传奇影业` |
| Illumination | `s-hw-illumination` | `(?i)illumination\|照明娱乐` |
| Blumhouse | `s-hw-blumhouse` | `(?i)blumhouse` |
| Skydance | `s-hw-skydance` | `(?i)skydance\|天空之舞` |
| Columbia | `s-hw-columbia` | `(?i)columbia\s*pictures\|哥伦比亚` |
| TriStar | `s-hw-tristar` | `(?i)tristar\|三星影业` |
| Orion | `s-hw-orion` | `(?i)orion\s*pictures\|猎户座` |
| Focus Features | `s-hw-focus` | `(?i)focus\s*features\|焦点影业` |

## 日本影视/动画（studio-jp）· 23 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 吉卜力 | `s-jp-ghibli` | `(?i)(studio\s*ghibli\|吉卜力)` |
| 东宝 | `s-jp-toho` | `(?i)(\btoho\b\|东宝)` |
| 东映 | `s-jp-toei` | `(?i)(\btoei\b\|东映)` |
| 松竹 | `s-jp-shochiku` | `(?i)(shochiku\|松竹)` |
| 日活 | `s-jp-nikkatsu` | `(?i)(nikkatsu\|日活)` |
| 角川 | `s-jp-kadokawa` | `(?i)(kadokawa\|角川)` |
| 京都动画 | `s-jp-kyoto` | `(?i)(kyoto\s*animation\|京都动画\|京阿尼)` |
| ufotable | `s-jp-ufotable` | `(?i)ufotable` |
| MAPPA | `s-jp-mappa` | `(?i)\bMAPPA\b` |
| BONES | `s-jp-bones` | `(?i)\bbones\b\|骨头社` |
| SUNRISE | `s-jp-sunrise` | `(?i)sunrise\|日升` |
| MADHOUSE | `s-jp-madhouse` | `(?i)madhouse` |
| WIT STUDIO | `s-jp-wit` | `(?i)wit\s*studio` |
| TRIGGER | `s-jp-trigger` | `(?i)trigger\s*(inc\|studio)` |
| SHAFT | `s-jp-shaft` | `(?i)\bSHAFT\b` |
| A-1 Pictures | `s-jp-a1` | `(?i)a[\s._-]?1\s*pictures` |
| CloverWorks | `s-jp-clover` | `(?i)cloverworks` |
| P.A.WORKS | `s-jp-pa` | `(?i)p\.?a\.?\s*works` |
| J.C.STAFF | `s-jp-jc` | `(?i)j\.?c\.?\s*staff` |
| 动画工房 | `s-jp-doga` | `(?i)(动画工房\|動画工房\|doga\s*kobo)` |
| 小丑社 | `s-jp-pierrot` | `(?i)(pierrot\|小丑社)` |
| TMS | `s-jp-tms` | `(?i)\bTMS\b` |
| CoMix Wave | `s-jp-comixwave` | `(?i)comix\s*wave` |

## 中国影视公司（studio-cn）· 33 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 华谊兄弟 | `s-cn-huayi` | `(?i)(华谊兄弟\|Huayi)` |
| 光线传媒 | `s-cn-enlight` | `(?i)(光线传媒\|光线影业)` |
| 博纳影业 | `s-cn-bona` | `(?i)(博纳影业\|Bona)` |
| 万达影视 | `s-cn-wanda` | `(?i)(万达影视\|万达影业)` |
| 中影 | `s-cn-cfpi` | `(?i)(中影集团\|中国电影集团\|CFPIC)` |
| 阿里影业 | `s-cn-alibaba` | `(?i)(阿里影业\|Alibaba\s*Pictures)` |
| 腾讯影业 | `s-cn-tencentpics` | `(?i)(腾讯影业\|Tencent\s*Pictures)` |
| 新丽传媒 | `s-cn-xinli` | `(?i)(新丽传媒\|新丽电视)` |
| 正午阳光 | `s-cn-zhengyang` | `(?i)(正午阳光)` |
| 华策影视 | `s-cn-huace` | `(?i)(华策影视\|华策)` |
| 柠萌影业 | `s-cn-linmon` | `(?i)(柠萌影业\|柠萌)` |
| 欢瑞世纪 | `s-cn-huanrui` | `(?i)(欢瑞世纪\|欢瑞)` |
| 慈文传媒 | `s-cn-ciwen` | `(?i)(慈文传媒\|慈文)` |
| 唐德影视 | `s-cn-tangde` | `(?i)(唐德影视\|唐德)` |
| 嘉行传媒 | `s-cn-jiaxing` | `(?i)(嘉行传媒\|嘉行)` |
| 爱奇艺影业 | `s-cn-iqiyipics` | `(?i)(爱奇艺影业)` |
| 猫眼 | `s-cn-maoyan` | `(?i)(猫眼电影\|猫眼)` |
| 淘票票 | `s-cn-taopiaopiao` | `(?i)(淘票票)` |
| 北京文化 | `s-cn-bjwh` | `(?i)(北京文化)` |
| 横店影视 | `s-cn-hengdian` | `(?i)(横店影视\|横店)` |
| 上影集团 | `s-cn-sfic` | `(?i)(上影集团\|上海电影集团)` |
| 乐视影业 | `s-cn-lepics` | `(?i)(乐视影业)` |
| 工夫影业 | `s-cn-gongfu` | `(?i)(工夫影业)` |
| 坏猴子 | `s-cn-badmonkey` | `(?i)(坏猴子影业\|坏猴子)` |
| 开心麻花 | `s-cn-mahua` | `(?i)(开心麻花)` |
| 追光动画 | `s-cn-zhuiguang` | `(?i)(追光动画\|Light\s*Chaser)` |
| 彩条屋 | `s-cn-caitiaowu` | `(?i)(彩条屋)` |
| 玄机科技 | `s-cn-xuanji` | `(?i)(玄机科技\|玄机)` |
| 若森数字 | `s-cn-ruosen` | `(?i)(若森数字\|若森)` |
| 艺画开天 | `s-cn-yihua` | `(?i)(艺画开天)` |
| 中影年年 | `s-cn-zhongyingniannian` | `(?i)(中影年年)` |
| 绘梦动画 | `s-cn-huimeng` | `(?i)(绘梦动画\|绘梦)` |
| 好传动画 | `s-cn-haochuan` | `(?i)(好传动画)` |

## 韩国影视（studio-kr）· 9 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| CJ ENM | `s-kr-cjenm` | `(?i)CJ\s*ENM` |
| Studio Dragon | `s-kr-dragon` | `(?i)studio\s*dragon` |
| tvN | `s-kr-tvn` | `(?i)\btvN\b` |
| JTBC | `s-kr-jtbc` | `(?i)\bJTBC\b` |
| SBS | `s-kr-sbs` | `(?i)\bSBS\b` |
| KBS | `s-kr-kbs` | `(?i)\bKBS\b` |
| MBC | `s-kr-mbc` | `(?i)\bMBC\b` |
| Showbox | `s-kr-showbox` | `(?i)showbox` |
| 乐天 | `s-kr-lotte` | `(?i)(lotte\|乐天)` |

## Resolution（resolution）· 22 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 8K | `r-8k` | `(?i)\b(8k\|4320[pi]?)\b` |
| 4K Ultra HD | `r-4k` | `(?i)\b(4k\|2160[pi]?\|uhd\|ultra[\s._-]*hd)\b` |
| 1080p Full HD | `r-1080p` | `(?i)\b(1080[pi]?\|fhd\|full[\s._-]*hd)\b` |
| 720p HD | `r-720p` | `(?i)\b720[pi]?\b` |
| 480p SD | `r-480p` | `(?i)\b480[pi]?\b` |
| 1440p | `r-2k` | `(?i)\b1440p?\b` |
| 540p | `r-540p` | `(?i)\b540p\b` |
| 360p | `r-360p` | `(?i)\b360p\b` |
| 576 PAL SD | `r-576p` | `(?i)\b576[pi]\b` |
| 240 LOW RES | `r-240p` | `(?i)\b240p\b` |
| 180 LOW RES | `r-180p` | `(?i)\b180p\b` |
| 1080i | `scan-1080i` | `(?i)\b1080i\b` |
| 576i | `scan-576i` | `(?i)\b576i\b` |
| 480i | `scan-480i` | `(?i)\b480i\b` |
| 12K | `v32-12k` | `(?i)(?:^\|[^a-z0-9])(?:12k\|12288x6480)(?![a-z0-9])` |
| 5K | `v32-5k` | `(?i)(?:^\|[^a-z0-9])(?:5k\|5120x2880)(?![a-z0-9])` |
| 6K | `v32-6k` | `(?i)(?:^\|[^a-z0-9])(?:6k\|6144x3456)(?![a-z0-9])` |
| DCI 4K | `v32-dci4k` | `(?i)(?:^\|[^a-z0-9])(?:dci[ ._-]*4k\|4096x2160)(?![a-z0-9])` |
| DCI 2K | `v32-dci2k` | `(?i)(?:^\|[^a-z0-9])(?:dci[ ._-]*2k\|2048x1080)(?![a-z0-9])` |
| 超高清 | `v33-cn-uhd` | `(?i)(?:^\|[^a-z0-9])(?:超高清)(?![a-z0-9])` |
| 4K HDR | `v34-4khdr` | `(?i)(?:^\|[^a-z0-9])(?:4k[ ._-]+hdr(?:10)?\|2160p[ ._-]+hdr(?:10)?)(?![a-z0-9])` |
| 8K HDR | `v34-8khdr` | `(?i)(?:^\|[^a-z0-9])(?:8k[ ._-]+hdr(?:10)?\|4320p[ ._-]+hdr(?:10)?)(?![a-z0-9])` |

## Source（source）· 60 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| Ultra HD Blu-ray | `s-uhdbd` | `(?i)\b(uhd\|ultra[\s._-]*hd)[\s._-]*(blu[\s._-]?ray\|bluray\|bd\|原盘)\b` |
| Blu-ray Disc | `s-bluray` | `(?i)(\bblu[\s._-]?ray\b\|\bbluray\b\|\bbdmv\b\|原盘\|(?:^\|[^a-z])diy\|标准收藏\|CC标准收藏\|cc版\|\bcriterion\b\|箭影\|碟影\|moc版\|华录版\|国盘\|国行\|原生中字\|原生简繁\|港版\|日版\|美版\|台版\|韩版\|法版\|德版\|英版\|欧版\|澳版\|意版\|西版\|全区版\|国际版\|上译\|长译)` |
| REMUX | `s-remux` | `(?i)\b(remux\|bdremux)\b` |
| BDRip | `s-bdrip` | `(?i)\b(bd[\s._-]?rip\|br[\s._-]?rip)\b` |
| WEB-DL | `s-webdl` | `(?i)\b(web[\s._-]?dl\|webdl)\b` |
| WEBRip | `s-webrip` | `(?i)\b(web[\s._-]?rip\|webrip)\b` |
| HDRip | `s-hdrip` | `(?i)\b(hd[\s._-]?rip\|hdrip)\b` |
| HDTV | `s-hdtv` | `(?i)\bhdtv\b` |
| DVD RIP | `s-dvdrip` | `(?i)\b(dvd[\s._-]?rip\|dvdrip)\b` |
| ISO 镜像 | `s-iso` | `(?i)(\biso\b\|原盘镜像\|镜像原盘)` |
| 高码率 | `s-highbit` | `(?i)(高码率\|高码\|high[\s._-]*bitrate)` |
| Netflix | `s-netflix` | `(?i)\b(netflix\|nf)[ ._-]+web[ ._-]?(dl\|rip)\b` |
| Disney+ | `s-disney` | `(?i)\b(disney\+\|dsnp)[ ._-]+web[ ._-]?(dl\|rip)\b` |
| Prime Video | `s-amazon` | `(?i)\b(amzn\|prime video)[ ._-]+web[ ._-]?(dl\|rip)\b` |
| Apple TV+ | `s-apple` | `(?i)\b(atvp\|apple tv\+)[ ._-]+web[ ._-]?(dl\|rip)\b` |
| Max | `s-max` | `(?i)\b(hmax\|hbomax)[ ._-]+web[ ._-]?(dl\|rip)\b` |
| BDMV | `s-bdmv` | `(?i)\bbdmv\b` |
| Hulu | `s-hulu` | `(?i)\bhulu\b` |
| Paramount+ | `s-paramount` | `(?i)\bparamount\s*\+` |
| Peacock | `s-peacock` | `(?i)\bpeacock[\s._-]*(?:web\|rip\|dl)\b` |
| Crunchyroll | `s-crunchyroll` | `(?i)\bcrunchyroll\b` |
| MUBI | `s-mubi` | `(?i)\bmubi\b` |
| DVD 原盘 | `s-dvd` | `(?i)(dvd[ _-]*原盘\|\bdvd[ _-]*full\b)` |
| LaserDisc | `v20-laserdisc` | `(?i)(?:^\|[^a-z0-9])(?:laser[ ._-]*disc)(?![a-z0-9])` |
| VHSRip | `v20-vhsrip` | `(?i)(?:^\|[^a-z0-9])(?:vhs[ ._-]*rip)(?![a-z0-9])` |
| HD DVD | `v20-hddvd` | `(?i)(?:^\|[^a-z0-9])(?:hd[ ._-]*dvd)(?![a-z0-9])` |
| Digital Cinema Package | `v20-dcp` | `(?i)(?:^\|[^a-z0-9])(?:digital[ ._-]*cinema[ ._-]*package\|dcp)(?![a-z0-9])` |
| 16mm Scan | `v22-16mm-scan` | `(?i)(?:^\|[^a-z0-9])(?:16[ ._-]*mm[ ._-]*scan)(?![a-z0-9])` |
| 35mm Scan | `v22-35mm-scan` | `(?i)(?:^\|[^a-z0-9])(?:35[ ._-]*mm[ ._-]*scan)(?![a-z0-9])` |
| 70mm Scan | `v22-70mm-scan` | `(?i)(?:^\|[^a-z0-9])(?:70[ ._-]*mm[ ._-]*scan)(?![a-z0-9])` |
| Betamax | `v22-betamax` | `(?i)(?:^\|[^a-z0-9])(?:betamax)(?![a-z0-9])` |
| SVCD | `v22-svcd` | `(?i)(?:^\|[^a-z0-9])(?:svcd)(?![a-z0-9])` |
| VCD | `v22-vcd` | `(?i)(?:^\|[^a-z0-9])(?:vcd)(?![a-z0-9])` |
| 爱奇艺 | `v37-iqiyi` | `(?i)(?:^\|[^a-z0-9])(?:爱奇艺\|iqiyi)(?![a-z0-9])` |
| 优酷 | `v37-youku` | `(?i)(?:^\|[^a-z0-9])(?:优酷\|youku)(?![a-z0-9])` |
| 芒果TV | `v37-mgtv` | `(?i)(?:^\|[^a-z0-9])(?:芒果tv\|mgtv\|mango[ ._-]*tv)(?![a-z0-9])` |
| 哔哩哔哩 | `v37-bilibili` | `(?i)(?:^\|[^a-z0-9])(?:哔哩哔哩\|bilibili)(?![a-z0-9])` |
| WeTV | `v37-wetv` | `(?i)(?:^\|[^a-z0-9])(?:wetv)(?![a-z0-9])` |
| VIU | `v37-viu` | `(?i)(?:^\|[^a-z0-9])(?:viu)(?![a-z0-9])` |
| RAKUTEN TV | `v37-rakuten` | `(?i)(?:^\|[^a-z0-9])(?:rakuten[ ._-]*tv)(?![a-z0-9])` |
| TUBI | `v37-tubi` | `(?i)(?:^\|[^a-z0-9])(?:tubi)(?![a-z0-9])` |
| SHUDDER | `v37-shudder` | `(?i)(?:^\|[^a-z0-9])(?:shudder)(?![a-z0-9])` |
| 中央电视台 | `v38-cctv` | `(?i)(?:^\|[^a-z0-9])(?:cctv\|中央电视台)(?![a-z0-9])` |
| 无线电视 | `v38-tvb` | `(?i)(?:^\|[^a-z0-9])(?:tvb\|香港无线电视)(?![a-z0-9])` |
| 香港电台 | `v38-rthk` | `(?i)(?:^\|[^a-z0-9])(?:rthk\|香港电台)(?![a-z0-9])` |
| NHK | `v38-nhk` | `(?i)(?:^\|[^a-z0-9])(?:nhk)(?![a-z0-9])` |
| KBS | `v38-kbs` | `(?i)(?:^\|[^a-z0-9])(?:kbs)(?![a-z0-9])` |
| JTBC | `v38-jtbc` | `(?i)(?:^\|[^a-z0-9])(?:jtbc)(?![a-z0-9])` |
| tvN | `v38-tvn` | `(?i)(?:^\|[^a-z0-9])(?:tvn)(?![a-z0-9])` |
| SHOWTIME | `v38-showtime` | `(?i)(?:^\|[^a-z0-9])(?:showtime)(?![a-z0-9])` |
| AMC | `v38-amc` | `(?i)(?:^\|[^a-z0-9])(?:amc)(?![a-z0-9])` |
| FX | `v38-fx` | `(?i)(?:^\|[^a-z0-9])(?:fx[ ._-]*networks\|fx[ ._-]*original)(?![a-z0-9])` |
| NATIONAL GEOGRAPHIC | `v38-natgeo` | `(?i)(?:^\|[^a-z0-9])(?:national[ ._-]*geographic\|nat[ ._-]*geo\|国家地理频道)(?![a-z0-9])` |
| DISCOVERY | `v38-discovery` | `(?i)(?:^\|[^a-z0-9])(?:discovery[ ._-]*channel\|探索频道)(?![a-z0-9])` |
| ANIMAL PLANET | `v38-animalplanet` | `(?i)(?:^\|[^a-z0-9])(?:animal[ ._-]*planet\|动物星球)(?![a-z0-9])` |
| HISTORY | `v38-history` | `(?i)(?:^\|[^a-z0-9])(?:history[ ._-]*channel\|历史频道)(?![a-z0-9])` |
| ARTE | `v38-arte` | `(?i)(?:^\|[^a-z0-9])(?:arte[ ._-]*(?:tv\|channel))(?![a-z0-9])` |
| PBS | `v38-pbs` | `(?i)(?:^\|[^a-z0-9])(?:pbs)(?![a-z0-9])` |
| BBC EARTH | `v38-bbc-earth` | `(?i)(?:^\|[^a-z0-9])(?:bbc[ ._-]*earth)(?![a-z0-9])` |
| CURIOSITY STREAM | `v38-curiosity` | `(?i)(?:^\|[^a-z0-9])(?:curiosity[ ._-]*stream)(?![a-z0-9])` |

## Video Tech（video-tech）· 50 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| Dolby Vision | `v-dv` | `(?i)(\b(dolby[\s._-]*vision\|dovi\|dv)\b\|杜比视界)` |
| HDR10+ | `v-hdr10p` | `(?i)\b(hdr10\+\|hdr10[\s._-]*plus\b\|hdr[\s._-]*10[\s._-]*\+)` |
| HDR10 | `v-hdr10` | `(?i)\b(hdr10\|hdr[\s._-]*10)\b(?!\s*\+\|\s*plus)` |
| HDR | `v-hdr` | `(?i)\bhdr\b` |
| SDR | `v-sdr` | `(?i)\bsdr\b` |
| HLG | `v-hlg` | `(?i)\bhlg\b` |
| HDR Vivid | `v-hdrvivid` | `(?i)(hdr[\s._-]*vivid\|hdrvivid\|菁彩hdr\|菁彩视听)` |
| IMAX Enhanced | `v-imaxe` | `(?i)\bimax[\s._-]*enhanced\b` |
| IMAX | `v-imax` | `(?i)\bimax\b(?![\s._-]*enhanced)` |
| BT.2020 | `v-bt2020` | `(?i)\b(?:bt\|rec)[. _-]?2020\b` |
| BT.709 | `v-bt709` | `(?i)\b(?:bt\|rec)[. _-]?709\b` |
| PQ | `v-pq` | `(?i)\b(?:smpte[ _-]*st[ _-]*2084\|st[ _-]*2084\|pq[ _-]*transfer)\b` |
| DCI-P3 | `color-dcip3` | `(?i)\bdci[ ._-]*p3\b` |
| VistaVision | `v22-vistavision` | `(?i)(?:^\|[^a-z0-9])(?:vista[ ._-]*vision)(?![a-z0-9])` |
| Technicolor | `v22-technicolor` | `(?i)(?:^\|[^a-z0-9])(?:technicolor)(?![a-z0-9])` |
| CinemaScope | `v22-cinemascope` | `(?i)(?:^\|[^a-z0-9])(?:cinema[ ._-]*scope)(?![a-z0-9])` |
| Panavision | `v22-panavision` | `(?i)(?:^\|[^a-z0-9])(?:panavision)(?![a-z0-9])` |
| Super 35 | `v22-super35` | `(?i)(?:^\|[^a-z0-9])(?:super[ ._-]*35)(?![a-z0-9])` |
| Super 16 | `v22-super16` | `(?i)(?:^\|[^a-z0-9])(?:super[ ._-]*16)(?![a-z0-9])` |
| 16mm | `v22-16mm` | `(?i)(?:^\|[^a-z0-9])(?:16[ ._-]*mm)(?![a-z0-9])` |
| 65mm | `v22-65mm` | `(?i)(?:^\|[^a-z0-9])(?:65[ ._-]*mm)(?![a-z0-9])` |
| Todd-AO | `v22-todd-ao` | `(?i)(?:^\|[^a-z0-9])(?:todd[ ._-]*ao)(?![a-z0-9])` |
| Cinerama | `v22-cinerama` | `(?i)(?:^\|[^a-z0-9])(?:cinerama)(?![a-z0-9])` |
| WCG | `v32-widecolor` | `(?i)(?:^\|[^a-z0-9])(?:wcg\|wide[ ._-]*color[ ._-]*gamut)(?![a-z0-9])` |
| HDR10+ Adaptive | `v32-hdr10adaptive` | `(?i)(?:^\|[^a-z0-9])(?:hdr10\+[ ._-]*adaptive\|hdr10[ ._-]*plus[ ._-]*adaptive)(?![a-z0-9])` |
| Dolby Vision IQ | `v32-dv-iq` | `(?i)(?:^\|[^a-z0-9])(?:dolby[ ._-]*vision[ ._-]*iq\|dovi[ ._-]*iq)(?![a-z0-9])` |
| 帧绮映画 | `v33-frame-vivid` | `(?i)(?:^\|[^a-z0-9])(?:帧绮映画\|帧绮)(?![a-z0-9])` |
| 杜比视听 | `v33-dolby-av` | `(?i)(?:^\|[^a-z0-9])(?:杜比视听)(?![a-z0-9])` |
| REC.2100 | `v33-rec2100` | `(?i)(?:^\|[^a-z0-9])(?:(?:rec\|bt)[ ._-]*2100)(?![a-z0-9])` |
| REC.601 | `v33-rec601` | `(?i)(?:^\|[^a-z0-9])(?:(?:rec\|bt)[ ._-]*601)(?![a-z0-9])` |
| DOLBY CINEMA | `v33-dolby-cinema` | `(?i)(?:^\|[^a-z0-9])(?:dolby[ ._-]*cinema\|杜比影院)(?![a-z0-9])` |
| IMAX 70mm | `v33-imax70` | `(?i)(?:^\|[^a-z0-9])(?:imax[ ._-]*70[ ._-]*mm\|70[ ._-]*mm[ ._-]*imax)(?![a-z0-9])` |
| SCREENX | `v33-screenx` | `(?i)(?:^\|[^a-z0-9])(?:screen[ ._-]*x)(?![a-z0-9])` |
| 4DX | `v33-4dx` | `(?i)(?:^\|[^a-z0-9])(?:4dx)(?![a-z0-9])` |
| AI 超分 | `v33-ai-upscale` | `(?i)(?:^\|[^a-z0-9])(?:ai[ ._-]*超分(?:辨率)?\|ai[ ._-]*upscal(?:e\|ed\|ing))(?![a-z0-9])` |
| 4:4:4 | `v33-yuv444` | `(?i)(?:^\|[^a-z0-9])(?:(?:yuv[ ._-]*\|chroma[ ._-]*)4:4:4)(?![a-z0-9])` |
| 4:2:2 | `v33-yuv422` | `(?i)(?:^\|[^a-z0-9])(?:(?:yuv[ ._-]*\|chroma[ ._-]*)4:2:2)(?![a-z0-9])` |
| 4:2:0 | `v33-yuv420` | `(?i)(?:^\|[^a-z0-9])(?:(?:yuv[ ._-]*\|chroma[ ._-]*)4:2:0)(?![a-z0-9])` |
| 4K DV | `v34-4kdv` | `(?i)(?:^\|[^a-z0-9])(?:(?:4k\|2160p)[ ._-]+(?:dolby[ ._-]*vision\|dovi\|dv))(?![a-z0-9])` |
| sRGB | `v34-srgb` | `(?i)(?:^\|[^a-z0-9])(?:srgb)(?![a-z0-9])` |
| Adobe RGB | `v34-adobergb` | `(?i)(?:^\|[^a-z0-9])(?:adobe[ ._-]*rgb)(?![a-z0-9])` |
| DISPLAY P3 | `v34-displayp3` | `(?i)(?:^\|[^a-z0-9])(?:display[ ._-]*p3)(?![a-z0-9])` |
| LOSSLESS | `v34-losslessvideo` | `(?i)(?:^\|[^a-z0-9])(?:lossless[ ._-]*video\|无损视频)(?![a-z0-9])` |
| DYNAMIC HDR | `v35-hdr-dynamic` | `(?i)(?:^\|[^a-z0-9])(?:dynamic[ ._-]*hdr\|动态hdr)(?![a-z0-9])` |
| STATIC HDR | `v35-hdr-static` | `(?i)(?:^\|[^a-z0-9])(?:static[ ._-]*hdr\|静态hdr)(?![a-z0-9])` |
| SL-HDR1 | `v35-slhdr1` | `(?i)(?:^\|[^a-z0-9])(?:sl[ ._-]*hdr[ ._-]*1)(?![a-z0-9])` |
| SL-HDR2 | `v35-slhdr2` | `(?i)(?:^\|[^a-z0-9])(?:sl[ ._-]*hdr[ ._-]*2)(?![a-z0-9])` |
| HDR10+ GAMING | `v35-hdr10gaming` | `(?i)(?:^\|[^a-z0-9])(?:hdr10\+[ ._-]*gaming\|hdr10[ ._-]*plus[ ._-]*gaming)(?![a-z0-9])` |
| ALL-I | `v35-all-i` | `(?i)(?:^\|[^a-z0-9])(?:all[ ._-]*intra\|all[ ._-]i)(?![a-z0-9])` |
| LONG GOP | `v35-longgop` | `(?i)(?:^\|[^a-z0-9])(?:long[ ._-]*gop)(?![a-z0-9])` |

## Video Codec（video-codec）· 27 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| HEVC | `c-hevc` | `(?i)\b(hevc\|h[\s._-]?265\|x265)\b` |
| AVC | `c-avc` | `(?i)\b(avc\|h[\s._-]?264\|x264)\b` |
| AV1 | `c-av1` | `(?i)\bav1\b` |
| VVC | `c-vvc` | `(?i)\b(vvc\|h[\s._-]?266\|x266)\b` |
| VP9 | `c-vp9` | `(?i)\b(vp9\|vp-9)\b` |
| VP8 | `c-vp8` | `(?i)\b(vp8\|vp-8)\b` |
| MPEG-2 | `c-mpeg2` | `(?i)\b(mpeg[\s._-]?2\|mp2v)\b` |
| ProRes | `c-prores` | `(?i)\b(prores\|pro[\s._-]?res)\b` |
| MPEG-4 | `c-mpeg4` | `(?i)\b(mpeg-?4 visual\|xvid\|divx)\b` |
| VC-1 | `c-vc1` | `(?i)\bvc-?1\b` |
| Theora | `c-theora` | `(?i)\btheora\b` |
| MJPEG | `c-mjpeg` | `(?i)\bmjpeg\b` |
| H.263 | `c-h263` | `(?i)\bh[.\s_-]?263\b` |
| DivX | `c-divx` | `(?i)\bdivx\b` |
| Xvid | `c-xvid` | `(?i)\bxvid\b` |
| DNxHD | `c-dnxhd` | `(?i)\bdnxhd\b` |
| DNxHR | `c-dnxhr` | `(?i)\bdnxhr\b` |
| CineForm | `v20-cineform` | `(?i)(?:^\|[^a-z0-9])(?:cineform)(?![a-z0-9])` |
| JPEG 2000 | `v20-jpeg2000` | `(?i)(?:^\|[^a-z0-9])(?:jpeg[ ._-]*2000\|j2k)(?![a-z0-9])` |
| FFV1 | `v35-ffv1` | `(?i)(?:^\|[^a-z0-9])(?:ffv1)(?![a-z0-9])` |
| HUFFYUV | `v35-huffyuv` | `(?i)(?:^\|[^a-z0-9])(?:huffyuv)(?![a-z0-9])` |
| LCEVC | `v35-lcevc` | `(?i)(?:^\|[^a-z0-9])(?:lcevc\|mpeg[ ._-]*5[ ._-]*part[ ._-]*2)(?![a-z0-9])` |
| MPEG-5 EVC | `v35-evc` | `(?i)(?:^\|[^a-z0-9])(?:mpeg[ ._-]*5[ ._-]*evc)(?![a-z0-9])` |
| HEVC MAIN 10 | `v35-hevc-main10` | `(?i)(?:^\|[^a-z0-9])(?:hevc[ ._-]*main[ ._-]*10\|h[ ._-]*265[ ._-]*main[ ._-]*10)(?![a-z0-9])` |
| AVC HIGH 10 | `v35-avc-high10` | `(?i)(?:^\|[^a-z0-9])(?:(?:avc\|h[ ._-]*264)[ ._-]*high[ ._-]*10\|hi10p)(?![a-z0-9])` |
| PRORES 4444 | `v35-prores4444` | `(?i)(?:^\|[^a-z0-9])(?:prores[ ._-]*4444)(?![a-z0-9])` |
| PRORES 422 HQ | `v35-prores422hq` | `(?i)(?:^\|[^a-z0-9])(?:prores[ ._-]*422[ ._-]*hq)(?![a-z0-9])` |

## Audio Tech（audio-tech）· 59 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| Dolby Atmos | `a-atmos` | `(?i)(\b(dolby[\s._-]*atmos\|atmos)\b\|杜比全景声\|全景声)` |
| TrueHD | `a-truehd` | `(?i)(\b(truehd\|true[\s._-]*hd\|dolby[\s._-]*truehd)\b\|杜比无损)` |
| Dolby Digital Plus | `a-ddp` | `(?i)(\b(ddp[\s._-]*[0-9][\s._-]*[0-9]\|ddp\|dd\+\|dolby[\s._-]*digital[\s._-]*plus\|e-?ac-?3)(?![a-z])\|杜比数字\+)` |
| Dolby Digital | `a-dd` | `(?i)(\b(dd[\s._-]*[0-9][\s._-]*[0-9]\|dd\|dolby[\s._-]*digital\|ac-?3)(?![\s._-]*plus\|\+\|p\|[a-z])\|杜比数字(?!\+))` |
| DTS:X | `a-dtsx` | `(?i)\b(dts[:\s._-]*x)\b` |
| DTS-HD Master Audio | `a-dtshdma` | `(?i)\b(dts[\s._-]*hd[\s._-]*ma\|dtshd[\s._-]*ma\|dts[\s._-]*hd[\s._-]*master)\b` |
| DTS-HD | `a-dtshd` | `(?i)\b(dts[\s._-]*hd\|dtshd)(?![\s._-]*(ma\|master)\|ma)\b` |
| DTS | `a-dts` | `(?i)\bdts\b(?![\s._:-]*(x\|hd))` |
| FLAC | `a-flac` | `(?i)\bflac\b` |
| LPCM | `a-lpcm` | `(?i)\b(lpcm\|pcm)\b` |
| AAC | `a-aac` | `(?i)\baac\b` |
| 无损音轨 | `a-lossless` | `(?i)(无损\|lossless\|\balac\b\|\bape\b\|\bwav\b)` |
| Opus | `a-opus` | `(?i)\bopus\b` |
| AC-4 | `a-ac4` | `(?i)\bac-?4\b` |
| MP3 | `a-mp3` | `(?i)\bmp3\b` |
| Vorbis | `a-vorbis` | `(?i)\bvorbis\b` |
| ALAC | `a-alac` | `(?i)\balac\b` |
| Monkey’s Audio | `a-ape` | `(?i)\b(monkey.s audio\|ape audio)\b` |
| WAV | `a-wav` | `(?i)\bwav\b` |
| DTS-HD HRA | `a-dtshra` | `(?i)\bdts[\s._-]*hd[\s._-]*(?:hra\|high[\s._-]*resolution)\b` |
| HE-AAC | `a-aache` | `(?i)\bhe[\s._-]*aac\b` |
| AAC-LC | `a-aaclc` | `(?i)\baac[\s._-]*lc\b` |
| MP2 | `a-mp2` | `(?i)\bmp2\b` |
| DSD | `a-dsd` | `(?i)\bdsd(?:64\|128\|256\|512)?\b` |
| AMR | `a-amr` | `(?i)\bamr(?:-nb\|-wb)?\b` |
| WMA | `a-wma` | `(?i)\bwma\b` |
| Hi-Res | `a-hires` | `(?i)\bhi[ _-]*res(?:[ _-]*audio)?\b` |
| Auro-3D | `a-auro3d` | `(?i)\bauro[ _-]*3d\b` |
| DTS Express | `a-dtsexpress` | `(?i)\bdts[ _-]*express\b` |
| E-AC-3 JOC | `a-eac3joc` | `(?i)\be[ _-]*ac[ _-]*3[ _-]*joc\b` |
| 44.1 kHz | `sample-44-1` | `(?i)(?:^\|[^\d.])44\.1\s*k\s*hz\b` |
| 48 kHz | `sample-48` | `(?i)(?:^\|[^\d.])48\s*k\s*hz\b` |
| 88.2 kHz | `sample-88-2` | `(?i)(?:^\|[^\d.])88\.2\s*k\s*hz\b` |
| 96 kHz | `sample-96` | `(?i)(?:^\|[^\d.])96\s*k\s*hz\b` |
| 176.4 kHz | `sample-176-4` | `(?i)(?:^\|[^\d.])176\.4\s*k\s*hz\b` |
| 192 kHz | `sample-192` | `(?i)(?:^\|[^\d.])192\s*k\s*hz\b` |
| 16 Bit Audio | `audio-depth-16` | `(?i)(?:\baudio[ ._-]*16[ ._-]*bit\b\|\b16[ ._-]*bit[ ._-]*(?:audio\|pcm\|flac)\b)` |
| 24 Bit Audio | `audio-depth-24` | `(?i)(?:\baudio[ ._-]*24[ ._-]*bit\b\|\b24[ ._-]*bit[ ._-]*(?:audio\|pcm\|flac)\b)` |
| 32 Bit Audio | `audio-depth-32` | `(?i)(?:\baudio[ ._-]*32[ ._-]*bit\b\|\b32[ ._-]*bit[ ._-]*(?:audio\|pcm\|flac)\b)` |
| DSD64 | `v20-dsd64` | `(?i)(?:^\|[^a-z0-9])(?:dsd[ ._-]*64)(?![a-z0-9])` |
| DSD128 | `v20-dsd128` | `(?i)(?:^\|[^a-z0-9])(?:dsd[ ._-]*128)(?![a-z0-9])` |
| DSD256 | `v20-dsd256` | `(?i)(?:^\|[^a-z0-9])(?:dsd[ ._-]*256)(?![a-z0-9])` |
| MLP | `v20-mlp` | `(?i)(?:^\|[^a-z0-9])(?:meridian[ ._-]*lossless[ ._-]*packing\|mlp)(?![a-z0-9])` |
| MPEG-H Audio | `v20-mpegh` | `(?i)(?:^\|[^a-z0-9])(?:mpeg[ ._-]*h[ ._-]*audio)(?![a-z0-9])` |
| WavPack | `v20-wavpack` | `(?i)(?:^\|[^a-z0-9])(?:wavpack)(?![a-z0-9])` |
| Monkey's Audio | `v20-ape-lossless` | `(?i)(?:^\|[^a-z0-9])(?:monkey.s[ ._-]*audio\|ape[ ._-]*lossless)(?![a-z0-9])` |
| DTS:X PRO | `v36-dts-x-pro` | `(?i)(?:^\|[^a-z0-9])(?:dts[ ._-]*x[ ._-]*pro)(?![a-z0-9])` |
| IMAX DTS:X | `v36-imax-dts` | `(?i)(?:^\|[^a-z0-9])(?:imax[ ._-]*dts[ ._-]*x)(?![a-z0-9])` |
| DOLBY MAT | `v36-dolby-mat` | `(?i)(?:^\|[^a-z0-9])(?:dolby[ ._-]*mat)(?![a-z0-9])` |
| DOLBY SURROUND | `v36-dolby-surround` | `(?i)(?:^\|[^a-z0-9])(?:dolby[ ._-]*surround)(?![a-z0-9])` |
| DTS NEURAL:X | `v36-dts-neural` | `(?i)(?:^\|[^a-z0-9])(?:dts[ ._-]*neural[ ._:-]*x)(?![a-z0-9])` |
| 360 REALITY | `v36-sony360` | `(?i)(?:^\|[^a-z0-9])(?:360[ ._-]*reality[ ._-]*audio)(?![a-z0-9])` |
| AUDIO VIVID | `v36-audio-vivid` | `(?i)(?:^\|[^a-z0-9])(?:audio[ ._-]*vivid\|菁彩声)(?![a-z0-9])` |
| xHE-AAC | `v36-xhe-aac` | `(?i)(?:^\|[^a-z0-9])(?:xhe[ ._-]*aac\|usac)(?![a-z0-9])` |
| ACELP | `v36-acelp` | `(?i)(?:^\|[^a-z0-9])(?:acelp)(?![a-z0-9])` |
| CAF AUDIO | `v36-caf` | `(?i)(?:^\|[^a-z0-9])(?:caf[ ._-]*audio)(?![a-z0-9])` |
| DSD512 | `v36-dsd512` | `(?i)(?:^\|[^a-z0-9])(?:dsd[ ._-]*512)(?![a-z0-9])` |
| 384 kHz | `v36-384khz` | `(?i)(?:^\|[^a-z0-9])(?:384[ ._-]*khz)(?![a-z0-9])` |
| 352.8 kHz | `v36-352khz` | `(?i)(?:^\|[^a-z0-9])(?:352\.8[ ._-]*khz)(?![a-z0-9])` |

## Dolby Vision Profile（dv-profile）· 3 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| Dolby Vision P5 | `dvp5` | `(?i)\b(?:dovi\|dv\|dolby[\s._-]*vision)[\s._-]*(?:p(?:rofile)?[.\s_-]?0?5\|0?5)\b\|\bprofile[.\s_-]?0?5\b` |
| Dolby Vision P7 | `dvp7` | `(?i)\b(?:dovi\|dv\|dolby[\s._-]*vision)[\s._-]*(?:p(?:rofile)?[.\s_-]?0?7\|0?7)\b\|\bprofile[.\s_-]?0?7\b` |
| Dolby Vision P8 | `dvp8` | `(?i)\b(?:dovi\|dv\|dolby[\s._-]*vision)[\s._-]*(?:p(?:rofile)?[.\s_-]?0?8\|0?8)\b\|\bprofile[.\s_-]?0?8\b` |

## Bit Depth（bit-depth）· 5 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 12Bit | `bd-12` | `(?i)\b(12[\s._-]?bit\|12b)\b` |
| 10Bit | `bd-10` | `(?i)\b(10[\s._-]?bit\|10b\|hi10p)\b` |
| 8Bit | `bd-8` | `(?i)\b(8[\s._-]?bit\|8b)\b` |
| 14 BIT | `v32-14bit` | `(?i)(?:^\|[^a-z0-9])(?:14[ ._-]*bit)(?![a-z0-9])` |
| 16 BIT | `v32-16bit` | `(?i)(?:^\|[^a-z0-9])(?:16[ ._-]*bit[ ._-]*(?:video\|color\|colour))(?![a-z0-9])` |

## Audio Channels（audio-channels）· 16 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 7.1.4 Audio | `ch-714` | `(?i)\b7[.\-]1[.\-]4\b` |
| 5.1.4 Audio | `ch-514` | `(?i)\b5[.\-]1[.\-]4\b` |
| 5.1.2 Audio | `ch-512` | `(?i)\b5[.\-]1[.\-]2\b` |
| 7.1 Audio | `ch-71` | `(?i)\b(7\.1\|7-1\|8ch\|8[\s._-]*channel)\b(?![.\-]\d)` |
| 5.1 Audio | `ch-51` | `(?i)\b(5\.1\|5-1\|6ch\|6[\s._-]*channel)\b(?![.\-]\d)` |
| 2.0 Audio | `ch-20` | `(?i)\b2\.0\s*(audio\|ch\|channels)\b` |
| 1.0 Audio | `ch-10` | `(?i)\b1\.0\s*(audio\|ch\|channels)\b` |
| 4.0 Audio | `ch-40` | `(?i)\b(?:4[.]0[\s._-]*(?:audio\|ch)\|4ch\|4[\s._-]*channel)\b` |
| 7.1.2 Audio | `ch-712` | `(?i)\b7[.\-]1[.\-]2\b` |
| 9.1.6 Audio | `ch-916` | `(?i)\b9[.\-]1[.\-]6\b` |
| 3.0 CHANNELS | `ch-30` | `(?i)\b(?:3\.0\s*(?:audio\|ch)\|3ch\|3\s*channels?)\b` |
| 2.1 CHANNELS | `ch-21` | `(?i)\b2\.1\s*(?:audio\|ch)\b` |
| 6.1 SURROUND | `ch-61` | `(?i)\b(?:6\.1\|7ch\|7\s*channels?)\b(?![.-]\d)` |
| 9.1.4 | `v36-714` | `(?i)(?:^\|[^a-z0-9])(?:9\.1\.4)(?![a-z0-9])` |
| 11.1.6 | `v36-916` | `(?i)(?:^\|[^a-z0-9])(?:11\.1\.6)(?![a-z0-9])` |
| 5.2.4 | `v36-512` | `(?i)(?:^\|[^a-z0-9])(?:5\.2\.4)(?![a-z0-9])` |

## 字幕（subtitle）· 19 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 特效字幕 | `sub-fx` | `(特效字幕\|特效字幕组\|ass特效)` |
| 中字 | `sub-zh` | `(?i)(中字\|中文字幕\|简繁\|chs\|cht\|软字幕)` |
| 简中 | `sub-cn` | `(?i)(简中\|简体\|简体中文\|chs\|gb)` |
| 繁中 | `sub-tw` | `(?i)(?:^\|[^简])(繁中\|繁体\|cht\|big5)` |
| 中英 | `sub-en` | `(中英\|简英\|繁英)` |
| 内封 | `sub-in` | `(内封)` |
| 内嵌 | `sub-emb` | `(内嵌)` |
| 外挂 | `sub-ext` | `(外挂)` |
| 英字 | `sub-eng` | `(?i)(英字\|英文字幕\|eng[\s._-]*sub)` |
| 无字幕 | `sub-no` | `(无字幕\|无中字)` |
| 原生中字 | `sub-native` | `原生中字\|原生简繁` |
| PGS | `sub-pgs` | `(?i)\bpgs\b` |
| SRT | `sub-srt` | `(?i)\bsrt\b` |
| ASS 字幕 | `sub-ass` | `(?i)(\bass[\s._-]*sub\b\|ass字幕\|\.ass\b)` |
| WebVTT | `sub-vtt` | `(?i)\b(?:webvtt\|\.vtt)\b` |
| SSA | `sub-ssa` | `(?i)(\.ssa\b\|\bssa[\s._-]*sub\b)` |
| 日文字幕 | `sub-jp` | `(日文字幕\|日语字幕\|日字)` |
| 韩文字幕 | `sub-kr` | `(韩文字幕\|韩语字幕\|韩字)` |
| 多语言字幕 | `sub-multi` | `(?i)(多语言字幕\|多国字幕\|\bmulti[ _-]*subs?\b)` |

## 配音（language）· 15 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 国配 | `lang-cn` | `(?:^\|[^配])(国配\|国语\|中文配音\|普通话)` |
| 台配 | `lang-tw` | `(台配\|台湾配音\|台版国语)` |
| 粤语 | `lang-yue` | `(粤语\|粤配)` |
| 日语 | `lang-jp` | `(日语\|日配)` |
| 韩语 | `lang-kr` | `(韩语\|韩配)` |
| 英语 | `lang-en` | `(英语\|英配)` |
| 双语 | `lang-dual` | `(双语\|中英双语\|简日\|繁日\|中日\|简繁日)` |
| 上译 | `lang-shangyi` | `(上译\|上译国语\|上海电影译制厂)` |
| 长译 | `lang-changyi` | `(长译\|长译国语\|长春电影译制厂)` |
| 法语 | `lang-fr` | `(法语\|法配)` |
| 德语 | `lang-de` | `(德语\|德配)` |
| 西班牙语 | `lang-es` | `(西班牙语\|西语配音)` |
| 意大利语 | `lang-it` | `(意大利语\|意语配音)` |
| 泰语 | `lang-th` | `(泰语\|泰配)` |
| 俄语 | `lang-ru` | `(俄语\|俄配)` |

## 其他（misc）· 42 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 3D | `m-3d` | `(?i)\b3d\b` |
| 未删减 | `m-uncut` | `(未删减\|无删减\|完整版)` |
| 导演剪辑 | `m-director` | `(?i)(导演剪辑\|加长版\|\bextended\b)` |
| 高帧率 | `m-hfr` | `(?i)(高帧率\|\b(60\|120)fps\b)` |
| 臻彩 | `m-zhencai` | `(臻彩\|臻彩视听)` |
| 完结 | `m-complete` | `(完结\|全集\|全季\|已完结)` |
| 热更 | `m-hot` | `(热更\|更新中\|连载\|追更)` |
| MKV | `m-mkv` | `(?i)\b(mkv)\b` |
| MP4 | `m-mp4` | `(?i)\b(mp4)\b` |
| 修复版 | `m-restored` | `(?i)(修复版\|\brestored\b)` |
| 重制版 | `m-remastered` | `(?i)(重制版\|\bremastered\b)` |
| 院线版 | `m-theatrical` | `(?i)(院线版\|theatrical[ ._-]*cut)` |
| 收藏版 | `m-collectors` | `(?i)(收藏版\|collector.s[ ._-]*edition)` |
| 加长版 | `m-extended` | `(?i)(加长版\|extended[ ._-]*cut)` |
| MPEG-TS | `m-ts` | `(?i)\bmpeg[ ._-]*ts\b` |
| WebM | `m-webm` | `(?i)\bwebm\b` |
| 3D SBS | `m-sbs` | `(?i)\b(?:3d[\s._-]*sbs\|half[\s._-]*sbs\|full[\s._-]*sbs)\b` |
| 3D OU | `m-ou` | `(?i)\b(?:3d[\s._-]*ou\|half[\s._-]*ou\|full[\s._-]*ou)\b` |
| AVI | `m-avi` | `(?i)\bavi\b` |
| MOV | `m-mov` | `(?i)\bmov\b` |
| M2TS | `m-m2ts` | `(?i)\bm2ts\b` |
| FLV | `m-flv` | `(?i)\bflv\b` |
| ASF | `m-asf` | `(?i)\basf\b` |
| 3GP | `m-3gp` | `(?i)\b3gp\b` |
| OGG | `m-ogg` | `(?i)\bogg\b` |
| VOB | `m-vob` | `(?i)\bvob\b` |
| WMV | `m-wmv` | `(?i)\bwmv\b` |
| 原生4K | `m-native4k` | `(?i)(原生4k\|\bnative[ _-]*4k\b)` |
| 4K 修复 | `m-restored4k` | `(?i)(4k[ _-]*修复\|\b4k[ _-]*restor(?:ed\|ation)\b)` |
| 8K 修复 | `m-restored8k` | `(?i)(8k[ _-]*修复\|\b8k[ _-]*restor(?:ed\|ation)\b)` |
| 35mm | `m-film35` | `(?i)\b35[ _-]*mm\b` |
| 70mm | `m-film70` | `(?i)\b70[ _-]*mm\b` |
| IMAX 70mm | `m-imax70` | `(?i)\bimax[ _-]*70[ _-]*mm\b` |
| 16:9 | `ratio-16-9` | `(?i)(?:^\|[^\d.])16:9(?![\d.])` |
| 21:9 | `ratio-21-9` | `(?i)(?:^\|[^\d.])21:9(?![\d.])` |
| 4:3 | `ratio-4-3` | `(?i)(?:^\|[^\d.])4:3(?![\d.])` |
| 2.39:1 | `ratio-2-39-1` | `(?i)(?:^\|[^\d.])2\.39:1(?![\d.])` |
| 2.35:1 | `ratio-2-35-1` | `(?i)(?:^\|[^\d.])2\.35:1(?![\d.])` |
| 1.43:1 | `v34-143` | `(?i)(?:^\|[^a-z0-9])(?:1\.43:1)(?![a-z0-9])` |
| 1.90:1 | `v34-190` | `(?i)(?:^\|[^a-z0-9])(?:1\.90:1)(?![a-z0-9])` |
| 1.85:1 | `v34-185` | `(?i)(?:^\|[^a-z0-9])(?:1\.85:1)(?![a-z0-9])` |
| 2.66:1 | `v34-266` | `(?i)(?:^\|[^a-z0-9])(?:2\.66:1)(?![a-z0-9])` |

## 发行版本（edition）· 60 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| CC标准收藏 | `ed-cc` | `(?i)(CC标准收藏\|标准收藏\|cc版\|\bcriterion\b)` |
| 箭影 | `ed-arrow` | `(箭影\|箭影版)` |
| 碟影 | `ed-dieying` | `(碟影\|碟影版)` |
| 港版 | `ed-hk` | `港版` |
| 台版 | `ed-tw` | `台版` |
| 日版 | `ed-jp` | `日版` |
| 美版 | `ed-us` | `美版` |
| 英版 | `ed-uk` | `英版` |
| 德版 | `ed-de` | `德版` |
| 法版 | `ed-fr` | `法版` |
| 欧版 | `ed-eu` | `欧版` |
| 韩版 | `ed-kr` | `韩版` |
| 全区版 | `ed-allregion` | `全区版\|国际版` |
| 澳版 | `ed-au` | `澳版` |
| 意版 | `ed-it` | `意版` |
| 西版 | `ed-es` | `西版` |
| MOC | `ed-moc` | `(?i)moc版` |
| 华录版 | `ed-hualu` | `华录版` |
| 国盘 | `ed-cn` | `国盘\|国行` |
| SteelBook | `ed-steelbook` | `(?i)(\bsteel[\s._-]*book\b\|铁盒版)` |
| 周年纪念版 | `ed-anniversary` | `(?i)(周年纪念版\|\banniversary[\s._-]*edition\b)` |
| 豪华版 | `ed-deluxe` | `(?i)(豪华版\|\bdeluxe[\s._-]*edition\b)` |
| 限量版 | `ed-limited` | `(?i)(限量版\|\blimited[\s._-]*edition\b)` |
| Final Cut | `ed-finalcut` | `(?i)(\bfinal[\s._-]*cut\b\|最终剪辑版)` |
| 特别版 | `ed-special` | `(?i)(特别版\|\bspecial[\s._-]*edition\b)` |
| Kino Lorber | `ed-kino` | `(?i)\bkino[\s._-]*lorber\b` |
| Shout Factory | `ed-shout` | `(?i)\bshout[\s._-]*factory\b` |
| Eureka | `ed-eureka` | `(?i)(\beureka[\s._-]*video\b\|\bmasters[\s._-]*of[\s._-]*cinema\b)` |
| Second Run | `ed-secondrun` | `(?i)\bsecond[\s._-]*run[\s._-]*(?:edition\|dvd\|bluray)\b` |
| Open Matte | `edition-openmatte-v19` | `(?i)\bopen[ ._-]*matte\b` |
| 黑白版 | `edition-bw-v19` | `(?i)(黑白版\|\bblack[ ._-]*(?:and\|&)[ ._-]*white\b\|\bmonochrome\b)` |
| 彩色修复版 | `edition-colorized-v19` | `(?i)(彩色修复版\|\bcolori[sz]ed\b)` |
| Festival Cut | `v20-festival-cut` | `(?i)(?:^\|[^a-z0-9])(?:festival[ ._-]*cut)(?![a-z0-9])` |
| Preview Cut | `v20-preview-cut` | `(?i)(?:^\|[^a-z0-9])(?:preview[ ._-]*cut)(?![a-z0-9])` |
| Workprint | `v20-workprint` | `(?i)(?:^\|[^a-z0-9])(?:workprint)(?![a-z0-9])` |
| Roadshow Edition | `v20-roadshow` | `(?i)(?:^\|[^a-z0-9])(?:roadshow[ ._-]*edition)(?![a-z0-9])` |
| Silent Film | `v20-silent-film` | `(?i)(?:^\|[^a-z0-9])(?:silent[ ._-]*film)(?![a-z0-9])` |
| Original Cut | `v20-original-cut` | `(?i)(?:^\|[^a-z0-9])(?:original[ ._-]*cut)(?![a-z0-9])` |
| TV Cut | `v20-tv-cut` | `(?i)(?:^\|[^a-z0-9])(?:tv[ ._-]*cut)(?![a-z0-9])` |
| MediaBook | `v22-mediabook` | `(?i)(?:^\|[^a-z0-9])(?:media[ ._-]*book)(?![a-z0-9])` |
| Digipak | `v22-digipak` | `(?i)(?:^\|[^a-z0-9])(?:digi[ ._-]*pak)(?![a-z0-9])` |
| Box Set | `v22-boxset` | `(?i)(?:^\|[^a-z0-9])(?:box[ ._-]*set\|盒装收藏版)(?![a-z0-9])` |
| Deluxe Collector | `v22-deluxe-collector` | `(?i)(?:^\|[^a-z0-9])(?:deluxe[ ._-]*collector)(?![a-z0-9])` |
| Criterion 4K | `v22-criterion-4k` | `(?i)(?:^\|[^a-z0-9])(?:criterion[ ._-]*4k)(?![a-z0-9])` |
| Theatrical Restoration | `v22-theatrical-restoration` | `(?i)(?:^\|[^a-z0-9])(?:theatrical[ ._-]*restoration\|院线修复版)(?![a-z0-9])` |
| Digital Restoration | `v22-digital-restoration` | `(?i)(?:^\|[^a-z0-9])(?:digital[ ._-]*restoration\|数字修复版)(?![a-z0-9])` |
| 2K修复 | `v22-2k-restoration` | `(?i)(?:^\|[^a-z0-9])(?:2k[ ._-]*(?:restoration\|restored\|修复))(?![a-z0-9])` |
| Original Negative Scan | `v22-negative-scan` | `(?i)(?:^\|[^a-z0-9])(?:original[ ._-]*negative[ ._-]*scan\|原始底片扫描)(?![a-z0-9])` |
| New Transfer | `v22-new-transfer` | `(?i)(?:^\|[^a-z0-9])(?:new[ ._-]*transfer)(?![a-z0-9])` |
| Uncut Restored | `v22-uncut-restored` | `(?i)(?:^\|[^a-z0-9])(?:uncut[ ._-]*restored)(?![a-z0-9])` |
| Festival Restoration | `v22-festival-restoration` | `(?i)(?:^\|[^a-z0-9])(?:festival[ ._-]*restoration)(?![a-z0-9])` |
| AI 修复 | `v33-ai-restore` | `(?i)(?:^\|[^a-z0-9])(?:ai[ ._-]*修复\|ai[ ._-]*restoration)(?![a-z0-9])` |
| VINEGAR SYNDROME | `v37-vinegar` | `(?i)(?:^\|[^a-z0-9])(?:vinegar[ ._-]*syndrome)(?![a-z0-9])` |
| SEVERIN FILMS | `v37-severin` | `(?i)(?:^\|[^a-z0-9])(?:severin[ ._-]*films)(?![a-z0-9])` |
| INDICATOR | `v37-indicator` | `(?i)(?:^\|[^a-z0-9])(?:powerhouse[ ._-]*films\|indicator[ ._-]*(?:edition\|blu[ ._-]*ray))(?![a-z0-9])` |
| 88 FILMS | `v37-88films` | `(?i)(?:^\|[^a-z0-9])(?:88[ ._-]*films)(?![a-z0-9])` |
| RADIANCE FILMS | `v37-radiance` | `(?i)(?:^\|[^a-z0-9])(?:radiance[ ._-]*films)(?![a-z0-9])` |
| UMBRELLA | `v37-umbrella` | `(?i)(?:^\|[^a-z0-9])(?:umbrella[ ._-]*entertainment)(?![a-z0-9])` |
| 4K MEDIABOOK | `v37-mediabook4k` | `(?i)(?:^\|[^a-z0-9])(?:4k[ ._-]*mediabook\|mediabook[ ._-]*4k)(?![a-z0-9])` |
| 4K 纪念版 | `v37-anniversary4k` | `(?i)(?:^\|[^a-z0-9])(?:4k[ ._-]*周年纪念版\|4k[ ._-]*anniversary[ ._-]*edition)(?![a-z0-9])` |

## Frame Rate（epx-fps）· 18 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 120 FPS | `epx-custom_fps_120` | `(?i)\b119\.880?(?:[\s._-]*fps)?\b\|\b120(?:\.0+)?[\s._-]*fps\b\|\b120\.0{1,3}\b\|\b120p\b\|\b(?:4k\|2160p?\|1080p?\|720p?)[\s._-]*120(?:p\|fps)?\b` |
| 60 FPS | `epx-custom_fps_60` | `(?i)\b59\.940?(?:[\s._-]*fps)?\b\|\b60(?:\.0+)?[\s._-]*fps\b\|\b60\.0{1,3}\b\|\b60p\b\|\b(?:4k\|2160p?\|1080p?\|720p?)[\s._-]*60(?:p\|fps)?\b` |
| 25 FPS | `epx-custom_fps_25` | `(?i)\b25(?:\.0+)?[\s._-]*fps\b\|\b25\.0{1,3}\b\|\b25p\b\|\b(?:4k\|2160p?\|1080p?\|720p?)[\s._-]*25(?:p\|fps)?\b` |
| 24 FPS | `epx-custom_fps_24` | `(?i)\b(?:23\.(?:97[68]?\|980?)\|24\.(?:97[568]\|980?))(?:[\s._-]*fps)?\b\|\b24(?:\.0+)?[\s._-]*fps\b\|\b24\.0{1,3}\b\|\b24p\b\|\b(?:4k\|2160p?\|1080p?\|720p?)[\s._-]*24(?:p\|fps)?\b` |
| 30 FPS | `epx-custom_fps_30` | `(?i)\b29\.970?(?:[\s._-]*fps)?\b\|\b30(?:\.0+)?[\s._-]*fps\b\|\b30\.0{1,3}\b\|\b30p\b\|\b(?:4k\|2160p?\|1080p?\|720p?)[\s._-]*30(?:p\|fps)?\b` |
| 50 FPS | `epx-custom_fps_50` | `(?i)\b50(?:\.0+)?[\s._-]*fps\b\|\b50\.0{1,3}\b\|\b50p\b\|\b(?:4k\|2160p?\|1080p?\|720p?)[\s._-]*50(?:p\|fps)?\b` |
| 48 FPS | `epx-custom_fps_48` | `(?i)\b48\s*fps\b` |
| 90 FPS | `epx-custom_fps_90` | `(?i)\b90\s*fps\b` |
| 100 FPS | `epx-custom_fps_100` | `(?i)\b100\s*fps\b` |
| 23.976 FPS | `epx-custom_fps_23_976` | `(?i)\b23\.976\s*fps\b` |
| 29.97 FPS | `epx-custom_fps_29_97` | `(?i)\b29\.97\s*fps\b` |
| 59.94 FPS | `epx-custom_fps_59_94` | `(?i)\b59\.94\s*fps\b` |
| 15 FPS | `epx-custom_fps_15` | `(?i)\b15\s*fps\b` |
| 20 FPS | `epx-custom_fps_20` | `(?i)\b20\s*fps\b` |
| 240 FPS | `epx-custom_fps_240` | `(?i)\b240\s*fps\b` |
| HFR | `v32-hfr` | `(?i)(?:^\|[^a-z0-9])(?:hfr\|high[ ._-]*frame[ ._-]*rate)(?![a-z0-9])` |
| 144 FPS | `v32-144fps` | `(?i)(?:^\|[^a-z0-9])(?:144[ ._-]*fps)(?![a-z0-9])` |
| 165 FPS | `v32-165fps` | `(?i)(?:^\|[^a-z0-9])(?:165[ ._-]*fps)(?![a-z0-9])` |

## 评分（ratings）· 3 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 豆瓣9.0+ | `v46-ratings-1` | `(?i)(?:豆瓣(?:评分)?[ :：=_-]*(?:9(?:[.][0-9]+)?\|10(?:[.]0+)?)(?![0-9]\|[.][0-9]))` |
| IMDb8.5+ | `v46-ratings-2` | `(?i)(?:IMDb(?:评分)?[ :：=_-]*(?:8[.][5-9][0-9]*\|9(?:[.][0-9]+)?\|10(?:[.]0+)?)(?![0-9]\|[.][0-9]))` |
| 烂番茄95%+ | `v46-ratings-3` | `(?i)(?:(?:烂番茄\|Rotten Tomatoes)(?:评分)?[ :：=_-]*(?:9[5-9]\|100)[ ]*[%％](?![0-9]\|[.][0-9]))` |

## 国家与地区（region）· 6 条

| 名称 | ID | 匹配规则 |
|---|---|---|
| 中国大陆 | `v46-region-1` | `(?i)(?:(?:国家\|地区\|产地\|制片国家/地区\|country)[ ：:._-]*(?:中国大陆\|大陆\|中国内地)(?![配语字])\|[【「](?:中国大陆\|大陆\|中国内地)[】」])` |
| 中国香港 | `v46-region-2` | `(?i)(?:(?:国家\|地区\|产地\|制片国家/地区\|country)[ ：:._-]*(?:中国香港\|香港)(?![配语字])\|[【「](?:中国香港\|香港)[】」])` |
| 中国台湾 | `v46-region-3` | `(?i)(?:(?:国家\|地区\|产地\|制片国家/地区\|country)[ ：:._-]*(?:中国台湾\|台湾)(?![配语字])\|[【「](?:中国台湾\|台湾)[】」])` |
| 美国 | `v46-region-4` | `(?i)(?:(?:国家\|地区\|产地\|制片国家/地区\|country)[ ：:._-]*(?:美国)(?![配语字])\|[【「](?:美国)[】」])` |
| 日本 | `v46-region-5` | `(?i)(?:(?:国家\|地区\|产地\|制片国家/地区\|country)[ ：:._-]*(?:日本)(?![配语字])\|[【「](?:日本)[】」])` |
| 韩国 | `v46-region-6` | `(?i)(?:(?:国家\|地区\|产地\|制片国家/地区\|country)[ ：:._-]*(?:韩国)(?![配语字])\|[【「](?:韩国)[】」])` |
