# Horizon 仓库导览

## 1. 这个项目是做什么的

Horizon 是一个 **AI 驱动的信息聚合与日报生成系统**。它会从 RSS、Hacker News、Reddit、Telegram、X/Twitter、GitHub、Google News、GDELT、OpenBB 等来源抓取内容，经过 AI 分析、打分、去重、补充背景，再生成可发布的中英双语日报。

从实现上看，Horizon 同时提供两种使用方式：

- **CLI 模式**：本地或容器里直接运行完整流水线（抓取 → 分析 → 过滤 → 增强 → 汇总 → 分发）。
- **MCP 模式**：通过内置 MCP Server 暴露分阶段工具，供外部 AI 助手按步骤调用。

---

## 2. 目录结构逐项说明

> 说明粒度：先覆盖仓库根目录主要项，再展开 `src/` 核心模块。

## 2.1 根目录

| 路径 | 说明 |
|---|---|
| `src/` | 核心 Python 源码，包含抓取、AI 处理、编排、分发、MCP 等主要逻辑。 |
| `tests/` | pytest 测试集，覆盖抓取器、AI 客户端、去重/筛选、MCP、Webhook、微信、邮件等模块。 |
| `profiles/` | Profile 定义目录（每个子目录一套“读法”），包括匹配规则、分析提示词、增强区块配置。 |
| `data/` | 运行配置与样例数据目录（如 `config.example.json`、`presets.json`）。默认运行态产物也写在此目录下。 |
| `docs/` | 项目文档与静态站点素材（配置指南、抓取器说明、评分机制等）。 |
| `skills/` | Agent Skill 相关内容（用于 AI 助手集成与自动化配置）。 |
| `scripts/` | 辅助脚本（如日常运行/检查脚本）。 |
| `.github/` | GitHub 配置（Issue/PR 模板、工作流；`daily-summary.yml.disabled` 为可启用模板）。 |
| `README.md` / `README_zh.md` / `README_ja.md` | 多语言总览文档与快速开始入口。 |
| `pyproject.toml` | Python 项目配置、依赖、可执行脚本入口（`horizon`、`horizon-mcp`、`horizon-wizard` 等）。 |
| `uv.lock` | 锁定依赖版本（uv 生态）。 |
| `Dockerfile` / `docker-compose.yml` | 容器化构建与运行配置。 |
| `.env.example` | 环境变量模板。 |
| `CONTRIBUTING.md` / `CODE_OF_CONDUCT.md` / `SECURITY.md` / `LICENSE` | 贡献、行为规范、安全与许可证文档。 |

## 2.2 `src/` 逐项说明

| 路径 | 作用 |
|---|---|
| `src/main.py` | CLI 入口：解析参数、加载配置、初始化编排器并执行主流程。 |
| `src/orchestrator.py` | 流程编排核心：串联抓取、跨源去重、AI 分析、筛选/配额、增强、总结、保存与通知。 |
| `src/models.py` | 统一数据模型与配置模型（Pydantic），定义内容项、源配置、AI 配置、Digest 配置等。 |
| `src/scrapers/` | 各信息源抓取器实现（RSS/Reddit/HN/GitHub/Telegram/Twitter/OpenBB/GDELT/Google News 等）。 |
| `src/ai/` | AI 处理模块：模型客户端、分析器、分类器、增强器、摘要器、提示词相关逻辑。 |
| `src/processing/` | 内容处理与规则层：Profile 注册/校验、内容分块、工具注册、筛选辅助逻辑。 |
| `src/extractors/` | RSS 全文提取器（trafilatura、firecrawl、outcrawl、specstream）及注册逻辑。 |
| `src/services/` | 输出分发：邮件、Webhook、微信推送及对应 CLI。 |
| `src/storage/` | 配置与状态持久化（加载配置、保存日报、订阅者管理、路径安全等）。 |
| `src/setup/` | 初始化向导与配置辅助（如 `horizon-wizard`、ChatGPT 相关配置流程）。 |
| `src/mcp/` | MCP Server 与服务层：把 Horizon 流水线暴露为分阶段工具与只读资源。 |
| 其他文件（`_cli.py`、`logging_config.py` 等） | 参数、日志、控制台输出、时间窗口等公共支撑模块。 |

