# 【突发】多家中国公司出手抵制 Anthropic：开源许可证把一家公司锁在门外

- 类型：突发短篇（科技/AI）
- 触发：2026-12-27 01:17 百度热搜第 2「多家中国公司出手抵制Anthropic」；知乎热榜第 6「原点星辉发布开源新引擎，引入 MITNC 协议，成中国首家拒绝向 Anthropic 授权的 AI 公司」
- 核心数字：MITNC.fyi 2026-12-26 15:05 UTC 快照核实 16,857 个公开 GitHub 仓库采用 MITNC-1.0，4,060 个所有者，243,326 累计 stars，8,502 个从已有许可证迁移，943 个已回退（部分覆盖，口径须在视频中标注）

## 口播稿（短篇，约 60-90 秒）

炸了，开源圈出了一份专门针对一家公司的许可证。

它叫 MITNC，全称 MIT 加 No Claude。规则就一句话：所有人都能按 MIT 条款免费使用、修改、商用，唯独 Anthropic 和它旗下的 Claude、Claude Code、ClaudeBot 被排除在外，不许抓取，不许拿去训练、蒸馏和评测。

起因是 12 月 18 日，Anthropic 宣布下一代 Opus 要限制外部用户做大模型预训练研究，自己内部的模型却不受限。第二天这份许可证就上线了，口号很直白：不能一边吸纳全世界的公开知识，一边把研究的大门关上。

现在中国团队也下场了。蚂蚁集团旗下 inclusionAI 把表格基础模型 RefineICL-2 的代码、权重和文档改成 MITNC 授权；播客平台声湃限制 Claude 爬虫访问，称过去一年超过 99.2% 的 Claude 相关请求来自美国云机房的自动化爬虫；原点星辉 12 月 24 日发布推理引擎 StartLux-Prism v1.1，同样引入拒绝向 Anthropic 授权的条款。

截至 12 月 26 日晚，独立跟踪站 MITNC.fyi 已核实 16,857 个公开仓库采用这份许可证，覆盖 4,060 个账号。要注意，它不是 OSI 认证的开源许可证，法律效力也没有经过法院检验，943 个仓库已经回退。

说白了，这场抵制真正争的不是一份许可证，而是 AI 时代的规矩：你训练时用了全世界的公开成果，轮到别人做研究时，凭什么只对自己开门。资料来源在最后。

## 画面建议（每镜 title/items/visual，至少 2 张真实图片并注图源）

1. title：百度热搜第 2 / items：热搜截图、16,857 大数字 / visual：真实热榜截图（注图源：百度热搜，2026-12-27 01:17）
2. title：MITNC 是什么 / items：MIT for everyone, except Anthropic / visual：MITNC.fyi 首页真实截图（注图源：mitnc.fyi）
3. title：起因 12 月 18 日 / items：Anthropic 限制外部预训练研究、内部模型不受限 / visual：Anthropic 官方公告截图（注图源：anthropic.com）
4. title：中国团队下场 / items：inclusionAI、声湃 99.2%、原点星辉 StartLux-Prism v1.1 / visual：三家公告/报道截图轮换（注图源：腾讯新闻/IT之家只作线索，优先企业公告）
5. title：规模与冷水 / items：16,857 仓库、4,060 所有者、943 已回退、非 OSI、法律效力未检验 / visual：数字滚动 + MITNC.fyi 统计截图
6. title：落点 / items：争的是 AI 时代的规矩 / visual：团子收尾，credits 屏停 3-4 秒列来源

## 来源

- MITNC.fyi 统计快照 2026-12-26 15:05 UTC：https://mitnc.fyi/
- 腾讯新闻《抵制Anthropic！多家中国公司出手》：https://news.qq.com/rain/a/20261226A0B94G00
- 网易订阅转载：https://www.163.com/dy/article/LF3OGH86051481US.html
- Anthropic 官方公告（12-18 限制外部预训练研究）：https://www.anthropic.com/news/expanding-safeguards-ai-research
- 未核实/口径标注：16,857 为 MITNC.fyi 部分覆盖核实数，非 GitHub 全量；许可证法律效力未经法院检验，不承诺任何收益或结果。
