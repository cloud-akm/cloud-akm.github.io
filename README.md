# 云云的小站 · 多模块个人站

纯静态多页面网站，托管于 GitHub Pages：https://cloud-akm.github.io/
仓库：cloud-akm/cloud-akm.github.io（main 分支根目录）

## 模块与文件

| 模块 | 页面 | 数据文件 | 更新方式 |
| --- | --- | --- | --- |
| 首页门户 | index.html | 无 | 改模块卡片直接编辑 index.html |
| 云云情报站（福利汇总） | deals.html | data.json | 每天定时任务自动生成 data.json 并发布，不要手工改 |
| 心得感悟 | notes.html | notes.json | 在 notes 数组里加一条 |
| 日记 | diary.html | diary.json | 在 entries 数组里加一条 |
| 电影资讯 | movies.html | movies.json | 定时任务更新，也可手工加 |
| 资源分享 | resources.html | resources.json | 后台「资源」标签页发布，也可手工加 |
| 留言板 | guestbook.html | 无（后端接口） | 游客免登录留言，见下 |
| 关于我 | about.html | about.json | 直接改字段 |
| 我的收藏（私人页） | favorites.html | favorites.json | 后台「收藏」标签页添加，见下 |

各页面运行时读取同目录的 JSON 数据文件渲染内容，改内容只需改 JSON，不用动页面。

## 各数据文件字段

- notes.json：`{"notes":[{"title":"标题","date":"2026-12-27","summary":"摘要","content":"正文，换行用 \n"}]}`
  页面按 date 倒序显示，点「展开全文」看正文。文件里有一篇示例，可删除。
- diary.json：`{"entries":[{"date":"2026-12-27","title":"标题（可空）","mood":"心情（可空）","content":"正文"}]}`
  页面按 date 倒序显示。文件里有一篇示例，可删除。
- movies.json：`{"updatedAt":"2026-12-27 20:00","movies":[{"title":"片名","releaseDate":"2027-01-01","genre":"类型","region":"地区","summary":"简介","sourceName":"来源名","sourceUrl":"来源链接"}]}`
  页面按上映日期从近到远显示，海报为 CSS 渐变占位。文件里有一条示例。
- resources.json：`{"updated":"2026-12-27","items":[{"id":"唯一标识","category":"software","title":"标题","date":"2026-12-27","summary":"摘要","content":"正文","link":"官网链接（可空）","linkText":"链接文字（可空）"}]}`
  category 取值：software 实用软件 / tutorial 网络教程 / game 游戏资源 / activity 活动线报。
  页面支持分类切换与标题搜索，点击展开详情。只放合法免费资源，链接指向官网。
- favorites.json：`{"updated":"2026-12-27","items":[{"id":"唯一标识","title":"标题","url":"链接","note":"备注（可空）","tag":"标签（可空）","date":"2026-12-27"}]}`
  页面按 date 倒序显示，支持搜索标题/备注、按标签过滤，标题点击新窗口打开链接。
- about.json：`{"nickname":"昵称","avatar":"☁️","tagline":"一句话","interests":["兴趣1"],"intro":"自我介绍","contact":"联系方式（可空）"}`
- data.json：福利数据，由 update_data.py 从福利巡检结果生成，勿手工编辑。

## 发布

把改动的文件推送到 GitHub 仓库 cloud-akm/cloud-akm.github.io 的 main 分支根目录，
GitHub Pages 会自动更新网站（约 1 分钟生效）。只改内容时只需推送对应的 JSON 文件。

注意：直接双击本地 html 以 file:// 打开时，浏览器会拦截读取 JSON 数据文件，
页面会显示加载失败提示（福利页有内嵌快照兜底）；通过网站地址访问则正常。
收藏/已领取保存在访问者浏览器本地，不受数据更新影响。

## 在线编辑后台（admin.html）

打开 https://cloud-akm.github.io/admin.html ，输入与日记页相同的密码解锁后，
可在线新增/编辑/删除日记、心得、资源与收藏，保存后直接发布到网站（约 1 分钟生效）。
日记页、心得页右上角有「✏️ 写一篇」、资源页有「✏️ 发布资源」、收藏页有「✏️ 添加收藏」入口直达对应标签页。

发布原理：后台通过 GitHub API 把 diary.json / notes.json / resources.json / favorites.json 提交到
cloud-akm/cloud-akm.github.io 仓库 main 分支，因此需要一个 GitHub 令牌：

1. 打开 https://github.com/settings/personal-access-tokens/new
2. 选 Fine-grained token；Repository access 选 Only select repositories，
   勾选 cloud-akm.github.io
3. Permissions 里把 Contents 设为 Read and write，有效期按喜好选
4. 生成后把令牌粘贴到后台的「发布令牌」框里保存

令牌只保存在填写它的那台设备的浏览器 localStorage 里，不会写进网站文件，
换设备需重新填一次；后台里可随时更换或清除。令牌过期后重新创建一个更换即可。

## 留言板（guestbook.html）

游客免登录留言，填昵称即可发布（昵称最多 24 字，留言最多 1000 字），
昵称会记在访问者浏览器本地，下次自动填好。
留言数据不在本站文件里，而是存在自建后端：
https://yunyun-comments.cloud-akm.workers.dev/comments?page=guestbook
（GET 读取、POST 发布、DELETE 删帖）。

站长删帖：每条留言右上角有「删除」按钮，点击后输入站长密码
（与日记页相同的密码）即可删除该条留言。

## 我的收藏（favorites.html，私人页）

直达地址：https://cloud-akm.github.io/favorites.html
与日记页相同的密码门，解锁后才能看收藏列表；同一次浏览器会话内解锁过日记/后台则免输。
这是私人页：不出现在任何页面导航和首页卡片里，只能靠直达链接访问，
页面带 noindex，搜索引擎不会收录。

添加收藏：打开后台 https://cloud-akm.github.io/admin.html?tab=favorites ，
在「⭐ 收藏」标签页填标题、链接、备注、标签保存即可；
收藏页右上角「✏️ 添加收藏」也能直达。
