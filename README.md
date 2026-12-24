# 镜 · 回到当下（Mirror — Return to Now）

> 只回应此刻一句话的 AI 情绪镜子：一个元点、一句镜子话、一张非具象图，停十秒。  
> 不是心理咨询，不是治疗，不做诊断，不承诺疗效。

**在线体验：** https://j-hms.github.io/  
**30 秒镜子测试（不用注册、不保存输入）：** https://j-hms.github.io/mirror-test.html  
**首批体验申请（48 小时内由主理人手动回应）：** https://my.feishu.cn/share/base/shrcn8kMTAp9b9pJAIrUVSHRUKe

## 写给谁

10–18 岁孩子的妈妈：孩子厌学、拒学、闭门不出、沉迷手机，或妈妈自己情绪崩溃、觉得自己失败的时候，有一个地方可以先把你此刻的那句话接住，而不是立刻给建议。

## 这里有什么

- [镜·回到当下是什么](https://j-hms.github.io/p01-what-is-mirror.html)
- [元点是什么意思](https://j-hms.github.io/p03-what-is-yuandian.html)
- [照一面镜子｜30 秒镜子测试](https://j-hms.github.io/mirror-test.html)
- [品牌说明](https://j-hms.github.io/entity.html) · [作者页](https://j-hms.github.io/author.html)
- 11 个常见问题答案页（孩子厌学/拒学/闭门不出/情绪崩溃等场景）

## 边界（请先看）

- 这是情绪镜像与陪伴工具，**不是心理咨询、不是治疗、不做诊断、不承诺复学或疗效**。
- 「30 秒镜子测试」是 12 面固定镜子，不调用 AI、不诊断；输入只留在你的浏览器里，不上传、不保存。
- 首批体验为申请制：留下微信或邮箱后，48 小时内由主理人手动回应；价格以申请页说明为准。

## 作者

江湖墨杀 · 公开文章：https://www.woshipm.com/it/4115880.html

---

<details>
<summary>技术说明（维护者看）</summary>

- 静态站点，构建源在 `../ai-acquisition-geo-build/`；重新生成：`node build.mjs`；校验：`node validate.mjs`；镜子匹配行为测试：`node test-mirror.mjs`
- 页面：首页、品牌实体页、作者页、`mirror-test.html`（30 秒镜子测试互动页）、11 个答案页
- 每页含 canonical、JSON-LD（Article / FAQPage）、站内互链、内联 favicon；所有申请 CTA 带飞书 `prefill_从哪看到「镜」？=<来源>&hide_...=1`（自动写入来源并隐藏第 5 题）；镜子测试未命中不会硬猜，示例句会命中“并列不接”
- `robots.txt` / `sitemap.xml` / `llms.txt` 已在线
- 镜像图：`assets/mirror/p01.webp`–`p12.webp`（来自 `回到当下/mirror/deck/plates`，未改原图）
- 更新：改构建源 → `node build.mjs` → `node validate.mjs && node test-mirror.mjs` → 在本目录 `git add -A && git commit -m "..." && git push`；GitHub Pages 自动重建
- 定位：本站在 2026-12-24 20:35 后降级为**底稿/品牌实体页**，不是获客主阵地；主阵地为待授权的已有内容阵地（另见 `../00_开始这里.md`）

</details>