# 抖音去广告 · Loon 插件

一个 iOS [Loon](https://loon0x00.github.io/LoonManual/) 插件，去除 **抖音 / 抖音极速版** 的各类广告：

- 刷视频时插入的**广告推荐视频**
- 看**视频合集 / 短剧合集**时下滑触发的**强制观看广告视频**
- 开屏与信息流中的**穿山甲 / 巨量引擎**广告素材与投放请求
- 广告相关的埋点上报

## 工作原理

抖音信息流广告素材与正常视频**共用同一 CDN**（`douyinvod.com` / `douyinpic.com`），无法按域名区分，因此采用三层拦截：

| 层 | 段 | 作用 | 是否需要 MitM |
|---|---|---|---|
| 域名拦截 | `[Rule]` | 拦截穿山甲 / 巨量广告 SDK、投放平台、广告 API 集群、素材 CDN、埋点域名 | 否 |
| 响应体过滤 | `[Rewrite]` | 递归清扫接口响应，剔除任意数组容器中的广告条目 | 是 |
| 广告接口 | `[Map Local]` | 对 `/api/ad/`、`/aweme/v1/ad/`、`/series/ad/` 广告下发接口返回 `{}` | 是 |

响应体过滤不绑定固定键名：脚本递归遍历整个 JSON（最多 10 层），对**任何数组**里的广告对象做剔除，因此信息流 `aweme_list`、短剧 / 合集切集用的 `series_aweme_list` / `episode_list` / `mix_aweme_list` 等容器都能覆盖。判定依据：

- 标记字段：`is_ads`、`is_ad`、`has_ad`、`is_advertisement`（兼容 `true` 与 `1` 两种下发形式）
- 载荷字段：`ad_info`、`raw_ad_data`、`ad_candidates`、`ad_aweme_source`、`ad_data`、`ad_extra`（非空才判定）
- 推广字段：`commerce_top_labels`、`simple_promotions`、`promotions`（非空数组）
- 通用兜底：键名含 `ad` / `ads` 片段（如 `is_insert_ad`、`ad_type`）且值非空
- 包装体：`{aweme: {...}}`、`{item: {...}}` 这样的卡片包装，会递归检查内层对象

被剔除的条目不会下发，从而不下载、不解码整条广告视频。无广告时响应原样放行，不改动其他字段。

## 导入方式

### 方式一：从链接导入（推荐）

在 Loon 中：**配置 → 插件 → `+`**，粘贴下面的链接：

```
https://raw.githubusercontent.com/xiaoyinge/Loon-Douyin-AdBlock/main/抖音去广告.plugin
```

> 若 GitHub 访问不畅，可将 `raw.githubusercontent.com` 替换为 `cdn.jsdelivr.net/gh/xiaoyinge/Loon-Douyin-AdBlock@main/抖音去广告.plugin`。

### 方式二：本地文件导入

将 `抖音去广告.plugin` 保存到设备后，在 Loon **配置 → 插件 → `+`** 中从本地选择该文件导入。

## MitM 设置（必需）

`[Rewrite]` 和 `[Map Local]` 需要解密抖音主 API 域名。在 Loon 中：

1. **工具 → MitM**，确认 `*.amemv.com`、`aweme.snssdk.com`、`zlink.ugsdk.cn` 在 hostname 列表中。插件已自动追加，也可手动确认。
2. 按 Loon 提示生成并安装 CA 证书：**设置 → 通用 → VPN与设备管理** 安装描述文件，再进入 **设置 → 通用 → 关于本机 → 证书信任设置** 开启完全信任。

## 功能开关与降级

- 若抖音启用**证书固定（SSL Pinning）**，开启 MitM 后可能出现打不开 / 一直转圈。此时删除 `[MITM]` 及 `[Rewrite]`、`[Map Local]` 段，仅保留 `[Rule]` 段——域名拦截仍能拿到大部分收益。
- 埋点 / 日志上报拦截对去广告帮助很小，若担心误伤可注释 `[Rule]` 中「埋点 / 日志上报」部分。

## 文件说明

- `抖音去广告.plugin` — Loon 插件主体。
- `README.md` — 本说明。

## 抓包与诊断

抖音 / 极速版用 ttnet 网络栈，下发的网络配置里 `ttnet_quic_enabled=1`，`api5-normal*`、`ads5-normal-*` 等接口域默认走 QUIC（UDP）。Loon 的 MitM / Rewrite 和「抓包」只能看到 TCP/TLS，拿不到 QUIC 流量；开启抓包后还会和 App 自带的 HTTPDNS、QUIC 抢连接，表现就是抖音提示无网络。所以抓包不是可靠的排查手段。

插件内置诊断日志，不依赖抓包：`[Rewrite]` 脚本开头的 `DBG` 默认是 `true`。

- 命中广告条目：`[DYXJ] drop <n> ad item(s) @ <url> keys=<首条字段名>`
- 短剧 / 合集 / mix 接口未命中：`[DYXJ] keys <url> :: [条目数]{首条字段名}`

复现步骤：Loon → 日志，过滤 `DYXJ`；进短剧连切几集；把这几行复制出来。日志会直接给出接口路径、响应结构、广告条目字段。定位清楚后把 `DBG` 改成 `false` 静音。

另外，ttnet 配置里 `ad.zijieapi.com` / `ads5-normal.zijieapi.com` 会被 IDC 改写为 `ads5-normal-lf.zijieapi.com` 这类带 region 后缀的真实域名（lf/hl/lq/hj/jj/zjg），插件已用 `^ads\d+-normal(-[a-z0-9]+)?\.zijieapi\.com$` 拦截；广告素材域 `p3-ad.byteimg.com` / `p3-ad-sign.byteimg.com` / `p6-ad.byteimg.com` 用 `^p\d+-ad(-sign)?\.byteimg\.com$` 一并拦。

## 更新与适配

抖音版本更新后广告字段可能变化，或广告出现在插件未匹配的接口上。若广告仍出现，按下面顺序查：

1. 不抓包：用上面的 `[DYXJ]` 日志。切集时没有 `drop` 行但有 `keys` 行，说明字段没识别出来，按 `keys` 里的字段名补 `isAd()`；连 `keys` 行都没有，说明该接口不在 `[Rewrite]` 匹配范围或走了 QUIC。
2. 若接口路径不在 `[Rewrite]` 匹配范围（`aweme` / `api` / `series` / `episode` / `mix` / `collection` / `feed` / `ad`），补路径；若域名不在 MitM 列表，追加到 `[MITM]`（只加承载该接口的单个域，不要扩大到 `*.snssdk.com` 这种通配）。
3. 若接口走 QUIC，Rewrite 和 MitM 都看不到：优先用 `[Rule]` 按域名拦广告 API（`ads*` / `ad.zijieapi.com`），或查 Loon 是否有阻断 QUIC / HTTP3 的开关，强制 App 回落到 TCP。
4. 若广告来自服务端拼在单条 `aweme` 对象里（而不是数组条目），列表过滤无效，需要在 `[Map Local]` 把该下发接口按路径置空并验证 App 降级行为。

## 许可

MIT
