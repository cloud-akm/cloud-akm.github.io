# 云云情报站

纯静态网站，托管于 GitHub Pages：https://cloud-akm.github.io/
仓库：cloud-akm/cloud-akm.github.io（main 分支根目录）

打开网站即情报站，汇总免费福利、电影资讯与资源分享。

## 模块

| 模块 | 页面 | 数据 | 更新方式 |
| --- | --- | --- | --- |
| 情报站（首页） | index.html | data.json | 每日巡检后同步 data.json（update_data.py 生成） |
| 电影 | movies.html | movies.json | 每天更新近期定档影片 |
| 资源分享 | resources.html | resources.json | 每天同步合法活动线报/教程/正版免费软件资讯，或在后台发布 |
| 留言板 | guestbook.html | 自建后端 | 游客免登录留言 |
| 资源后台 | admin.html | resources.json | 密码解锁后在线编辑资源 |

旧地址 deals.html 会自动跳转到首页 index.html。

## 数据文件

- `data.json`：情报站福利数据（更新时间 + deals 数组），首页运行时读取，内嵌快照兜底。
- `movies.json`：电影条目（片名/上映日期/类型/简介/来源链接）。
- `resources.json`：资源条目 `{updated, items:[{id,category,title,date,summary,content,link,linkText}]}`，
  category 取 software（实用软件）/ tutorial（网络教程）/ game（游戏资源）/ activity（活动线报）。

## 资源后台（admin.html）

打开 https://cloud-akm.github.io/admin.html ，输入站长密码解锁后，
可新增/编辑/删除资源条目，保存后通过 GitHub API 把 resources.json
提交到 cloud-akm/cloud-akm.github.io 仓库 main 分支发布，约 1 分钟网站更新。

发布需要一个 GitHub 令牌（只保存在填写它的那台设备的浏览器 localStorage 里，
不会写进网站文件，换设备需重新填一次）：

1. 打开 https://github.com/settings/personal-access-tokens/new
2. 选 Fine-grained token；Repository access 选 Only select repositories，
   勾选 cloud-akm.github.io
3. Permissions 里把 Contents 设为 Read and write，有效期按喜好选
4. 生成后把令牌粘贴到后台的「发布令牌」框里保存

资源页右上角「✏️ 发布资源」可直达后台。

## 留言板（guestbook.html）

游客免登录留言，填昵称即可发布（昵称最多 24 字，留言最多 1000 字），
昵称会记在访问者浏览器本地，下次自动填好。
留言数据不在本站文件里，而是存在自建后端：
https://yunyun-comments.cloud-akm.workers.dev/comments?page=guestbook
（GET 读取、POST 发布、DELETE 删帖）。

站长删帖：每条留言右上角有「删除」按钮，点击后输入站长密码即可删除该条留言。
