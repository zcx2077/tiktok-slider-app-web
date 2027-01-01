# TikTok 滑块 App / Web 双端（纯算 + 补环境）

> TikTok 滑块 App 端（OEC captcha / H5 1128）与 Web 端（TikTok Shop H5）的纯算 + 补环境实践：还原取题、缺口距离、行为参数、`captchaBody` 与校验提交，用纯 Python 补齐环境字段；不依赖浏览器自动化、真机点击或 JS 引擎。

**关键词 / Keywords**：`TikTok` · `TikTok 滑块` · `TikTok slider` · `OEC captcha` · `oec-captcha` · `captchaBody` · `verify_data` · `H5 1128` · `TikTok Shop` · `X-Bogus` · `X-Dynosaur` · `X-Gnarly` · `补环境` · `纯算` · `pure Python`

## 如果你正在遇到这些问题

- 滑块取题正常，但 `verify` 一直返回 `500 VerifyErr`
- 不知道 `verify_data` / `detail` / `log_id` 哪些字段必须原样带、哪些可以现算
- App 端 1233 与 H5 1128 两条链路混在一起，不知道当前请求该走哪条
- `captchaBody` 的加密/封装对不上，或换版本后字段值变了
- 缺口识别偶发偏几像素，拖拽距离总差一点
- Web 端 `X-Bogus` / `X-Dynosaur` / `X-Gnarly` 或 canvas 环境对不上
- 单发失败后反复重试，越试越差、还触发冷却

## 做了什么

### App 端（OEC captcha）

- 还原 App 端滑块的纯协议链路：`captcha/get` 取题 → 解密题目 → 缺口识别与距离计算 → 行为参数 / 轨迹 → `captchaBody` 封装 → `verify`。
- 对齐过 3.0.77 / 2.0.0.899 的 payload 字段差异（设备信息、重力、时间关系、版本字段等），协议层与加密层不改。
- 做成了最小入参的单发接口：只需 `did / iid / verify_data / proxy`，不依赖 cookie、xtoken 或额外签名头；单次调用直接返回结果。
- 区分过 `VerifyErr`、`VerifyModelErr1`、`5014 操作过快`、`5014 网络环境较差`、验证频繁、超时等不同响应形态。
- 结论：App 直连单发受身份风险分和冷却影响明显，干净身份首发约 3–4 成；同一身份高频连发会越试越差，合适做法是干净身份低频单发 + 多出口 / 身份池轮换。

### App 内 H5 路线（aid=1128）

- 还原 App WebView 里的 H5 滑块纯协议：取题密文解密 → 两图并流下载 → 本地缺口检测 → 组装 H5 payload → `captchaBody` → `verifyV2`。
- 验证过 verify URL 去掉 Web 签名参数（`X-Tts-Oec-Bsid` / `msToken` / `X-Bogus` / `_signature`）仍可 200，说明这条 H5 纯协议链路协议层可独立走通。
- 性能：HTTP/3 连接复用 + 两图并行 + 本地计算，热态单次约 **1.5–2.2s**，单发不重试返回 `code=200`。
- 实测同一 `did` 走 H5 过题后，再请求 App 1233 业务接口会从返回滑块变成正常 `code:0` 数据。
- 限频：同一出口连续通过约 5–6 次后可能进入 500 冷却，静默数分钟或换出口恢复。

### Web 端（TikTok Shop H5）

- 还原 Web 端 TikTok Shop 滑块链路：`captcha/get` 取题 → 缺口距离识别 → 轨迹与环境字段补齐 → `verify` 提交。
- 处理过 `X-Bogus`（含 canvas 环境）、`X-Dynosaur`、`X-Gnarly` 等 Web 签名头与浏览器环境画像的一致性。
- 对齐过 H5 SDK 3.0.77 / 2.0.0.899 的字段值和版本差异，区分 `platform=h5` 与 App 直连 payload 的指纹差异。
- 补齐 `captchaBody` 需要的环境字段与行为参数，不依赖浏览器执行页面脚本。

## 已知边界

