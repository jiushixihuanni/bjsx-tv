# 百家碎戏TV（bjsx-tv）

Android TV 点播 App：百家碎戏 / 秦人秦腔 / 电视直播 / 东马寨回忆。minSdk 17，小米电视等老机型都能跑。

## 下载

见 Releases 页：https://github.com/jiushixihuanni/bjsx-tv/releases

- `bjsx-tv-1.3.78.apk`　标准版（内置 119 台 udpxy 组播源，含「4K频道」14 个 4K 台，EPG 走 NAS 5678）
- `bjsx-tv-1.3.78-parent.apk`　父母版（内置 136 台陕西电信单播源，EPG 走 e.v1iptv.com）

安装：电视上「设置 → 系统设置 → 检查新版本」自动升级，或 adb install -r 覆盖安装。

## 电视直播分类（1.3.78 起）

中央电视台 / 省内电视台 / 卫视 / 4K频道 / 其他频道，有内容才显示。

4K 归类规则：台名带 4K / UHD，或源里分组写成 `group-title="4K"`，都进「4K频道」；自己加 4K 台时名字带上 4K 就行。

内置 119 台：央视 26 / 省内 22 / 卫视 38 / 4K 14 / 其他 19；父母版 136 台里只有 `CCTV4K` 一个 4K 台。

## 检测更新（GitHub 镜像源 · 自动测速）

1.3.77 起，「检查新版本」和「下载 APK」都同时并发探测十来条线路（raw、GitHub Pages、jsDelivr 的 cdn / gcore / fastly / testingcf、gh-proxy、ghfast、cdn.gh-proxy、gh.catmak），谁先答应用谁，失败自动按快慢顺序往后兜；多条线路命中不同缓存时取 versionCode 最大的那份。

在线更新清单：

- 标准版：https://jiushixihuanni.github.io/bjsx-tv/version.json
- 父母版：https://jiushixihuanni.github.io/bjsx-tv/version-parent.json

（上面两条只是其中一路，App 里另外还有 raw、jsDelivr 四个节点和几条反代，随便通一条就能更新）

## 开发者

就是喜欢你　·　一个不会代码的英语盲