# 智悲佛网 · iOS 与 iPadOS

iPhone 和 iPad 共用此 App 目标。工程包含主屏幕小组件和随 iOS App 嵌入的 Apple Watch App。

## 本地构建

在 Xcode 中打开 `ios/ZhibeiFW.xcodeproj`，选择 `ZhibeiFW` 方案及对应设备。以下命令可在装有相应平台 SDK 的 Mac 上检查编译。

```sh
xcodebuild -project ios/ZhibeiFW.xcodeproj -scheme ZhibeiFW -configuration Debug -destination "generic/platform=iOS Simulator" CODE_SIGNING_ALLOWED=NO build
```
