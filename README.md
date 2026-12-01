# ss_qx_plan

个人自用的 Quantumult X 分流配置 —— 基于「墨鱼自用QX配置 2.0」做了一轮重构与精简。

> ⚠️ 本仓库是**个人自用版本**，不是墨鱼官方发布，也**未获原作者授权**。
> 想要原版请去：<https://ddgksf2013.top/Profile/QuantumultX.conf>

---

## 这套配置的逻辑，两行说清

```ini
geoip, cn, direct     # 国内 IP 直连
final, proxy          # 其余全部出国
```

就这两行。国内网站直接放行，其余一切走代理。**不再维护「国外网站白名单」** —— 国外冒出新站点，它自己就会走代理，不需要改配置。

---

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `QuantumultX.conf` | 主配置（**公开版，已脱敏**，见下方「注意事项 1」） |
| `docs/` | 6 份中文文档：使用说明 / 规则总清单 / 导入后验证清单 / 体检与优化方案 / 去广告清单与卡顿排查 / 版本对比 |
| `rules/` | `domestic-direct.list` —— 早期抽出的国产直连白名单。当前主配置已不需要，可单独引用，见下方说明 |
| `icons/` | 自绘图标：AI / VPN / 交易所三组图标 + `flags/` 国家图标补充包 24 国 |

## 来源与致谢

