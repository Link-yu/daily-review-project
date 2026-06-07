# 项目记忆

## 项目概述
每日复盘系统 - 通过五维客观评分模型，预判次日开盘前2小时的大盘风格和潜在机会，制定交易计划。

## 技术栈
- 数据源A：westock-data（腾讯自选股行情接口）- 用于指数/个股行情、K线、龙虎榜、宏观、涨跌分布等
- 数据源B：neodata-financial-search - 用于板块资金流、期货持仓、主力资金、美股行情、汇率商品等
- 报告格式：交互式HTML（单文件，内嵌CSS/JS）
- 评分模型1：五维加权评分（趋势/量能/情绪/板块/外部各20%）
- 评分模型2：11项多空逐项判断（多方占优+1 / 空方占优+1）

## 评分区间定义
- ≥80：强势进攻型
- 60-79：偏多震荡型
- 40-59：中性观望型
- 20-39：偏空防御型
- <20：弱势回避型

## 多空评分11项
1. A50/沪深300/科创50期货多空单变化
2. 融资盘增减变化
3. 前一日主力资金整体流向
4. 外围市场（美股/汇率/大宗商品）
5. 板块资金流入前五
6. 板块资金流出前三
7. 龙虎榜资金结构
8. 涨停板梯队完整度
9. 市场最高标（龙头）状态
10. 涨停股板块分布（主线/毕业照）
11. 新政策/消息面催化

## 数据获取命令
- 指数行情：westock-data quote sh000001,sz399001,...
- K线：westock-data kline sh000001 --period day --limit 20
- 涨跌分布：westock-data changedist hs
- 板块排行：westock-data sector --rank interval_chg_rank_sw1
- 市场资讯：westock-data marketnews hs
- 龙虎榜：westock-data lhb
- 热门板块：westock-data hot board
- 宏观数据：westock-data macro core_indicatros_cur
- 投资日历：westock-data calendar YYYY-MM-DD
- 美股：westock-data quote usDJI
- 板块资金流/期货/汇率/主力资金：neodata (python scripts/query.py --query "...")
- neodata鉴权：首次运行需 connect_cloud_service → --save-token
