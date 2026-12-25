# 音频素材（本地合成无版权）

## 音效激昂版 v2（2026-12-26 必用，旧版太平作废默认）

用户反馈旧音效不够激情。新版在 `topics/assets/audio/`，本地合成无版权：

- `sfx-opening-hit.mp3`（2.2秒）：开头重击，上升音蓄势0.8秒后重鼓+冲击。**每条视频开头前2秒必须用**，钩子句的落点/关键词对齐0.8秒重击处，第一秒就要抓人，不要静音开场、不要BGM慢慢淡入。
- `sfx-riser.mp3`（1.8秒）：上升蓄势。反转、揭晓、数字公布前用，结尾切到结论画面。
- `sfx-impact.mp3`（1.2秒）：转场重击。章节切换、大数字出现、结论砸屏时用。
- `bgm-energetic.mp3`（75秒，128BPM有鼓点贝斯）：**默认BGM**，科技/财经/娱乐/赚钱类都用这个，循环播放。
- `bgm-urgent.mp3`（约60秒，145BPM更紧张）：突发热点、时效新闻用。
- `bgm-calm.mp3` / `bgm-serious.mp3`：只留给严肃民生、沉重话题，不要再当默认。

使用规则：
1. 开头：sfx-opening-hit + BGM同时起，钩子处BGM可短暂抬升，口播正式开始后BGM压到约-18dB不盖人声（ducking）。
2. BGM默认bgm-energetic，突发bgm-urgent，严肃民生才calm/serious；循环点短淡入淡出，结尾淡出不硬切。
3. 转场/数字出现用sfx-impact或sfx-whoosh，揭晓前用sfx-riser；每屏最多1个音效，不要乱加、不要每句都加。
4. 结尾credits用sfx-ding收尾，关注话术处可轻抬BGM。
5. 音效音量低于人声但要有冲击感，不要压得听不见；峰值已控制不爆音，不要再整体拉满。

旧音效：sfx-pop转场、sfx-ding数据叮、sfx-whoosh划过、sfx-click点击，按需用，每屏最多1个。