本配置基于 [@ddgksf2013](https://github.com/ddgksf2013)（墨鱼手记）的
**「墨鱼自用QX配置 2.0」** 修改而成：

- 原配置：<https://ddgksf2013.top/Profile/QuantumultX.conf>
- TG 频道：[@ddgksf2021](https://t.me/ddgksf2021)

配置中另外引用了以下作者的成果：

- **图标**：[Orz-3](https://github.com/Orz-3/mini)、[Koolson](https://github.com/Koolson/Qure)
- **分流规则**：[blackmatrix7](https://github.com/blackmatrix7/ios_rule_script)、[ConnersHua](https://github.com/ConnersHua/RuleGo)、[Cats-Team](https://github.com/Cats-Team/AdRules)、[VirgilClyne](https://github.com/VirgilClyne)
- **脚本 / 重写**：[chavyleung](https://github.com/chavyleung/scripts)、[KOP-XIAO](https://github.com/KOP-XIAO/QuantumultX)

**原配置及上述各项资源，版权归各自作者所有。本仓库仅为个人自用定制版，禁止任何商业用途。**

---

## 相对上一版改了什么

对照基线：仓库 2026-09-26 那份 `QuantumultX.conf`（853 行 / 16 个策略组 / 90 条本地规则）。

| # | 主题 | 改动 |
| --- | --- | --- |
| 1 | **兜底反转**（最重要） | `final, direct` → `final, proxy`。旧写法只代理名单内站点，名单外一律直连，导致大量国外站点打不开且难以察觉。反过来之后自愈 |
| 2 | 策略组 16 → 9 | 全部为 `static` 手动组，**没有任何 `url-latency-benchmark` 测速组**。理由见下方「为什么不放自动测速组」 |
| 3 | 删除空转组 | `Soul`（不再使用）、`兜底分流`（无规则引用） |
| 4 | 合并重复组 | 「全球加速」与「代理应用」成员完全一样，合并为 `VPN` |
| 5 | 地区组精简 | 10 个测速地区组 → 5 个手动地区组（美国 / 香港 / 日本 / 台湾 / 狮城）+ 1 个 `其他节点` 兜底组 |
| 6 | 本地规则 90 → 58 | 删掉大量「以防万一」式白名单，只留实际在用的 |
| 7 | 输入法 / 语音白名单精简 | 旧版按搜狗 / 讯飞 / 百度 / 手心 / QQ 五家铺了 20 多行。实测「广告终结者」的 21.9 万条 reject 清单后确认：实际在用的微信输入法与豆包输入法**一条都没被封**，白名单全部移除 |
| 8 | 国产 AI 白名单精简 | 23 条 → 8 条，只留豆包 / DeepSeek / Kimi / 智谱 / 千问 |
| 9 | 规则集顺序调整 | `Ai-All-In-One` 提到广告规则之前，否则 Meta 系登录域名会被 reject |
| 10 | 放行 HTTP/3 | `udp_drop_list` 去掉 `443`，只保留 `STUN, QUIC` |
| 11 | 注释重写 | 删掉历史改动记录，只留「为什么这么设计」 |
| 12 | 图标自备 | AI / VPN / 交易所三个组用自绘图标，托管在 `icons/`，走 raw 直链 |

> 完整的逐条对照（含行数、策略组、本地规则的精确数字）见
> [`docs/2026-12-01-迭代日志.html`](docs/2026-12-01-迭代日志.html)。

---

## 策略组一览（9 个）

| 组 | 管什么 | 默认出口 |
| --- | --- | --- |
| **VPN** | 所有需要出国的流量：X / Telegram / YouTube / Twitch / Discord / Instagram / Threads / GitHub，以及约 500 条被墙站点 | 美国节点 |
| **AI** | ChatGPT / Claude / Gemini / Muse 等 | 美国节点 |
| **交易所** | 币安 / OKX / Bybit / Bitget / BitKeep | `direct`（建议保持） |
| 美国 / 香港 / 日本 / 台湾 / 狮城 | 按节点名关键词自动归集，点进去选具体机器 | — |
| **其他节点** | 名字里不含上面五地关键词的节点全收进来（韩 / 英 / 马 / 德 / 土 / 俄…） | — |

功能组成员的排列统一为：**美国 → 香港 → 日本 → 台湾 → 狮城 → 其他节点 → proxy / direct**。

### 为什么不放自动测速组

选哪台就是哪台，节点挂了要手动点一下。这是有意的取舍：

- 自动切换会让**出口 IP 跳来跳去**，ChatGPT 和加密货币交易所都会因此触发风控
- 测速结果和实际体验经常不一致，最终还是要手动挑

---

## 怎么用

### 方式一 · 订阅导入（推荐）

1. 打开 Quantumult X → 「设置」→「配置文件」→「导入」
2. 粘贴地址：

```
https://raw.githubusercontent.com/peqw0312/ss_qx_plan/main/QuantumultX.conf
```

> 国内网络直连 `raw.githubusercontent.com` 可能失败，可加加速前缀：
> `https://ghproxy.net/https://raw.githubusercontent.com/peqw0312/ss_qx_plan/main/QuantumultX.conf`

### 方式二 · 手动复制

把 `QuantumultX.conf` 内容整体复制，粘贴进 Quantumult X 的配置文件编辑器。

---

## 注意事项

### 1. 仓库里这份配置是脱敏的

`QuantumultX.conf` 是**公开版**，导入前有两处要自己补：

| 被移除的内容 | 位置 | 原因 |
| --- | --- | --- |
| 节点订阅地址 | `[server_remote]` | 链接内含专属 token，公开会被人蹭流量 |
| `passphrase` 与 `p12` | `[mitm]` | p12 内含 CA 私钥，不应公开 |

补法：打开自己在用的配置，把这几行整段复制过去即可，不用重装证书。**只当作结构参考的话完全不用管。**

### 2. 本仓库不含任何节点

`[server_local]` 与 `[server_remote]` **都是空的** —— 节点请自行添加。

这既是隐私考虑，也是一条底线：**任何情况下都不要把节点或订阅链接提交进本仓库**。一旦提交，即使之后删除，git 历史里仍然翻得出来。

### 3. 地区组靠关键词匹配节点名

`其他节点` 用的是排除式正则：名字里不含 `港 / 台 / 日 / 新 / 美` 等关键词的节点，全部归入这里。前五个地区组各带排除段，保证一个节点只进一个组。

**如果你的节点命名习惯不同，需要改对应的 `server-tag-regex`**，否则该组会是空的。配置里每个组上方都有一行注释，写明它匹配哪些关键词。

### 4. 输入法语音失灵 / AI 一直转圈

这类症状几乎总是**去广告规则误伤了功能域**，而不是分流走错。

`rules/domestic-direct.list` 是早期为此准备的直连白名单（搜狗 / 讯飞 / 百度 / 手心 / QQ 输入法 + 国产 AI）。当前主配置已不需要它 —— 实测确认在用的两家输入法不在拦截清单里。

如果确实遇到问题，两种做法：

```ini
# 做法一：把整段 host-suffix 拷进 [filter_local]（最稳，本地规则永远优先）
host-suffix, qq.com, direct
```

```ini
# 做法二：单独引用那个文件（要排在去广告规则集之前，否则等于没写）
[filter_remote]
https://raw.githubusercontent.com/peqw0312/ss_qx_plan/main/rules/domestic-direct.list, tag=国产直连, force-policy=direct, update-interval=604800, enabled=true
```

代价是腾讯系 App 里少量广告会回来。

### 5. 分不清「卡」是谁的锅

先跑一遍 `docs/圈X导入后验证清单.html`，里面有针对性排查步骤。

---

## 目录结构

```
ss_qx_plan/
├── QuantumultX.conf            主配置（公开版，已脱敏）
├── README.md
├── docs/
│   ├── 圈X定制版使用说明.html
│   ├── 圈X规则总清单.html
│   ├── 圈X导入后验证清单.html
│   ├── 圈X体检与优化方案.html
│   ├── 墨鱼2.0去广告清单与卡顿排查.html
│   └── 2026-12-01-迭代日志.html       ← 新旧版本对比
├── rules/
│   └── domestic-direct.list            ← 早期直连白名单（主配置已不使用）
└── icons/
    ├── ai.png                         AI 组图标
    ├── vpn.png                        VPN 组图标
    ├── crypto.png                     交易所组图标
    └── flags/                         国家图标补充包（24 国，108×108 方版）
```

## 改图标

圈X 的策略组图标有三条硬规矩，不满足就显示空白或灰块：

| 规矩 | 表现 |
| --- | --- |
| 只认位图 | 放 SVG 进去显示空白 |
| 必须是 **144×144** PNG | 尺寸超了显示灰块 |
| 地址手机必须能访问 | 电脑 `curl` 返回 200 不代表手机能加载 —— 电脑可能走了代理 |

所以图标统一放本仓库 `icons/` 目录，用 raw 直链。换图只需同名覆盖上传，配置文件一个字都不用改。

```ini
static=交易所, direct, 美国节点, …, img-url=https://raw.githubusercontent.com/peqw0312/ss_qx_plan/main/icons/crypto.png
```

### 国家图标补充包（24 国）

`icons/flags/` 是 24 个方版国家/地区图标（108×108 PNG），用来补齐
[Orz-3/mini](https://github.com/Orz-3/mini) 图标库里缺失的国家 ——
它那 336 个图标里国家/地区类只有 17 个，**南美 / 中美 / 加勒比 / 欧洲小国基本空白**，
想给「巴西节点」配个同风格图标都找不到。

覆盖范围：**南美 12 国 + 中美与加勒比 4 国 + 欧洲小国 8 国**，
规格、光泽、外轮廓都与 Orz-3 同源。

![国家图标库预览](icons/flags/_preview-24-countries.png)

```ini
static=巴西节点, img-url=https://raw.githubusercontent.com/peqw0312/ss_qx_plan/main/icons/flags/BR.png, 节点1, 节点2
```

⚠️ Quantumult X 的 `img-url=` **只接受公网地址**，不能填本地路径 —— 所以这批图标挂在 GitHub 上正好能用。
完整清单、规格与许可说明见 [`icons/flags/README.md`](icons/flags/README.md)。

---

## 说明

个人自用配置，**不保证长期可用，也不承诺处理 issue**。

Quantumult X 的版本更新、各 App 的域名变化、远程规则集的新增改动，
都可能让某条规则失效。遇到问题请优先参考 `docs/` 里的文档自行排查。
