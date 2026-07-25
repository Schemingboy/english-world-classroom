# English World 一对一词汇课堂台

单文件离线 HTML 词汇教学工具，无框架、无 CDN、无后端。

## 部署

纯静态托管，根目录直接输出 `index.html`：

- 构建命令：留空
- 输出目录：`./`
- 环境变量：无

入口：
- 国内：EdgeOne Pages（腾讯云国内版，加速区域「全球可用区（不含中国大陆）」）
- 海外：Cloudflare Pages

## 课堂流程

准备 → 认识 → 听辨 → 主动回忆 → 拼写 → 消消乐 → 错词重练 → 总结

消消乐支持中英 / 英英两种配对模式。

## 自检

访问 `?selftest=1` 运行内置自测，全绿为正常。

## 浏览器依赖

- `speechSynthesis` 朗读单词（缺语音包时降级，不阻断课程）
- `localStorage` 保存进度
- `navigator.clipboard` 复制家长反馈

## 源文件

开发副本：`F:\10 AI\Inbox\一对一词汇课堂台.html`
本仓库 `index.html` 为其部署副本，改动以源文件为准，同步后重新提交。
