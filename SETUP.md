# 每日复盘系统 - 同步指南

## 在新电脑上配置

### 1. Clone 项目
```bash
git clone <仓库地址> daily-review-project
```

### 2. 安装依赖 Skill

新电脑需要安装两个金融数据 skill：

```
在 WorkBuddy 中输入：
"安装 westock-data skill"
"安装 neodata-financial-search skill"
```

### 3. 创建自动化任务

在 WorkBuddy 中输入以下内容即可重建自动化：

```
帮我创建一个自动化任务：
- 名称：每日复盘系统
- 调度：每个交易日（周一至周五）
- 从明天开始生效
- 执行内容：加载 daily-review 技能，按 SKILL.md 流程拉取数据、评分、生成HTML报告
```

### 4. 首次鉴权

首次运行时 neodata 需要鉴权，AI 会自动处理（调用 connect_cloud_service 获取凭证）。

## 项目结构

```
daily-review-project/
├── .workbuddy/
│   ├── skills/
│   │   └── daily-review/       # 复盘技能（项目级，跨电脑同步）
│   │       ├── SKILL.md
│   │       └── references/
│   │           └── scoring_model.md
│   └── memory/
│       ├── MEMORY.md            # 项目规则
│       └── YYYY-MM-DD.md        # 每日工作日志
├── daily_review_YYYY-MM-DD.html # 生成的复盘报告
└── .gitignore
```

## 自动化配置（参考）

```
ID：automation-1780750304553
RRULE：FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR
状态：ACTIVE
生效日期：2026-06-08
```
