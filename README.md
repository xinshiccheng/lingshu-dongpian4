# 懂片帝 · 灵枢插件（dongpian4）

给 [灵枢 Lingshu](https://github.com/kongtong9527/Lingshu-releases) iOS 客户端写的懂片帝（dongpian4.com）专属插件：在灵枢里浏览懂片帝的电影、剧集、短剧、动漫、综艺、纪录片，搜索片名，进详情选集，直接播放。

- 插件 id：`dongpian4`
- 版本：`1.0.0`
- 内容分级：`suggestive`（站点含成人分类，插件已在列表/搜索中过滤 `adult` 条目）
- 最低运行时契约：`1.7.0`

## 文件清单

| 文件 | 用途 |
| --- | --- |
| `dongpian4.plugin.js` | 插件本体（单文件，自包含） |
| `manifest.json` | 仓库索引，App「添加仓库」时读取 |
| `_fixtures/dongpian4/` | 离线快照，仅用于本地验证，可不部署 |

## 已实现的能力

| 入口 | 说明 |
| --- | --- |
| 发现页 | 8 个分区：大家都在看、韩剧在追、日剧上新、美剧续看、国产新剧、高分电影、电影热播、院线热映；每区可「更多」 |
| 目录页 | 电影 / 剧集 / 短剧 / 动漫 / 综艺 / 纪录片 / 热播榜 / 高分电影 / 韩剧在追，带排序筛选 |
| 搜索 | 站内片名搜索，可按类型过滤（电影/剧集/短剧/动漫/综艺/纪录片） |
| 详情 | 简介、类型/地区/年份/主演/导演（可点进列表或搜索）、全部剧集、其他季与版本 |
| 播放 | 按集解析多采集线路，自动选站点偏好最高且可直连的 m3u8；官方加密线路不在插件内绕过 |

## 安装（推荐：自建一个仓库）

灵枢通过仓库索引安装插件，插件文件与 `manifest.json` 放在同一个目录即可。

1. 在 GitHub 新建一个 **public** 仓库（例如 `lingshu-dongpian4`）。
2. 上传本目录里的 `dongpian4.plugin.js` 和 `manifest.json` 到仓库根目录。
3. 取得 manifest 的 raw 地址：

   ```text
   https://raw.githubusercontent.com/<你的用户名>/lingshu-dongpian4/main/manifest.json
   ```

   默认分支是 `master` 时把 `main` 换成 `master`。
4. 打开灵枢 App →「插件」tab → 右上角「仓库」→「添加仓库」→ 粘贴上面的 raw 地址 → 确认。
5. 在仓库列表里安装「懂片帝」，装好后即可在插件页使用。

> 任何能直接返回 JSON 的静态 HTTPS 地址都可以（对象存储、自建站点等），不限于 GitHub。
> 更新插件时同步改插件头与 `manifest.json` 的 `version` / `updatedAt`。

## 本地验证（可选）

需要 Node.js 18+，以及 `lingshu-runtime` 的 CLI：

```bash
git clone https://github.com/kongtong9527/lingshu-runtime.git
cd lingshu-runtime && npm install && npm run build

cd /path/to/lingshu-dongpian4
node ../lingshu-runtime/dist/index.js test dongpian4 --dir .

# 在线
node ../lingshu-runtime/dist/index.js run dongpian4 list --dir .
node ../lingshu-runtime/dist/index.js run dongpian4 search "庆余年" --dir .
node ../lingshu-runtime/dist/index.js run dongpian4 explore --dir .
node ../lingshu-runtime/dist/index.js run dongpian4 detail "https://dongpian4.com/player/<影片ID>" --dir .
node ../lingshu-runtime/dist/index.js run dongpian4 play "https://dongpian4.com/player/<剧集token>" --dir .

# 离线（用随附快照）
node ../lingshu-runtime/dist/index.js run dongpian4 list --dir . --fixture _fixtures/dongpian4/list.json
node ../lingshu-runtime/dist/index.js run dongpian4 search "庆余年" --dir . --fixture _fixtures/dongpian4/search.json
node ../lingshu-runtime/dist/index.js run dongpian4 explore --dir . --fixture _fixtures/dongpian4/feed.json
node ../lingshu-runtime/dist/index.js run dongpian4 detail "https://dongpian4.com/player/av_TXzT3H4oWOyHE5q5oYZQxiyDolnTJI6v7txq9JwZKliUq3vC_9sHaYKid7rH9rxAY5JrrBbwWcgiGl4" --dir . --fixture _fixtures/dongpian4/detail.json
```

`play` 会用快照里的线路地址去请求真实视频流，因此需要联网。

## 已知限制

- 站点给官方线路（1080P/4K「官方V/S/Z」等）返回的是需要额外票据解析的加密入口；插件不绕过站点登录、额度或加密，只在**游客可直连**的采集线路里择优。个别影片若只剩官方加密线路，插件会明确报错并提示到站点内观看。
- 采集线路由第三方 CDN 提供，可能临时失效或限地区；同一条目通常有多条线路，重进详情换一集/重试即可。
- 站点含成人分类，插件在列表与搜索结果中过滤 `adult` 条目；搜索露骨词可能得到空结果，这是预期行为。
- 数据与版权归懂片帝及对应内容方所有，插件只做页面数据整理，不缓存、不转存任何视频。

## 免责声明

本项目是非官方第三方插件，与懂片帝、灵枢均无隶属关系。使用前请确认你所在地区访问该站点、观看其中内容的合法性，并遵守站点条款。插件按「现状」提供，不对站点可用性、内容合法性或播放质量作任何担保。
