# 造物所手记 · 评论后端（Twikoo on Netlify）

这是博客评论区 Twikoo 的后端，对应 `qqtryai/qqtryai.github.io` 仓库的 `twikoo-netlify` 分支。

- Netlify 导入本分支，构建命令留空，发布目录 `.`，函数目录 `netlify/functions`
- 数据库：MongoDB Atlas 免费 M0 集群
- 环境变量（Netlify 站点设置里配）：`MONGODB_URI` = Atlas 连接字符串（含数据库名，如 `...mongodb.net/twikoo?retryWrites=true&w=majority`）
- 云函数地址：`https://<你的站点>.netlify.app/.netlify/functions/twikoo`，填进博客 `source` 分支的 `config/_default/params.toml` → `[comments.twikoo] envId`
