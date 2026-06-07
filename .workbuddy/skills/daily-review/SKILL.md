---
name: daily-review
description: 每日复盘系统 - 收盘后自动拉取市场数据，通过五维加权评分和11项多空逐项判断预判次日大盘风格，生成交互式HTML报告。触发词：每日复盘、盘后复盘、生成复盘报告、daily review。
agent_created: true
---

# 每日复盘系统 (Daily Review)

## 概述

每天A股收盘后自动执行复盘流程：拉取市场核心数据 → 五维加权评分(48分) + 多空11项评分(6:5) → 生成交互式HTML报告。

## 工作流程

### 第一步：拉取数据（并行执行，约8个任务）

**优先使用已安装的 skill 提供的脚本，不要自己写新脚本。** 

| 数据项 | 命令 | 数据源 |
|--------|------|--------|
| 指数行情 | `node <westock>/scripts/index.js quote sh000001,sz399001,sz399006,sh000688,sh000300,sh000905,sh000852` | westock-data |
| 涨跌分布 | `node <westock>/scripts/index.js changedist hs` | westock-data |
| 板块排行 | `node <westock>/scripts/index.js sector --rank interval_chg_rank_sw1 --sort chg5Days` | westock-data |
| 热门板块 | `node <westock>/scripts/index.js hot board --limit 10` | westock-data |
| 龙虎榜（全量） | `node <westock>/scripts/index.js lhb` | westock-data |
| 龙虎榜（机构榜） | `node <westock>/scripts/index.js lhb --tab jg` | westock-data |
| 龙虎榜（游资榜） | `node <westock>/scripts/index.js lhb --tab yzb` | westock-data |
| 龙虎榜（活跃席位） | `node <westock>/scripts/index.js lhb --tab yyb` | westock-data |
| 龙虎榜（高胜率买入） | `node <westock>/scripts/index.js lhb --tab gslmr` | westock-data |
| 市场资讯 | `node <westock>/scripts/index.js marketnews hs` | westock-data |
| 宏观数据 | `node <westock>/scripts/index.js macro core_indicatros_cur` | westock-data |
| 美股指数 | `node <westock>/scripts/index.js quote usDJI` | westock-data |
| 板块/期货/汇率/主力资金 | `python <neodata>/scripts/query.py --query "查询内容"` | neodata-financial-search |

**热门概念成份股**（龙虎榜个股归类用）：从热点板块结果中取前5个热门概念板块的 `symbol`（如 `pt02GN2238`），分别查询其成份股，用于后续将龙虎榜个股按板块/概念做分类展示。

```bash
node <westock>/scripts/index.js sector <板块代码> --list <清单代码> --limit <数量>
# 或直接查板块成份股（返回全部符合条件的个股）：
node <westock>/scripts/index.js sector <板块代码>
```

**建议查询的热点概念**（取热门板块结果中前5个概念板块的 symbol）：
- `pt02GN2238` 人形机器人
- `pt02GN2306` 商业航天
- `pt02GN2305` 玻璃基板封装
- `pt02GN2211` 共封装光模块(CPO)
- `pt02003640` 机器人概念

查询方式：对每个 symbol 执行 `sector <symbol>`，解析返回的成份股列表。

**查找 westock-data 脚本路径**:
```bash
find ~/.workbuddy -path "*/westockdata/scripts/index.js" 2>/dev/null
# 或 Windows:
dir /s C:\Users\kevin\.workbuddy\westockdata\scripts\index.js
```

**查找 neodata 脚本路径**:
```bash
find ~/.workbuddy -path "*/neodata-financial-search/scripts/query.py" 2>/dev/null
# 或 Windows:
dir /s C:\Users\kevin\.workbuddy\neodata-financial-search\scripts\query.py
```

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

### 第三步.5（新增）：龙虎榜个股按板块/概念归类

**目的**：将机构榜中的个股和游资买卖的个股，匹配到对应的热门概念板块，实现按概念维度展示龙虎榜数据，让复盘时能一眼看出资金在哪些概念方向上集中。

**处理流程**：

