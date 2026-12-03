# AGENTS.md · Loon-Douyin-AdBlock

## 这是什么

一个 iOS [Loon](https://loon0x00.github.io/LoonManual/) 去广告插件，单文件交付，去除抖音 / 抖音极速版的开屏、信息流、合集 / 短剧强制广告。没有构建系统、没有依赖、没有测试、没有 CI——仓库里只有插件本体和说明。

```
抖音去广告.plugin   # 唯一交付物，Loon 直接解析（文件名非 ASCII，shell 里要引号）
README.md           # 原理、导入方式、MitM 步骤、适配指引
.gitattributes      # 强制 *.plugin / *.md 使用 LF
```

远端 `github.com/xiaoyinge/Loon-Douyin-AdBlock`，用户用 raw 链接直接订阅，所以**文件名和分支路径就是公开 API**：改文件名或移动目录会打断所有已导入用户的更新，非必要不改。

## 插件结构（改之前先看懂三层）

| 段 | 作用 | 需要 MitM |
|---|---|---|
| `[Rule]` | 按域名 REJECT 穿山甲 / 巨量 / 埋点 | 否 |
| `[Rewrite]` | 递归清扫响应 JSON，剔除任意数组里的广告条目 | 是 |
| `[Map Local]` | `/api/ad/`、`/aweme/v1/ad/`、`/series/ad/` 返回 `{}` | 是 |
| `[MITM]` | `%APPEND%` 追加解密域 | — |

硬约束：

- `[Rewrite]` 里的 JS 必须**整段在一行内**、写在 `javascript=` 之后到行尾（Loon 把标记后全部内容当脚本体）。换行会截断脚本。
- 过滤逻辑是递归清扫（深度上限 10），只删**数组元素**，不改标量字段：这是为了让 `aweme_list` / `series_aweme_list` / `episode_list` 等未知容器名都能覆盖，同时避免破坏响应 schema。不要退化成写死 `aweme_list` 键名。
- 广告判定兼容 `is_ads: true` 与 `is_ads: 1` 两种形式（`on()` 同时排除 `0` / `"0"` / `false` / 空对象 / 空数组），另有键名含 `ad`/`ads` 片段的通用兜底。新增字段优先加进 `isAd()` 的显式列表，不要过度放宽通用兜底以免误删正常条目。
- `[Map Local]` 用合法空 JSON `{}` + 200，**不要改成 REJECT**：REJECT 会让 App 当网络错误反复重试，反而拉更多请求。
- `[MITM]` 只加承载广告/信息流接口的域（`*.amemv.com`、`aweme.snssdk.com`、`zlink.ugsdk.cn`）。视频 CDN、直播、支付域一律不加；也不要扩大到 `*.snssdk.com` / `*.douyin.com`，会把登录等无关域一起解密，收益低风险高。
- 广告判别字段与 README「工作原理」里的判定列表必须同步（`is_ads` / `is_ad` / `ad_info` / `raw_ad_data` / `ad_candidates` / `ad_aweme_source` / `ad_data` / `ad_extra` / `commerce_top_labels` / `simple_promotions` / `promotions`）。
- 广告 API 的真实域名带 region 后缀：ttnet 配置把 `ad.zijieapi.com` / `ads5-normal.zijieapi.com` 改写成 `ads5-normal-lf.zijieapi.com`（lf/hl/lq/hj/jj/zjg）。规则必须用 `^ads\d+-normal(-[a-z0-9]+)?\.zijieapi\.com$` 这种形态，不要写死单个 region，也不要再用匹配不到后缀的旧正则。
- 抖音用 ttnet + QUIC（配置里 `ttnet_quic_enabled=1`），`api5-normal*` / `ads5-normal-*` 走 UDP。Rewrite 和 MitM 只能看 TCP/TLS，抓包也抓不到 QUIC；排查优先用插件内置的 `[DYXJ]` 日志（脚本开头 `DBG`），不要依赖「抓包」，抓包模式还会让 App 提示无网络。
- `DBG` 诊断日志是临时手段：字段适配完成后改回 `false`，不要长期在正常使用路径上刷日志。
- `#!loon_version` 是插件声明的最低 Loon 版本，降级前先确认用到的段/语法在该版本存在。

## 改完怎么验

没有自动化手段。最小检查：

```bash
git ls-files --eol | grep -v "w/lf"        # 应无输出，确认全是 LF
grep -c "" "抖音去广告.plugin"             # Rewrite 段行数不应增长（脚本仍是一行）
git diff --stat
```

脚本本身可以离线验证：把 `javascript=` 之后的内容截出来存成 `.js`，先 `node --check`，再用 `new Function('$request','$response','$done', code)` 加 mock 跑样例 JSON（广告条目 `is_ads:1`、`is_insert_ad`、`ad_info` 包装体必须被删除；正常条目、空 `ad_info:{}`、`download_addr` 必须保留）。这能挡住单行拼接和误删正常条目的回归。

然后用 Loon 从本地文件导入实机验证：信息流下滑不出现广告推荐、合集/短剧切集不触发插播广告、正常视频仍能播放。改广告字段适配时，靠 Loon MitM 日志看切集前后的接口响应，对照实际字段再补。

## 风格

- 注释、规则分组标题用中文，分组用 `# ── 名称 ──` 分隔，段与段之间空行。
- 域名规则一律大写动作（`REJECT`），同组内按 SDK → 投放 → 埋点排序。
- 埋点类规则视为可选收益，改动时保留「介意可注释掉」的注释，别升级成必需依赖。
- 提交信息用 conventional commits，描述用中文（`feat: …` / `chore: …`），一次提交只做一件事。

## 不要做

- 不要引入打包、压缩、混淆步骤——Loon 读的是源码，用户要能在 GitHub 上 review 每一行。
- 不要顺手重构规则顺序或重命名文件，除非任务就是它。
- 不要声称做过的实机验证；没有设备验证就写明「未实机验证」。
