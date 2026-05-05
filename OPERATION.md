# AI Factory OS — 操作手册

本文说明如何在本机运行系统、环境变量含义，以及**若要改业务/演示效果时应改哪些接口与代码**。

---

## 一、环境要求

| 组件 | 版本建议 |
|------|----------|
| Python | **3.8+**（项目按 3.8 语法兼容；推荐固定使用 `py -3.8` 或 `python3.8`） |
| Node.js | 18+（用于前端 Vite） |

---

## 二、运行方法

### 1. 安装后端依赖

在 **`ai_factory` 目录**（与 `backend`、`frontend` 同级）执行：

```bash
py -3.8 -m pip install -r backend/requirements.txt
```

### 2. 启动后端 API

**必须**设置 `PYTHONPATH` 为当前目录（`.`），否则 `import backend` 会失败。

**Windows PowerShell：**

```powershell
cd ai_factory
$env:PYTHONPATH="."
# 可选：大模型可解释输出
# $env:DEEPSEEK_API_KEY="sk-64e47565367d4e73a40fdeeda6bdc149"
py -3.8 -m uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

**Linux / macOS：**

```bash
cd ai_factory
export PYTHONPATH=.
python3.8 -m uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

- 服务地址：`http://127.0.0.1:8000`
- 交互文档（Swagger）：`http://127.0.0.1:8000/docs`
- 健康检查：`GET http://127.0.0.1:8000/health`

### 3. 安装并启动前端

```bash
cd ai_factory/frontend
npm install
npm run dev
```

- 浏览器访问：`http://localhost:5173`
- 开发时请求：`/api/*` 由 Vite **代理**到 `http://127.0.0.1:8000/*`（见 `frontend/vite.config.js`）

### 4. 生产环境前端（可选）

```bash
cd ai_factory/frontend
npm run build
npm run preview
```

若前后端不同域部署，需设置环境变量 **`VITE_API_BASE`** 为后端根地址（例如 `https://api.example.com`），并改 `frontend/src/api/client.js` 中 `base` 逻辑（见下文「前端要改哪里」）。

---

## 三、环境变量说明

**DeepSeek 推荐配置方式**：将 `ai_factory/.env.example` 复制为 `ai_factory/.env`，填写 `DEEPSEEK_API_KEY`。启动时 `backend/config.py` 会自动加载该文件（依赖 `python-dotenv`）。

| 变量 | 作用 | 不设置时 |
|------|------|----------|
| `PYTHONPATH` | 需包含 `ai_factory` 根目录，Python 才能找到 `backend` 包 | 后端无法启动 |
| `DEEPSEEK_API_KEY` | DeepSeek 对话，用于各 Agent 的「explanation」 | 使用本地占位解释，算法数值仍正常 |
| `DEEPSEEK_BASE_URL` | API 地址，默认 `https://api.deepseek.com` | 同上 |
| `DEEPSEEK_MODEL` | 模型名，默认 `deepseek-chat`（可改为 `deepseek-reasoner`） | 同上 |
| `CORS_ORIGINS` | 允许跨域的前端源，逗号分隔 | 默认含 `http://localhost:5173` |
| `LOG_LEVEL` | 日志级别，如 `INFO` / `DEBUG` | `INFO` |

---

## 四、HTTP API 一览（一般不需要改路由名）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/health` | 健康检查 |
| GET/POST | `/plan` | 主生产计划 MPS |
| GET/POST | `/mrp` | 物料需求 MRP |
| GET/POST | `/schedule` | OR-Tools 排程 |
| GET/POST | `/dispatch` | 动态调度（扰动） |
| GET/POST | `/quality` | 质量风险 |
| GET/POST | `/simulate` | SimPy 仿真 |
| GET/POST | `/design` | 布局最短路径 |
| GET/POST | `/decision` | 总控汇总决策 |
| GET | `/recent` | 最近决策日志（SQLite） |

**GET 常用查询参数示例：**

- `/plan?strategy=delivery_first` 或 `inventory_first`
- `/decision?strategy=delivery_first`
- `/dispatch?machine_failure_prob=0.2`（`seed`、`material_shortage` 可选）
- `/simulate?duration_min=480&arrival_interval_min=25&num_products=40`

