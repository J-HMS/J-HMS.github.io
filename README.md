# 镜·回到当下｜GEO 答案站（构建产物）

- 生成时间：2026-12-24
- 默认 origin：`https://j-hms.github.io`
- 重新生成：在 `../ai-acquisition-geo-build/` 运行 `node build.mjs`（可用 `SITE_ORIGIN` 覆盖域名）
- 校验：`node validate.mjs`

## 页面

- `index.html` 首页
- `entity.html` 品牌实体页
- `author.html` 作者页（江湖墨杀）
- 11 个 P0 答案页（超出 Gate 1 最低 10 页要求 1 页）：M01、M02、M03、M05、M06、M08、E01、E02、E04、P01、P03

## 技术项

- 每页：H1、首段直答、canonical、JSON-LD（Article / FAQPage）、CTA 到体验申请表
- `robots.txt`、`sitemap.xml`、`llms.txt`
- 共享样式：`assets/style.css`

## 发布

- 线上地址：https://j-hms.github.io/
- 仓库：https://github.com/J-HMS/J-HMS.github.io （main 分支根目录，`.nojekyll`）
- 状态：14 页 + `robots.txt` / `sitemap.xml` / `llms.txt` 均已在线（HTTP 200）；已向 IndexNow 提交全部 URL
- 更新方式：本地改完 `node build.mjs` 后，在本目录 `git add -A && git commit -m "..." && git push`；Pages 会自动重建（约 1 分钟）