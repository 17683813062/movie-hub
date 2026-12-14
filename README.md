# 影视插件合集（movie-hub）

一个仓库托管全部 Stremio 影视插件 + 网页播放壳子。所有插件的 manifest 都能在线访问，添加到壳子即可播放。

---

## 一、在线地址总表

### 网页播放壳子

| 用途 | 地址 |
|---|---|
| GitHub Pages 版 | `https://17683813062.github.io/stremio-web-player/` |
| WorkBuddy 托管版 | `https://stremio-web-player.app.workbuddy.host/?sharecode=DOORFB77YV` |
| 壳子仓库 | `https://github.com/17683813062/stremio-web-player` |

### 三个影视插件（统一从本仓库安装）

| 插件 | manifest.json 地址 | 类型 | 说明 |
|---|---|---|---|
| **橘子TV · 实时影视** ⭐ | `https://17683813062.github.io/movie-hub/juzitv87/manifest.json` | 运行时插件 | 零后端、**运行时获取**，点哪集才解析哪集，剧集完整，播放直连 CDN |
| **韩小圈影视** | `https://17683813062.github.io/movie-hub/jennyhow/manifest.json` | 静态插件 | 韩剧/电影/综艺/动漫，离线有限预生成 + 播放直连 CDN，零后端 |
| **静态插件示例** | `https://17683813062.github.io/movie-hub/demo/manifest.json` | 静态插件 | 教学用演示数据（4 电影 + 1 剧集 + 多画质 + 字幕） |

本仓库 Pages 站点:`https://17683813062.github.io/movie-hub/`
本仓库地址:`https://github.com/17683813062/movie-hub`

### 各插件资源路径

```
https://17683813062.github.io/movie-hub/demo/manifest.json
https://17683813062.github.io/movie-hub/jennyhow/manifest.json
https://17683813062.github.io/movie-hub/juzitv87/manifest.json
```

### 旧地址（仍可用，推荐用上表统一地址）

| 插件 | 旧地址 |
|---|---|
| 韩小圈 | `https://17683813062.github.io/jennyhow-addon/manifest.json` |
| 静态示例 | `https://17683813062.github.io/stremio-addon/manifest.json` |

---

## 二、怎么用

**在网页壳子里**：打开壳子 → 右上角齿轮 → 插件管理 → 粘贴上表 manifest 地址 → 添加 → 点「切换」激活。可同时添加多个插件。

**在 Stremio 客户端里**：设置 → 附加组件 → 添加 → 粘贴 manifest 地址。
⚠️ 仅静态插件（demo / jennyhow）支持；橘子TV 是运行时插件，依赖壳子内置适配器，只能在上面的网页壳子里用。

---

## 三、三个插件的区别

| 维度 | 橘子TV (juzitv87) | 韩小圈 (jennyhow) | 示例 (demo) |
|---|---|---|---|
| 数据来源 | 浏览器运行时直连站点 API | 离线预生成的静态 JSON | 手写静态 JSON |
| 是否需要服务器 | ❌ 不需要 | ❌ 不需要 | ❌ 不需要 |
| 是否全量拉取 | ❌ 点哪集解析哪集 | ❌ 每类限量 + 首集/最新集 | 数据量本身就很小 |
| 剧集完整度 | 完整（API 一次返回全部分集） | 有限（每部约 6 集） | 演示用 3 集 |
| 技术关键 | 浏览器内复现 MD5 签名 + CORS | 播放页 m3u8 直链稳定 | 文件路径映射 URL |
| 客户端要求 | 需支持 `x-runtime` 的壳子 | 标准 Stremio 客户端即可 | 标准 Stremio 客户端即可 |

### 橘子TV 为什么能「零服务器 + 运行时获取」

实测 `juzitv87.app` 的关键性质：

| 检查项 | 结果 |
|---|---|
| API 域名 | `/js/baseUrlList.js` 下发多个轮换域名 |
| CORS | API 域名全部 `Access-Control-Allow-Origin: *`，OPTIONS 预检通过 ✅ |
| 登录/验证码 | 不需要，匿名即可取全部数据 ✅ |
| 请求签名 | 算法完全在前端 JS：参数排序拼 `k=v&` + appKey 取 MD5，浏览器可原样复现 ✅ |
| 播放地址 | 详情接口一次返回完整剧集列表 + 多条 m3u8 直链 ✅ |
| 视频分片 | 主清单、子清单、TS 分片全部 GET 200 且 CORS `*` ✅ |

链路：浏览器内算签名 → 直连站点 API 取列表/详情/播放地址 → hls.js 直连 CDN。全程无自建服务器、无全量拉取。

风险：商业接口的签名算法与轮换域名可能变动，稳定性不如静态预生成站。

---

## 四、目录结构

```
movie-hub/
├── demo/       静态示例插件（manifest + catalog/meta/stream/subtitles）
├── jennyhow/   韩小圈静态插件（离线预生成数据）
├── juzitv87/   橘子TV 运行时插件（仅 manifest + 图标，数据由壳子适配器实时生成）
└── publish.js  一键发布整个仓库到 GitHub Pages（REST API，无需 git push）
```

橘子TV 的运行时适配器在壳子仓库：`stremio-web-player/js/runtime/juzitv87.js`。

---

## 五、合规说明

本合集仅做技术演示。目标站点是未授权的影视采集站，内容涉及版权保护作品。
公开发布等同于协助盗版分发，请自行评估并在适用法律框架内使用。
示例插件使用的是版权清晰的公开测试素材。
