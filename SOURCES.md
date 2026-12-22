# 图片出处（SOURCES）

五张实景主图均来自 **Pexels**，适用 [Pexels License](https://www.pexels.com/license/)（可免费使用、可修改、无需署名；本站仍在页脚与灯箱中署名致谢）。

| 文件名 | 画面描述 | 来源页 | 作者 | 许可 | 下载日期 |
| --- | --- | --- | --- | --- | --- |
| `assets/img/hainan.jpg` | 海南三亚湾：高处俯瞰的新月形海湾，碧绿海水、椰林、海滨建筑群与远处丘陵（地点标注 Sanya, Hainan, China） | <https://www.pexels.com/photo/stunning-coastal-view-of-sanya-hainan-39555096/> | Alex Peet | Pexels License | 2026-12-22 |
| `assets/img/suzhou.jpg` | 苏州水巷：石拱桥与水中圆拱倒影、粉墙黛瓦的临河民居、木栏廊棚与悬着的灯笼（地点标注 Suzhou, China） | <https://www.pexels.com/photo/traditional-asian-bridge-and-canal-reflection-39997939/> | jim | Pexels License | 2026-12-22 |
| `assets/img/beijing.jpg` | 北京故宫角楼与护城河：傍晚的鎏金翘角、环抱的柳树与水中倒影（地点标注 Beijing, China） | <https://www.pexels.com/photo/the-forbidden-city-is-reflected-in-the-water-27768632/> | yuyang zhang | Pexels License | 2026-12-22 |
| `assets/img/jinan.jpg` | 济南大明湖：挂红灯笼的画舫驶过湖面，远处为泉城天际线（地点标注 Jinan, China） | <https://www.pexels.com/photo/boat-on-a-daming-lake-in-china-19418023/> | 晓逸 善 | Pexels License | 2026-12-22 |
| `assets/img/xizang.jpg` | 西藏纳木错：湛蓝湖水、念青唐古拉雪山群与大片积云（同一作者同批次的纳木错实拍） | <https://www.pexels.com/photo/majestic-snow-capped-mountains-by-crystal-lake-38373287/> | Yudi Ding | Pexels License | 2026-12-22 |

## 统一处理

- 五张原图均按 `images.pexels.com/photos/<id>/pexels-photo-<id>.jpeg?auto=compress&cs=tinysrgb&w=2600` 下载；
- 按 **16:9** 裁切后缩至 **2000 × 1125**、JPEG quality 82、progressive、optimize：
  - 海南 / 苏州 / 济南的原图本身为 2600 × 1463（约 16:9），仅居中微裁 1 px；
  - 北京（2600 × 1733）裁去上方多余天空（保留 28% 余量给水面倒影），西藏（2600 × 1734）上下各让 35% / 65%，让雪山群与湖面同框；
- 每张主图再由**同一文件**缩出一张 **800 × 450**（quality 82）的 `*_sm.jpg`，用于明信片卡片与灯箱，保证主图与缩略图永远同源；
- 全部存放于 `assets/img/`，页面只引用本地文件，**无外链图片**。

## 选图与核验备注

- 逐张目视核验：地点与标题一致、无水印、无叠加文字、无近景人物正脸、画面留白可压字、字幕胶囊处不压主体。
- **交付前二次复核（重要）**：目检时发现 `assets/img/` 曾被早期一版 Flickr 候选图整体覆盖（其中含带作者水印「LWTT93」的日落海景、景区售票价目牌、以及并非纳木错雪山的湖景等）。该组全部废弃，已按上表五张 Pexels 原图重新下载、裁切落盘（`hainan.jpg` 356 KB、`suzhou.jpg` 497 KB、`beijing.jpg` 249 KB、`jinan.jpg` 430 KB、`xizang.jpg` 321 KB），并对**最终文件本身**（主图 + 缩略图）逐张放大核对，现五张与描述一致、无水印与叠加文字。
- **被淘汰的候选**：Pexels 上一张名为 “Beautiful Tropical Beach and Sea”（id 7623126）的海湾图初看很像三亚，核验页面后发现拍摄地为**广东惠州**，已弃用；另有若干「泉城公园 / 千佛山」候选因画面主体不契合或人物过近而未采用。
- **济南一地的调整**：Pexels 上没有可确认地点且为免费许可的趵突泉实景图，故按「宁可换同城次要地标，也不放错城市」的原则改用**济南大明湖**（由众泉汇流而成），场景标题、示意图与文案同步改为「大明湖 · 泉城」，考点仍为「岩溶承压水上升成泉」。
- **西藏一图**：`38373287` 与同作者同批次上传的 `38373286`（标题明确为 Namtso Lake）为同一组纳木错实拍，故用作纳木错场景主图。
