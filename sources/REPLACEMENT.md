# 更换 OneBox 使用的 VLCKit 动态库

本包提供开发者自行构建、未经过 App Store 加密的 OneBox 可执行形式，包含运行所需资源与动态框架。Apple 开发者签名和描述文件已移除，不包含开发者私钥或用户媒体凭证。`build.json` 标明版本、平台及原始可执行文件哈希；请与同次发布的版本配套使用。

我们授予为自己使用而更换 LGPL 库、修改及调试的权限，详见 `OneBox-LGPL-permission.txt`。第三方许可证仍适用。库可在不重新编译 OneBox 的情况下更换；新的框架需要保持公开 API 和目标平台兼容。

## 准备框架

从同页下载对应源码包，解压后运行其中的 `restore-source-tree.py`，按其 README 构建你修改后的 tvOS VLCKit。真机选择 `tvos-arm64/VLCKit.framework`，模拟器选择 `tvos-arm64_x86_64-simulator/VLCKit.framework`。真机和模拟器的框架不能混用。

## 签名与安装

需要 macOS、Xcode、Python 3.9+。在 Xcode 为自己的 Apple 开发账号准备 tvOS 应用签名证书及匹配 `com.mervyn.onebox.tv` 的描述文件；如该标识不能在你的团队注册，可在本包 `OneBox.app/Info.plist` 修改 `CFBundleIdentifier` 为你拥有的标识，再使用匹配的描述文件。仅个人安装时开发签名即可，签名有效期由自己的账号决定。

```sh
python3 replace-vlckit.py OneBox.app \
  --framework /path/to/tvos-arm64/VLCKit.framework \
  --output /tmp/OneBox-Modified.app \
  --identity 'Apple Development: Your Name (YOURTEAM)' \
  --profile /path/to/your-tvos.mobileprovision
xcrun devicectl device install app --device YOUR_APPLE_TV_UDID /tmp/OneBox-Modified.app
xcrun devicectl device process launch --device YOUR_APPLE_TV_UDID com.mervyn.onebox.tv
```

模拟器使用单独生成的模拟器可执行包，无需开发者证书：

```sh
python3 replace-vlckit.py OneBox.app \
  --framework /path/to/tvos-arm64_x86_64-simulator/VLCKit.framework \
  --output /tmp/OneBox-Modified-Simulator.app --identity -
xcrun simctl install booted /tmp/OneBox-Modified-Simulator.app
xcrun simctl launch booted com.mervyn.onebox.tv
```

辅助脚本只操作新输出目录，会重新签名框架及应用，并检查签名。自行安装到同一标识可能覆盖已有应用；换用自己的应用标识可以独立安装。App Store 下载的加密可执行文件不适用于本流程；使用本页提供的开发者原始可执行包。
