# AI Factory OS — 植保无人机智能生产指挥系统

多智能体协同（MPS / MRP / OR-Tools 排程 / 动态调度 / 质量预警 / SimPy 仿真 / 布局最短路径 / 总控仲裁）+ **可解释 AI（DeepSeek）** + **工业风 Vue3 大屏**。

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Python 3.8+、FastAPI、SQLite、logging |
| AI | DeepSeek（OpenAI 兼容，`llm_client` 封装） |
| 算法 | OR-Tools（Job Shop）、SimPy、Pandas |
| 前端 | Vue 3、Vite、Element Plus、ECharts、Pinia、Axios |

## 目录结构

```
ai_factory/
├── backend/          # FastAPI、agents、data、SQLite
└── frontend/         # Vue3 大屏
```

## 快速启动

### 1. 后端

```bash
cd ai_factory
py -3.8 -m pip install -r backend/requirements.txt
# Windows PowerShell
$env:PYTHONPATH="."
# Linux/macOS: export PYTHONPATH=.
# 可选：配置 DeepSeek
# $env:DEEPSEEK_API_KEY="sk-..."
py -3.8 -m uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
# 若默认解释器已是 3.8+，可将 py -3.8 换为 python
```

### 2. 前端

```bash
cd ai_factory/frontend
npm install
npm run dev
```

浏览器访问：**http://localhost:5173**（Vite 已将 `/api` 代理到 `http://127.0.0.1:8000`）。

### 3. API 自测

```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/plan
curl http://127.0.0.1:8000/decision
```

Swagger：**http://127.0.0.1:8000/docs**

## 演示要点（答辩 / 路演）

1. **指挥大屏**：KPI + 甘特图 + 右侧「AI 解释」+ 底部日志流。  
2. **总控**：左侧「总控决策」调用 `/decision`，规则 **质量 > 交付 > 成本**。  
3. **无 Key 也可跑**：未配置 `DEEPSEEK_API_KEY` 时 LLM 返回结构化本地可解释文本，数值仍以算法结果为准。

## 许可证

演示与竞赛用途 — 按团队要求自行补充。