**POST** 时 JSON 体字段与 `backend/main.py` 中 `PlanBody`、`MrpBody`、`DispatchBody`、`SimulateBody`、`DecisionBody` 一致。

---

## 五、「要改业务」时该改哪里（不必改 API 路径）

下面这些**不是**必须改 HTTP 路径；多数场景只改**实现文件**或**数据**，路由保持不变即可。

### 1. 改订单、BOM、库存（演示数据）

| 文件 | 内容 |
|------|------|
| `backend/data/orders.json` | 订单、产能假设 |
| `backend/data/bom.json` | 产品结构、替代料 |
| `backend/data/inventory.json` | 现存量、安全库存 |

改完后**无需**改 API，除非你要新增字段并在 Agent 里解析。

### 2. 改各智能体逻辑或返回结构

| 能力 | 主要代码文件 | 对应 API |
|------|----------------|----------|
| MPS 计划 | `backend/agents/planner_agent.py` | `/plan` |
| MRP | `backend/agents/data_agent.py` | `/mrp` |
| 排程（甘特数据） | `backend/agents/scheduler_agent.py` | `/schedule` |
| 调度扰动 | `backend/agents/dispatcher_agent.py` | `/dispatch` |
| 质量模型 | `backend/agents/quality_agent.py` | `/quality` |
| 产线仿真 | `backend/agents/simulation_agent.py` | `/simulate` |
| 布局图与最短路 | `backend/agents/design_agent.py` | `/design` |
| 总控仲裁规则 | `backend/agents/coordinator_agent.py` | `/decision` |

若你**增加/删除返回字段**，前端 `frontend/src/views/*.vue` 与 `frontend/src/api/client.js` 里用到的字段需同步。

### 3. 改 LLM 提示词或可解释性

| 文件 | 作用 |
|------|------|
| `backend/llm/llm_client.py` | DeepSeek 调用与占位解释；`explain_decision()` 的 prompt |

### 4. 改 CORS、端口、数据库路径

| 文件 | 作用 |
|------|------|
| `backend/config.py` | `CORS_ORIGINS`、`DEEPSEEK_*`、`LOG_LEVEL`；`DB_PATH` 如需改库位置可在此扩展 |
| `backend/main.py` | 注册路由、请求体模型；**只有**当你要新增/重命名 HTTP 接口时才改这里 |

### 5. 前端「连哪个后端」

| 文件 | 作用 |
|------|------|
| `frontend/vite.config.js` | 开发代理：`/api` → `http://127.0.0.1:8000` |
| `frontend/src/api/client.js` | `baseURL`：`import.meta.env.DEV` 用 `/api`，生产环境用 `VITE_API_BASE` |

---

## 六、什么时候才需要「改 API」本身？

在以下情况，你才需要改 `backend/main.py`（或新增路由文件）：

1. **新增能力**：例如 `/forecast`、对接真实 MES，需新路由 + 新 Agent。
2. **改 URL 设计**：例如把 `/plan` 改成 `/api/v1/mps`（同时改前端 `client.js` 与所有调用处）。
3. **改鉴权**：例如加 `APIKey`、`JWT`，在 `main.py` 加中间件或依赖，各路由可统一校验。

日常演示、换数据、调算法、调仲裁规则：**优先改 Agent 与 `data/`，不必改 API 路径。**

---

## 七、常见问题

| 现象 | 处理 |
|------|------|
| `ModuleNotFoundError: No module named 'backend'` | 在 `ai_factory` 下设置 `PYTHONPATH=.` 再启动 |
| 前端能开但接口 404/连不上 | 确认后端已监听 `8000`；开发时应用 `npm run dev`（走代理） |
| SQLite 相关错误 | 首次运行会在 `backend/data/factory.db` 建表；勿删正在使用的库文件除非你知道后果 |
| 控制台中文乱码（Windows） | `backend/utils/logging_setup.py` 已尽量把标准输出设为 UTF-8；仍乱码可检查终端字体与编码设置 |

---

## 八、快速自检命令

```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/plan
curl http://127.0.0.1:8000/decision
```

若三条均返回 JSON 且无 5xx，即可配合前端做演示。