- App 1233 直连单发成功率是概率性行为评分，受身份风险分、出口 IP、冷却影响；无法靠单发稳定拉满。
- 通过态有时效：过完尽快请求业务接口，通常几分钟内有效，偶有更短。
- 滑块版本迭代会改 payload 内字段值、重力/时间字段和 Web 签名参数，需要按版本差分。
- 缺口检测存在约 ±3px 容差，偶发失败属于检测噪声。
- 这里只记录思路与指标，不公开核心实现代码、密钥、环境样本和可直接复用的成品。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok Android 六神 / App 签名套件（纯 Python）](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：TikTok 滑块 App 1233 / H5 1128 链路、`captchaBody` 结构、缺口识别、行为参数、Web 签名与补环境、失败码排查
- 不公开：核心实现代码、密钥、环境样本、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Pure protocol + environment patching for TikTok slider on both App (OEC captcha / H5 1128) and Web (TikTok Shop H5): restore challenge fetching, gap distance, behavior parameters, `captchaBody`, and verification, filling in environment fields with pure Python — no browser automation, device clicking, or JS engine required.

**Keywords**: `TikTok` · `TikTok slider` · `OEC captcha` · `oec-captcha` · `captchaBody` · `verify_data` · `H5 1128` · `TikTok Shop` · `X-Bogus` · `X-Dynosaur` · `X-Gnarly` · `environment patching` · `pure calculation` · `pure Python`

### Problems this work addresses

- Challenge fetch succeeds, but `verify` keeps returning `500 VerifyErr`
- Unclear which of `verify_data` / `detail` / `log_id` must be sent as-is and which can be generated
- App 1233 and H5 1128 paths are mixed up and it is unclear which one the current request uses
- `captchaBody` encryption / wrapping does not match, or field values change after a version update
- Gap detection is occasionally off by a few pixels and the drag distance is always slightly wrong
- Web `X-Bogus` / `X-Dynosaur` / `X-Gnarly` or canvas environment does not match
- Retrying repeatedly after a failed single shot makes things worse and triggers a cooldown

### What I did

#### App (OEC captcha)

- Restored the App slider pure protocol flow: `captcha/get` → decrypt challenge → gap detection and distance calculation → behavior parameters / trajectory → `captchaBody` wrapping → `verify`.
- Aligned payload field differences across 3.0.77 / 2.0.0.899 (device info, gravity, timing relations, version fields, etc.) while keeping protocol and encryption layers unchanged.
- Built a minimal-input single-shot API: only `did / iid / verify_data / proxy`, with no cookie, xtoken, or extra signing headers; one call returns the result.
- Distinguished response shapes such as `VerifyErr`, `VerifyModelErr1`, `5014 too fast`, `5014 poor network environment`, verification too frequent, and timeout.
- Finding: single-shot App direct success is probabilistic and heavily affected by identity risk score and cooldown — roughly 30–40% on a clean identity's first attempt; repeated calls on the same identity make it worse. Clean identities, low frequency, and egress/identity rotation work best.

#### In-App H5 path (aid=1128)

- Restored the H5 slider pure protocol inside App WebView: decrypt challenge payload → parallel download of both images → local gap detection → assemble H5 payload → `captchaBody` → `verifyV2`.
- Confirmed that removing Web signing parameters (`X-Tts-Oec-Bsid` / `msToken` / `X-Bogus` / `_signature`) from the verify URL still returns 200, showing the H5 pure protocol path works independently.
- Performance: HTTP/3 connection reuse + parallel image downloads + local computation; a warm single solve takes ~**1.5–2.2s** and returns `code=200` in one attempt without retry.
- Verified that after the same `did` passes the H5 challenge, calling the App 1233 business endpoint switches from "slider required" to normal `code:0` data.
- Rate limit: after about 5–6 consecutive passes on one egress, verify may enter a 500 cooldown; recover after a few quiet minutes or switch egress.

#### Web (TikTok Shop H5)

- Restored the Web TikTok Shop slider flow: `captcha/get` → gap distance → trajectory and environment fields → `verify`.
- Handled consistency of Web signing headers and browser environment fingerprints including `X-Bogus` (with canvas environment), `X-Dynosaur`, and `X-Gnarly`.
- Aligned H5 SDK 3.0.77 / 2.0.0.899 field values and version differences, separating `platform=h5` from App direct payload fingerprints.
- Filled in `captchaBody` environment fields and behavior parameters without executing page scripts in a browser.

### Known limits

- App 1233 direct single-shot success is a probabilistic behavior score affected by identity risk, egress IP, and cooldown; it cannot be pushed to a stable 100% single shot.
- Pass state is time-limited: call the business API soon after passing (usually valid for a few minutes, occasionally shorter).
- Slider updates change payload values, gravity/timing fields, and Web signing parameters, requiring per-version diffs.
- Gap detection has roughly ±3px tolerance; occasional failures are detection noise.
- Only approach and metrics are documented here; core implementation code, keys, environment samples, and ready-to-use end products are not published.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok Android six-header signing / App Signature Suite (pure Python)](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: TikTok slider App 1233 / H5 1128 flows, `captchaBody` structure, gap detection, behavior parameters, Web signing and environment patching, failure code analysis
- Not shared: core implementation code, keys, environment samples, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
