# 班史模板 class-history-template

基于 **Astro 7 + Cloudflare Pages** 的班级纪念册模板：班史文章、班级歌单、留言墙、在线投稿（PR 审核流）开箱即用。

## 功能一览

- 🏠 **首页**：班级简介、人物志、荣誉墙、记忆墙（均为示例文案，可自行替换）
- 📖 **班史列表 / 文章页**：`src/content/*.md` 自动生成，按日期升序排列，支持封面、摘要、上下篇导航
- 🎵 **班级歌单**：`src/songs/*.json` 自动生成，支持每日随机排序、随机抽歌
- 💬 **留言墙**：Cloudflare D1 数据库存储
- 📝 **在线投稿**：班史 / 音乐两种表单，提交后由 [cms-bot](https://github.com/Vb-Lg/class-history-template/wiki/CMS-Bot) 自动建分支并发 PR，管理员审核合并后自动发布

## 文档导航

| 页面 | 内容 |
| --- | --- |
| [快速开始与定制](https://github.com/Vb-Lg/class-history-template/wiki/Quick-Start) | 本地开发、班级信息定制、删除示例内容 |
| [内容格式](https://github.com/Vb-Lg/class-history-template/wiki/Content-Format) | 班史文章 / 歌曲的文件格式与字段说明 |
| [部署到 Cloudflare Pages](https://github.com/Vb-Lg/class-history-template/wiki/Deployment) | 构建配置、环境变量总表 |
| [cms-bot 使用教程](https://github.com/Vb-Lg/class-history-template/wiki/CMS-Bot) | 投稿机器人的创建、安装与配置 |
| [留言墙（D1）](https://github.com/Vb-Lg/class-history-template/wiki/Message-Board) | D1 数据库建表与绑定 |
| [Turnstile 人机验证](https://github.com/Vb-Lg/class-history-template/wiki/Turnstile) | 投稿表单人机验证（可选） |

## 相关链接

- 模板仓库：[Vb-Lg/class-history-template](https://github.com/Vb-Lg/class-history-template)
- cms-bot 公开页（创建后可用）：https://github.com/apps/cms-bot
