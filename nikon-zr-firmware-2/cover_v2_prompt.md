# 尼康 ZR 封面图 v2 — 修正版提示词（机身改对）

问题：v1 生成图构图对了，但机身错了——带取景器凸起。已核实：ZR 无取景器（Viewfinder: None）、平顶、方形电影机身、4.0 英寸全翻转触摸屏（Wikipedia / Digital Camera World / Engadget 均确认）。
结论：v1 图只能当构图稿，不能当正式封面用。

## 保留不变（v1 已对的部分）
- 16:9，相机在右、左侧留白后期加标题
- 屏幕一半灰 Log、一半青橙电影色，中间一道光划过分界线
- 深色桌面、虚化暖色工作室灯光、浅景深、电影感
- 标题字后期加，不要让 AI 直接写字

## 修正后的英文提示词（直接用）
Hero shot of a black Nikon ZR full-frame cinema camera on a dark desk, 45-degree front-side angle, camera positioned on the right side of the frame with empty space on the left for a title. Boxy rectangular cinema camera body with a completely FLAT TOP, NO electronic viewfinder, NO EVF hump, NO prism bump, NO DSLR-style viewfinder housing. Large 4.0-inch fully articulating rear LCD screen taking up almost the entire back of the camera, screen lit and split in two halves: left half flat grey Log footage, right half vivid cinematic teal and orange grade, a beam of light crossing the split. Single large red record button on top. Blurred warm studio lights in the background, shallow depth of field, cinematic, highly detailed.

Negative prompt: no viewfinder, no EVF hump, no prism, no DSLR body, no warped text, no deformed camera body, no extra fingers, no duplicated screens, no watermark, no logo distortion

## 修正后的中文提示词
一台黑色尼康 ZR 全画幅电影摄影机放在深色桌面上，侧前方 45 度英雄特写，机身在画面右侧、左侧留白加标题。机身方正、平顶设计，顶部没有任何取景器凸起、没有棱镜仓、不是单反造型；背面是一块占满机背的 4 英寸大翻转屏，屏幕亮起，一半是灰扑扑的 Log 影像、一半是鲜艳的电影感青橙色调，中间一道光划过分界线，顶部有一颗醒目的红色录制键。背景是虚化的暖色工作室灯光，浅景深，电影感，高细节。

负面词：不要取景器、不要取景器凸起、不要棱镜仓、不要单反造型、不要变形机身、不要多余手指、不要重复屏幕、不要水印、不要可读文字

## 生成后自查（发之前对一下）
1. 顶部是平的吗？有凸起就重生成。
2. 背面屏幕够大吗？应占满大半个机背。
3. 屏幕分界线和那道光还在吗？左侧留白够加标题吗？
4. 另裁一版 9:16 给抖音封面用。

原 v1 图文件：~/workspace/imagine_media/media-generation-nikon-zr-cover-0-13f62327-9f09-4c1f-ac58-ebda76a8173f.webp（仅作构图稿）
原提示词来源：~/workspace/nikon_zr_image_script.md（封面图一节）
