# pronzcw 的数字工坊

在线主页：<https://pronzcw.github.io>

这是一个极简、纯静态、数据驱动的个人数字作品库，用来集中收纳游戏插件、互动网页、小说、视频演示与 AI 创造实验。

## 如何添加新作品或修改个人资料

所有内容都在 [`works.json`](./works.json) 中维护，不需要修改页面代码：

- **修改主页标题 / 统一 ID / 简介 / 添加 B站等链接**：编辑 `works.json` 顶部的 `profile` 字段。
- **新增一件作品**：在 `works.json` 的 `works` 数组里追加一条对象即可，提交后 GitHub Pages 会自动更新上线。
