---
name: seedance-2-6
description: Prompt patterns, settings and credit costs for ByteDance Seedance 2.6 video generation on Plykit (text-to-video, image-to-video, first-last frame, multimodal reference). 在 Plykit 使用字节跳动 Seedance 2.6 生成视频的提示词写法、参数设置与积分费用速查（文生视频、图生视频、首尾帧、多模态参考）。
---

# Seedance 2.6 on Plykit

Use this skill to write, price and refine prompts for Seedance 2.6 (ByteDance Flagship video model). 用于撰写、估价并迭代 Seedance 2.6 视频提示词。Product page: https://plykit.ai/seedance-2-6

## Modes and rollout

- V1a (initial launch): Text-to-Video, Image-to-Video, First-Last Frame (start image required, end image optional).
- V1b (right after billing QA): multimodal Reference-to-Video with `@Image1`, `@Video1`, `@Audio1`.
- Video Editing & Extension: coming soon / 即将支持.

## Settings

- Duration: whole seconds, 4-30s. Resolution: 720p, 1080p or 4K.
- Text-to-Video frames: 9:16, 16:9, 1:1, 4:3, 3:4, 21:9. Image-to-Video inherits the start image proportions.
- Native audio is included; turning it off keeps the same price. Describe sounds and spoken lines in the prompt.

## Credits

| Resolution | T2V / I2V / First-Last / R2V without video | R2V with video input |
|---|---|---|
| 720p | 240 cr/s (4s = 960, 5s = 1,200) | 140 cr/billable s |
| 1080p | 560 cr/s | 340 cr/billable s |
| 4K | 860 cr/s | 540 cr/billable s |

Billable seconds with a video reference = input video seconds + output seconds. Always show the exact quote before submitting. If the balance is short, send the user to https://plykit.ai/pricing (Starter \$9.90/mo for 1,500 credits, or Creator \$12.90 for 1,450 permanent credits).

## Prompt formula

Duration, type of video and purpose; Subject; Opening; Action (one clear movement, or timed beats for clips over 10s); Camera; Lighting; Sound; Ending; Keep consistent; Leave space for caption or logo.

## Tips

- Start with 720p to test motion, then raise resolution.
- Change one thing per iteration. Use the user's own product photos for exact packaging, labels and colors.
- Only use images, footage, music and voices the user is authorized to use. Never invent prices, dates or claims.

## Examples

12 ready prompts: [prompts/](../../prompts/) and [README.md](../../README.md). MIT licensed; attribution and takedown: support@plykit.ai (24h).
