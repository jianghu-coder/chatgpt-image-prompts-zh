# AI 生图风格词怎么选？水彩、油画、赛博朋克、3D 动画风词库对照

> 同一个主体，换风格词就是完全不同的图。这篇给四种常用风格的选词表和同题对照模板，配合上一篇四段式公式使用。模型口径：`gpt-6.3-astra`；接口地址：`https://llai.pro/v1`。

## 3 步结论

1. 风格段 = 画风词 + 质感词 + 色彩词，只写“水彩风”太单薄，要写“水彩插画，纸纹质感，柔和晕染，留白”。
2. 一次只用一种主风格，不要把水彩、油画、赛博朋克堆在同一句里，风格互相打架是跑偏主因。
3. 选风格先看用途：治愈/文艺用水彩，厚重/古典用油画，科技/夜景用赛博朋克，可爱/角色用 3D 动画风。

## 实操步骤

### 第 1 步：四种风格词库（中英文对照）

| 风格 | 中文风格词组 | English style phrases | 适合题材 |
|---|---|---|---|
| 水彩 | 水彩插画、纸纹质感、颜料晕染、柔和边缘、大量留白、清新配色 | watercolor illustration, paper texture, soft color bleeding, gentle edges, lots of negative space, fresh palette | 风景、治愈日常、明信片、儿童绘本 |
| 油画 | 油画质感、厚涂笔触、画布纹理、古典构图、暖色调、明暗对比强 | oil painting, thick impasto brushstrokes, canvas texture, classical composition, warm tones, strong chiaroscuro | 人像、静物、复古海报、历史题材 |
| 赛博朋克 | 赛博朋克、霓虹灯光、雨夜街道、蓝紫配色、未来都市、全息广告牌、湿润反光地面 | cyberpunk, neon lighting, rainy night street, blue and purple palette, futuristic city, holographic billboards, wet reflective ground | 城市夜景、科幻角色、游戏海报 |
| 3D 动画风 | 3D 动画电影风格、圆润造型、大眼睛、柔和体积光、细腻材质、明亮配色 | 3D animated film style, rounded shapes, big expressive eyes, soft volumetric lighting, detailed materials, bright colors | 角色设计、头像、儿童向、表情包 |

### 第 2 步：同题对照——只换风格段

固定主体+场景+光影（来自上一篇公式），只替换最后一句风格词，就能得到四张同题不同风的图：

固定部分（中文）：

```text
一只橘色短毛猫戴着红色围巾，坐在老街咖啡馆的窗台上回头看镜头，玻璃上有水珠，背景是虚化的街道灯光，黄昏暖光从左侧照进来
```

依次接上四种风格尾巴：

```text
水彩版：……，水彩插画，纸纹质感，颜料柔和晕染，大量留白，清新配色
油画版：……，油画质感，厚涂笔触，画布纹理，暖色调，明暗对比强
赛博朋克版：……，赛博朋克风格，霓虹灯光，蓝紫配色，雨夜街道，全息广告牌，湿润反光地面
3D 动画版：……，3D 动画电影风格，圆润造型，大眼睛，柔和体积光，明亮配色
```

英文对照（固定部分 + 风格尾巴）：

```text
Fixed: An orange short-haired cat wearing a red scarf, sitting on the windowsill of an old-street cafe, looking back at the camera, water droplets on the glass, blurred street lights in the background, warm sunset light from the left
Watercolor: ..., watercolor illustration, paper texture, soft color bleeding, lots of negative space
Oil: ..., oil painting, thick impasto brushstrokes, canvas texture, warm tones, strong chiaroscuro
Cyberpunk: ..., cyberpunk style, neon lighting, blue and purple palette, rainy night street, holographic billboards
3D animation: ..., 3D animated film style, rounded shapes, big expressive eyes, soft volumetric lighting, bright colors
```

### 第 3 步：词组拆解——风格段三层怎么搭

| 层 | 作用 | 例 |
|---|---|---|
| 画风词 | 定大方向 | 水彩插画 / 油画 / 赛博朋克 / 3D 动画电影风格 |
| 质感词 | 定画面肌理 | 纸纹、厚涂笔触、霓虹反光、细腻材质 |
| 色彩/氛围词 | 定情绪 | 清新配色、暖色调、蓝紫配色、明亮配色 |

三层各选 1-2 个词就够；堆太多同义词不会更准，反而稀释主体。风格词放 Prompt 句尾，模型对结尾词的权重通常更敏感。

### 第 4 步：变体改法

- **同风格换配色**：只换色彩词，如水彩“清新配色”→“莫兰迪低饱和配色”，其余不动。
- **同风格换构图**：风格段后加构图词，如“特写”“全身”“俯视”“留白构图”。
- **风格强度调节**：想更像该风格就重复画风词一次并删掉冲突词；想弱化就只留画风词、删质感词。
- **跨风格只借一个元素**：如水彩图借赛博朋克的“霓虹灯光”，只借光影词，不借整个画风，避免打架。

【待实操截图：同一主体四种风格的成图四宫格对照（水彩/油画/赛博朋克/3D 动画）；生成界面与其中一条完整 Prompt 同框（账号信息打码）。】

## 报错 / 翻车对照表

| 翻车现象 | 原因 | 怎么改 |
|---|---|---|
| 风格不明显，像普通照片 | 只写了画风词 | 补质感词+色彩词，风格放句尾 |
| 两种风格混在一起 | 堆了冲突画风 | 只保留一种主风格，删冲突词 |
| 主体被风格吞掉 | 风格词太多太强 | 删到三层各 1-2 词，主体写更具体 |
| 颜色脏/过饱和 | 色彩词与光影冲突 | 让色彩词与光影段时段一致 |
| 3D 风却像真人 | 没写圆润造型等特征 | 补“圆润造型、大眼睛、动画电影风格” |
| 赛博朋克只有紫色 | 只写了配色没写元素 | 补霓虹灯、雨夜、全息广告牌等元素词 |

## 下一步

上一篇 A1 是 [AI 生图提示词公式：主体+场景+光影+风格四段式](./a1-ai.md)，公式和词库配合用：先按公式写主体场景，再从本篇挑风格尾巴。下一篇按提纲进入场景模板篇目，见 [学习路径提纲](../OUTLINE.md)；主仓生图专题在 [chatgpt-guide-zh](https://github.com/jianghu-coder/chatgpt-guide-zh)。

---

> **来啦API**：https://llai.pro ｜ OpenAI 兼容 `base_url`：`https://llai.pro/v1` ｜ 模型示例：`gpt-6.3-astra`
> 注册赠测试额度，起充 1 元，邀请返佣 10%；加 QQ 群 13909619 送 3 刀。API Key 只放在本机环境变量里，不要提交到仓库、不要发到群里。
