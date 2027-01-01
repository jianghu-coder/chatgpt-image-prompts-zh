# 人体细胞科普图解提示词：课件图先出底图再加标注

科普图解最怕两件事：结构画错、标注乱码。解法和地图篇一样——**模型负责画结构，你负责加文字**。这篇给一套细胞剖面图的写法，迁移到心脏、地球内部、发动机剖面都适用。

## 中文提示词（直接复制）

```text
人体细胞结构剖面科普插画，3D 医学插画风：一个被切开四分之一的圆形细胞，清晰可见细胞膜、细胞质、中央的细胞核、橙色线粒体、层叠的高尔基体、内质网和散布的核糖体小颗粒；每个细胞器颜色区分明显、边缘干净；深蓝渐变背景，柔和的体积光，横版 16:9；不要生成任何文字、箭头和标注线
```

## English Prompt

```text
Scientific illustration of a human cell cross-section, 3D medical illustration style: a spherical cell with a quarter wedge cut away, clearly showing cell membrane, cytoplasm, central nucleus, orange mitochondria, stacked Golgi apparatus, endoplasmic reticulum and scattered ribosome dots; each organelle in a distinct clean color with crisp edges; deep blue gradient background, soft volumetric light, horizontal 16:9; no text, no arrows, no labels
```

## 加标注的正确流程

1. 生成 2–3 张底图，挑结构最清楚的一张（对照教材核对细胞器位置）。
2. 在 PPT/Figma 里加引线和名称，字号统一、引线不交叉。
3. 导出时保留一版无字底图，方便以后换语言/换年级复用。

⚠️ 教学使用前务必人工核对结构准确性，AI 图适合做示意和氛围，不替代教材图。

## 变量替换表

| 主题 | 结构清单示例 |
|---|---|
| 心脏剖面 | 心房、心室、瓣膜、主动脉、肺动脉 |
| 地球内部 | 地壳、地幔、外核、内核 |
| 植物细胞 | 细胞壁、叶绿体、液泡（与动物细胞对比讲） |

## 翻车修正

- **细胞器糊成一团**：减少清单到 5–6 个，并写“彼此之间留有间隔”。
- **太写实吓人**：加“教科书插画风、色彩明快”，删“真实、显微摄影”。
- **背景太花**：写死“纯色/渐变背景”，主体才立得住。

相关：[03 手绘导览地图](03-illustrated-map-prompt.md) · [01 奶茶甜品广告图](01-3d-food-ad-prompt.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
