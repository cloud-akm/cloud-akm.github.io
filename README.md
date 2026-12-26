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
| 关于我 | about.html | about.json | 直接改字段 |

各页面运行时读取同目录的 JSON 数据文件渲染内容，改内容只需改 JSON，不用动页面。

## 各数据文件字段

- notes.json：`{"notes":[{"title":"标题","date":"2026-12-27","summary":"摘要","content":"正文，换行用 \n"}]}`
  页面按 date 倒序显示，点「展开全文」看正文。文件里有一篇示例，可删除。
- diary.json：`{"entries":[{"date":"2026-12-27","title":"标题（可空）","mood":"心情（可空）","content":"正文"}]}`
  页面按 date 倒序显示。文件里有一篇示例，可删除。
- movies.json：`{"updatedAt":"2026-12-27 20:00","movies":[{"title":"片名","releaseDate":"2027-01-01","genre":"类型","region":"地区","summary":"简介","sourceName":"来源名","sourceUrl":"来源链接"}]}`
  页面按上映日期从近到远显示，海报为 CSS 渐变占位。文件里有一条示例。
- about.json：`{"nickname":"昵称","avatar":"☁️","tagline":"一句话","interests":["兴趣1"],"intro":"自我介绍","contact":"联系方式（可空）"}`
- data.json：福利数据，由 update_data.py 从福利巡检结果生成，勿手工编辑。

## 发布

把改动的文件推送到 GitHub 仓库 cloud-akm/cloud-akm.github.io 的 main 分支根目录，
GitHub Pages 会自动更新网站（约 1 分钟生效）。只改内容时只需推送对应的 JSON 文件。

注意：直接双击本地 html 以 file:// 打开时，浏览器会拦截读取 JSON 数据文件，
页面会显示加载失败提示（福利页有内嵌快照兜底）；通过网站地址访问则正常。
收藏/已领取保存在访问者浏览器本地，不受数据更新影响。
