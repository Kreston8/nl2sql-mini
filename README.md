<div align="center">

# nl2sql-mini

**约 430 行 Python：一句中文问题 → 读取 SQLite 表结构 → 调 LLM 生成一条 SELECT → 校验只读并执行 → 报错回喂重试一次。**

最小可运行 · 只放行 SELECT / WITH · Gradio 单页界面 · 无账号 · 无埋点

[![Release](https://img.shields.io/badge/release-v1.0.0-2f5d50)](https://github.com/Kreston8/nl2sql-mini/releases/latest)
[![Python](https://img.shields.io/badge/python-3.10%2B-2f5d50)](requirements.txt)
[![License](https://img.shields.io/badge/license-MIT-6b6c66)](LICENSE)

**官网** [nl2sql-mini.kreston8.xyz](https://nl2sql-mini.kreston8.xyz/zh/) · **English site** [nl2sql-mini.kreston8.xyz](https://nl2sql-mini.kreston8.xyz/) · **最新版本** [Releases](https://github.com/Kreston8/nl2sql-mini/releases/latest)

![nl2sql-mini 官网预览](docs/assets/og.jpg)

</div>

---

## 上线发布

nl2sql-mini 已公开发布，当前版本 **v1.0.0**。以源码形式发布，用于本地学习与实验：不提供托管服务、不采集用户数据，也不依赖任何特定厂商的闭源平台。

| 入口 | 地址 |
| --- | --- |
| 官网（中文 / English） | https://nl2sql-mini.kreston8.xyz/zh/ · https://nl2sql-mini.kreston8.xyz/ |
| 最新版本 | https://github.com/Kreston8/nl2sql-mini/releases/latest |
| 源码 | https://github.com/Kreston8/nl2sql-mini |
| 依赖清单 | [requirements.txt](requirements.txt) |
| 示例数据初始化 | [init_db.py](init_db.py) |

## 真实界面

`python web.py` 起在 `http://localhost:7860` 的 Gradio 页面实拍：点了一条示例问题填进输入框。截图的机器没有配置 API Key，所以没有发起查询——SQL 面板和结果表还是空的，只有按下「生成 SQL 并执行」或回车才会去调模型。

![nl2sql-mini 界面](docs/assets/shot-ui.jpg)

## 它能做什么

- **一句问题 → 一条 SQLite SELECT**：`app/schema.py` 抽表结构，`app/sql_gen.py` 拼 Prompt 调任意 OpenAI 兼容接口，`app/executor.py` 校验并只读执行。
- **只放行只读**：语句必须以 `SELECT` 或 `WITH` 开头；整句里出现 insert / update / delete / drop / alter / create / replace / attach / detach / pragma / vacuum 一律拒绝；连接带 `PRAGMA query_only = ON`；结果超过 1000 行只返回前 1000 行。
- **报错回喂重试一次**：SQLite 拒绝或执行失败时，报错原文作为 `error_hint` 再问一次模型；第二次仍失败就如实显示 `⚠️ ...`。
- **模型不稳定也能扛**：429 等 2 秒重试，空输出或不是 SELECT 开头等 1 秒重试，一共最多 5 次；`clean_sql()` 去掉 markdown 围栏、只取第一条语句。
- **启动先自检模型**：`web.py` 启动时发一句只占 5 个 token 的 "hi"，在终端打印 `模型 <name> ✅ 可用` 或 ❌。
- **Gradio 单页**：问题输入框（回车也会提交）、7 条示例问题（点一下快速填充）、🤖 生成的 SQL、📊 查询结果、执行状态。

## 快速开始

Python 3.10+ 和任意一个 OpenAI 兼容接口。所有命令都在仓库根目录执行：`./data/demo.db` 与 `import app` 都按当前目录解析。

```bash
git clone https://github.com/Kreston8/nl2sql-mini.git
cd nl2sql-mini
pip install -r requirements.txt

# bash / zsh
export LLM_API_KEY="sk-..."                         # 必填
export LLM_BASE_URL="https://api.deepseek.com/v1"   # 任意 OpenAI 兼容 endpoint
export LLM_MODEL="deepseek-chat"

python init_db.py
python web.py                                       # 浏览器打开 http://localhost:7860
```

PowerShell 把三行换成 `$env:LLM_API_KEY="sk-..."` 这样的写法即可。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `LLM_API_KEY` | 无（代码里的占位值 `your-zhipu-api-key`） | 必填；不填则启动自检 ❌，之后每次提问都在鉴权处失败 |
| `LLM_BASE_URL` | `https://open.bigmodel.cn/api/paas/v4` | 任意 OpenAI 兼容接口，例如 `https://api.deepseek.com/v1` |
| `LLM_MODEL` | `glm-4-flash` | 该接口上的模型名 |

`OpenAI(...)` 客户端在 `app/sql_gen.py` 被 import 时就创建，所以变量要在启动 `web.py` 之前设好。

`python init_db.py` 写出 `data/demo.db`：100 个客户、20 种商品、1000 条订单。姓名、城市、日期、金额都是随机生成，每跑一次都会重写这个文件。

## 一条问题走完全程

1. `app/schema.py` · `extract_schema(db_path)`：从 `sqlite_master` 取表名，再对每张表跑 `PRAGMA table_info` 取列，一张表一行。**不读任何数据行。**

   ```text
   - customers(customer_id INTEGER, name TEXT, gender TEXT, age INTEGER, city TEXT, register_date TEXT)
   - products(product_id INTEGER, product_name TEXT, category TEXT, price REAL)
   - orders(order_id INTEGER, customer_id INTEGER, product_id INTEGER, quantity INTEGER, total_amount REAL, order_date TEXT, status TEXT)
   ```

2. `app/sql_gen.py` · `generate_sql(question, schema, db_path, error_hint=None)`：把上表和问题填进 `PROMPT_TEMPLATE` 调模型。模板里固定写了表关系（`customers.customer_id = orders.customer_id`、`products.product_id = orders.product_id`）和两条业务规则——销售额只算 `status='已完成'` 的订单、查询明细加 `LIMIT 1000`。`temperature=0.1`、`max_tokens=500`。

3. `app/executor.py` · `validate_sql()` → `execute_sql()`：只读校验后以 `PRAGMA query_only = ON` 执行 `pandas.read_sql_query`，返回 `list[dict]`，最多 1000 行；失败时返回 SQLite 报错原文。

4. `web.py` · `do_query()`：执行失败就把报错当作 `error_hint` 重新生成并再试一次；页面同时给出生成的 SQL、结果 DataFrame 和状态（`✅ 查询成功，共 N 行` / `⚠️ ...` / `SQL 生成失败: ...`）。

## 项目结构

```text
nl2sql-mini/
├── app/
│   ├── schema.py      21 行  表名 + 列名 + 类型，不读数据
│   ├── sql_gen.py     95 行  Prompt 模板、clean_sql()、重试与 429 退避
│   └── executor.py    60 行  SELECT/WITH 校验、关键词拦截、只读连接执行
├── web.py            144 行  Gradio 单页界面与错误回喂
├── init_db.py        111 行  生成 data/demo.db
├── requirements.txt          gradio / openai / pydantic / fastapi / uvicorn
├── docs/                     官网（GitHub Pages：docs/index.html + docs/zh/index.html）
└── LICENSE                   MIT
```

## 边界与隐私

- **只在本机运行。** 离开这台机器的只有三样东西：你的问题、表结构字符串（表名、列名、类型，不含数据行），以及重试时带上的那条 SQLite 报错——都发给你自己配置的 LLM 接口。
- **只读防护是关键词扫描 + 只读连接，不是沙箱。** 它拦得住明显的写操作，别把生产库或敏感表直接接到未经验证的 LLM 上。
- **业务规则写死在 Prompt 里**（`status='已完成'`、`LIMIT 1000`）；换一个库就要自己改 `PROMPT_TEMPLATE`。
- **只支持 SQLite**：`init_db.py`、`PRAGMA query_only` 与表名查询都按 SQLite 写的。
- **没有 HTTP API。** 唯一入口是 `web.py`（Gradio，7860 端口）；仓库里没有 FastAPI 服务，也没有 `/api/query` 端点。`requirements.txt` 里的 `fastapi` / `uvicorn` 当前没有代码引用，`executor.py` 用到的 `pandas` 由 gradio 带入安装。
- **单轮对话**：没有历史、没有导出、没有登录、没有行级权限。页面监听 `0.0.0.0:7860`，同一局域网的其他设备也能打开——别在你不信任的网络里跑着不管。
- **页面由 Gradio 提供**：Gradio 自己的版本检查与使用统计由其默认行为决定，可用环境变量 `GRADIO_ANALYTICS_ENABLED=False` 关掉；项目本身没有账号、埋点或遥测。
- **提示文案的小遗留**：`web.py` 启动失败的提示里还写着 `~/.llm_key`，实际读取的是上面的三个环境变量（`.llm_key` 只保留在 `.gitignore` 里）。
- **最多试 5 次**仍拿不到可用 SQL 时，直接把报错文本返回，不猜。
- **示例数据**由 `init_db.py` 随机生成，姓名与城市名均为虚构，不含真实个人信息。

## 商标与版权声明

- 本项目为独立的非商业开源实验，与 DB-GPT、DeepSeek、OpenAI、智谱、通义千问等任何项目或厂商无隶属、背书或赞助关系。
- 「NL2SQL」「SQLite」「FastAPI」「Gradio」「DeepSeek」「智谱」等名称仅用于说明技术栈与兼容性，商标归各自权利人所有。
- 本仓库不包含任何第三方闭源代码、Logo 或付费素材；`docs/assets/icon.svg` 是为本项目绘制的图标（数据库圆柱 + `>` 光标），界面截图来自本地运行，只使用随机示例数据。

## 许可

MIT，见 [LICENSE](LICENSE)。
