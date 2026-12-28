<div align="center">

# nl2sql-mini

**约 500 行 Python：自然语言 → 读取 SQLite Schema → 调用 LLM 生成 SQL → 安全执行返回结果。**

最小可运行 · 仅允许 SELECT · 失败自动回喂重试 · 无账号 · 无外部服务依赖

[![Python](https://img.shields.io/badge/python-3.10%2B-2f5d50)](requirements.txt)
[![License](https://img.shields.io/badge/license-MIT-6b6c66)](LICENSE)

</div>

---

## 发布说明

`nl2sql-mini` 以源码形式公开发布，用于本地学习与实验，不提供托管服务、不采集用户数据，也不依赖任何特定厂商的闭源平台。

| 入口 | 地址 |
| --- | --- |
| 源码与安装说明 | https://github.com/Kreston8/nl2sql-mini |
| 依赖清单 | [requirements.txt](requirements.txt) |
| 示例数据初始化 | [init_db.py](init_db.py) |

> 仓库暂无真实运行截图；下方为数据流程示意。需要真实界面截图时，可在本地启动后补充。

![nl2sql-mini 流程示意](/projects/nl2sql-mini-flow.jpg)

## 快速开始

```bash
git clone https://github.com/Kreston8/nl2sql-mini.git
cd nl2sql-mini
pip install -r requirements.txt

export LLM_API_KEY="your-api-key"
export LLM_BASE_URL="https://api.deepseek.com/v1"   # 任意 OpenAI 兼容 endpoint
export LLM_MODEL="deepseek-chat"

python init_db.py
cd app && uvicorn main:app --reload --port 8000
```

验证：

```bash
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"question": "天津有多少个用户？"}'
```

## 工作原理

1. `app/schema.py` 提取 SQLite 建表语句和每张表前 3 行示例数据，拼成精简上下文，避免整库塞进 Prompt。
2. `app/sql_gen.py` 把 Schema 与用户问题交给 OpenAI 兼容的 LLM 接口生成 SQL。
3. `app/executor.py` 做安全检查，**只允许 SELECT**，然后执行查询。
4. 若执行报错，把错误信息回喂 LLM 自动重试一次，最后以 JSON 返回。

## 项目结构

```text
nl2sql-mini/
├── app/
│   ├── main.py       FastAPI 入口
│   ├── schema.py     SQLite 表结构与示例数据提取
│   ├── sql_gen.py    Prompt 拼接与 LLM 调用
│   └── executor.py   SELECT 白名单与执行
├── init_db.py        生成示例数据库
├── requirements.txt
└── README.md
```

## 边界与隐私

- 仅本地运行；你输入的自然语言、表结构与生成的 SQL 会发送给你自己配置的 LLM 接口，本项目不额外上传任何数据、不含埋点或统计。
- `executor.py` 仅放行只读 SELECT，避免写操作；请勿把生产库或含敏感信息的表直接接入未经验证的 LLM。
- 示例数据由 `init_db.py` 生成，不含真实个人信息。

## 商标与版权声明

- 本项目为独立的非商业开源实验，与 DB-GPT、DeepSeek、OpenAI、通义千问等任何项目或厂商无隶属、背书或赞助关系。
- 「NL2SQL」「SQLite」「FastAPI」「DeepSeek」等名称仅用于说明技术栈与兼容性，商标归各自权利人所有。
- 本仓库不包含任何第三方闭源代码、Logo 或付费素材；若后续补充真实界面截图，将只使用本地脱敏演示数据。

## 许可

MIT，见 [LICENSE](LICENSE)。
