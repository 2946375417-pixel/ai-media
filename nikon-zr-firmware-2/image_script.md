# 尼康 ZR 固件 2.0 图片脚本

用法说明：图片分两类，千万别混。
- A 类实拍 / 录屏：菜单、拨盘、监视器、峰值对焦这类涉及产品真实界面的画面，必须实拍或录屏。AI 生成的菜单文字会出错，会被观众挑出来，毁可信度。
- B 类 AI 生成：封面、氛围图、分镜预演图、示意对比图，可以用生图工具生成。提示词已写好，可直接粘贴到 Flow（Nano Banana / Gemini Omni）或 Muse Image 里。
通用负面提示词（B 类每条都加）：no warped text, no deformed camera body, no extra fingers, no duplicated screens, no watermark, no logo distortion

## 封面图（最重要，先做这张）

- 类型：B 类 AI 生成 + 后期加字，画幅 16:9，另裁 9:16 一版给抖音
- 中文提示词：一台黑色全画幅电影摄影机风格的无反相机放在深色桌面上，侧前方 45 度英雄特写，机身屏幕亮起，屏幕画面一半是灰扑扑的 Log 影像、一半是鲜艳的电影感青橙色调，中间一道光划过分界线，背景是虚化的暖色工作室灯光，浅景深，电影感，高细节
- 英文提示词：Hero shot of a black full-frame cinema-style mirrorless camera on a dark desk, 45-degree front-side angle, its rear screen lit, the screen image split in two halves, left half flat grey Log footage, right half vivid cinematic teal and orange grade, a beam of light crossing the split, blurred warm studio lights in the background, shallow depth of field, cinematic, highly detailed
- 加字位置：左侧留白处后期加标题“RED 的颜色，装进了小文件里”，不要让 AI 直接生成文字

## 5 分钟版逐镜图片脚本

| 镜号 | 类型 | 画面 / 提示词 | 用途 |
|---|---|---|---|
| 1 | A 实拍 | ZR 机身大特写实拍，手指入画按下录制键，屏幕亮起 | 开场帧 / 分镜帧 |
| 2 | A 实拍 | 主播拿机口播实拍，LUT 切换前后各截一帧 | 前后对比静帧 |
| 3 | A 录屏 | 菜单录屏截帧：H.265 10-bit 已选，Log3G10 高亮 | 关键证据图，图文版必用 |
| 4 | B 生成 | 英文提示词：Split comparison graphic, left side a huge stack of external hard drives labelled with massive video files, right side a single small memory card, dark studio background, clean infographic style, no text except simple file size numbers. 中文：左右分屏示意，左为堆积的硬盘代表巨大 RAW 文件，右为一张小存储卡代表 H.265 小文件，深色背景，简洁信息图风 | 文件体积示意 |
| 5 | B 生成 | 英文提示词：Screen-style view of professional color grading software, scopes and color wheels softly blurred, a timeline clip transforming from flat grey Log to rich cinematic colors, dark editing suite, moody, no readable text. 中文：调色软件氛围图，画面由灰 Log 变鲜艳，无可读文字 | 调色段配图 |
| 6 | A 录屏 | 高 ISO 降噪菜单录屏截帧，四档选项可见 | 证据图 |
| 7 | A 实拍 | 同一夜景机位四档降噪各截一帧，拼四宫格 | 全片最有说服力的对比图，必须实拍 |
| 8 | A 实拍 | 夜景暗部静帧，画面稳定干净 | 暗部优化配图 |
| 9 | A 实拍 | 外接监视器实拍，画面为套 LUT 后的监看效果 | 监看段配图 |
| 10 | A 实拍 | 手动对焦时峰值描边截帧 | 峰值对焦证据图 |
| 11 | A 实拍 | 手指按 Fn 键特写实拍 | 操作图 |
| 12 | A 实拍 | 转动指令拨盘特写，数值变化截前后两帧 | 操作图 |
| 13 | A 实拍 | 主播中景口播截帧 | 过渡图 |
| 14 | B 生成 | 英文提示词：Wide shot of a cinema camera and an external monitor side by side on a desk in a warm studio, both screens showing the same vivid cinematic image, calm professional atmosphere, shallow depth of field, no text. 中文：相机与外接监视器同框全景，两块屏幕显示同一鲜艳画面，暖色工作室 | 结论段全景 |
| 15 | A 实拍 | 主播对镜收尾截帧，留白给片尾字幕 | 片尾图 |

## 抖音版图片脚本

| 镜号 | 类型 | 画面 / 提示词 | 用途 |
|---|---|---|---|
| D1 | B 生成 | 复用封面图 9:16 裁切版，标题字后期加在上方留白 | 抖音封面 |
| D2 | A 录屏 | 复用镜 3 录屏截帧 + 镜 5 调色氛围图上下拼 | 核心卖点图 |
| D3 | A 实拍 | 复用镜 7 四宫格降噪对比，竖版改为上下四格 | 夜景对比图 |
| D4 | A 实拍 | 镜 9、10、12 三张操作图三连拼 | 快剪配图 |
| D5 | A 实拍 | 竖屏正面口播截帧 | 收尾图 |

## 图文版（小红书 / 公众号）配图顺序

1. 封面图（B 生成）
2. 镜 3 菜单截帧（Log3G10 证据）
3. 镜 4 文件体积示意（B 生成）
4. 镜 7 四宫格降噪对比（实拍）
5. 镜 9 监视器 LUT 画面（实拍）
6. 镜 14 结论全景（B 生成），图上后期加三行结论字

## 注意事项

- AI 生成图里不要出现可读的菜单文字和品牌字样特写，商标和文字最容易变形，远景氛围没问题，特写必须实拍。
- 所有对比图（降噪、LUT 前后）严禁用 AI 生成，必须同机位同曝光实拍，这是这类测评内容的可信度底线。
- 封面图先出 16:9，构图时主体靠右、左侧留白，方便加标题字和裁 9:16。
