# OneBox TV Player · 支持与发布材料

OneBox 是 Apple TV 上的用户媒体播放器，连接用户自行提供的 Emby、SMB、HTTP/HTTPS 媒体与播放列表。应用不附赠影视内容。

## 公开页面

- [网站首页](https://onebox-tv.github.io/)
- [隐私政策](https://onebox-tv.github.io/privacy.html)
- [使用与支持](https://onebox-tv.github.io/support.html)
- [开源许可与下载](https://onebox-tv.github.io/licenses.html)
- [源码、动态库替换包及校验值](https://github.com/onebox-tv/onebox-tv.github.io/releases/tag/v1)

本仓库仅存放公开网页与分发说明。OneBox 应用源码、开发者签名凭证、用户服务器配置和验收日志不在此仓库。

## 源码与动态库替换

当前材料对应 OneBox 1.0.1 (2)、VLCKit 4.0.0a26。GitHub Releases 提供 VLCKit/VLC/contrib 对应源码、UniFFI 0.32.2 源码、同版本未加密应用可执行形式、替换工具与 SHA-256 校验值。替换包移除了原签名和描述文件，供个人更换兼容动态库并使用自己的 Apple 身份重新签名。

下载后可在同一目录执行：

```sh
shasum -a 256 -c SHA256SUMS
```

请保留旧发行版本的下载。较大的归档不提交到普通 Git 历史。

## 网站维护

GitHub Pages 从 main 分支根目录发布；网站为无脚本的静态 HTML/CSS。网页由主项目的 scripts/prepare-public-site.cjs 按明确文件清单导出，归档单独上传 Releases。本仓库的 publication.json 记录下载仓库及已确认的标签。

第三方组件遵循各自许可证，完整版权告知见许可页和源码包；本仓库的公开可见性不改变 OneBox 应用的版权或第三方许可。

请通过 [OneBox 项目支持](https://github.com/onebox-tv/onebox-tv.github.io/issues) 联系我们。Issue 是公开的。需要私下处理的隐私请求，可先提交一条不含个人信息的 Issue，注明希望私下联系。

## 播放演示

- [六段 OneBox 图标动效短片](https://onebox-tv.github.io/demo/brand/)
- [原创短片的主页目录](https://onebox-tv.github.io/demo/onebox-brand-catalog.json)
- [原创短片的两路测试频道](https://onebox-tv.github.io/demo/onebox-brand.m3u)
- [六条样片的示例目录](https://onebox-tv.github.io/demo/onebox-demo-catalog.json)
- [两路测试图的频道列表](https://onebox-tv.github.io/demo/onebox-demo.m3u)
- [自制测试图 MP4](https://onebox-tv.github.io/demo/onebox-demo.mp4)
