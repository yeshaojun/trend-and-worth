# 知势知值 · Trend & Worth

跟踪市场趋势，研究企业价值的个人投研工作台。

## 项目定位

知势知值在同一个项目中管理两条研究线：短期持续观察市场环境，长期研究产业趋势与企业价值。初期聚焦 A 股，目录与研究模板为后续扩展其他市场预留空间。

| 模块 | 核心问题 | 研究内容 | 更新节奏 |
| --- | --- | --- | --- |
| [趋势观察](modules/trend/README.md) | 市场赚钱效应如何？哪些方向持续走强？ | 市场广度、成交活跃度、板块相对强弱、主线持续性、重要资讯 | 盘中、每日、每周 |
| [价值研究](modules/worth/README.md) | 企业的长期价值来自哪里？什么价格值得关注？ | 产业趋势、商业模式、管理层、竞争优势、财务质量、估值 | 财报、重大事件、季度复核 |

## 两个模块如何协作

- 趋势观察发现行业或公司的变化，为价值研究提供待核实的线索。
- 价值研究建立投资论点，新资讯持续关联到支持或削弱论点的证据。
- 两个模块分别保留结论；短期热度与长期价值不合并成一个买入评分。
- 研究记录标明观察时点、数据来源，并区分事实、推断与待验证问题。

## 目录结构

```text
trend-and-worth/
├── README.md
├── modules/
│   ├── trend/                  # 趋势观察
│   │   ├── README.md
│   │   ├── reports/            # 每日与每周市场观察
│   │   └── watchlists/         # 行业、主题与主线跟踪
│   └── worth/                  # 价值研究
│       ├── README.md
│       ├── companies/          # 公司档案与投资论点
│       ├── industries/         # 产业趋势与竞争格局
│       └── valuations/         # 估值假设、情景与更新
└── shared/
    ├── sources/               # 数据与资料来源登记
    └── templates/             # 研究记录模板
        ├── market-observation.md
        └── company-research.md
```

## 开始使用

1. 从[市场观察模板](shared/templates/market-observation.md)复制一份至 `modules/trend/reports/YYYY-MM-DD.md`，记录当天的市场环境。
2. 从[公司研究模板](shared/templates/company-research.md)复制一份至 `modules/worth/companies/<market>-<ticker>.md`，建立公司档案。
3. 在[来源登记](shared/sources/README.md)中记录实际采用的数据与资料来源，在每份研究中引用具体链接和日期。
4. 每周复核趋势线索，每次财报或重大事件后复核相关投资论点，保留原有记录与更新日期。

## 当前进度

已建立项目目录、模块说明和研究模板。行情采集、资讯处理、自动报告、估值计算与界面尚未实现，技术栈及数据供应商待确定。
