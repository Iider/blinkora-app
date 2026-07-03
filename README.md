# Blinkora App

这是 Blinkora 的 Android 套壳 App，使用 HBuilderX / uni-app x 开发。App 本身只负责保存服务器地址、承载 Blinkora WebView、处理启动页和安卓返回手势。

## 当前行为

- 首屏直接进入 `pages/webview/webview`，避免已配置地址后冷启动闪现配置页。
- 未配置服务器地址时跳到 `pages/index/index` 填写地址。
- WebView 加载阶段显示 Blinkora logo 启动页。
- 安卓系统返回会先通过 `blinkora:native-back` 事件交给 Blinkora 网页处理；网页没有消费时再走 WebView 历史返回。
- 支持局域网 HTTP 地址，网络安全配置在 `nativeResources/android/res/xml/blinkora_network_security_config.xml`。

## 开发和打包

1. 用 HBuilderX 打开本目录。
2. 使用 HBuilderX 云打包生成 Android 安装包。
3. `unpackage/dist` 和 `unpackage/resources` 是生成产物，不提交到 git。

## 入口文件

- `pages.json`：页面顺序和启动页配置。
- `pages/webview/webview.uvue`：Blinkora WebView、启动页、安卓返回桥接。
- `pages/index/index.uvue`：服务器地址配置页。
- `static/splash-logo.png`：启动页高清 logo。