---

## 3. 怎么安装和运行

## 3.1 环境要求

- Python **3.11+**
- 推荐使用 `uv`（也支持 `pip`）
- 若用 Docker，则需要 Docker / Docker Compose

## 3.2 本地安装（推荐）

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon

# 基础依赖
uv sync

# 若需要测试/开发依赖
uv sync --extra dev
```

也可使用 pip：

```bash
pip install -e .
```

## 3.3 配置

推荐使用交互式向导：

```bash
uv run horizon-wizard
```

手动配置方式：

```bash
cp .env.example .env
cp data/config.example.json data/config.json
```

然后在 `.env` 中填入所需密钥，在 `data/config.json` 配置信息源、Profile、筛选阈值与投递方式。

## 3.4 运行主流程

```bash
uv run horizon [OPTIONS]
```

常见参数：

- `--hours N`：抓取最近 N 小时内容
- `-d, --data-dir PATH`：指定数据目录
- `-c, --config PATH`：指定配置文件
- `-l, --log-level LEVEL`：日志级别

## 3.5 Docker 运行

```bash
docker compose run --rm horizon [OPTIONS]
```

## 3.6 MCP 模式（可选）

```bash
uv run horizon-mcp
```

启动后可通过 MCP 客户端调用 `hz_fetch_items`、`hz_score_items`、`hz_filter_items`、`hz_enrich_items`、`hz_generate_summary` 等分阶段工具。

---

## 4. 主要模块之间的关系

## 4.1 主流程调用链（CLI）

`src/main.py` 负责启动与参数处理，然后把工作交给 `HorizonOrchestrator`：

1. `storage.load_config()` 读取并校验配置（`src/storage/manager.py` + `src/models.py`）。
2. `orchestrator.fetch_all_sources()` 调用 `src/scrapers/*` 抓取多源内容。
3. `merge_cross_source_duplicates()` 做跨源 URL 去重。
4. `analyze_items()` 调用 `src/ai/analyzer.py` 对内容打分/分类。
5. `select_digest_items()` 进行阈值筛选、主题去重、配额平衡（`src/processing/*` 参与）。
6. `enrich_items()` 调用 `src/ai/enricher.py` 生成背景与补充区块。
7. `DailySummarizer.generate_summary()` 生成日报 Markdown。
8. `StorageManager.save_daily_summary()` 写入 `data/summaries/`，并复制到 `docs/_posts/` 供 Pages 发布。
9. 按配置触发 `EmailManager`、`WebhookNotifier`、`WeChatNotifier` 分发结果。

## 4.2 Profile 在系统中的角色

`profiles/` 是 Horizon 的核心“策略层”：

- 决定不同内容类型（如 tech-news / tech-blog / finance-news）的匹配与分析方式；
- 定义 enrichment 的区块结构与可用工具；
- 与 `processing.profile_settings`（阈值、topic 去重等）共同决定最终入选日报的内容。

这使得“改阅读策略”主要通过 Profile 与配置完成，而不是频繁改 Python 代码。

## 4.3 MCP 与主流程的关系

`src/mcp/service.py` 并不重写业务逻辑，而是复用 `HorizonOrchestrator` 与现有模块，把流水线拆成可重入的阶段：

- `fetch` → `score` → `filter` → `enrich` → `summary`

每一步产物写入 `data/mcp-runs/<run_id>/`，方便 AI 助手按阶段继续执行与回溯。

---

## 5. 一句话理解这个仓库

Horizon 是一个把“多源信息抓取 + AI 分析筛选 + 多渠道投递”整合成可配置流水线的项目，既可作为日常 CLI 工具运行，也可作为 MCP 能力供智能体编排调用。
