# HelloAgents Trip Planner Frontend

智能旅行规划助手前端应用，基于 Vue 3、Vite 和 Ant Design Vue 构建。用户可以填写目的地、日期、交通方式、住宿偏好和个性化需求，前端调用后端 AI 规划接口生成旅行计划，并支持地图展示、行程编辑和导出。

## 技术栈

- Vue 3
- TypeScript
- Vite
- Vue Router
- Ant Design Vue
- Axios
- 高德地图 JS API
- html2canvas
- jsPDF

## 目录结构

```text
frontend/
  src/
    services/          # API 请求封装
    types/             # TypeScript 类型定义
    views/             # 页面视图
    App.vue
    main.ts
  index.html
  package.json
  vite.config.ts
  .env.example
```

## 环境变量

复制示例文件并填写自己的配置：

```bash
copy .env.example .env
```

主要配置项：

```env
VITE_API_BASE_URL=http://localhost:8000
VITE_AMAP_WEB_KEY=your_amap_web_key
VITE_AMAP_WEB_JS_KEY=your_amap_web_js_key
```

注意：Vite 中以 `VITE_` 开头的变量会打包到前端代码里。不要在前端放置服务端私密密钥。

## 安装依赖

```bash
npm install
```

## 启动开发服务

```bash
npm run dev
```

默认访问地址：

```text
http://localhost:5173
```

开发环境下，`vite.config.ts` 已配置 `/api` 代理到后端：

```text
http://localhost:8000
```

## 构建生产包

```bash
npm run build
```

构建产物输出到：

```text
dist/
```

## 本地预览生产包

```bash
npm run preview
```

## 主要功能

- 提交旅行规划表单
- 展示 AI 生成的每日行程
- 展示预算、天气、酒店和景点信息
- 使用高德地图展示景点位置和路线
- 支持编辑已生成的行程
- 支持导出图片和 PDF

## 后端联调

请先启动后端服务：

```bash
cd ../backend
uvicorn app.api.main:app --host 0.0.0.0 --port 8000 --reload
```

再启动前端：

```bash
cd ../frontend
npm run dev
```

浏览器访问：

```text
http://localhost:5173
```
