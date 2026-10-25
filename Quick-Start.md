# 快速开始与定制

## 环境要求

Node.js ≥ 22.12。

## 本地开发

```bash
npm install
npm run dev        # http://localhost:4321
```

注意：`npm run dev` 只渲染页面，`/api/*` 由 Cloudflare Pages Functions 提供服务，**只有线上可用**——本地留言墙会显示「加载失败」、投稿提交会报错，属正常现象。需要本地调试 API 时可用 `npx wrangler pages dev`。

## 定制班级信息

1. **`src/site.config.ts`**：班级名、顶栏 logo、首屏徽章、首页统计数字——改这一个文件，全站所有「XX届X班」字样自动更新。
2. **`src/pages/index.astro`**：班级简介、人物志、荣誉、记忆墙的示例文案（搜索 `20XX` 和各区块的中文示例）。
3. **`public/js/index.js`**：首屏打字机轮播文案（`lines` 数组）。
4. 主题色（金色 `#e6c068`）在 `public/css/*.css` 中定义。

## 删除示例内容

模板自带三处示例，正式使用前删除前两个：

- `src/content/20250101.md` —— 示例文章
- `src/songs/20250101-example.json` —— 示例歌曲
- `public/pages/static/cover-placeholder.svg` —— 占位封面（可保留备用）

正式写内容请看 [内容格式](https://github.com/Vb-Lg/class-history-template/wiki/Content-Format)。
