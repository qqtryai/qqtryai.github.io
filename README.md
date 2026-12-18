# 造物所手记 · 站点源码

这是 `https://qqtryai.github.io/` 的 Hugo 源码分支。

- `source` 分支：Hugo 源码（本分支）
- `main` 分支：构建产物（由 GitHub Actions 自动更新，不要手改）
- 写文章：在 `content/post/` 下新建文件夹并放 `index.md`，推到 `source` 分支即可自动部署
- 站点配置：`config/_default/`
- 评论（Twikoo）的 envId：`config/_default/params.toml` → `[comments.twikoo] envId`
- 评论后端代码在 `twikoo-netlify` 分支（Netlify Functions 入口，免费额度）；数据库用 MongoDB Atlas 免费 M0，连接串以环境变量 `MONGODB_URI` 配在 Netlify 站点里
