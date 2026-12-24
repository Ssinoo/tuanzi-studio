# 团子说话分层素材（透明底）

不要再切分表情合集图。用这一套分层图叠加，眼睛和嘴巴就能动。
所有图层都是 1024x1024 透明底 PNG，同一画布、同一坐标，叠的时候全部放在 (0,0)，不要单独裁剪、不要单独缩放某一层；要缩放就整组等比缩放。

## 文件
- `body.png` 身体底图（已去掉眼睛和嘴巴，奶白波波头+琥珀眼位置留空+团子发夹+暖白毛衣）
- `eyes-open.png` 睁眼层
- `eyes-closed.png` 闭眼层（眨眼用）
- `mouth-closed.png` 闭嘴层（微笑）
- `mouth-half.png` 半张嘴层
- `mouth-open.png` 张嘴层
- `full-open-closed.png` 睁眼闭嘴整图（不用分层时的静态版）
- `preview.png` 组合预览；`tuanzi-talk-preview.gif` 眨眼+口型动效预览
- `anchors.json` 眼睛/嘴巴坐标框

## 叠加顺序（从下到上）
1. body.png
2. eyes-open.png 或 eyes-closed.png（二选一）
3. mouth-closed.png / mouth-half.png / mouth-open.png（三选一）

## 眨眼
平时用 eyes-open，每 2.5-4 秒切到 eyes-closed 停留 120-180ms 再切回。不要整图淡入淡出，只切眼睛层。

## 口型（跟配音走）
- 没声音/停顿：mouth-closed
- 轻声、过渡音：mouth-half
- 正常说话：mouth-half 和 mouth-open 交替，约每 120-180ms 切一次；音量大/重音帧用 mouth-open，音量小用 mouth-half。
- 简单做法：按配音音量包络分三档（静音=closed，低=half，高=open），逐帧选嘴层。不要随机乱切，不要嘴巴一直张着不动。

## 身体活气
整组一起做：呼吸浮动（上下 ±4px，周期约 2.4s）、轻微摆动（旋转 ±1 度）、说话时头部连同整组小幅点头。眼睛层、嘴巴层必须跟 body 同步变换，不能各动各的，否则五官会漂移。

## 换衣服
这套是暖白毛衣版。换主题衣服时 Muse 会重新给整套分层（坐标不变），不要自己切旧合集图、不要把新衣服贴到旧 body 上硬凑。

## 禁止
- 不要在画面加「AI示意图」等水印文字。
- 不要把团子拉伸变形；保持等比。

修正（2026-12-25）：发夹为最初定稿的普通白色圆团子，无脸、无猫耳、无腮红。不要自行加五官。
