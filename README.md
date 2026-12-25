# 全球幸福感如何变化？

**2011–2025 全球趋势与刚果共和国、印度国家案例**｜数据分析作品集

[在线浏览作品集](https://zwjaiuser-rgb.github.io/global-happiness-portfolio/) · [研究主题](#一研究主题说明) · [图形说明](#二图形说明) · [结论](#三结论) · [数据字段与来源](#四数据字段与来源)

---

## 一、研究主题说明

**核心问题：经济增长是否必然带来幸福感的提升？**

本项目以 2011–2025 年 Gallup 世界民意调查（World Happiness Report 汇编、Our World in Data 整理）的 **Cantril 阶梯生活评价（0–10 分）** 度量幸福感：先从全球视角观察幸福感的分布与变化，再从全球样本中筛选出「人均 GDP 与幸福感反向变化」的国家做专题拆解，比较宏观增长与居民主观福祉的走势。

| 研究问题 | 研究内容 | 分析路径 | 对应图表 |
| --- | --- | --- | --- |
| **RQ1 全球趋势** | 幸福感在全球如何分布、如何变化？哪些国家长期领先？ | 167 个国家和地区、14 个调查期的时空分布 → 分地区等权均值 → 141 个固定样本首末期对照 | 图 1、图 2 |
| **RQ3 国家案例** | 经济增长与幸福感是否总是同步？不同步时有哪些结构线索？ | 135 个首末期配对实体的变化方向筛选 → 刚果共和国、印度专题拆解（资源租金、产业结构、就业、收入分配、物价） | 图 3–图 8 |

**数据范围**

| 数据集 | 覆盖范围 | 用途 |
| --- | --- | --- |
| 幸福感主表 | 167 个国家和地区 · 14 个调查期（2011–2025，2013 缺测）· 2,116 条国家-期记录 | RQ1 全球分布；RQ3 案例筛选 |
| 案例筛选样本 | 135 个 2011 与 2025 均有观测的配对实体 | 按人均 GDP 与幸福感的首末期变化方向分类 |
| 刚果共和国专题 | 2011–2025（幸福度、人均 GDP 缺 2013；油租 2011–2021） | 资源型经济体：资源租金、产业结构与民生指标 |
| 印度专题 | 2011–2025（幸福度、人均 GDP 缺 2013；CPI 2014–2025） | 收入分配、青年就业与物价 |

**个人负责**：RQ1 与 RQ3 的专题制图与分析。本项目为课程小组作业，本作品集仅展示个人负责部分。

**技术栈**：Python（数据合并、首末期复算与相关系数检验）· Tableau（热力图、地平线图）· Flourish（动态排名、瀑布图、百分比堆叠面积图）· ECharts / 原生 SVG（交互地图、桑基图、花朵图）

---

## 二、图形说明

8 张图按「先看全局 → 再筛案例 → 再拆机制」的顺序组织：图 1–2 呈现全球幸福感的空间分布、动态排名与整体趋势；图 3 从 135 个配对实体中筛出两类反向案例；图 4–5 拆解刚果共和国的资源租金、产业结构与民生指标；图 6–8 拆解印度的收入分配、就业结构与物价。

| 编号 | 图名 | 图表类型 | 工具 | 入口 |
| --- | --- | --- | --- | --- |
| 图 1 | 全球幸福感时空分布 | 交互世界地图 | ECharts | [交互图](charts/world-map.html) · [预览](assets/previews/world-map-latest.jpg) |
| 图 2 | 全球幸福感动态排名 | 动态条形竞赛图 | Flourish | [动画](https://flo.uri.sh/visualisation/31216508/embed) · [预览](assets/previews/rankings-latest.jpg) |
| 图 3 | GDP 与幸福感变化热力图 | 双热力图 | Tableau | [原图](assets/previews/divergence.png) · [工作簿](materials/tableau-divergence.twbx) |
| 图 4 | 刚果共和国石油租金瀑布图 | 瀑布图 | Flourish | [交互图](https://flo.uri.sh/visualisation/31033816/embed) · [预览](assets/previews/congo-oil-waterfall-latest.jpg) |
| 图 5 | 刚果共和国经济结构与民生桑基图 | 两期对照桑基图 | 原生 SVG / JS | [交互图](charts/congo-industry.html) · [预览](assets/previews/congo-industry-latest.jpg) |
| 图 6 | 印度经济与幸福感花朵图 | 径向花朵图 | ECharts | [交互图](charts/india-flower.html) · [预览](assets/previews/india-flower-latest.jpg) |
| 图 7 | 印度就业结构与幸福感地平线图 | 地平线图 | Tableau | [原图](assets/previews/india-horizon.png) · [工作簿](materials/tableau-india-employment.twbx) |
| 图 8 | 印度就业与幸福感指数构成 | 百分比堆叠面积图 | Flourish | [交互图](https://flo.uri.sh/visualisation/31045675/embed) · [预览](assets/previews/india-employment-shares-latest.jpg) |

### RQ1 全球趋势

#### 图 1 全球幸福感时空分布

- **图表类型**：交互世界地图（ECharts）。
- **读图方式**：下拉切换 2011–2025 共 14 个调查期，支持自动播放；颜色深浅表示各国幸福感均值（0–7 视觉映射，越深越高），灰色表示该年无观测；悬停可查看国家、分数与地区，底部显示当年有数据的国家数。
- **口径提示**：2013 期缺测，年份列表只展示实际存在的调查期。
- **入口**：[交互图](charts/world-map.html) · [静态预览](assets/previews/world-map-latest.jpg) · [数据](data/rq1/rq1_happiness.csv)

#### 图 2 全球幸福感动态排名

- **图表类型**：动态条形竞赛图（Flourish）。
- **读图方式**：各调查期国家幸福感评分从高到低动态排序，颜色区分地区，字幕标注每期榜首与地区格局变化（如 2011 期丹麦 7.856 分第一、欧洲占前十 7 席；2017 期芬兰首次登顶）。
- **入口**：[动画](https://flo.uri.sh/visualisation/31216508/embed) · [静态预览](assets/previews/rankings-latest.jpg) · [数据](data/rq1/rankings-final.csv)

### RQ3 国家案例

#### 图 3 GDP 与幸福感变化热力图

- **图表类型**：双热力图（Tableau）。
- **读图方式**：行 = 6 个地区（非洲、亚洲、欧洲、北美洲、大洋洲、南美洲）的 12 个代表国家，列 = 14 个调查期。上图为各国人均 GDP 指数（2011=100），下图为幸福感相对 2011 期的分差（分）。两张热力图方向相反的国家即「经济与幸福感不同步」的候选案例。
- **分析用途**：从 135 个首末期配对实体中筛选出刚果共和国（GDP 降、幸福感升）与印度（GDP 升、幸福感降），作为后续专题拆解的对象。
- **入口**：[原图](assets/previews/divergence.png) · [Tableau 工作簿](materials/tableau-divergence.twbx) · [数据](data/rq3/rq3_economy.csv)

#### 图 4 刚果共和国石油租金瀑布图

- **图表类型**：瀑布图（Flourish）。
- **读图方式**：指标为世界银行 WDI「石油租金占 GDP 比重」（`NY.GDP.PETR.RT.ZS`）。起点柱 = 2011 年水平；中间每根柱 = 相对上一个有效观测年份的百分点变化；末柱 = 累计终点水平。
- **口径提示**：油租 ≠ 石油行业增加值 ≠ 政府石油财政收入；2013 年缺测、不插值，2014 年柱为 2012→2014 的累计变化；序列止于 2021 年（2022 年起无观测）。Flourish 模板将末柱标签显示为「2022」，实际为 2021 年终点 34.38%。
- **入口**：[交互图](https://flo.uri.sh/visualisation/31033816/embed) · [静态预览](assets/previews/congo-oil-waterfall-latest.jpg) · [数据](data/archive/研究问题三刚果共和国_油租占GDP比重变化_瀑布图.csv) · [字段说明](materials/congo-chart-notes.md)

#### 图 5 刚果共和国经济结构与民生桑基图

- **图表类型**：两期对照桑基图（原生 SVG + JavaScript）。
- **读图方式**：2011 基准年与所选年份（2012–2025）上下并排、共用同一线宽尺度。左列为农业 / 工业（含油气）/ 服务业增加值占 GDP；中列为政府最终消费 / GDP、估算就业人数、家庭实际人均消费（2015 年不变价美元）；右列为同期幸福度评分（独立节点，虚线仅作同期对照）。支持切换对照年份、突出单一产业、悬停查看代理权重、导出 SVG / PNG。
- **编码说明**：线宽 = 归一化产业份额 × 民生指标年度指数（2011=100）的代理权重，用于把结构变化与指标变化放在同一画面比较；它不是资金流，也不代表产业对民生或幸福感的因果贡献。
- **入口**：[交互图](charts/congo-industry.html) · [静态预览](assets/previews/congo-industry-latest.jpg) · [数据](data/rq3/congo/rq3_congo_sankey_proxy_2011_2025.csv) · [字段说明](data/rq3/congo/rq3_congo_data_dictionary_zh.csv)

#### 图 6 印度经济与幸福感花朵图

- **图表类型**：径向花朵图（ECharts）。
- **读图方式**：14 个有效年份沿圆周等距排列（2011、2012、2014–2025；2013 缺测，2012 直接连接 2014），8 项指标叠加：幸福度、人均 GDP、青年失业率（15–24 岁）、税前国民收入 Top 10% / Top 1% 份额、CPI 合并 / 农村 / 城市。
- **编码说明**：各指标以首个可用年为 100（幸福度、人均 GDP、青年失业率、收入份额以 2011 年为基期；CPI 展示期为 2014–2025，原序列 2012=100），再在指标内做最小—最大缩放映射到半径 0.08–0.92。花瓣半径只表示该指标相对自身序列的位置，不代表指标间可比或「越大越好」。图例可开关指标，选择年份可同时查看指数与原始值。
- **入口**：[交互图](charts/india-flower.html) · [静态预览](assets/previews/india-flower-latest.jpg) · [数据](data/archive/研究问题三印度_经济指标与幸福变化_花朵图年度宽表.csv) · [来源与清洗表](data/archive/研究问题三印度_经济指标与幸福变化_花朵图原始指标来源与清洗表.csv)

#### 图 7 印度就业结构与幸福感地平线图

- **图表类型**：地平线图（Tableau）。
- **读图方式**：6 个推荐指标（人均 GDP、幸福评分、青年失业率、就业人口比率、脆弱就业占比、女性劳动力参与率），2011–2025。
- **编码说明**：标准化变化 =（当年值 − 2011 年值）÷ 该指标全期最大绝对基期差，取值 −1 至 1；橙色表示高于 2011 年，绿色表示低于 2011 年，三层色带深浅表示幅度；缺失年份按连续段编号分段，不跨缺口连线。标准化只在指标内部可比，不是 Z 分数或效应量。
- **入口**：[原图](assets/previews/india-horizon.png) · [Tableau 工作簿](materials/tableau-india-employment.twbx) · [数据](data/archive/研究问题三印度_就业结构与幸福变化_地平线图.csv) · [字段说明](data/archive/研究问题三印度_就业结构与幸福变化_地平线图字段说明.csv)

#### 图 8 印度就业与幸福感指数构成

- **图表类型**：百分比堆叠面积图（Flourish）。
- **读图方式**：9 个序列——幸福指数（10 倍幸福指数）、总体失业率、青年失业率、就业人口比率、受薪就业占比、自雇就业占比、脆弱就业占比、女性劳动参与率、男性劳动参与率。各序列先换算为 2011=100 的指数（失业率、青年失业率、脆弱就业占比采用反向指数），再计算各指数在当年合计中的占比。
- **读图提示**：纵轴是「指数构成」，不是就业结构，也不能读作指标对幸福感的贡献；幅度比较以[就业原始序列](data/archive/研究问题三印度_就业结构与幸福变化_地平线图就业原始序列.csv)为准。公开版自雇就业指数与原始底表存在小幅偏差。
- **入口**：[交互图](https://flo.uri.sh/visualisation/31045675/embed) · [静态预览](assets/previews/india-employment-shares-latest.jpg) · [数据](data/archive/研究问题三印度_就业结构与幸福变化_百分比堆叠面积图.csv)

---

## 三、结论

| 研究问题 | 一句话结论 | 关键数据 |
| --- | --- | --- |
| RQ1 全球趋势 | 全球幸福感缓慢上升；高分国家集中在欧洲、北美与大洋洲，2017 期起芬兰蝉联榜首 | 141 国固定样本等权均值 5.43 → 5.69；2025 期芬兰 7.764 分 |
| RQ3 案例筛选 | GDP 与幸福感不同步并不少见，约三分之一的配对实体走向相反 | 135 个中 46 个反向：6 个 GDP 降 / 幸福感升，40 个 GDP 升 / 幸福感降 |
| 刚果共和国 | 资源租金与工业占比回落、宏观产出下降；幸福度端点上升，但 2020 期后震荡回落 | 实际人均 GDP −27.1%；幸福度 +0.636 分（2020 期 5.342 → 2025 期 4.456） |
| 印度 | 先「增长但幸福感下降」，后「就业改善、幸福感回升」，2025 期仍未回到 2011 期水平 | 人均 GDP +96.9%；幸福度 −0.439 分；青年失业率 23.64% → 16.02% |

### RQ1 全球趋势

**① 全球幸福感缓慢上升，在固定样本下结论依然成立。**

- 2011 期 156 个国家和地区的等权均值为 5.39 分，2025 期 147 个国家和地区为 5.65 分。
- 为排除样本覆盖变化，取 2011 与 2025 均有观测的 141 个固定样本：等权均值由 **5.43 升至 5.69（+0.25 分）**，标准差 1.10 → 1.14，离散度基本稳定。
- 各期有数据的国家数在 137（2022 期）至 158（2014 期）之间，年度均值仅作描述；2013 期无数据，不插值。

**② 高分国家集中在欧洲、北美与大洋洲；2017 期起芬兰连续九期居首。**

- 2011 期丹麦以 7.856 分第一，欧洲占前十 7 席；2014 期瑞士升至第一；2017 期芬兰首次登顶，此后至 2025 期连续 9 期第一（2025 期 7.764 分）。
- 2025 期欧洲仍占前十 8 席，哥斯达黎加升至第 4（7.439 分）；榜尾为阿富汗（1.446 分）。
- 区域等权均值（2011 → 2025，各年样本数不同）：欧洲 6.05 → 6.53、北美 6.19 → 6.54、南美 5.89 → 6.24、亚洲 5.29 → 5.63、非洲 4.32 → 4.48；大洋洲仅 2 个样本（7.36 → 6.96），不作趋势解读。

### RQ3 国家案例

**③ GDP 与幸福感不同步并不少见：约三分之一的配对实体走向相反。**

- 135 个 2011 与 2025 均有观测的配对实体中：GDP 与幸福感同向 89 个（同升 82 个、同降 7 个，占 65.9%）；反向 46 个（GDP 降、幸福感升 6 个；GDP 升、幸福感降 40 个，占 34.1%）。
- 选取专题数据完整的两个代表案例：刚果共和国（人均 GDP −27.1%、幸福感 +0.636 分）与印度（人均 GDP +96.9%、幸福感 −0.439 分）。
- **稳健性**：以 2012 或 2014 期为基期，两国反向分类仍成立（印度 2014→2025 幸福感分差仅 −0.029，刚果 2012→2025 仅 +0.159）；以 2019 期为基期，刚果 GDP −10.7% 且幸福感 −0.738 分、印度 GDP +30.3% 且幸福感 +0.963 分，均转为同向。反向走势主要存在于「早期基期 → 2025」，解读时需要结合中间年份。

**④ 刚果共和国：资源租金与工业占比回落，宏观产出下降；幸福感端点上升，但 2020 期后震荡回落。**

- **宏观**：实际人均 GDP（2015 年不变价）2,307 → 1,683 美元（−27.1%）；幸福度 3.820 → 4.456（+0.636 分），其间 2020 期升至 5.342 分后震荡回落，2024→2025 期下降 0.574 分。
- **资源租金**：油租占 GDP 比重 48.67%（2011）→ 12.27%（2015）→ 38.25%（2018）→ 22.41%（2020）→ 34.38%（2021）；2011–2021 净降 14.28 个百分点，呈剧烈波动而非单边下降（2013 缺测，2022 年起无观测）。
- **产业结构（2011 → 2025）**：工业（含油气）增加值占 GDP 65.9% → 35.6%，服务业 25.5% → 54.3%，农业 4.0% → 10.1%。
- **民生指标（2011 → 2025）**：家庭实际人均消费 829.5 → 860.3 美元（+3.7%）；政府最终消费占 GDP 12.83% → 14.88%（+2.04 个百分点）；估算就业人数 149.4 万 → 211.6 万（+41.6%），但 15 岁及以上就业人口比率 54.61% → 54.34%（−0.27 个百分点）。
- **解读**：油租与工业占比回落是宏观产出下降的背景；家庭实际消费、政府消费占比保持稳定，提示居民生活并未与 GDP 同步下滑。就业人数增长伴随人口扩张，不能等同于个人就业机会改善。
- **补充核验**（财政与项目账目，详见[刚果图表口径](materials/congo-chart-notes.md)）：2025 年预算总收入 2,276.5 十亿 FCFA，其中石油财政收入 1,031.6 十亿 FCFA（约 45.3%）；世界银行 Lisungi 项目 2014–2024 年累计实际成本 31.53 百万美元，其中 48.1%（15.18 百万美元）通过现金补助与创收补助直接转移给家庭。这提供了资源收入 → 财政 / 社保 → 家庭的传导线索，但无法量化其对全国幸福感的贡献。

**⑤ 印度：先「增长但幸福感下降」，后「就业改善、幸福感回升」，2025 期仍未回到 2011 期水平。**

- **全期（2011 → 2025）**：人均 GDP +96.9%，幸福度 4.975 → 4.536（−0.439 分）。其中 2011→2019 期幸福度由 4.975 降至 3.573（−1.402 分），同期人均 GDP 增长 51.1%；2019 期触底后回升，2021 期 3.777，2021→2025 期升至 4.536（+0.759 分）。
- **收入分配**：税前国民收入 Top 10% 份额 55.17%（2011）→ 58.70%（2019）→ 58.72%（2025）；Top 1% 份额 21.54% → 22.03%（2019）→ 24.22%（2021 峰值）→ 23.75%（2025）。
- **就业与物价**：青年失业率 23.64%（2011）→ 26.00%（2018 峰值）→ 22.95%（2019）→ 20.82%（2021）→ 16.02%（2025），2021–2025 下降 4.80 个百分点；同期受薪就业占比 23.35% → 25.10%，脆弱就业占比 74.55% → 71.58%，女性劳动参与率 27.72% → 32.43%。CPI（合并，2012=100）由 2014 年的 117.35 升至 2025 年的 195.08。
- **相关性核验**（描述性，非因果）：青年失业率与幸福度的全期水平相关 r = 0.05（14 对），相邻一年差分相关 r = 0.16（12 对），2021–2025 阶段水平相关 r ≈ −0.77（5 对）；Top 10% 收入份额的水平相关 r = −0.71，差分后减弱至 −0.30；合并 CPI 水平相关 r ≈ −0.03。
- **解读**：收入集中是贯穿全期的长期背景；青年就业改善与 2021 年后的幸福感回升在时间上相伴。小样本时间序列相关只能提供线索，不足以对不同因素排序或推断因果。

### 小结

- 全球层面幸福感的改善是缓慢的；国家层面，经济增长与幸福感可以同向，也可以反向，约三分之一的配对实体表现为反向。
- 宏观指标（GDP、油租、工业占比）说明「经济发生了什么」，民生指标（家庭消费、就业人口比率、收入份额、就业结构）说明「居民生活感受到了什么」，两者需要并置解读。
- 局限与边界：国家均分受调查窗口、国家覆盖与受访人群影响；全部结论为描述性关联；因果关系需要家庭 / 个体层面的匹配数据与对照设计。

---

## 四、数据字段与来源

### 4.1 数据表与字段

#### RQ1 全球趋势

| 数据表 | 核心字段 | 说明 |
| --- | --- | --- |
| [rq1_happiness.csv](data/rq1/rq1_happiness.csv) | Country, ISO3, Year, Happiness, Region | 国家—调查期幸福感主表：2,116 行、167 个实体、14 个调查期（2011–2025，缺 2013） |
| [rq1_global_annual_stats.csv](data/rq1/rq1_global_annual_stats.csv) | Year, Mean_Happiness, SD_Happiness, Country_Count | 各期国家等权均值、标准差与样本量 |
| [rq1_region_trends.csv](data/rq1/rq1_region_trends.csv) | Year, Region, Mean_Happiness, Country_Count | 6 个 OWID 地区的年度等权均值（84 行） |
| [rq1_common_country_comparison.csv](data/rq1/rq1_common_country_comparison.csv) | Year, Mean_Happiness, SD_Happiness, Country_Count | 2011 与 2025 均有观测的 141 个固定样本 |
| [rankings-final.csv](data/rq1/rankings-final.csv) | Region, Flag, Country, 2011…2025 | 动态排名的宽表（167 行，年份为列名） |

#### RQ3 国家案例

| 数据表 | 核心字段 | 说明 |
| --- | --- | --- |
| [rq3_economy.csv](data/rq3/rq3_economy.csv) | Country, ISO3, Year, Happiness, GDP_per_capita, Region, Healthy_Life_Expectancy | 国家—调查期面板：2,051 行、160 个实体；案例筛选主表（135 个首末期配对实体） |
| [rq3_congo_trend_2011_2025.csv](data/rq3/congo/rq3_congo_trend_2011_2025.csv) | Year, GDP_per_capita_WDI_constant_2015_USD, GDP_Index_2011_100, Happiness_Score, Agriculture_Value_Added_pct_GDP, Industry_Value_Added_pct_GDP, Services_Value_Added_pct_GDP, Government_Consumption_pct_GDP, Employment_Rate_15plus_pct, Estimated_Employed_Population_persons, Household_Consumption_Per_Capita_2015_USD 等 | 刚果共和国年度宽表（15 年），桑基图与卡片数值来源 |
| [rq3_congo_sankey_proxy_2011_2025.csv](data/rq3/congo/rq3_congo_sankey_proxy_2011_2025.csv) | record_type, year, source, target, value, value_unit, raw_value, raw_unit, metric, source_name, source_url, flow_basis, estimate_status, note | 桑基图节点、边与代理权重（225 条记录） |
| [rq3_congo_gdp_structure_continuous_2011_2025.csv](data/rq3/congo/rq3_congo_gdp_structure_continuous_2011_2025.csv) | Country, ISO3, Year, Metric_Group, Component, Value, Unit, Source, Source_Code, Source_URL, Estimate_Status, Note | 刚果三部门结构、政府消费等连续年度序列（45 行） |
| [瀑布图数据](data/archive/研究问题三刚果共和国_油租占GDP比重变化_瀑布图.csv) | Year, Value, Oil_Rents_pct_GDP, Period_Start, Period_End, Row_Type | 油租占 GDP 比重的起点、区间变化与终点（11 行） |
| [花朵图年度宽表](data/archive/研究问题三印度_经济指标与幸福变化_花朵图年度宽表.csv) | year, happiness_score, gdp_per_capita, youth_unemployment_rate_pct, wid_top10_income_share_fraction, wid_top1_income_share_fraction, cpi_combined_by_2012_annual_mean_index, cpi_rural_by_2012_annual_mean_index, cpi_urban_by_2012_annual_mean_index | 印度 8 项指标年度值（14 个有效年份） |
| [印度地平线图长表](data/archive/研究问题三印度_就业结构与幸福变化_地平线图.csv) | 国家, 年份, 指标代码, 指标名称, 原始值, 单位, 2011基准值, 较2011变化, 2011基期指数, 标准化尺度, 标准化变化, 变化方向, 连续段编号 等 | 150 行 = 15 年 × 10 个指标（GDP、幸福度各缺 2013） |
| [印度就业原始序列](data/archive/研究问题三印度_就业结构与幸福变化_地平线图就业原始序列.csv) | year + 8 个 ILO 就业指标（总体 / 青年失业率、就业人口比率、受薪 / 自雇 / 脆弱就业、女性 / 男性劳动参与率） | 2011–2025 年年度原始值（就业指标完整） |
| [指数构成数据](data/archive/研究问题三印度_就业结构与幸福变化_百分比堆叠面积图.csv) | 年份 + 9 个指数序列（幸福、总体 / 青年失业率、就业人口比率、受薪 / 自雇 / 脆弱就业、女性 / 男性劳动参与率） | 各指标 2011=100 指数；失业率、青年失业率、脆弱就业为反向指数 |

### 4.2 关键字段口径

| 字段 | 定义 / 计算 | 单位 | 口径与限制 |
| --- | --- | --- | --- |
| Happiness / Happiness_Score | 各国 Cantril 阶梯生活评价的时期均值（自报生活满意度） | 0–10 分 | 年份 = 调查窗口结束年；2011 为早期多年度汇总，2025 对应 2023–2025 调查期（WHR 2026）；2013 缺测；与 WHR 三年平均生活评价及因素贡献值不是同一序列 |
| GDP_per_capita（rq3_economy） | 人均 GDP（PPP，2021 年不变国际元），World Bank WDI 发布、OWID 整理 | 国际元 | 用于 135 个配对实体的首末期方向筛选 |
| GDP_per_capita_WDI_constant_2015_USD | 实际人均 GDP（WDI `NY.GDP.PCAP.KD`） | 2015 年不变价美元/人 | 刚果产业图卡片与报告使用；与上一行 PPP 口径数值不可直接比较 |
| GDP_Index_2011_100 / Happiness_Change_From_First_Obs | 筛选派生字段：人均 GDP 指数（2011=100）；幸福感相对首个观测年的分差 | 指数 / 分 | 相对指数不是实际增长率 |
| Oil_Rents_pct_GDP | 石油租金占 GDP 比重（WDI `NY.GDP.PETR.RT.ZS`）=（按地区价格计算的原油产出价值 − 总生产成本）÷ GDP | % GDP | ≠ 石油行业增加值 ≠ 政府石油财政收入；有值年份为 2011、2012、2014–2021 |
| Agriculture_Value_Added_pct_GDP / Industry_Value_Added_pct_GDP / Services_Value_Added_pct_GDP | 农业、工业、服务业增加值占 GDP 比重（WDI `NV.AGR.TOTL.ZS`、`NV.IND.TOTL.ZS`、`NV.SRV.TOTL.ZS`） | % GDP | 工业包含油气相关活动；三部门合计不一定恰好为 100% |
| Government_Consumption_pct_GDP | 政府最终消费支出占 GDP 比重（WDI `NE.CON.GOVT.ZS`） | % GDP | 不是政府全部支出或社会支出 |
| Estimated_Employed_Population_persons | 估算就业人数，由劳动力人数与模型失业率估算 | 人 | 不是新增岗位数，未按产业拆分 |
| Employment_Rate_15plus_pct | 15 岁及以上人口就业人口比率 | % | 与估算就业人数是不同指标；人数增加不等于就业机会改善 |
| Household_Consumption_Per_Capita_2015_USD | 家庭实际人均消费（WDI `NE.CON.PRVT.PC.KD`） | 2015 年不变价美元/人 | 购买力代理，不等于可支配收入 |
| 桑基图 value（代理权重） | 归一化产业份额 × 民生指标年度指数（2011=100） | 代理指数点 | 不是资金金额、实际就业分布或因果贡献；图右侧幸福度为独立同期观测 |
| youth_unemployment_rate_pct | 15–24 岁失业人口占该年龄段劳动力比例（WDI `SL.UEM.1524.ZS`） | % | ILO 模型估计；分母仅限参与劳动力市场的青年 |
| wid_top10_income_share_fraction / wid_top1_income_share_fraction | 税前国民收入 Top 10% / Top 1% 份额（WID `sptinc992j`：p90p100 / p99p100） | 0–1 比例 | 不可据此判断低收入家庭的实际收入是否下降 |
| cpi_*_by_2012_annual_mean_index | RBI 月度 CPI（合并 / 农村 / 城市）当年 12 个月算术平均得到的年度指数 | 指数（2012=100） | 价格水平不是通胀率；花朵图展示期为 2014–2025 |
| 标准化变化（地平线图） | （当年值 − 2011 年值）÷ 该指标 2011–2025 最大绝对基期差 | −1 至 1 | 只在指标内部可比，非 Z 分数或效应量 |
| 连续段编号（地平线图） | 按指标的有效数据缺口分段，缺失行留空 | 文本 / 数值 | 防止图表跨 2013 年缺口连线 |
| 指数构成（堆叠图） | 各指标 2011=100 指数 ÷ 当年指数合计 | % | 失业率、青年失业率、脆弱就业用反向指数；份额不是就业结构，也不是对幸福感的贡献 |
| WHR_*_Contribution（扩展表） | 世界幸福报告模型归因于各因素的解释贡献分 | 贡献分 | 仅 2019–2024 有值；是模型分解结果，不是原始问卷分数或支出 |

### 4.3 数据来源

| 数据 | 来源 | 说明 |
| --- | --- | --- |
| 幸福感（Cantril 阶梯生活评价） | Gallup World Poll 采集，World Happiness Report 汇编，Our World in Data 整理 | [WHR Data Sharing](https://www.worldhappiness.report/data-sharing/) · [OWID: happiness-cantril-ladder](https://ourworldindata.org/grapher/happiness-cantril-ladder) |
| 人均 GDP（PPP，2021 年不变国际元；案例筛选主序列） | World Bank WDI，OWID 整理 | [OWID: gdp-per-capita-worldbank](https://ourworldindata.org/grapher/gdp-per-capita-worldbank) |
| 实际人均 GDP（2015 年不变价美元） | World Bank WDI `NY.GDP.PCAP.KD` | [WDI](https://data.worldbank.org/indicator/NY.GDP.PCAP.KD) |
| 健康预期寿命 | WHO Global Health Observatory，OWID 整理（2011–2021） | [OWID: healthy-life-expectancy-at-birth](https://ourworldindata.org/grapher/healthy-life-expectancy-at-birth) |
| 石油租金占 GDP 比重 | World Bank WDI `NY.GDP.PETR.RT.ZS` | [WDI](https://data.worldbank.org/indicator/NY.GDP.PETR.RT.ZS) |
| 产业结构、政府消费、就业与家庭消费（刚果） | World Bank WDI（`NV.AGR.TOTL.ZS`、`NV.IND.TOTL.ZS`、`NV.SRV.TOTL.ZS`、`NE.CON.GOVT.ZS`、`NE.CON.PRVT.PC.KD` 等） | [WDI](https://data.worldbank.org/) |
| 印度就业指标（8 项） | ILO 模型估计，World Bank WDI 发布：`SL.UEM.TOTL.ZS`、`SL.UEM.1524.ZS`、`SL.EMP.TOTL.SP.ZS`、`SL.EMP.WORK.ZS`、`SL.EMP.SELF.ZS`、`SL.EMP.VULN.ZS`、`SL.TLF.CACT.FE.ZS`、`SL.TLF.CACT.MA.ZS` | [WDI](https://data.worldbank.org/) · [指标口径](data/archive/研究问题三印度_就业结构与幸福变化_地平线图指标说明.csv) |
| 印度收入份额 | World Inequality Database（税前国民收入份额 `sptinc992j`：p90p100 / p99p100） | [WID](https://wid.world/data/) |
| 印度 CPI | Reserve Bank of India 数据库（数据流 `RBI:CPI_RUC_ST_RN`，月度；年度取 12 个月算术平均，2012=100） | [RBI](https://data.rbi.org.in/) |
| 刚果财政预算（补充核验） | 刚果共和国财政部 2025 年预算执行决算草案公告（2026-10） | [来源页面](https://www.finances.gouv.cg/fr/articles/pr%C3%A9sentation-du-projet-de-loi-de-r%C3%A8glement-exercice-2025-et-du-projet-de-loi-de-finances-de) |
| 刚果 Lisungi 项目（补充核验） | World Bank, Lisungi Safety Nets System Project (P145263), Implementation Completion and Results Report, 2024-11 | [项目页](https://projects.worldbank.org/en/projects-operations/project-detail/P145263) · [报告](https://documents1.worldbank.org/curated/en/099111124112029221/pdf/BOSIB1b55c4f490ca19a1b1b7a848347be2.pdf) |
| 世界地图底图 | 仓库文件 `data/rq1/countries.geojson`（含 ISO3 代码） | [countries.geojson](data/rq1/countries.geojson) |

### 4.4 口径与使用限制

- **调查期标记**：幸福感按调查窗口结束年标记；2011 期为早期多年度汇总，2025 期对应 2023–2025 年调查（WHR 2026）。2013 期在项目快照中缺测，所有图表均保留缺失，不插值、不填 0。
- **样本不一致时不做直接比较**：各期有数据的国家数不同（137–158 个），跨期比较整体水平时使用 141 个固定样本；地区均值同为国家等权。
- **指标不可混用**：油租占 GDP ≠ 石油行业增加值 ≠ 政府石油财政收入；工业增加值包含油气相关活动；估算就业人数 ≠ 新增岗位，就业人口比率 ≠ 就业人数；CPI 价格水平 ≠ 通胀率；政府最终消费 ≠ 政府全部支出或社会支出。
- **派生指标的口径**：桑基图线宽为代理权重，不是资金流或因果贡献；地平线图标准化值只在指标内部可比；花朵图半径是指标自身序列内的相对位置，不代表指标间可比；百分比堆叠图展示的是指数构成，不是就业结构。
- **相关不等于因果**：国家案例为同期变化的描述性证据；印度相关系数基于 5–14 对年度观测；刚果财政与项目账目只提供传导渠道线索，不能换算为对全国幸福感的贡献。
- **已知数据偏差**：百分比堆叠面积图公开版的自雇就业指数与原始底表存在小幅偏差，涉及该指标的判断以[就业原始序列](data/archive/研究问题三印度_就业结构与幸福变化_地平线图就业原始序列.csv)为准；瀑布图末柱在 Flourish 中显示为「2022」，实际为 2021 年终点。

更多细节：[完整数据来源与复现说明](data/README.md) · [刚果图表口径与字段说明](materials/congo-chart-notes.md) · [项目数据说明表（XLSX）](materials/project-data-guide.xlsx)
