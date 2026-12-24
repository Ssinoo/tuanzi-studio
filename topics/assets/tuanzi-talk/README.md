# 团子说话分层素材库（定死 IP 版 · 2026-12-25）

这是目前视频**唯一 IP 形象**，已定死，不要再改形象、不要自己切旧合集图重做。
形象特征：奶白齐下巴波波头+空气刘海、琥珀色大眼睛、圆脸腮红、暖棕描边、柔和水彩平涂；
发夹在画面右侧太阳穴，是**稍微扁的椭圆白色团子**（宽略大于高、不要正圆、不要小小一个），
带简单小脸（两点眼睛、小嘴、粉色腮红），无猫耳、不要无脸版。
构图：肚子以上上半身，不露腿、不露裙裤，不要补画下半身，不要拉长身体凑全身。

## 怎么让眼睛和嘴巴动（核心）
说话镜头不要只用一张整图定格，也不要自己去切 9 格图（单张已切好放在本文件夹，见下）。说话镜头用分层叠加，所有图层都是 1024×1024 透明底 PNG，
同一画布、同一坐标，全部叠在 (0,0)，不要单独裁剪/缩放某一层；缩放就整组等比缩放。

叠加顺序（从下到上）：
1. `body.png` 身体底图（已去掉眼睛和嘴巴）
2. 眼睛二选一：`eyes-open.png`（睁眼）/ `eyes-closed.png`（闭眼，眨眼用）
3. 嘴巴三选一：`mouth-closed.png`（闭嘴微笑）/ `mouth-half.png`（半张）/ `mouth-open.png`（张嘴）

- 眨眼：平时 eyes-open，每 2.5–4 秒切 eyes-closed 停留 120–180ms 再切回。只切眼睛层，不要整图淡入淡出。
- 口型跟配音走：停顿/静音=mouth-closed；轻声/过渡=mouth-half；正常说话 mouth-half 与 mouth-open
  交替约每 120–180ms 切一次，重音/音量大用 mouth-open。推荐按配音音量包络分三档逐帧选嘴层。
  不要随机乱切，不要嘴巴一直张着不动，不要只动嘴巴不动眼睛。
- 身体活气：整组一起呼吸浮动（上下 ±4px、周期约 2.4s）、轻微摆动（±1°）、说话时小幅点头。
  眼睛层、嘴巴层必须跟 body 同步变换，不能各动各的，否则五官漂移。

## 文件清单
- `body.png` / `eyes-open.png` / `eyes-closed.png`
- `mouth-closed.png` / `mouth-half.png` / `mouth-open.png`
- `full-open-closed.png` 睁眼闭嘴整图（静态版，透明底）
- `expressions-9grid.webp` 9 格表情动作定稿图（总览/参考，不要自己切，单张已切好见下）
- 单张表情动作图（已切好、直接用，不要再切 9 格图）：
  `expression-01-surprise-transparent.png` 惊讶托脸 / `expression-02-doubt-transparent.png` 疑惑问号 /
  `expression-03-thinking-transparent.png` 思考托腮 / `expression-04-happy-transparent.png` 开心托脸 /
  `expression-05-serious-transparent.png` 严肃讲解指点 / `expression-06-thumbs-up-transparent.png` 点头大拇指 /
  `expression-07-wave-transparent.png` 挥手打招呼 / `expression-08-point-transparent.png` 指向讲解 /
  `expression-09-wink-transparent.png` 眨眼比耶。均为透明底、上半身不露腿。
  用法：按每镜文案情绪选对应单张做表情/动作定格、转场或强调帧（可轻微缩放/浮动入场）；
  持续说话的镜头仍优先用分层版（body+眼睛+嘴巴）保证眨眼+口型，不要整段只贴一张单张不动。
  不要只按六种分层组合做视频——表情动作要跟着文案换，9 张都要会用。
- `expressions.json` 表情按文案匹配的机器可读预设
- `anchors.json` 眼睛/嘴巴/发夹坐标框
- `preview.png` / `preview-final-ip.png` 六种组合预览；`tuanzi-talk-preview.gif` 眨眼+口型动效预览

