# Data Engineering — 热点挖掘与主题发现引擎

## 一句话概括

从 9+ 个平台（微博、知乎、百度、头条、B站、公众号、Google News、Reddit、YouTube、NewsAPI）自动采集热点数据 → 去重归类 → 输出结构化 JSON + Markdown 日报。

## 快速开始

```bash
# 1. 安装 Python 3.11+ 依赖
pip install -r requirements.txt

# 2. (可选) 注册 API Key 并填入 .env
#    YouTube:  https://console.cloud.google.com/apis/credentials
#    NewsAPI:  https://newsapi.org/register

# 3. 跑引擎
python -m app.engine          # 全量模式（所有数据源）
python -m app.engine --quick  # 快速模式（仅 RSS 源，不需要 Key）

# 4. 查看结果
#    输出在 data/YYYY-MM-DD/ 目录下
```

## 项目结构

```
Data_Engineering/
├── app/
│   ├── engine.py              # 核心调度引擎
│   ├── models.py              # SQLite 数据模型
│   ├── database.py            # 数据库会话管理
│   ├── fetchers/
│   │   ├── base.py            # BaseFetcher + RawTopic
│   │   ├── google_news.py     # Google News RSS (10领域)
│   │   ├── rsshub.py          # RSSHub 适配器 (微博/知乎/百度/头条/B站/公众号)
│   │   ├── reddit.py          # Reddit JSON API
│   │   ├── youtube.py         # YouTube Data API (需 Key)
│   │   └── newsapi.py         # NewsAPI 聚合新闻 (需 Key)
│   ├── pipeline/
│   │   ├── dedup.py           # 跨平台去重
│   │   ├── classify.py        # 领域分类 (10领域 + 泛财经)
│   │   └── rank.py            # 热度排序
│   └── output/
│       ├── to_json.py         # JSON 格式化导出
│       └── to_report.py       # Markdown 每日热点报告
├── data/
│   └── YYYY-MM-DD/            # 每日数据输出
│       ├── raw/               # 各平台原始数据
│       ├── deduped.json       # 去重后全集
│       ├── classified.json    # 分类后全集
│       └── report.md          # 人类可读日报
├── .env                       # API Keys (不入 Git)
├── .gitignore
└── requirements.txt
```

## 数据源一览

| 平台 | 接入方式 | 需要 Key | 内容类型 |
|------|----------|----------|----------|
| 微博热搜 | RSSHub | 否 | 实时热搜榜 |
| 知乎热榜 | RSSHub | 否 | 热榜问题 |
| 百度热搜 | RSSHub | 否 | 搜索趋势 |
| 今日头条 | RSSHub | 否 | 头条热榜 |
| B站热门 | RSSHub | 否 | 视频排行 |
| 微信公众号 | RSSHub | 否 | 热文推荐 |
| Google News | RSS XML | 否 | 10领域财经新闻 |
| Reddit | JSON API | 否 | 5个子版块 |
| YouTube | Data API v3 | 是 | 8个关键词搜索 |
| NewsAPI | REST API | 是 | 8个关键词搜索 |

## 单独测试某个 Fetcher

```bash
python -m app.fetchers.google_news
python -m app.fetchers.rsshub weibo
python -m app.fetchers.rsshub zhihu
python -m app.fetchers.reddit
```

## 10 个领域分类

保险保障 · 养老规划 · 子女教育 · 房产置业 · 税务法务 · 财富传承 · 基金投资 · 寿险规划 · 财富管理 · 医疗健康 · 泛财经(兜底)