1. **提取所有龙虎榜个股**：从机构榜（`jg`）取所有个股代码（如 `sz300319`），从游资榜（`yzb`）取买入/卖出股票列表中的代码。

2. **加载热门概念成份股池**：对热门板块结果中的前5个概念板块，分别执行 `sector <symbol>`，建立 **概念名 → 股票代码列表** 的映射表（如 `人形机器人 → [sz300319, sz002896, sh688017, ...]`）。

3. **交叉匹配**：遍历每个龙虎榜个股的代码，在概念映射表中查找它属于哪些概念。一个股票可能属于多个概念（如 `sz300319 麦捷科技` 同时属于人形机器人和机器人概念）。

4. **按概念分组输出**：
   - **概念 A**：机构净买入股票列表（按净买入额排序）+ 游资动向
   - **概念 B**：机构净买入股票列表 + 游资动向
   - **无法归类**：归入"其他"分类
   
5. **关键观察**：识别出哪些概念有机构/游资共振（机构净买入 + 游资也买入），哪些概念存在分歧（机构买、游资卖）。

### 第四步：生成HTML报告

根据模板结构生成单文件交互式HTML（内嵌CSS/JS），包含：
1. 头部标题 + 日期 + 下一交易日
2. 综合评分圆环 + 风格判断 + 标签
3. 五维评分进度条
4. 11项多空评分表格 + 多空比汇总
5. Tab切换面板：主要指数 / 板块分析 / 龙虎榜 / 龙虎榜概念分类 / 重要资讯
6. **龙虎榜概念分类面板**（新增）：按概念分组展示机构净买入和游资动向，含概念小计数据
7. 交易计划：仓位 + 方向 + 节奏
8. 宏观经济背景速览
9. 底部评分模型说明

**龙虎榜概念分类面板结构**：

```
┌─────────────────────────────────────────┐
│  龙虎榜－概念分类                       │
│                                         │
│  ▶ 人形机器人（3只机构净买，合计+6.7亿） │
│     ┌─────────────────────┐              │
│     │ 麦捷科技 +5.54亿 机构3席          │
│     │ 中大力德 +4170万 机构2席           │
│     │ 奋达科技 +3999万 机构4席           │
│     └─────────────────────┘              │
│     游资：炒股养家买入绿的谐波/奋达科技  │
│                                         │
│  ▶ 电力（2只机构净买，合计+3120万）      │
│     ┌─────────────────────┐              │
│     │ 京能电力 +5331万                  │
│     │ 粤电力A +2984万                    │
│     └─────────────────────┘              │
│     游资：无                            │
│                                         │
│  ▶ 其他（...）                          │
│     ┌─────────────────────┐              │
│     │ 顺络电子 +4.02亿                  │
│     │ 嘉美包装 +1.71亿                   │
│     └─────────────────────┘              │
└─────────────────────────────────────────┘
```

**配色规则**（中国股市惯例）：
- 上涨/多方 = 红色 (`#e63946`)
- 下跌/空方 = 绿色 (`#2d6a4f`)
- 中性 = 橙色 (`#f0a500`)

**报告文件命名**: `daily_review_YYYY-MM-DD.html`，存储在当前工作目录（此项目目录）。

### 第五步：交付并记录

1. 调用 `preview_url` 预览HTML
2. 调用 `deliver_attachments` 交付文件
3. 更新 `.workbuddy/memory/YYYY-MM-DD.md` 记录工作日志
4. 更新 `.workbuddy/memory/MEMORY.md` 补充新发现/规则变更
5. **推送到 GitHub**（自动备份复盘报告）：
   ```bash
   cd <项目目录>
   git add -A
   git commit -m "feat: daily review YYYY-MM-DD"
   git push origin main
   ```
   如果 `git push` 遇到 SSH 鉴权失败，检查 GitHub SSH key 是否配置：`ssh -T git@github.com`

## 执行时机

- 仅在A股交易日执行（周一至周五，排除法定节假日）
- 建议执行时间：每个交易日 16:00-16:30（收盘后1小时，数据已充分更新）
- 如果16:00执行但数据不全，可延迟到16:30重试
