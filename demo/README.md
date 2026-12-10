# OneBox review media

These synthetic video patterns and audio tones were generated with FFmpeg for OneBox playback testing. The MP4 and each of the two OneBox HLS samples are 48 seconds long.

- [OneBox test catalog](onebox-demo-catalog.json) is a static CMS JSON entry for the app's Home tab. It lists six HLS URLs, including four Apple CDN examples and two original OneBox test patterns. Apple hosts its examples. See [Apple Developer's HLS examples](https://developer.apple.com/streaming/examples/).
- [OneBox channel list](onebox-demo.m3u) contains the two original HLS samples for the TV tab.

Add the catalog URL as an HTTP / HTTPS server with Auto Detect. The static catalog supports browsing and opening individual details. It sends the same list for category, search and paging requests.
