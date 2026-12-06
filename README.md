# 🚨【最新更新 · 2026-12-06】Ultra 开通方法已失效，请等待新的方案……

> [!CAUTION]
> ## ⛔ Ultra 开通方法已全部失效
>
> **本仓库此前公开的所有 Ultra（20TB / 30TB）开通方法目前均已失效，请勿再尝试！**
>
> - ❌ 请**不要**继续使用下方文档中的 Ultra 相关模块、模板与脚本，避免产生意外扣款或订阅异常
> - ⏳ **新的方案正在研究中，请耐心等待……**
> - 🐦 新方案上线会第一时间在官方推特 [`@zixunclub`](https://x.com/zixunclub) 同步，欢迎 **Star / Watch** 本仓库获取更新通知
>
> *以下为历史内容，仅供参考。*

---


# ⚡ 【新功能 · 2026-12-04 · `v11.1`】Pro 试用一键批量叠加（18 SKU 一次搞定）

> [!TIP]
> ## 🆕 v11.1：批量叠加模式
>
> **原来**：`g1stack.py` 只用 `g1.2tb.ai.subs_variant` 的 4 个 offer，逐个拉收银台，每次都要手动点。
>
> **现在**：新增 `--batch` 模式，**18 个候选 SKU 一次查询，全部 $0 免费 offer 塞进同一个 Play 收银台，点一次订阅全部叠上。**
>
> ### 新增候选 SKU 池（18 个，覆盖全网已知免费试用）
> `g1.2tb.ai.subs_variant` · `g1.2tb.ai.18months_eft` · `g1.2tb.ai.12months_eft` · `g1.2tb.ai.9months_eft` · `g1.2tb.ai.6months_eft` · `g1.2tb.ai.4months_eft` · `g1.2tb.ai.3months_eft` · `g1.2tb.ai.2months_eft` · `g1.2tb.ai.1month_eft` · `g1.5tb.ai.12months_eft` · `g1.5tb.ai.6months_eft` · `g1.30tb.ai.12months_eft` · `g1.play.2tb.ai` · `g1.play.2tb.ai.student` · `g1.play.ai` · `g1.ai.2tb.12months_eft` · `g1.ai.5tb.12months_eft` · `g1.gemini.2tb.12months_eft`
>
> ### 用法
> ```bash
> # 双击一键叠加（推荐）
> 04_Pro试用一键批量叠加.bat
>
> # 先扫描看看有哪些免费档（只看不买，零风险）
> 05_扫描全部免费试用SKU.bat
>
> # 命令行
> python g1stack.py --batch              # 批量叠加
> python g1stack.py --batch --dry        # 只扫描不下单
> python g1stack.py                      # 原来的逐个叠加模式（仍可用）
> ```
>
> ### 安全保证
> - 收银台只在应付金额 = **US$0.00** 时才自动点「订阅」，任何非零金额一律不点
> - 自动剔除 15 个月档（已知拉起会被 Play 拒绝）
> - 每个 SKU 只取一个最优 $0 offer，不重复

---

# 🔬 【重大更新 · 2026-12-04 · `v11.0`】SKU 全网深度研究报告 + 20 款 Android 新工具脚本上线！

> [!IMPORTANT]
> ## 🆕 2026-12-04 更新内容
>
> ### 📊 新增：全网 SKU 深度研究报告（[`docs/SKU-新发现-20261204.md`](docs/SKU-新发现-20261204.md)）
> 对 GitHub 全站 7+ 个参考仓库 + 设备端 Play Billing 进行了 **199 个 SKU 全量穷举实测**，核心发现：
> - ✅ **Mode 5 突破**：发现用 `CHARGE_FULL_PRICE`（mode 5）可以将免费叠出来的 Pro 折算升级 Ultra 20TB，**$99.99 换 191 天 Ultra 20TB（等效月费 $15.70，相当于原价 84% off）**——这是 Android 端目前唯一能低价拿到 Ultra 的方法！
> - ⚠️ **`g1.20tb` 和 `g1.30tb` 旧 SKU 已被 Google 下架**（分别在 11-26 和 11-22 下架），土区便宜价线已断
> - ⚠️ **`ip_83p` 折扣档不存在**——社区编造的，Play 服务端不认
> - ⚠️ **`ip_100p`（100% off）不存在**——1600 个候选两个号穷举全部 n=0
> - ✅ 发现 `.acq` 后缀不是必须的，不带 `.acq` 照样上架并返回 `introprice`
> - ✅ 发现 `g1.20tb.v2` 第二条定价线（US$99.99/月，与 `g1.play.20tb` 并列）
> - ✅ 发现 `g1.play.helium.student` 学生版 AI Plus 400GB 新 SKU
> - ✅ 黑五 5 折档：`g1.2tb.3months_ip_50p` / `g1.helium.3months_ip_50p` / `g1.helium.12months_ip_50p`
> - ❌ 拆穿 `thammynakisa/google-ultra-enhanced`「Ultra 30TB $0」假仓库——硬编码的 token 实际是 `g1.play.helium` 的 400GB AI Plus 免费 token
>
> ### 🛠️ 新增：20+ 款 Android 高级工具脚本（位于 [`android-mumu-scripts/`](android-mumu-scripts/)）
> | 文件 | 功能 |
> |---|---|
> | [`g1menu.py`](android-mumu-scripts/g1menu.py) + [`启动菜单.bat`](android-mumu-scripts/启动菜单.bat) | **全新 20 项交互式主菜单**（环境自检/查优惠/下单/叠时长/升 Ultra/手动操作/修复工具） |
> | [`ultra0_opt.py`](android-mumu-scripts/ultra0_opt.py) | **优化版核心库**：adb/frida 封装、PLAN_SPEC（208 个 SKU）、注入模板 |
> | [`g1sweep.py`](android-mumu-scripts/g1sweep.py) | 全量穷举 ~200 个候选 SKU，列出当前账号所有上架档与价格 |
> | [`g1scan_new.py`](android-mumu-scripts/g1scan_new.py) | 扫一批指定的新 SKU |
> | [`g1newdiff.py`](android-mumu-scripts/g1newdiff.py) | 扫全网抽出来的、PLAN_SPEC 里没有的 SKU |
> | [`g1ultra_hunt.py`](android-mumu-scripts/g1ultra_hunt.py) | 专扫 Ultra 的 `ip_` 折扣档（`--wide` 铺 1/6/12 个月） |
> | [`g1ipmatrix.py`](android-mumu-scripts/g1ipmatrix.py) | Ultra 基座 × 百分比(70p\~100p) × 周期 折扣矩阵 |
> | [`g1bfmatrix.py`](android-mumu-scripts/g1bfmatrix.py) | 低百分比档（40p\~69p，黑五那类）矩阵 |
> | [`g1aipro_matrix.py`](android-mumu-scripts/g1aipro_matrix.py) | AI Pro / AI Plus 家族 `ip_` 折扣矩阵 |
> | [`g1probe_upgrade.py`](android-mumu-scripts/g1probe_upgrade.py) | 用现有订阅逐个试「叠加升级」，记录哪些 SKU 能拉起收银台 |
> | [`g1v2proration.py`](android-mumu-scripts/g1v2proration.py) | 对指定 SKU 拉起 proration 升级，读出折算天数 |
> | [`g1stack.py`](android-mumu-scripts/g1stack.py) / [`g1stack2.py`](android-mumu-scripts/g1stack2.py) | 把 Pro 的四档免费 offer 依次叠满 |
> | [`g1region.py`](android-mumu-scripts/g1region.py) | 检测 / 切换 Play 计费区 |
> | [`g1_18m_ultra.py`](android-mumu-scripts/g1_18m_ultra.py) | 18 个月 Ultra 专项 |
> | [`g1_race.py`](android-mumu-scripts/g1_race.py) | 竞态条件测试 |
> | [`g1jio.py`](android-mumu-scripts/g1jio.py) | Jio 运营商通道 |
> | [`g1redeem.py`](android-mumu-scripts/g1redeem.py) | 兑换码工具 |
> | [`megacart.py`](android-mumu-scripts/megacart.py) | 批量购物车 |
> | [`plan_a.py`](android-mumu-scripts/plan_a.py) | 方案 A 自动化 |
> | [`token_buy.py`](android-mumu-scripts/token_buy.py) | Token 购买工具 |
> | [`gpt_promax.py`](android-mumu-scripts/gpt_promax.py) | GPT ProMax 工具 |
> | [`g1fake.js`](android-mumu-scripts/g1fake.js) / [`g1mismatch.js`](android-mumu-scripts/g1mismatch.js) | 实验脚本（订阅状态伪造 / token 跨 SKU 测试，结论见研究报告） |
>
> ### 📱 新增：辅助模块
> - [`android-mumu-scripts/modules/module_910.apk`](android-mumu-scripts/modules/module_910.apk) — 计费辅助模块
>
> ### 📖 新增文档
> - [`docs/SKU-新发现-20261204.md`](docs/SKU-新发现-20261204.md) — 全网 SKU 检索结果与深度分析（13 章完整研究报告）
> - [`docs/工具说明.md`](docs/工具说明.md) — 全部工具功能速查表
> - [`docs/说明-v11.txt`](docs/说明-v11.txt) — 小白教程（从零开始的完整操作指南）
>
> 🐦 **后续动态**：更多发掘进展第一时间在 [`@zixunclub`](https://x.com/zixunclub) 同步！

---

# 🇹🇷 【今日更新 · 2026-12-01 · `v9.7.0`】土区～三折～ 30TB 新 SKU 已替换上线！

> [!IMPORTANT]
> ## 🚀 今日最新更新（置顶醒目通知）
> # **土区～三折～（30TB）新 SKU 已替换上线！支持双 App 通道！**
> - ✅ **最新替换存活 SKU（土区～三折～ 30TB，约 ₺2,949.99/月 ≈ ¥585/月）**：
>   1. **`com.google.one.30tb.m`** —— 适用 iOS **Google One App**（默认自动启用）
>   2. **`com.google.GoogleMobile.30tb.m`** —— 适用 iOS **Google App（彩色 G 图标）**（默认模式下识别客户端自动切换，亦可在管理页一键固定）
> - ✅ **土区 `Ultra 5x`（20TB）同步保留**：`g1.ios.20tb.m.v2` → **`g1.ios.20tb.m`**（土区 Apple ID 约 **₺1,989.99/月 ≈ ¥395/月**）。
> - ⚠️ **老用户升级必看**：请在 Shadowrocket 模块页**左滑更新模块至 `v9.7.0`**；若此前手动点过旧版模板（本地缓存了已失效的 `g1.ios.30tb.m`），请用 Safari 打开 [`https://one.google.com/g1-sku-report`](https://one.google.com/g1-sku-report) 点击 **「恢复默认映射」** 或上方最新 **「🇹🇷 土区～三折～」** 模板！
> - 🐦 **后续动态**：更多新通道发掘进展第一时间在官方推特 [`@zixunclub`](https://x.com/zixunclub) 同步！

[![Twitter Contact](https://img.shields.io/badge/Twitter_%2F_X-@zixunclub-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/zixunclub)

> 🐦 **有任何问题联系推特：[https://x.com/zixunclub](https://x.com/zixunclub)（`@zixunclub`）**  
> ✦ **作者 / 归属**：`nnnnbbbplus`（[@Dgkncn](https://github.com/Dgkncn)）

---

# G1 ACQ Plus (`v9.7.0`) — Google AI Pro (5TB) & Ultra (20TB / 30TB) 全平台隐藏优惠终极工具箱（iOS 小火箭模块 + Android MuMu 脚本强拉）

> **开源出处与致谢（Attribution & Credits）**
> - **iOS 模块部分**基于开源项目 [**`crhywun/g1-acq`**](https://github.com/crhywun/g1-acq)（[@crhywun](https://github.com/crhywun)）扩展构建，同步了 `com.google.gemini.*` 命名空间引擎与本机可视化规则编辑器架构；感谢 [@duwqijlk](https://github.com/duwqijlk) 在 [PR #8](https://github.com/crhywun/g1-acq/pull/8) 中贡献的 **`com.google.gemini.2tb.ai.m.3month_ip_99p`** 实测方案。
> - **Android 脚本强拉部分**位于本仓库 [**`android-mumu-scripts/`**](android-mumu-scripts/) 目录，基于 **MuMu 模拟器 (Root) + Frida + Google Play `BillingClient`** 原生接口直接向 Google Play 商店强拉隐藏 \$0 免费试用与 1 折收银台。

---

## ⚠️ 核心必读：iOS 小火箭改写 vs. Android 脚本强拉的本质区别（严禁混用 SKU！）

我们在逆向 iOS 正版 `GoogleOne.ipa` / `GoogleGemini.ipa` 与 Android `com.google.android.apps.subscriptions.red.apk` 后证实：**iOS Apple App Store (`StoreKit`) 与 Android Google Play (`BillingClient`) 的后台商品目录完全隔离**！

| 对比维度 | 🍎 **一、iOS 端（Shadowrocket 小火箭网页响应改写）** | 🤖 **二、Android 端（MuMu 模拟器 + Frida 脚本强拉 `BillingClient`）** |
| :--- | :--- | :--- |
| **底层结算通道** | **Apple App Store (`StoreKit 2`)** | **Google Play Store (`BillingClient` 原生内购接口)** |
| **专属存活 SKU** | • **`com.google.one.30tb.m`**（**土区～三折～ 30TB · Google One App 通道**，土区 Apple ID **₺2,949.99/月 ≈ ¥585/月**）<br>• **`com.google.GoogleMobile.30tb.m`**（**土区～三折～ 30TB · Google App 彩色G图标通道**，土区 Apple ID **约三折**）<br>• **`g1.ios.20tb.m`**（**真 Ultra 20TB 5x**，土区 Apple ID **₺1,989.99/月 ≈ ¥395/月**） | • **`g1.2tb.ai.subs_variant`**（**Pro 5TB 12 个月 \$0 免费试用** + 3 个 6 个月免费 Offer，**最高可叠加至 24 个月 \$0 免费！**）<br>• **`g1.2tb.ai.12months_eft`** 及 **`.1` ~ `.20`**（**21 个独立 12 个月 \$0 免费池**）<br>• **`g1.2tb.ai.6months_eft.1` ~ `.26`**（**26 个独立 6 个月 \$0 免费池**）<br>• **`g1.2tb.ai.3months_eft.1` ~ `.30`**（**30 个独立 3 个月 \$0 免费池**）<br>• **`g1.2tb.ai.12months_ip_90p` / `75p`**（**全年 12 个月 \$1.99/月 或 \$4.99/月**） |
| **付款方式要求** | 绑定在 **iPhone App Store（媒体与购买项目）** 上的 Apple ID 付款方式或礼品卡（不校验 Google 账号绑卡） | 绑定在 **Google Play 账号** 上的外币卡（Visa / MasterCard）或当地电子钱包 |
| **跨平台混用后果** | ❌ 如果把 Android 专属的 `g1.2tb.ai.12months_eft` 填进 iOS 小火箭，Apple Store 查无此 ID，点击必报 **`购买交易未完成，请尝试重新选择方案`**！ | ❌ 如果把 iOS 专属的 `com.google.one.*`、`com.google.GoogleMobile.*`、`com.google.gemini.*` 或 `g1.ios.*` 填进 Android 脚本，Google Play `BillingClient` 会返回 `0 offers`！ |

---

# 🍎 第一部分：iOS 端（Shadowrocket 小火箭）可订阅方案与教程

## 1. Shadowrocket（小火箭）模块安装地址

在 iPhone 的 Shadowrocket「模块（Modules）」中点击右上角 `+` 添加以下地址：

```text
https://raw.githubusercontent.com/Dgkncn/g1-acq-plus/main/g1-acq-v8.sgmodule
```
*(秒过缓存版本直链：`https://raw.githubusercontent.com/Dgkncn/g1-acq-plus/v9.7.0/g1-acq-v8.sgmodule`)*

## 2. iOS 端 HTTPS 解密证书开启与操作步骤（4 步搞定）
1. **开启 HTTPS 解密并装证书**：
   - 打开小火箭 → 底部 **「配置」** → 点击当前配置右侧蓝色 **`(i)`** → 进入 **「HTTPS 解密」** → 开启顶部的「HTTPS 解密」开关 → 点击 **「生成新的 CA 证书」→「安装证书」** 跳转到系统下载描述文件。
2. **安装并信任根证书（必做）**：
   - 打开 iPhone **系统设置 → 已下载描述文件** 完成安装；
   - 打开 iPhone **系统设置 → 通用 → 关于本机 → 滑到底部「证书信任设置」**，把 `Shadowrocket` 根证书右侧的开关打开（变成绿色）。
3. **打开本机可视化管理与调试面板**：
   - 用 Safari 访问：**[https://one.google.com/g1-sku-report](https://one.google.com/g1-sku-report)**（顶部显示 **`本机脚本已接管 · v9.7.0`**）。
   - **装上模块默认已启用「🇹🇷 土区～三折～ 30TB + 土区 20TB」自适应规则**（在 **Google One App** 内自动映射 **`com.google.one.30tb.m`**，在 **Google App 彩色 G 图标** 内自动映射 **`com.google.GoogleMobile.30tb.m`**）！如果你之前保存过旧版规则，在页面中点击 **「恢复默认映射」** 或对应模板的 **「应用模板」** 即可。
4. **进 App 调起 Apple Store 收银台**：
   - 确保 iPhone App Store 已登录 **土区 Apple ID**；
   - 从手机后台**彻底上滑划掉 Google One App / Google App**（清除旧缓存），重新打开进入升级方案页 → 点击 **Ultra 20x (30TB)**（或 **Ultra 5x (20TB)**）订阅按钮 → 弹出 **Apple App Store 系统付款框**核对价格后确认即可！

## 3. iOS 端 Pro / Ultra 方案存活状态实测表（2026-12-01 最新更新，失效方案已划线）

| 存活状态 | iOS 模板名称 | 源 SKU → 目标 SKU | 2026-12-01 最新状态与操作说明 |
| :--- | :--- | :--- | :--- |
| ✅ **存活（默认启用·Google One App）** | 🇹🇷 **土区～三折～ 30TB (Google One App) & 20TB** (`tr-ultra-legacy`) | `g1.ios.30tb.ai.pro.m` → **`com.google.one.30tb.m`**<br>`g1.ios.20tb.m.v2` → **`g1.ios.20tb.m`** | **12-01 最新替换上线**（需配合 **土区 Apple ID**）：<br>• ✅ **30TB (三折)**：**Google One App** 内点 Ultra 20x 调起 **`com.google.one.30tb.m`**（**₺2,949.99/月 ≈ ¥585/月，约三折**）<br>• ✅ **20TB (5x)**：点 Ultra 5x 调起 **`g1.ios.20tb.m`**（**₺1,989.99/月 ≈ ¥395/月**） |
| ✅ **存活（Google App 彩色G图标专用）** | 🇹🇷 **土区～三折～ 30TB (GoogleMobile) & 20TB** (`tr-ultra-gmobile`) | `g1.ios.30tb.ai.pro.m` → **`com.google.GoogleMobile.30tb.m`**<br>`g1.ios.20tb.m.v2` → **`g1.ios.20tb.m`** | **12-01 最新替换上线**（需配合 **土区 Apple ID**）：<br>• 打开 **Google App（彩色 G 图标）→ 右上角头像 → Google One 管理** → 点 Ultra 20x 调起 **`com.google.GoogleMobile.30tb.m`**（默认模式下自动识别客户端切换，也可手动应用本模板） |
| ✅ **存活（双槽位同页双挂）** | 🇹🇷 **土区～三折～ 双 30TB SKU 同页挂载** (`tr-ultra-dual`) | `g1.ios.30tb.ai.pro.m` → **`com.google.one.30tb.m`**<br>`g1.ios.2tb.ai.m` → **`com.google.GoogleMobile.30tb.m`**<br>`g1.ios.20tb.m.v2` → **`g1.ios.20tb.m`** | 同一页面同时挂齐两个土区三折 30TB SKU：点 **Ultra 20x** 触发 `com.google.one.30tb.m`，点 **Pro 按月** 触发 `com.google.GoogleMobile.30tb.m`，方便快速实测 |
| ⚠️ **部分风控/待核验** | 🔥 **0.05折 / \$0.29 / 1元开 Pro 5TB** (`pro-1yuan` / `pro-1yuan-from-2tb`) | `g1.ios.20tb.m.v2`（或 `g1.ios.2tb.ai.m`）→ `com.google.gemini.2tb.ai.m.3month_ip_99p` | 12-01 起部分地区/账号已被官方风控拦截，仅保留于管理面板供测试备查 |
| ❌ **已封堵失效** | ~~🇹🇷 旧版 `g1.ios.30tb.m`~~ | ~~`g1.ios.30tb.ai.pro.m` → `g1.ios.30tb.m`~~ | **已被封堵**，请更新至 `v9.7.0` 改用上方 **`com.google.one.30tb.m`** / **`com.google.GoogleMobile.30tb.m`** |
| ⚠️ **可弹窗但促销已停** | ~~💎 2TB / Pro 5TB · 全年 12个月 1折 (90p)~~ (`pro-12months-90p`) | ~~`g1.ios.2tb.ai.m` → `g1.2tb.ai.12months_ip_90p`~~ | **iOS 端实测促销已关**：商品 ID 在 Apple Store 仍存在可弹窗，但首年 \$1.99 促销属性已被关闭，iOS 弹窗直接回退显示原价 **US\$19.99/月**（Android Play 端仍可用） |
| ❌ **已拉闸下架** | ~~⚡ 真 Ultra 20TB / 30TB · 三个月 2.5折 (75p)~~ (`ultra-75p`) | ~~`g1.ios.20tb.m.v2` → `g1.20tb.3months_ip_75p.acq`~~<br>~~`g1.ios.30tb.ai.pro.m` → `g1.ai.ultra.3months_ip_75p.acq`~~ | **实测已拉闸**：Apple Store 已下架 `.acq` 75p 商品，点击直接报 `购买交易未完成` |
| ❌ **已拉闸下架** | ~~🎁 真 Ultra 20TB / 30TB · 1个月 \$0 免费试用~~ (`ultra-1m-free`) | ~~`g1.ios.20tb.m.v2` → `g1.20tb.1month_eft.acq`~~<br>~~`g1.ios.30tb.ai.pro.m` → `g1.ai.ultra.1month_eft.acq`~~ | **实测已拉闸**：iOS 端点击报 `购买交易未完成` |
| ❌ **已拉闸下架** | ~~⚡ 真 Ultra 20TB / 30TB · 三个月 1折 (90p)~~ | ~~`g1.20tb.3months_ip_90p.acq` / `g1.ai.ultra.3months_ip_90p.acq`~~ | **实测已拉闸**：iOS 端与 Google Play 端均已下架 |

---

# 🤖 第二部分：Android 端（MuMu 模拟器 + Frida 脚本强拉 `BillingClient`）完整教程

> 📁 **完整脚本目录**：已打包在本仓库的 [**`android-mumu-scripts/`**](android-mumu-scripts/) 文件夹中，下载本仓库到本地即可双击运行！

## 1. 为什么 Android 端能直接白嫖 **12 个月 ~ 24 个月 \$0 免费 Google AI Pro (5 TB)**？
- Google 在 Android 端的 Google Play 结算库（`BillingClient`）里，藏着大量页面上完全不展示的隐藏商品变体（如 `g1.2tb.ai.subs_variant`、`g1.2tb.ai.12months_eft` 以及 76 个 OEM 独立编号池 `.1` ~ `.30`）。
- 我们的 [`android-mumu-scripts/ultra0.py`](android-mumu-scripts/ultra0.py) 脚本通过 **Frida 注入 Google One 进程**，在内存中直接调用 `BillingClient.queryProductDetailsAsync` 拿出隐藏的 `$0.00` Offer Token，并在主线程直接执行 `launchBillingFlow` **强行拉起 Google Play 原生 0 元收银台**！

## 2. 准备工作（MuMu 模拟器 + 一键环境安装）

### 第一步：配置 MuMu 模拟器 12
1. 在电脑上安装并打开 **MuMu 模拟器 12**。
2. 点击模拟器右上角菜单 → **「设置中心」**：
   - 在 **「其他」**（或「常规」）中勾选开启 **「手机 ROOT 权限」**；
   - 在 **「磁盘」** 中选择 **「可写系统盘」**（可选，推荐开启），保存并重启模拟器。
3. 在模拟器中安装/开启 **Google Play 商店** 与 **Google One App**（`com.google.android.apps.subscriptions.red`），登录你要开通会员的 Google 账号（该账号需已绑定付款方式且当前无活跃 Google One 订阅）。

### 第二步：双击运行 `一键安装环境.bat`
进入本仓库的 [**`android-mumu-scripts/`**](android-mumu-scripts/) 目录，双击 [**`一键安装环境.bat`**](android-mumu-scripts/一键安装环境.bat)（或运行 `python setup_env.py`）：
- 脚本会自动完成：
  1. 检查本地 Python 环境（3.10+）；
  2. 自动安装兼容的 **`frida==16.5.9`**；
  3. 自动寻找 MuMu 模拟器自带的 `adb.exe` 并连接 `127.0.0.1:16384`（或 `emulator-5554`）；
  4. 自动向模拟器推送并启动 `frida-server`，推送辅助计费模块并完成全绿自检！

## 3. Android 端一键双击脚本使用指南（位于 `android-mumu-scripts/`）

环境自检全绿后，直接按你的需求双击以下 `.bat` 脚本，模拟器屏幕上就会自动弹出 Google Play 收银台：

### 🅰️ 方案一：\$0 免费白嫖 Google AI Pro (5 TB) 12 个月 ~ 24 个月（首选！）
1. **先查当前账号所有可用免费/折扣资格（零风险不下单）**：
   - 双击 [**`03_查询当前账号所有可用免费与折扣Offer.bat`**](android-mumu-scripts/03_查询当前账号所有可用免费与折扣Offer.bat)
   - 或命令行执行：
     ```bash
     python query_sku.py g1.2tb.ai.subs_variant g1.2tb.ai.12months_eft g1.2tb.ai.18months_eft g1.play.2tb.ai.student
     ```
2. **第 1 步：直拉 12 个月 \$0 免费 Google AI Pro (5 TB) 收银台**：
   - 双击 [**`01_Pro5TB_免费12个月_直拉收银台.bat`**](android-mumu-scripts/01_Pro5TB_免费12个月_直拉收银台.bat)
   - 模拟器会自动打开 Google One 并弹出 Google Play 收银台：确认显示 **「今天 US\$0.00 / 12 个月免费试用」** 后点击 **「订阅」**！
3. **第 2 步（进阶叠加）：在 12 个月免费基础上再叠加 +6 个月（累计 18 ~ 24 个月 \$0 免费）**：
   - 第 1 步开通成功后，双击 [**`02_Pro5TB_免费叠加6个月_可叠至24个月.bat`**](android-mumu-scripts/02_Pro5TB_免费叠加6个月_可叠至24个月.bat)
   - **叠加原理**：脚本会自动从 Google Play 的 `library.db` 读取你刚开通的 12 个月 `purchaseToken`，并通过 `SubscriptionUpdateParams.setOldPurchaseToken(旧Token).setReplaceProrationMode(5)` 调用 `g1.2tb.ai.subs_variant` 下的另外 3 个独立半年免费 Offer（`6months-eft` / `6months-eft-2` / `6months-eft-ss-2026`），将剩余天数无损折算顺延至 **18 个月（546 天）甚至 24 个月 \$0 免费**！

### 🅱️ 方案二：当普通免费档没资格时，调用新挖出的「76 个 OEM 独立编号免费池」！
我们在 2026-11-26 对 `BillingClient` 进行深度爆破，发现了 **76 个带 `.1` ~ `.30` 数字后缀的 OEM 独立免费试用 SKU**（每个编号在 Google Play 拥有独立的试用资格计数器！）。直接在 `android-mumu-scripts/` 目录下打开终端运行以下命令即可强制拉起任意一个独立池的 0 元收银台：

```bash
# 1. 强拉 20 个独立的「12 个月 $0 免费 Pro 5TB」OEM 池（可把末尾 .1 换成 .1 到 .20 任意数字）
python ultra0.py --account "current@device" --no-add --force --sku g1.2tb.ai.12months_eft.1

# 2. 强拉 26 个独立的「6 个月 $0 免费 Pro 5TB」OEM 池（可把末尾 .1 换成 .1 到 .26 任意数字）
python ultra0.py --account "current@device" --no-add --force --sku g1.2tb.ai.6months_eft.1

# 3. 强拉 30 个独立的「3 个月 $0 免费 Pro 5TB」OEM 池（如 .22 为小米15国际版 3个月免费池，可换 .1 到 .30）
python ultra0.py --account "current@device" --no-add --force --sku g1.2tb.ai.3months_eft.22
```

### 🅲 方案三：拿不到免费试用的老号，强拉 Android 端 1 折 / 0.5 折付费特惠收银台
对于曾经订阅过、完全无法享受 `eft` 免费试用的老 Google 账号，可直接双击以下脚本强拉 Android Play 的 `introprice` 折扣收银台：
- **连续 12 个月 1 折（\$1.99/月 × 12 = \$23.88/年）**：双击 [**`1_Pro5TB_每个月1.99_12个月.bat`**](android-mumu-scripts/1_Pro5TB_每个月1.99_12个月.bat)（若部分区 90p 已关，可把脚本内的 `90p` 改为 `g1.2tb.ai.12months_ip_75p` 享 \$4.99/月 × 12）
- **连续 3 个月 1 折（\$1.99/月 × 3）**：双击 [**`2_Pro5TB_每个月1.99_3个月.bat`**](android-mumu-scripts/2_Pro5TB_每个月1.99_3个月.bat)
- **首月 0.5 折（\$0.99/首月）**：双击 [**`3_Pro5TB_1个月0.99.bat`**](android-mumu-scripts/3_Pro5TB_1个月0.99.bat)

### 🅳 方案四：已开通 AI Pro 账号的「好友裂变 4 个月免费 AI Pro 邀请器」(`ReferralToolActivity`)
只要你的账号已经通过上述 iOS（\$0.29/月）或 Android（3个月/12个月免费）开通了 Google AI Pro，在 MuMu 模拟器连接 ADB 后执行以下一行命令，即可强行调起 Google One 隐藏的**好友裂变 4 个月免费 AI Pro 邀请面板**：
```bash
adb shell "su -c 'am start -n com.google.android.apps.subscriptions.red/com.google.android.apps.subscriptions.red.LauncherActivity -a android.intent.action.VIEW -d \"https://one.google.com/referral\"'"
```
每个 Pro 账号每年可生成 **3 条独立的「4 个月 Google AI Pro \$0 免费试用」邀请链接**，发给任意其他 Google 账号点击即可直接免门槛领取 4 个月 AI Pro！

---

## 4. Android Google Play 端 Pro / Ultra 全量隐藏 SKU 存活状态表（2026-11-26 实测）

| 存活状态 | Android Google Play 隐藏 SKU | Offer ID | 实测优惠内容与价格 |
| :--- | :--- | :--- | :--- |
| ✅ **100% 存活（主力白嫖）** | **`g1.2tb.ai.subs_variant`** | `12months-eft` / `6months-eft` / `6months-eft-2` / `6months-eft-ss-2026` | **Pro 5TB：12 个月 \$0 免费 + 3 个 6 个月 \$0 免费**（支持 `--stack` 叠加至 24 个月免费） |
| ✅ **100% 存活（全新挖出）** | **`g1.2tb.ai.12months_eft`** 及 **`.1` ~ `.20`** | `eft-12months` | **Pro 5TB：共 21 个独立的 12 个月 \$0 免费试用池 (`P1Y`)** |
| ✅ **100% 存活（全新挖出）** | **`g1.2tb.ai.6months_eft`** 及 **`.1` ~ `.26`** | `eft-6months` | **Pro 5TB：共 27 个独立的 6 个月 \$0 免费试用池 (`P6M`)** |
| ✅ **100% 存活（全新挖出）** | **`g1.2tb.ai.3months_eft`** 及 **`.1` ~ `.30`** | `eft-3months` | **Pro 5TB：共 31 个独立的 3 个月 \$0 免费试用池 (`P3M`)**（`.22` 为小米 15 国际版池） |
| ✅ **存活（特定资格）** | **`g1.2tb.ai.18months_eft`** / **`15months_eft`** | `eft-18months` / `eft-15months` | **Pro 5TB：18 个月 / 15 个月 \$0 免费试用** |
| ✅ **存活（学生 Play 档）** | **`g1.play.2tb.ai.student`** | `eft-12mo` | **Pro 5TB：学生通道 12 个月 \$0 免费试用 (`P1Y`)** |
| ✅ **存活（老号长期折扣）** | **`g1.2tb.ai.12months_ip_75p`** / **`12months_ip_90p`** | `introprice` / `ip-12mo-90p` | **Pro 5TB：连续 12 个月 2.5 折（\$4.99/月）或 1 折（\$1.99/月）** |
| ✅ **存活（老号短期折扣）** | **`g1.2tb.ai.3months_ip_90p.acq`** / **`1month_ip_95p.acq`** | `introprice` | **Pro 5TB：前 3 个月 \$1.99/月 或 首月 \$0.99** |
| ✅ **存活（大容量半价 Pro）** | **`g1.10tb`** | 基础月付 | **Google AI Pro (10 TB)**：\$49.99/月（比 Ultra 20TB 便宜一半，享全套 AI Pro 权益） |
| ❌ **已拉闸下架** | ~~`g1.ai.ultra.3months_ip_90p.acq` / `75p.acq`~~ | ~~`introprice`~~ | **Ultra 30TB (20x)：前 3 个月 1 折 (\$19.99) / 2.5 折 (\$49.99) 已在 Play 端下架** |
| ❌ **已拉闸下架** | ~~`g1.20tb.3months_ip_90p.acq` / `75p.acq` / `80p`~~ | ~~`introprice`~~ | **Ultra 20TB (5x)：前 3 个月 1 折 (\$9.99) / 2 折 / 2.5 折 已在 Play 端下架** |

---

## 五、免责声明与出处标注

- 响应中替换商品 ID 或通过 `BillingClient` 拉起收银台，最终是否展示试用、订阅周期与扣款金额**一律以 Apple App Store / Google Play 原生收银台弹窗显示为准**。免费试用或首期特惠到期前请务必在对应商店的「订阅管理」中取消自动续费。
- **上游项目致谢**：[https://github.com/crhywun/g1-acq](https://github.com/crhywun/g1-acq)（[@crhywun](https://github.com/crhywun)、[@duwqijlk](https://github.com/duwqijlk)、[@cehomecambodia-lang](https://github.com/cehomecambodia-lang)）。

---

## 📬 联系方式与问题反馈 (Contact & Links)

- 🐦 **有问题联系推特 / X**：[https://x.com/zixunclub](https://x.com/zixunclub)（`@zixunclub`）
- 🤝 **友情链接**：[LinuxDo 开源社区 (https://linux.do/)](https://linux.do/)
- ⭐ 如果本项目对你有帮助，欢迎点个 **Star** 支持！

<div align="center">

### 📢 **有任何问题联系推特：[https://x.com/zixunclub](https://x.com/zixunclub)**

[![Twitter Follow](https://img.shields.io/badge/X%20(Twitter)-%40zixunclub-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/zixunclub)

</div>
