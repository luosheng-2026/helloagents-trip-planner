# HelloAgents Trip Planner Backend

基于 FastAPI 和 HelloAgents 构建的智能旅行规划助手后端服务。后端负责接收旅行需求、调用多智能体规划流程，并结合高德地图、天气、POI 和图片服务生成结构化旅行计划。

## 技术栈

- Python 3.10+
- FastAPI
- Uvicorn
- Pydantic / pydantic-settings
- HelloAgents
- 高德地图 MCP 服务
- Unsplash 图片服务

## 目录结构

```text
backend/
  app/
    agents/                 # 多智能体旅行规划逻辑
    api/
      main.py               # FastAPI 应用入口
      routes/               # API 路由
    models/                 # Pydantic 数据模型
    services/               # LLM、地图、图片服务封装
    config.py               # 配置加载与校验
  requirements.txt
  run.py
  .env.example
```

## 环境变量

复制示例文件并填写自己的配置：

```bash
copy .env.example .env
```

主要配置项：

```env
LLM_MODEL_ID=qwen-plus
LLM_API_KEY=your_llm_api_key
LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1

AMAP_API_KEY=your_amap_api_key

UNSPLASH_ACCESS_KEY=your_unsplash_access_key
UNSPLASH_SECRET_KEY=your_unsplash_secret_key

HOST=0.0.0.0
PORT=8000
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
LOG_LEVEL=INFO
```

不要提交真实 `.env` 文件。

## 安装依赖

建议在虚拟环境或 Conda 环境中安装依赖：

```bash
pip install -r requirements.txt
```

## 启动服务

在 `backend` 目录下运行：

```bash
uvicorn app.api.main:app --host 0.0.0.0 --port 8000 --reload
```

启动成功后访问：

- API 文档：http://localhost:8000/docs
- ReDoc 文档：http://localhost:8000/redoc
- 健康检查：http://localhost:8000/health

## 主要接口

### 旅行规划

```http
POST /api/trip/plan
```

根据城市、日期、交通、住宿偏好和额外要求生成旅行计划。

### POI 服务

```http
GET /api/poi/search
GET /api/poi/detail/{poi_id}
GET /api/poi/photo
```

用于搜索兴趣点、获取 POI 详情和景点图片。

### 地图服务

```http
GET /api/map/poi
GET /api/map/weather
POST /api/map/route
GET /api/map/health
```

用于地图 POI 搜索、天气查询、路线规划和地图服务健康检查。

## 启动流程说明

1. Uvicorn 导入 `app.api.main:app`。
2. `main.py` 加载配置并创建 FastAPI 应用。
3. 注册 CORS 中间件。
4. 注册 `trip`、`poi`、`map` 三组 API 路由。
5. FastAPI 执行 lifespan 启动逻辑。
6. `validate_config()` 校验必要环境变量。
7. 服务开始监听请求。

## 常见问题

### attempted relative import with no known parent package

不要直接运行 `app/api/main.py` 文件。应在 `backend` 目录下使用模块方式启动：

```bash
uvicorn app.api.main:app --reload
```

### 配置验证失败

检查 `.env` 中是否填写了 `AMAP_API_KEY`。LLM 相关配置也需要正确填写，否则旅行规划功能可能不可用。
