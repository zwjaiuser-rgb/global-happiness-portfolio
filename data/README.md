# 数据来源与复现

## 数据入口

| 分析 | 主要输入 | 口径 |
| --- | --- | --- |
| 全球时空分布 | [国家—调查期记录](rq1/rq1_happiness.csv)、[全球趋势](rq1/rq1_global_annual_stats.csv)、[地区趋势](rq1/rq1_region_trends.csv)、[固定样本](rq1/rq1_common_country_comparison.csv) | 幸福感为 0–10 分生活评价。按调查窗口结束年标记。固定样本只包含 2011 与 2025 期均有观测的实体，各实体等权。2013 期缺测。 |
| GDP 与幸福感变化 | [经济主表](rq3/rq3_economy.csv)、[案例扩展表](rq3/rq3_country_cases_enriched.csv)、[字段字典](rq3/rq3_country_cases_data_dictionary.csv) | 案例使用世界银行 WDI 的实际人均 GDP（2015 年不变价美元）。样本和字段口径请见 [项目数据说明](../materials/project-data-guide.xlsx)。 |
| 刚果共和国 | [产业趋势与代理权重](rq3/congo)、[财政及项目账目来源](rq3/congo/sources_and_checks.json) | 产业桑基图线宽为计算权重。国家财政和 Lisungi 项目使用不同时间范围和货币单位。 |
| 印度 | [图表归档及字段说明](archive) | 花朵图按各指标基期换算指数，并在指标内归一化。地平线图编码相对 2011 年的标准化变化。堆叠图重现发布版指数构成，解读时对照原序列。 |

[原项目归档索引](archive/研究问题一及三全球与专题国家_数据来源_归档索引.csv)保留了原分析的文件名和取数位置。本仓库另提供可浏览的图表副本、使用的分析数据、可公开的作图输入和报告。外部原始报告及完整供应商下载包可从索引中的来源链接查阅。

## 图表输入与分析步骤

1. 按国家代码和调查期结束年匹配生活评价、GDP 与健康指标，保留各任务各自的有效样本。
2. 在 RQ1 同时查看当期国家等权汇总与固定国家样本。
3. 用 2011 与 2025 期的变化方向筛选刚果共和国和印度。再对照各国的产业、就业、收入分配和物价序列，使用与图表相匹配的计量单位。
4. Flourish 绑定数据按公开嵌入页的字段名称导出为 CSV。时间对象转换为 UTC 日期字符串。文件行数和来源见 [导出索引](flourish-export-index.json)。Tableau 工作簿绑定数据随 TWBX 打包。

## 原始来源

- 幸福感 [World Happiness Report 数据](https://www.worldhappiness.report/data-sharing/) · [Our World in Data 生活评价](https://ourworldindata.org/grapher/happiness-cantril-ladder)
- 经济与就业 [World Bank WDI](https://data.worldbank.org/) · [跨国关联所用人均 GDP](https://ourworldindata.org/grapher/gdp-per-capita-worldbank) · [实际人均 GDP，2015 年不变价美元](https://data.worldbank.org/indicator/NY.GDP.PCAP.KD)
- 健康 [Our World in Data 健康预期寿命](https://ourworldindata.org/grapher/healthy-life-expectancy-at-birth)
- 印度专题指标 [World Inequality Database](https://wid.world/data/) · [Reserve Bank of India 数据库](https://data.rbi.org.in/)
- 刚果共和国 Lisungi 项目 [世界银行项目页面](https://projects.worldbank.org/en/projects-operations/project-detail/P145263) · [资金、场景和术语说明](../materials/congo-chart-notes.md)

原始来源及第三方作品分别适用其发布者的使用条款。随仓库分发的 ECharts 文件保留其 Apache 许可证声明。

