---
name: daily-review
description: 每日复盘系统 - 收盘后自动拉取市场数据，通过五维加权评分和11项多空逐项判断预判次日大盘风格，生成交互式HTML报告。触发词：每日复盘、盘后复盘、生成复盘报告、daily review。
agent_created: true
---

# 每日复盘系统 (Daily Review)

## 概述

每天A股收盘后自动执行复盘流程：拉取市场核心数据 → 五维加权评分(48分) + 多空11项评分(6:5) → 生成交互式HTML报告。

历史复盘脚本目录：`C:\Users\yulk48789\.workbuddy\skills\daily-review\scripts\generate_review.py`

## 工作流程

### 第一步：拉取数据（并行执行，约8个任务）

**优先使用已安装的 skill 提供的脚本，不要自己写新脚本。** 

| 数据项 | 命令 | 数据源 |
|--------|------|--------|
| 指数行情 | `node <westock>/scripts/index.js quote sh000001,sz399001,sz399006,sh000688,sh000300,sh000905,sh000852` | westock-data |
| 涨跌分布 | `node <westock>/scripts/index.js changedist hs` | westock-data |
| 板块排行 | `node <westock>/scripts/index.js sector --rank interval_chg_rank_sw1 --sort chg5Days` | westock-data |
| 热门板块 | `node <westock>/scripts/index.js hot board --limit 10` | westock-data |
| 龙虎榜 | `node <westock>/scripts/index.js lhb` | westock-data |
| 市场资讯 | `node <westock>/scripts/index.js marketnews hs` | westock-data |
| 宏观数据 | `node <westock>/scripts/index.js macro core_indicatros_cur` | westock-data |
| 美股指数 | `node <westock>/scripts/index.js quote usDJI` | westock-data |
| 板块/期货/汇率/主力资金 | `python <neodata>/scripts/query.py --query "查询内容"` | neodata-financial-search |

**westock-data 脚本路径**: 查找 `C:\Users\yulk48789\.workbuddy\plugins\marketplaces\cb_teams_marketplace\plugins\finance-data\skills\westock-data\scripts\index.js`
**neodata 脚本路径**: 查找 `C:\Users\yulk48789\.workbuddy\plugins\marketplaces\cb_teams_marketplace\plugins\finance-data\skills\neodata-financial-search\scripts\query.py`

**neodata 鉴权**: 当 `query.py` 返回 TOKEN_EXPIRED 或 TOKEN_MISSING 时：
1. 调用 `connect_cloud_service` → 提取 `tempToken`
2. `python query.py --save-token "<tempToken>"`
3. 重新执行查询

**neodata 查询列表**（3个查询）：
1. "A股沪深300期货和中证500期货多空持仓变化，融资融券余额变化，北向资金和主力资金净流入流出情况" --data-type api
2. "今天A股板块资金流入前五和流出前三，美股纳斯达克和标普500最新收盘，人民币兑美元汇率，黄金原油大宗商品价格" --data-type api

### 第二步：五维加权评分

评分模型详见 `references/scoring_model.md`。每个维度 0-100 分，权重各 20%。

| 维度 | 权重 | 评分依据 |
|------|------|----------|
| 趋势维度 | 20% | 主要指数K线形态、均线排列、MACD状态、近期涨跌幅 |
| 量能维度 | 20% | 成交额绝对值、量比、放量/缩量方向、换手率 |
| 情绪维度 | 20% | 涨跌家数比、涨跌停比、龙虎榜活跃度、连板高度 |
| 板块维度 | 20% | 板块轮动持续性、领涨板块强度、热点题材扩散度 |
| 外部维度 | 20% | 隔夜外盘涨跌、汇率、大宗商品、宏观政策 |

**评分区间**：≥80=强势进攻 | 60-79=偏多震荡 | 40-59=中性观望 | 20-39=偏空防御 | <20=弱势回避

### 第三步：11项多空逐项评分

详见 `references/scoring_model.md`。对每项判断多/空，多方占优则多方+1，空方占优则空方+1。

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

### 第四步：生成HTML报告

根据模板结构生成单文件交互式HTML（内嵌CSS/JS），包含：
1. 头部标题 + 日期 + 下一交易日
2. 综合评分圆环 + 风格判断 + 标签
3. 五维评分进度条
4. 11项多空评分表格 + 多空比汇总
5. Tab切换面板：主要指数 / 板块分析 / 龙虎榜 / 重要资讯
6. 交易计划：仓位 + 方向 + 节奏
7. 宏观经济背景速览
8. 底部评分模型说明

**配色规则**（中国股市惯例）：
- 上涨/多方 = 红色 (`#e63946`)
- 下跌/空方 = 绿色 (`#2d6a4f`)
- 中性 = 橙色 (`#f0a500`)

**报告文件命名**: `daily_review_YYYY-MM-DD.html`，存储在当前工作目录。

### 第五步：交付并记录

1. 调用 `preview_url` 预览HTML
2. 调用 `deliver_attachments` 交付文件
3. 更新 `.workbuddy/memory/YYYY-MM-DD.md` 记录工作日志
4. 更新 `.workbuddy/memory/MEMORY.md` 补充新发现/规则变更

## 执行时机

- 仅在A股交易日执行（周一至周五，排除法定节假日）
- 建议执行时间：每个交易日 16:00-16:30（收盘后1小时，数据已充分更新）
- 如果16:00执行但数据不全，可延迟到16:30重试
