# 紫微命盘 · 安卓 APK / iOS 自签安装说明

壳工程（Capacitor 6 WebView）——App 内部直接加载 `https://ziwei.yumitudouni.cn:16666`，
所以**网页内容更新不需要重新打包**；只有改 App 图标/权限/包名/启动页时才需要重出包。

---

## 一、安卓 APK（已生成，可直接安装）

- 文件：`ziwei-android-cd4198970dd5.apk`（3.7 MB）
- 包名：`com.yumitudouni.ziwei`　版本：`1.0.0 (1)`　minSdk 22 / targetSdk 34
- 签名：自签证书 `CN=Yumitudouni, O=Ziwei`（SHA-256 `41f37dce…8627`），
  有效期 10000 天，后续升级必须用同一个 keystore（`ziwei-release.keystore`，口令 `Ziwei2026pwd`）。
- 下载（任选其一，手机浏览器打开）：
  - `https://ziwei.yumitudouni.cn:16666/api/dl/ziwei-android-cd4198970dd5.apk`
  - `http://192.168.1.4:3000/api/dl/ziwei-android-cd4198970dd5.apk`（同一 WiFi 时）

安装步骤：
1. 手机浏览器打开上面的链接 → 下载；
2. 点通知栏里的 apk → 允许「安装未知应用」→ 安装；
3. 首次打开若提示「网络不可用」，确认手机能访问 `ziwei.yumitudouni.cn:16666`（4G/5G 也行）。

> 微信内直接点链接会拦截 apk 下载，请复制到系统浏览器打开。

重新构建（改代码后）：
```bash
cd ziwei-app/android
export ANDROID_HOME=/opt/android-sdk JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
/opt/gradle-8.2.1/bin/gradle assembleRelease --no-daemon
# 产物：app/build/outputs/apk/release/app-release.apk
```

---

## 二、iOS：不能"未签名直接装"，必须签名（含免费自签）

iOS 的安全模型不允许安装未签名 App，所以路线是：**先产出未签名 .ipa，再用你自己的 Apple ID 签名安装**（不经过 App Store、不用 688 元开发者账号）。

### 2.1 为什么这台机器出不了 ipa
编译 iOS 必须有 macOS + Xcode（Swift 工具链只在苹果系统上）。当前服务器是 Linux，所以：
- ✅ 已完成：Capacitor iOS 工程（`ziwei-app/ios/App/App.xcodeproj`）、App 图标、启动图、显示名「紫微命盘」、`Info.plist` 已配好；
- ✅ 已完成：GitHub Actions 一键出包工作流 `.github/workflows/ios-unsigned-ipa.yml`（macOS runner，`CODE_SIGNING_ALLOWED=NO` 出未签名 ipa）；
- ❌ 未做：真正编译（需要 macOS 机器，或让 Actions 跑）。

### 2.2 三条可选路（按省事程度排序）

**路线 A：GitHub Actions 自动出 ipa（推荐，免费）**
1. 新建一个 GitHub 私有仓库（空仓库即可）；
2. 把 `ziwei-app` 目录推上去（`git init && git add . && git commit -m init && git push`）；
3. 仓库 → Actions → 左侧 `build-unsigned-ipa` → `Run workflow`；
4. 约 6–10 分钟跑完 → 页面底部 Artifacts 下载 `Ziwei-unsigned-ipa`（里面是 `Ziwei-unsigned.ipa`）。

**路线 B：借用 Mac 编译**
装有 Xcode 的 Mac + `cd ziwei-app && npm i && npx cap sync ios`，打开 `ios/App/App.xcworkspace`，
选中真机 → Signing & Capabilities 里填你的 Apple ID Team → Product → Archive →
Distribute App → Development → 导出 ipa。

**路线 C：直接把网页版加到主屏幕（零安装、零签名）**
Safari 打开 `https://ziwei.yumitudouni.cn:16666` → 分享 → 添加到主屏幕。功能和 App 完全一致（就是同一个网页），只是没有独立图标包名。

### 2.3 拿到 ipa 之后：用 Apple ID 自签安装

**方式一：Sideloadly（Windows / macOS 都能用，最简单）**
1. 电脑装 [Sideloadly](https://sideloadly.io/)（还有 iTunes / Apple Devices 驱动）；
2. 数据线连 iPhone，iPhone 上点「信任此电脑」；
3. Sideloadly 里选 ipa、填你的 Apple ID（会提示输入密码做签名，密码只在本机用）；
4. 点 Start → 手机桌面出现 App；
5. 首次打开前：设置 → 通用 → VPN与设备管理 → 信任你的 Apple ID 描述文件；
6. 免费 Apple ID 签名的 App **7 天后失效**，重连电脑用 Sideloadly 再签一次即可（数据不丢）。

**方式二：AltStore / SideStore（手机上续签，免电脑）**
- 需要一台常开的电脑跑 AltServer，或 SideStore 配 WireGuard；
- 优点：7 天到期可在手机上自动续签，不用插线。

**方式三：付费开发者账号（$99/年）**
- 签名有效期 1 年，可用 TestFlight 或 Ad Hoc 分发给 100 台设备，最省心的长期方案。

### 2.4 想改 App 信息时
- 图标：替换 `ios/App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png`（1024×1024）；
- 启动图：`ios/App/App/Assets.xcassets/Splash.imageset/splash-2732x2732*.png`；
- 显示名：`ios/App/App/Info.plist` 的 `CFBundleDisplayName`；
- 包名（Bundle ID）：Xcode 里 App target → General → Bundle Identifier（默认 `com.yumitudouni.ziwei`）；
- 加载的网址：`capacitor.config.json` 的 `server.url`。

---

## 三、两端的共同前提

- 手机必须能访问 `https://ziwei.yumitudouni.cn:16666`（该域名证书 2027-02-17 到期，注意 Lucky 自动续期）；
- App 是 WebView 壳，登录态存在 WebView 里；清除 App 数据等于退出登录；
- 若以后域名或端口变化，需要改 `capacitor.config.json` 并重新打包两端。
