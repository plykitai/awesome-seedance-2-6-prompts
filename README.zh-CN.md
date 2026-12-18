# Awesome Seedance 2.6 Prompts（中文）

![Awesome Seedance 2.6 Prompts 横幅](./assets/mosaic-banner.webp)

[English](./README.md) · [简体中文](./README.zh-CN.md)

**12 条可直接复制的视频提示词，面向小微商家、电商卖家和独立创作者。**

把一张曲奇照片变成烘焙店广告，让新品发布有记忆点的开场，或讲一个带声音的短故事。每个示例都给出建议时长、分辨率和可粘贴到视频工作台的完整提示词（提示词保持英文原文，便于直接使用）。

[![Seedance 2.6 蒙太奇](./assets/montage-poster.webp)](https://plykit.ai/seedance-2-6)

适用于字节跳动 Seedance 2.6——2026 年 12 月 16 日发布的旗舰视频模型。

[在 Plykit 体验 Seedance 2.6](https://plykit.ai/seedance-2-6) · [分步工作流指南](https://plykit.ai/posts/seedance-2-6-workflow-guide)

> **移动端复制提示：** 如果在 iOS 应用内置浏览器中阅读，请改用 Safari 打开本页，再选中提示词代码块内的文字并点按“拷贝”，即可复制为纯文本。

## 上线节奏

| 模式 | 开放情况 | 可以做什么 |
|---|---|---|
| 文生视频（Text-to-Video） | V1a 首发 | 根据文字描述生成视频。 |
| 图生视频（Image-to-Video） | V1a 首发 | 让商品照片或插画动起来。 |
| 首尾帧（First-Last Frame） | V1a 首发 | 提供起始图和可选的结束图来引导过渡。 |
| 多模态参考生视频（Reference-to-Video） | V1b，计费验收后紧接开放 | 用参考文件引导外观、动作与声音。 |
| 视频编辑与延长（Video Editing & Extension） | 即将支持（coming soon） | 未来用于修改或续写已有素材。 |

旗舰首发支持 720p、1080p 和 4K。Flash 版本尚未发布。

## 快速设置与定价

时长可选 **4–30 秒**的整数秒。原生音频已包含：直接在提示词中描述环境声、音效或台词即可。关闭音频，积分单价不变。

### Seedance 2.6 积分费率

以下费率适用于文生视频、图生视频、首尾帧，以及不含视频输入的参考生成。

| 分辨率 | 每秒积分 | 4 秒 | 5 秒 | 适用场景 |
|---|---:|---:|---:|---|
| 720p | 240 cr/s | 960 cr | 1,200 cr | 短社媒广告与动效试验 |
| 1080p | 560 cr/s | 2,240 cr | 2,800 cr | 商品页与精修活动短片 |
| 4K | 860 cr/s | 3,440 cr | 4,300 cr | 细节主图与大屏展示 |

### 参数速查

| 设置 | 可选项或建议 |
|---|---|
| 时长 | 4–30 秒，步长 1 秒 |
| 分辨率 | 720p、1080p 或 4K |
| 文生视频画幅 | 9:16、16:9、1:1、4:3、3:4 或 21:9 |
| 图生视频画幅 | 沿用起始图的比例 |
| 首尾帧 | 必须有起始图；结束图可选 |
| 原生音频 | 已包含；开关同价 |
| 积分预估 | 提交前请查看精确报价 |

**积分与充值说明：** Seedance 2.6 从 **720p** 起步（4 秒 **960 cr**、5 秒 **1,200 cr**，含原生音频）。120 点免费体验积分仅用于个人非商业测试，不足以生成一条 4 秒 720p 视频。余额不足时，请直接前往 [Plykit 定价页](https://plykit.ai/pricing)充值——例如 Creator 永久积分包（`$12.90` 得 `1,450` 永不过期积分）或 Starter 订阅（`$9.90/mo` 得 `1,500` 积分）——即可继续使用 Seedance 2.6 生成，并含商用授权。

## 使用方法

1. 选择最接近你目标的示例。
2. 在 Plykit 中选择对应的模式、时长和分辨率。
3. 示例需要时，上传你自己的商品图或已获授权的素材。
4. 复制提示词，把商品细节替换成你自己的。
5. 查看积分报价后生成，对比版本时每次只改一个变量。

做短广告时，建议一个商品、一个动作、一次运镜，并留出可在后期添加价格或行动号召的空间。

## 提示词索引

| # | 示例 | 模式 | 文件 |
|---|---|---|---|
| 01 | 周六曲奇特惠 — 美国俄亥俄 | 文生视频 | [prompts/saturday-cookie-special-ohio.md](./prompts/saturday-cookie-special-ohio.md) |
| 02 | 雨天蜡烛礼盒 — 英国巴斯 | 文生视频 | [prompts/rainy-day-candle-gift-bath.md](./prompts/rainy-day-candle-gift-bath.md) |
| 03 | 周末咖啡订单 — 巴西圣保罗 | 文生视频 | [prompts/weekend-coffee-order-sao-paulo.md](./prompts/weekend-coffee-order-sao-paulo.md) |
| 04 | 晨光中的护肤品瓶身 | 图生视频 | [prompts/skincare-bottle-morning-light.md](./prompts/skincare-bottle-morning-light.md) |
| 05 | 礼盒从合上到完整套装 | 首尾帧 | [prompts/closed-gift-box-to-gift-set.md](./prompts/closed-gift-box-to-gift-set.md) |
| 06 | 陶瓷马克杯从书架到茶几 | 首尾帧 | [prompts/ceramic-mug-shelf-to-coffee-table.md](./prompts/ceramic-mug-shelf-to-coffee-table.md) |
| 07 | 移动镜头中保持咖啡袋一致 | V1b 多模态参考生视频 | [prompts/reference-coffee-bag-moving-shot.md](./prompts/reference-coffee-bag-moving-shot.md) |
| 08 | 让球鞋展示贴合原创节拍 | V1b 多模态参考生视频 | [prompts/reference-sneaker-reveal-beat.md](./prompts/reference-sneaker-reveal-beat.md) |
| 09 | 保持原创插画吉祥物一致 | V1b 多模态参考生视频 | [prompts/reference-illustrated-mascot.md](./prompts/reference-illustrated-mascot.md) |
| 10 | 4 秒滑板落地 | 文生视频 | [prompts/skateboard-landing-4s.md](./prompts/skateboard-landing-4s.md) |
| 11 | 12 秒自行车快递员故事 | 文生视频 | [prompts/bicycle-courier-story-12s.md](./prompts/bicycle-courier-story-12s.md) |
| 12 | 30 秒纸船冒险 | 文生视频 | [prompts/paper-boat-adventure-30s.md](./prompts/paper-boat-adventure-30s.md) |

## A. 小商家与电商广告

三个日常店铺广告场景，用朴素英文写成。从最接近你业务的版本开始，替换商品、场景和口播台词。

### 01. 周六曲奇特惠 — 美国俄亥俄

[打开独立文件](./prompts/saturday-cookie-special-ohio.md)

**模式：** 文生视频 · **时长:** 4s · **分辨率:** 720p · **画幅:** 9:16 · **预估:** 960 cr

**目标：** 让顾客今天上午有理由走进你的烘焙店。

**改成你的：** 把巧克力曲奇换成你的爆款口味；营业时间在生成后再叠加。

```text
Make a four-second vertical ad for a small neighborhood cookie shop in Ohio. Open on a warm chocolate chip cookie resting on brown baking paper beside a bakery window. Two hands gently break the cookie in half, revealing a soft center and melted chocolate. Move the camera a little closer as the halves separate. Use warm morning light and natural colors. We hear a crisp cookie snap, quiet bakery sounds and a friendly voice saying, “Fresh out of the oven!” Keep the top quarter of the picture clear for our Saturday offer. No generated lettering.
```

### 02. 雨天蜡烛礼盒 — 英国巴斯

[打开独立文件](./prompts/rainy-day-candle-gift-bath.md)

**模式：** 文生视频 · **时长:** 6s · **分辨率:** 1080p · **画幅:** 9:16 · **预估:** 3,360 cr

**目标：** 让买家感受到拆开手工礼物的体验。

**改成你的：** 当包装外观必须精确时，改用图生视频并上传你自己的礼盒照片。

```text
Create a six-second vertical gift ad for an independent candle shop in Bath, England. A small kraft gift box sits on a wooden table beside a rain-speckled window. A hand lifts the lid and folds back cream tissue paper to reveal a pale green ceramic candle. The camera slowly moves from overhead to a gentle front angle. End with the candle centered beside a small sprig of rosemary. Keep the scene simple and believable. Include soft rain, paper rustling and a quiet ceramic tap. No music, no lettering, no extra products.
```

### 03. 周末咖啡订单 — 巴西圣保罗

[打开独立文件](./prompts/weekend-coffee-order-sao-paulo.md)

**模式：** 文生视频 · **时长:** 5s · **分辨率:** 720p · **画幅:** 1:1 · **预估:** 1,200 cr

**目标：** 为巴西咖啡卖家的网店制作方形商品短片。

**改成你的：** 把口播台词换成你自己的本地配送信息。

```text
Create a five-second square ecommerce ad for a small coffee roaster in São Paulo, Brazil. Begin with a matte terracotta coffee bag and a clear cup on a bright kitchen counter. Fresh coffee pours into the cup from the left, forming a thin golden swirl. The camera moves gently toward the cup while the coffee bag stays upright and visible. Finish with warm daylight catching the coffee. Include realistic pouring sounds and a friendly Brazilian Portuguese voice saying, “Café fresquinho para o seu sábado!” Leave room on the right for an offer added later. No invented logos or lettering.
```

## B. 图生视频与首尾帧商品展示

当形状、颜色和包装很重要时，请使用你自己的商品图。图生视频沿用起始图的比例，请先按目标版式裁剪。

首尾帧模式需要提供比例一致的两张图，并尽量保持商品位置一致。

### 04. 晨光中的护肤品瓶身

[打开独立文件](./prompts/skincare-bottle-morning-light.md)

**模式：** 图生视频 · **时长:** 5s · **分辨率:** 1080p · **预估:** 2,800 cr

**准备：** 在中性背景上拍一张干净的护肤瓶产品照。

**检查：** 商用前，将标签、瓶盖形状和瓶身轮廓与原照片逐一比对。

```text
Use my uploaded bottle photograph as the opening frame. Keep the bottle, cap, label placement and colors consistent with the photo. Over five seconds, move the camera slowly closer while a soft patch of morning sunlight travels across the background. A delicate leaf shadow passes beside the bottle without covering the label. Keep the bottle upright and in focus. Add quiet room ambience and a faint breeze. Finish on a steady product shot with clean space above the bottle. No added lettering or extra bottles.
```

### 05. 礼盒从合上到完整套装

[打开独立文件](./prompts/closed-gift-box-to-gift-set.md)

**模式：** 首尾帧 · **时长:** 6s · **分辨率:** 1080p · **预估:** 3,360 cr

**准备：** 起始帧用合上的礼盒；结束帧用同一盒子打开后展示真实礼品套装的照片。

**检查：** 检查最终摆放是否与提供的结束帧一致。

```text
Create one continuous six-second product reveal between the supplied starting and ending photographs. Begin with the closed gift box exactly as shown. A pair of hands gently loosens the ribbon, lifts the lid and folds back the tissue paper. Reveal the products in the arrangement shown in the final photograph. Keep the table, box dimensions and lighting consistent. Use a gentle overhead camera push and natural hand movements. Include ribbon sliding, paper rustling and a soft lid movement. Settle into the supplied final composition for the last second. Avoid sudden cuts or additional items.
```

### 06. 陶瓷马克杯从书架到茶几

[打开独立文件](./prompts/ceramic-mug-shelf-to-coffee-table.md)

**模式：** 首尾帧 · **时长:** 8s · **分辨率:** 4K · **预估:** 6,880 cr

**准备：** 分别拍摄同一只马克杯在书架上和茶几上的照片，两张照片中杯柄朝向保持一致。

**检查：** 若仍在挑选镜头方向，先用 720p 试运动效果。

```text
Connect the two supplied photographs with an eight-second continuous lifestyle shot. Begin with the handmade ceramic mug on the shelf. A hand lifts it carefully by the handle. Follow the mug at a comfortable walking pace as it moves toward the nearby coffee table. The hand sets it down in the position shown in the ending photograph. Preserve the speckled glaze, curved handle and proportions throughout. Let afternoon light reveal the texture of the ceramic. Include soft footsteps, fabric movement and a gentle ceramic tap. End with a steady close-up matching the final photo.
```

## C. 多模态参考——图像、视频与音频的一致性

> **V1b 预览——计费验收后紧接开放。** 这三个配方面向即将上线的参考生视频（Reference-to-Video）流程，不属于 V1a 首发。参考模式会用你上传的素材引导新的生成。视频编辑与延长（Video Editing & Extension）另行排期，即将支持。

在提示词中用引用名说明每个文件的作用：

| 引用 | 建议用途 |
|---|---|
| `@Image1` | 商品外观、角色设计或配色 |
| `@Video1` | 运镜、节奏或物理动作 |
| `@Audio1` | 节奏、环境声或已授权的录音 |

### 含视频参考时如何计费

包含参考视频时，按**输入视频时长 + 输出时长**计费，下表费率作用于合计的计费秒数。

| 分辨率 | 每计费秒 | 5 秒视频输入 + 5 秒输出 |
|---|---:|---:|
| 720p | 140 cr | 1,400 cr |
| 1080p | 340 cr | 3,400 cr |
| 4K | 540 cr | 5,400 cr |

不含视频输入的参考生成，按第一张价格表的输出时长费率计费。提交前请查看精确报价。

### 07. 移动镜头中保持咖啡袋一致

[打开独立文件](./prompts/reference-coffee-bag-moving-shot.md)

**模式：** V1b 多模态参考生视频 · **输出:** 5s · **分辨率:** 720p

**准备：** `@Image1` = 你的咖啡袋照片；`@Video1` = 一段 5 秒的运镜示例；`@Audio1` = 你的磨豆机录音。

**示例预估：** 5 秒输入视频 + 5 秒输出 = 1,400 cr。

```text
Create a new five-second coffee product shot. Use @Image1 for the exact bag shape, color palette and label placement. Follow the slow left-to-right camera movement in @Video1, but place the product on a clean wooden cafe counter. Use @Audio1 as the sound reference for a short coffee grinder burst followed by quiet cafe ambience. Keep one bag visible throughout. As the camera reaches the front of the bag, let warm window light reveal the paper texture. Finish with the bag centered and the camera still.
```

### 08. 让球鞋展示贴合原创节拍

[打开独立文件](./prompts/reference-sneaker-reveal-beat.md)

**模式：** V1b 多模态参考生视频 · **输出:** 8s · **分辨率:** 1080p

**准备：** `@Image1` = 你的球鞋照片；`@Video1` = 一段 4 秒的环绕运镜示例；`@Audio1` = 你原创的 8 秒打击乐循环。

**示例预估：** 4 秒输入视频 + 8 秒输出 = 4,080 cr。

```text
Create an eight-second studio sneaker reveal. Use @Image1 to guide the shoe silhouette, stitching, sole pattern and colors. Take the smooth orbit movement from @Video1 and repeat its visual rhythm across the shot. Follow the percussion timing in @Audio1. On the first strong beat, reveal the toe under a narrow strip of light. On the second, move around to show the side profile. On the final beat, settle into a clean three-quarter view. Keep the shoe design consistent, the background charcoal gray and the motion controlled. Add a subtle floor contact sound at the finish.
```

### 09. 保持原创插画吉祥物一致

[打开独立文件](./prompts/reference-illustrated-mascot.md)

**模式：** V1b 多模态参考生视频 · **输出:** 10s · **分辨率:** 720p

**准备：** `@Image1` = 你的原创烘焙店插画吉祥物；`@Video1` = 一段 6 秒的动作表演示例；`@Audio1` = 你已获授权的旁白。

**示例预估：** 6 秒输入视频 + 10 秒输出 = 2,240 cr。

```text
Create a ten-second animated bakery welcome featuring the original mascot shown in @Image1. Preserve its rounded body, yellow apron, simple eyes and hand-drawn outlines. Use the friendly wave and small bow in @Video1 as movement guidance. Use @Audio1 for the narration timing and cheerful delivery. Begin with the mascot peeking around a bakery doorway, then let it wave, step forward and present a tray of cookies. Match the mouth movement to the spoken greeting. End with a small bow and a steady smile. Keep the background simple, warm and softly illustrated.
```

## D. 4–30 秒高动态创作者叙事

给镜头一条清晰的路径，给故事一个清晰的结局。较长的视频请按时间节拍分段描述动作，而不是一次要求所有动作。

### 10. 4 秒滑板落地

[打开独立文件](./prompts/skateboard-landing-4s.md)

**模式：** 文生视频 · **时长:** 4s · **分辨率:** 720p · **画幅:** 9:16 · **预估:** 960 cr

**创意测试：** 相同动作下，对比低机位轮边镜头与更宽的侧面镜头。

```text
Create a four-second vertical skateboarding clip in an empty outdoor skate park at sunrise. Start low beside the front wheel as an adult skater wearing a helmet approaches a small ramp. Follow one clean ollie, briefly showing the board above the concrete, then move down with the landing. Keep the same skater, clothes and board throughout. Finish with the wheels rolling past the camera. Use realistic speed, strong morning shadows, wheel noise, a sharp board pop and a satisfying landing sound. One continuous tracking shot.
```

### 11. 12 秒自行车快递员故事

[打开独立文件](./prompts/bicycle-courier-story-12s.md)

**模式：** 文生视频 · **时长:** 12s · **分辨率:** 1080p · **画幅:** 16:9 · **预估:** 6,720 cr

**创意测试：** 保持提示词不变，把场景从午后阳光改成薄雾清晨。

```text
Tell a twelve-second story about an adult bicycle courier delivering a small bouquet along a quiet riverside cycle path. From 0–3 seconds, show a close-up of the flowers secured in the front basket as the bicycle begins moving. From 3–8 seconds, track alongside the cyclist in a blue jacket and helmet, with late afternoon sunlight flickering through trees. From 8–10 seconds, follow a smooth turn toward a small flower shop. From 10–12 seconds, the cyclist stops and hands the bouquet to a smiling shopkeeper. Keep the bicycle and bouquet consistent. Include chain clicks, bike wheels, a single bell ring and a soft spoken “Here you go.”
```

### 12. 30 秒纸船冒险

[打开独立文件](./prompts/paper-boat-adventure-30s.md)

**模式：** 文生视频 · **时长:** 30s · **分辨率:** 720p · **画幅:** 16:9 · **预估:** 7,200 cr

**创意测试：** 先生成 4 秒的开场版本，用来确定纸船造型与机位高度。

```text
Create a thirty-second miniature adventure following one bright yellow paper boat through a rain-washed garden. Use a playful cinematic style with realistic water movement and a camera close to the surface.

0–5 seconds: A raindrop lands beside the boat and sends it drifting away from a stone step. Start with a close-up of the folded paper.

5–12 seconds: Follow the boat as it gathers speed through a shallow stream. It passes floating leaves and ducks under an arch formed by a fallen twig.

12–20 seconds: The water turns a corner. The boat spins once in a tiny whirlpool, then escapes as a small wave pushes it forward. Keep the yellow folds and triangular sail recognizable.

20–26 seconds: The stream opens into a quiet garden pond. The camera rises slightly to reveal lily pads and reflections of the clearing sky.

26–30 seconds: The boat comes to rest beside a white flower. A final drop of rain lands nearby and the ripples fade.

Build the sound from lively rain and rushing water into quiet birdsong. Use a gentle original instrumental theme that becomes calmer toward the ending. No dialogue or lettering.
```

## 提示词公式

写自己的提示词时，可从以下结构开始：

```text
Create a [duration]-second [type of video] for [audience or purpose].

Subject: [product, person or original character].
Opening: [what viewers see immediately].
Action: [one clear movement or a short sequence].
Camera: [where the camera starts and how it moves].
Lighting: [time of day, colors and mood].
Sound: [ambient sound, effects and optional spoken words].
Ending: [the final image viewers should remember].
Keep consistent: [important shapes, colors and details].
Leave space for: [your own caption, offer or logo].
```

## 发布前检查

- [ ] 对照实物核对商品颜色、标签、包装和数量。
- [ ] 试听口播、名称和当地发音。
- [ ] 确认第一秒就能让人认出主体。
- [ ] 在最终剪辑中添加准确的价格、日期和优惠条款。
- [ ] 确认你有权使用所上传的图片、视频、音乐和人声。
- [ ] 以顾客实际观看的尺寸复查成片。

## 更多资源

- [Plykit 上的 Seedance 2.6](https://plykit.ai/seedance-2-6)
- [Seedance 2.6 工作流指南](https://plykit.ai/posts/seedance-2-6-workflow-guide)
- [Plykit 定价与积分包](https://plykit.ai/pricing)

## 许可与署名

本仓库的提示词与文字为 Plykit 原创，以 [MIT 许可证](./LICENSE) 发布。每个提示词文件都带有 7 字段署名表（案例编号、真实性层级、模型版本、分类、平台与创作者、原始来源、收录日期）。Plykit 是独立的多模型工作台，与模型厂商无隶属关系。如需更正署名或申请下架，请[提交下架 Issue](./.github/ISSUE_TEMPLATE/takedown-request.md)，或发邮件至 `support@plykit.ai`（注明案例编号），我们承诺 **24 小时内处理**。
