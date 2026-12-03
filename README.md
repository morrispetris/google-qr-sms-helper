# Google QR SMS Helper — Firefox 版 (`google-qr-sms-helper`)

> **🦊 这是 Firefox 版本。** 本仓库是上游 [havenicec/google-qr-sms-helper](https://github.com/havenicec/google-qr-sms-helper)（仅支持 Chrome / Edge / Brave）的 Firefox 移植版（v1.1.1），由 fork [morrispetris/google-qr-sms-helper](https://github.com/morrispetris/google-qr-sms-helper) 维护。
> Firefox 没有 Chrome 的原生 `BarcodeDetector`，本版改用本地打包的 [jsQR](https://github.com/cozmo/jsQR) 解码二维码，并适配了 Gecko 的 Manifest V3（`browser_specific_settings.gecko`、`background.scripts`、`browser.*` API）。其余逻辑（iPad Mini UA 伪装、`[3,null,4]` 降级流程）与上游一致。改动明细见 [README-FIREFOX.md](./README-FIREFOX.md)。
>
> **This is the Firefox port** of the Chrome-only upstream extension. It targets **Firefox 128+** — see the installation section below, which replaces the upstream Chrome instructions.

<p align="center">
  <img src="https://img.shields.io/badge/Manifest-V3-1a73e8?style=flat-square&logo=googlechrome&logoColor=white" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Version-1.1.1-34a853?style=flat-square" alt="Version 1.1.1" />
  <img src="https://img.shields.io/badge/License-MIT-fbbc04?style=flat-square" alt="MIT License" />
  <img src="https://img.shields.io/badge/Platform-Firefox%20128%2B-ea4335?style=flat-square&logo=firefox&logoColor=white" alt="Platform" />
</p>

<p align="center">
  <b>将 Google 桌面端强制跨设备扫码验证（MO-SMS / GMS Constellation）一键降级回传统的「输入手机号接收 6 位短信验证码」流程。</b><br/>
  Switch Google's mandatory cross-device QR verification back to standard 6-digit SMS / Voice verification on desktop browsers.
</p>

---

## 📦 一、安装教程 (Installation — Firefox)

> **要求：Firefox 128 或更高版本**（普通版 / ESR 128 均可）。以下步骤取代上游的 Chrome 安装方式（`chrome://extensions/` 在 Firefox 中不存在）。

### 方式 1：下载本仓库 ZIP，临时加载（最简单）
1. 在本仓库页面点击绿色 **Code** 按钮 → **Download ZIP**，并解压到本地文件夹（会得到 `google-qr-sms-helper-main` 文件夹）。
2. 在 Firefox 地址栏输入 `about:debugging#/runtime/this-firefox` 并回车。
3. 点击 **「临时载入附加组件… (Load Temporary Add-on…)」**。
4. 选中解压文件夹里面的 **`manifest.json`** 文件（不要直接选 GitHub 的 ZIP——它的 `manifest.json` 不在压缩包根目录）。
5. 附加组件出现在「临时扩展」列表且无报错即安装完成。

> ⚠️ 临时加载的附加组件在 **Firefox 关闭后会被移除**，下次使用前重复第 2–4 步即可。

### 方式 2：通过 Git 克隆安装
```bash
git clone https://github.com/morrispetris/google-qr-sms-helper.git
```
然后按方式 1 的第 2–4 步，在 `about:debugging` 中选中克隆目录里的 `manifest.json`。

### 方式 3：永久安装（可选）
普通版 Firefox 只接受已签名的附加组件，二选一：
- 将 ZIP 提交到 [addons.mozilla.org 开发者中心](https://addons.mozilla.org/developers/) 做自用分发（unlisted）签名，安装签名后返回的 `.xpi`；或
- 使用 Firefox Developer Edition / Nightly / ESR，在 `about:config` 中把 `xpinstall.signatures.required` 设为 `false`，再到 `about:addons` → ⚙ →「从文件安装附加组件」选择 ZIP / `.xpi`。

---

## 🚀 二、保姆级图文使用教程 (Step-by-Step Usage Guide)

> [!IMPORTANT]
> **核心前提（必看）**：**不要**直接从第三方客户端（如 Antigravity / Gemini Code Assist 授权页）弹出的二维码页面降级（因为其 `continue` 参数包含多层嵌套重定向，会被 Google 重新拦截回二维码）。  
> **必须先打开 Google Cloud Console 通过 Cloud Shell 唤出原生的 `Verify` 窗口**！在这里过完一次短信验证后，你的 Google 账号权限将全局解锁，再回 Antigravity 等工具登录即可直接丝滑通过。

### 第 1 步：打开 Google Cloud Console 并唤起 Cloud Shell 验证
1. 在浏览器中登录你需要验证的 Google 账号，访问 **[https://console.cloud.google.com/](https://console.cloud.google.com/)**。
   - 若尚未登录，页面会先跳转到 Google 登录页——这是正常的（Cloud Shell 的 `[>_]` 图标要进入控制台后才有）。直接在该页登录，登录过程中出现的二维码页同样可以使用本插件（其 `continue` 正是 `console.cloud.google.com`）。
   - 若登录后已进入控制台但激活 Cloud Shell 时又弹出 `Verify`，则按下面第 2–3 步从 Cloud Shell 入口唤出二维码页。
2. 如下图所示，点击页面右上角导航栏的 **「激活 Cloud Shell」终端图标 `[>_]`**（或者直接点击页面右下角插件悬浮窗里的 **`1. 自动点击 Cloud Shell 终端图标`** 按钮）。
3. 在底部弹出的 `Verify your account` 窗口中，点击蓝色的 **`Verify`** 按钮：

![Cloud Shell Verify 入口示意](./assets/cloud-shell-verify.png)

---

### 第 2 步：在二维码页面点击「一键降级到短信选择框」
1. 点击 `Verify` 后，会弹出 Google 的二维码验证页面（`/v3/signin/challenge/iap/qrcode`）。
2. 等待二维码图片加载出来后，点击页面右下角插件悬浮面板上的 **「⚡ 一键降级到短信选择框」** 按钮：
   - 插件会自动识别页面上的二维码（Firefox 版使用本地打包的 `jsQR` 解码；Firefox 不支持 Chrome 的原生 `BarcodeDetector`）；
   - 自动在后台向 Google 发送 `MypxBd` 与 `YDtwf ([null, uuid, dsh, 7, null, tl, false])` 数据包，拿到 `[3, null, 4]`（非 Android 设备回退短信验证状态）；
   - 自动将当前标签页的请求头与环境伪装为 **`iPad Mini`**（无需手动按 F12 切换设备），并重定向到 `uplevelingstep/selection?...&idv_xdevice=1`。

---

### 第 3 步：选择「短信 (Text message)」并输入手机号接码
1. 页面会自动跳转进带有单选框的 **验证方式选择页 (`/uplevelingstep/selection`)**：
   - 勾选 **Text message (SMS) / 短信**（或语音通话），点击下一步。
2. 在手机号输入框中填入你的接码手机号（支持任意国家/地区的接码平台号码或实体卡号），点击发送验证码。
3. 收到 `G-xxxxxx` 的 6 位数字验证码后填入并点击 **Next**，即可完成账号验证！
4. 验证通过后，回到 Cloud Shell 或 Antigravity / Gemini CLI 刷新即可正常使用。

---

## ❓ 三、常见问题与避坑指南 (FAQ & Troubleshooting)

### Q1: 为什么我从别的链接点进二维码页，点降级后又跳回了二维码？
- **原因**：只有从 `https://console.cloud.google.com/` 点击右上角 **Cloud Shell `[>_]` -> `Verify`** 唤出的二维码页，其 `continue` 参数才是纯净的 `https://accounts.google.com/uplevelingstep/selection?TL=...&authuser=0&flowName=GlifWebSignIn&sarp=1&scc=1`。请务必按「第 1 步」从 Cloud Shell 入口进入。

### Q2: 为什么插件默认伪装成 `iPad Mini` 而不是 `iPad Pro` 或桌面浏览器？
- **原因**：Google 的 `uplevelingstep/selection` 接口会校验 `User-Agent`：
  - 桌面端（Windows / macOS）以及 Chrome F12 中的 `iPad Pro 13` 发送的都是 `Macintosh; Intel Mac OS X` 桌面级 UA，Google 检测到桌面环境会无视 `idv_xdevice=1` 强行跳回二维码。
  - 而 `iPad Mini` 发送的是纯移动端 `iPad; CPU OS 16_6 like Mac OS X ... Mobile/15E148` 请求头，且在提交 6 位验证码的 `/_/IdvUplevelingUi/data/batchexecute` 接口上必须保持前后完全一致的 `iPad Mini` 请求头（已在 v1.1.0 中通过 `declarativeNetRequest` 全路径自动覆盖，无需手动开 F12）。

### Q3: 点击「一键降级」提示“未能在当前页面识别到二维码”怎么办？
- 请确认使用的是 **Firefox 128+**，并等待页面上的黑色二维码图案完全显示后再点击按钮（Firefox 版用打包的 `jsQR` 解码，无需 `BarcodeDetector`）。
- 若右下角根本没有出现蓝色悬浮面板：该页面是在安装插件之前打开的——插件只对安装后打开/刷新的页面生效，刷新一次页面（`Cmd+R` / `Ctrl+R`）即可。

---

## ✨ 四、技术原理与工作流 (Architecture & Workflow)

```mermaid
sequenceDiagram
    participant U as Desktop Browser (User)
    participant E as Extension (Content + DNR)
    participant B as Background (Firefox event page)
    participant G as Google Identity Backend

    U->>G: 1. Trigger Verify from Cloud Console (Cloud Shell)
    G-->>U: Render /v3/signin/challenge/iap/qrcode
    U->>E: 2. Click "⚡ 一键降级到短信选择框"
    E->>E: Decode QR Canvas/Image via jsQR (Firefox)
    E->>B: Send QR URL (devicephoneverification/begin)
    B->>G: POST MypxBd (SelectNextVerificationMethod -> consent)
    B->>G: GET /devicephoneverification/consent (extract request UUID)
    B->>G: POST YDtwf [null, uuid, dsh, 7, null, tl, false]
    G-->>B: Return ["wrb.fr", "YDtwf", "[3, null, 4]"] (Non-Android Fallback)
    B-->>E: Fallback state locked
    E->>G: Redirect to uplevelingstep/selection?...&idv_xdevice=1 (with iPad Mini UA)
    G-->>U: Render SMS / Voice Radio Selection & 6-Digit Code Input
```

---

## 📁 目录结构 (Project Structure)

```text
google-qr-sms-helper/
├── assets/
│   └── cloud-shell-verify.png  # Cloud Shell Verify 入口示意图
├── manifest.json               # Manifest V3 配置文件（Firefox / Gecko 版）
├── background.js               # DNR 全路径 iPad Mini 请求头伪装 + [3,null,4] RPC 注入
├── content.js                  # 悬浮控制面板 + jsQR 二维码识别 + URL 清洗跳转
├── jsQR.js                     # jsQR 1.4.0 二维码解码库（Apache-2.0，本地打包，替代 BarcodeDetector）
├── README-FIREFOX.md           # Firefox 移植说明（改动明细与永久安装）
├── ua_spoof.js                 # Main-world navigator 属性对齐
├── LICENSE                     # MIT 开源协议
└── README.md                   # 项目说明与图文教程
```

---

## 📄 License

Released under the [MIT License](./LICENSE).
