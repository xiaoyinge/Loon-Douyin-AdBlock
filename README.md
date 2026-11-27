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
| 域名拦截 | `[Rule]` | 拦截穿山甲 / 巨量广告 SDK、投放平台、埋点域名 | 否 |
| 响应体过滤 | `[Rewrite]` | 过滤信息流 / 合集 / 短剧接口返回的 `aweme_list`，剔除广告条目 | 是 |
| 广告接口 | `[Map Local]` | 对 `/api/ad/` 广告下发接口直接返回 `{}`，App 视为本次无广告 | 是 |

信息流接口过滤依据的广告判别字段：`is_ads`、`raw_ad_data`、`ad_candidates`、`ad_aweme_source`、`commerce_top_labels`、`simple_promotions`。被剔除的条目不会下发，从而不下载、不解码整条广告视频。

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

## 更新与适配

抖音版本更新后广告字段可能变化。若广告仍出现，可在 Loon 的 MitM 日志中查看信息流接口响应，对照本文「判别字段」补充新的广告标记字段即可。

## 许可

MIT
