# 手绘导览地图提示词：动物园、景区、市集都能套

导览图难在信息密度：区域、路线、图标都要有，还不能糊成一团。诀窍是**先分区、再定路线、最后限制文字**。这篇用动物园做例子，换成景区/校园/市集同理。

## 中文提示词（直接复制）

```text
一张动物园手绘导览地图，俯视等距视角，水彩插画风；园区被一条环形主路串起六个区域：大象区、熊猫馆、长颈鹿草原、企鹅馆、猴山、儿童乐园，每个区域有可爱的动物小插画和圆形图标；中央是湖泊和喷泉，入口在画面左下角有拱门；配色清新明快，绿色草地、米色小路；横版 16:9，只保留区域图标，不要生成任何文字标签
```

## English Prompt

```text
Hand-drawn illustrated zoo guide map, top-down isometric view, watercolor storybook style; a ring-shaped main path connects six zones: elephant area, panda house, giraffe savanna, penguin hall, monkey hill, kids playground, each with cute animal illustrations and round icons; a lake with fountain in the center, entrance arch at the lower left; fresh bright palette, green lawns and beige paths; horizontal 16:9, icons only, no text labels
```

## 为什么不要文字

模型写中文标签几乎必乱码。正确流程：生成无字底图 → 用 PPT/醒图/Figma 按区域加标签和图例。这样地图能真正交付使用，而不是只能看个热闹。

## 变量替换表

| 场景 | 区域清单示例 |
|---|---|
| 景区 | 山门、索道站、观景台、寺庙、瀑布、停车场 |
| 市集 | 小吃区、手作区、舞台、咖啡车、入口、休息区 |
| 校园 | 校门、图书馆、操场、食堂、宿舍、实验楼 |

## 翻车修正

- **区域挤在一起**：区域数控制在 5–7 个，并写“区域之间有明显绿化间隔”。
- **路线看不懂**：强调“一条环形主路连接所有区域，道路宽而清晰”。
- **风格太幼稚/太写实**：在“水彩绘本风”和“扁平矢量风”之间二选一写死。

相关：[05 东方庭院插画](05-oriental-garden-prompt.md) · [06 细胞科普图解](06-cell-diagram-prompt.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
