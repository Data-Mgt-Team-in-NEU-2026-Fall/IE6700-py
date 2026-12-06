# AGENTS.md

本仓库是 IE6700 课程项目的 Python 应用(`ie6700` CLI,MySQL 8.x)。它运行课程的 SQL 文件,并包含六个分析模块(P1 至 P6)。面向人的说明见 `README.md`,这里只写 agent 需要知道的部分。

## 目录

- `src/ie6700/`:CLI 与数据库代码。入口是 `cli.py`(`ie6700` 与 `python -m ie6700`)。`course.py` 是课程规则(库名、加载顺序、删除规则的判定),`runner.py` 逐条执行脚本,`sqlscript.py` 切分 mysql 客户端风格的 SQL;`analytics/` 包含 `p1_search_and_price.py` 到 `p6_trust_and_safety.py` 和 `common.py`。
- `mysql/`:课程 SQL。`marketplace.sql`(结构)、`queries.sql`、`delete_rules.sql`、`seed/`(三份种子数据)、`docker-compose.yaml`、`reset.sh`、`db.sh`、`import_local.sh`。`archive/` 是原始文件,已归档,不再修改。`finals/` 是提交的 PDF。
- `tests/`:单元测试在顶层;`tests/integration/` 需要 `DATABASE_URL` 且数据库已加载;`tests/expected/*.json` 是期望的行数和检查名。
- `docs/problems/`:六个问题的设计说明与状态表。`docs/RelationalModel.md` 是关系模型。
- `Prompts/`:生成本应用结构时用过的提示词和 OpenSpec 记录。只是记录,应用不使用它。
- `.github/workflows/`:`ci.yml`(Linux、Windows、macOS;Python 3.10 与 3.13 的单元测试)和 `sql-validation.yml`(MySQL 8.4 服务容器;加载、运行查询、运行删除规则测试、运行集成测试)。

## 命令

```bash
python -m pip install -e ".[test]"                 # 在 .venv 中安装
ie6700 --help
python -m pytest tests                             # 单元测试(不需要数据库)
python -m pytest tests/integration -v              # 需要 DATABASE_URL 且数据库已加载
ie6700 load                                        # 只能在空的服务器上运行
ie6700 queries | test | status                     # 支持 --format table|csv|json
./mysql/reset.sh [--load]                          # 重建本地 MySQL 8.4 沙箱
python -m ie6700.analytics.p1_search_and_price     # 其他模块同理,见 README 的 Analytics 一节
```

## 约定与陷阱

- **`mysql/` 下的 SQL 文件只读**,不要修改 `marketplace.sql`、`queries.sql`、`delete_rules.sql`、`seed/` 或 `archive/`。CLI 也不会修改它们。
- 种子数据改动时,要在同一次提交中更新 `tests/expected/*.json`(README 中有相同说明)。
- `ie6700 load` 只能在空库上运行。已加载过的数据库要先用 `./mysql/reset.sh` 或在自己的服务器上 `DROP DATABASE seattle_marketplace` 重建。
- 只支持 `mysql://` 连接串。根目录的 `.env` 含本机连接串,不要打印其中的密码。
- 服务器必须是 MySQL 8.x。MariaDB 与 5.x 会被拒绝。
- 分析模块只执行参数化的 SELECT,不会写数据库。不要添加会写库的分析代码。
- 课程提交稿和 `mysql/finals/` 的 PDF 是交付物,不要改动。

## 提交与推送

- 工作流形态是 `local-hub-source-2way`(见 mono 根目录 `.hagicode/monospecs.yaml`)。默认分支是 `main`。
- 提交前先 `git pull --rebase origin main`,再 `git push origin main`。GitHub 上的 `main` 也会有机器人提交;`.gitea/workflows/sync-main-2way.yml` 负责双向同步。
- 不要 force push,不要直接推送到 `github` 远端。
- 提交和推送只在用户要求时进行。提交信息遵循 Conventional Commits 加范围,例如 `feat(analytics): ...`、`docs(problems): ...`、`ci: ...`。