## 表情动作按文案匹配（必做，不要只用六种分层组合）
Muse 每期在 topic 正文/storyboard 每镜标注 `expression`，合成端按标注选单张表情动作图+分层预设；
没标注时按口播文案情绪自动选，同一镜只用一个表情，镜间切换，不要整条视频一个表情到底：
- 钩子/反转/意外数字/突发 = `expression-01-surprise-transparent.png`（surprise）
- 提问/质疑/为什么/争议 = `expression-02-doubt-transparent.png`（doubt）
- 原因分析/拆解/算账/对比 = `expression-03-thinking-transparent.png`（thinking）
- 利好/省钱/好消息/开心结论 = `expression-04-happy-transparent.png`（happy）
- 风险/处罚/亏损/严肃时政财经/提醒注意 = `expression-05-serious-transparent.png`（serious）
- 肯定/推荐/做对了/结论点赞 = `expression-06-thumbs-up-transparent.png`（thumbs-up）
- 开场打招呼/结尾再见/关注引导开场 = `expression-07-wave-transparent.png`（wave）
- 指向数据/重点强调/看这里/讲解关键句 = `expression-08-point-transparent.png`（point）
- 结尾关注/轻松收尾/彩蛋 = `expression-09-wink-transparent.png`（wink）
- 普通叙述/credits = 分层 neutral（body+眼睛+嘴巴）
眨眼和口型在说话镜头上全程叠加，不要因为换表情动作停掉眨眼/口型；
单张图用于该镜表情/动作呈现时，配合轻微浮动/缩放，不要长时间静止贴图。
预设细节（眼睛/嘴巴/动作/适用文案/对应单张文件）见 `expressions.json`。

## 换衣服
这套是暖白毛衣版。换主题衣服时 Muse 会按定死 IP 重新给整套分层（坐标不变、发夹不变），
不要自己切旧图、不要把新衣服贴到旧 body 上硬凑、不要改发夹形状大小。

## 禁止
- 不要在画面加「AI示意图」等水印/标注文字（AI 声明走平台自主声明）。
- 不要拉伸变形；不要露腿；不要改 IP 形象和发夹。

## 新增动作单张 10–18（2026-12-25，共 18 张）
同样定死 IP、上半身不露腿、透明底，已切好直接用，不要再切合集图：
- `expression-10-explain-transparent.png` 摊手讲解：展开讲、列举说明、介绍背景
- `expression-11-counting-transparent.png` 掰手指算账：算账、数字拆解、成本对比
- `expression-12-shocked-transparent.png` 捂嘴震惊：大反转、突发、离谱数字
- `expression-13-worried-transparent.png` 担忧：亏损、风险、压力、坏消息
- `expression-14-annoyed-transparent.png` 抱臂吐槽：吐槽、质疑商家/平台、辟谣
- `expression-15-pleading-transparent.png` 合十拜托感谢：拜托关注、感谢、求三连
- `expression-16-phone-transparent.png` 看手机：刷热点、看新闻、网友评论
- `expression-17-notes-transparent.png` 记笔记：划重点、教程步骤、总结要点
- `expression-18-celebrate-transparent.png` 举手庆祝：成功、突破、好消息高潮
总览：`expressions-9grid-actions2.webp`（新9格）、`expressions-18-preview.png`（18张总览）。
Muse 每期在 topic/storyboard 每镜标注用哪张（expression 字段），与口播文案情绪对齐，合成端按标注选，不要自己乱配、不要整条只用一张。

## 透明底动作图（2026-12-25 修正，必读）
- 18 张动作图已全部抠成**透明底**：`expression-01-*-transparent.png` … `expression-18-*-transparent.png`，
  1024×1024 RGBA、同画布、底部锚点一致，直接叠到任意场景背景上，不要再自己抠图。
- **旧版带深蓝底的 `expression-XX-*.png`（不带 -transparent 后缀）禁用**，叠上去会出现蓝方块；
  它们只保留作存档，不要用于合成。9 格总览图也只作参考，不要切。
- 合成硬规则：按 storyboard 每镜 `expression` 字段逐镜换透明底动作图，镜间约 150ms 淡入淡出，
  动作与口播文案情绪对齐（Muse 已在文卡/storyboard 标注）；**不要全程只用一张中性 body.png**。
- IP 显示宽度约占画面宽 18–22%，位置抬到字幕条上方，不要被字幕硬切、不要缩在角落看不清发夹。
- 总览验收图：`expressions-18-transparent-preview.png`（深红底叠加验收，无蓝边）。

## 统一版 v2（2026-12-25，覆盖旧版，必用）
- 18 张表情动作已按定死 IP 重新统一：同一人物、同一头身比、**每张都有暖白毛衣**（圆领罗纹+长袖+完整上半身躯干），
  不再有只有头/毛衣只剩一条/有的有衣服有的没衣服的问题。肚子以上、不露腿。
- 全部 1024×1024 RGBA 透明底、同一画布、底部锚点一致（人物底边 y=1000、水平居中），逐镜切换不会跳位/变大小。
- `expression-XX-*-transparent.png` 与不带后缀的 `expression-XX-*.png` 现在是**同一张透明底图**，任选其一都不会出现蓝方块；
  旧带深蓝底版本已全部覆盖作废，不要再找旧版。
- 摆放硬规则：IP 宽度占画面宽 18–22%，完整露出头+毛衣上半身，抬到字幕条上方，
  不要被字幕/画面底边切掉毛衣，不要只露一个头缩在角落。按 storyboard 每镜 expression 逐镜换图、动作对齐文案。
- 验收总览：`expressions-18-transparent-preview.png`（深红底，18 张全有毛衣、无蓝边）。
