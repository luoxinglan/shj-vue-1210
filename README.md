# shj-vue-1210 · 自动驾驶虚实结合验证平台前端

基于 **Vue 2 + Vue Router + Vuex + Element UI + ECharts + axios** 构建的自动驾驶虚实结合验证平台 Web 前端，配合 [SafeCereBro](https://github.com/luoxinglan/SafeCereBro) 的 FastAPI 后端，提供规控测试任务配置、评测指标看板、多传感器视频直播、车辆遥测可视化、漏洞库与案例展示等功能。

## 页面功能

| 路由 | 页面 | 功能 |
| --- | --- | --- |
| `/` | 无人车模式 | 漏洞分类词云、漏洞挖掘平台入口、感知/评测指标展示 |
| `/page2` | 智能漏洞挖掘 | 漏洞检测数据库、POC 视频库与漏洞详情弹窗 |
| `/page3` | 感知测试平台 | 感知测试库总览、指标雷达图与分布直方图 |
| `/page4` | 规控测试平台 | 配置算法/场景参数并启动评测（`POST /run-script`）、WebSocket 实时日志与进度、查询 `/metrics` 与 `/ttc/{id}`、评测视频回放 |
| `/page5` | 虚实结合测试 | 感知增强/决控增强对比展示、摄像头直播、CARLA 多路视频流（`stream_Carla_new/*`）与车辆遥测组件 |
| `/page6` | 应用验证案例 | 小车虚实结合验证、示范视频展示 |

## 技术栈

- Vue 2.6 + Vue Router 3 + Vuex 3
- Element UI 2.15、ECharts 5（`echarts` / `echarts-wordcloud`）、Chart.js
- axios、flv.js、ezuikit-js
- Vue CLI 5 构建

## 快速开始

```bash
# 1. 安装依赖
npm install

# 2. 配置萤石云 accessToken（page5 摄像头直播用）
#    在项目根目录新建 .env.local：
#    VUE_APP_EZVIZ_TOKEN=你的萤石云accessToken

# 3. 启动开发服务器（/api 代理到 http://127.0.0.1:8001）
npm run serve
# 打开 http://localhost:8080/

# 4. 生产构建
npm run build
```

后端需先启动 SafeCereBro 的 FastAPI 服务（默认端口 8001）：

```bash
uvicorn FastApi.main:app --port 8001
```

## 后端接口约定

页面中使用的后端地址默认是 `http://localhost:8001`（`vue.config.js` 中 `/api` 代理到 `http://127.0.0.1:8001`）：

- `POST /run-script`：提交规控测试参数，异步运行 `scripts/run.py`
- `WS /ws`：接收运行日志与 `[i/n]` 进度信息
- `GET /metrics`、`GET /ttc/{metric_id}`：读取评测指标与 TTC 数据
- `GET /stream_Carla_new/{camera,lidar,semantic,stitched}`、`GET /stream_Carla_new/multi-camera/{index}`：MJPEG 视频流
- `GET /get-vehicle-data/`：轮询车辆速度、加速度、TTC 等遥测数据

## 目录结构

```text
shj-vue-1210/
├── public/                  # index.html 入口与 favicon
├── src/
│   ├── views/               # page1 ~ page6 六个页面
│   ├── components/          # 图表、雷达图、视频、遥测等可复用组件
│   ├── assets/              # 图片、样式与演示视频（regulation / combine / leak）
│   ├── router/              # 前端路由
│   ├── store/               # Vuex 状态
│   └── echarts/             # ECharts 按需引入配置
├── vue.config.js            # 开发代理配置
└── package.json
```

## 说明与后续可优化项

- 萤石云 token 通过 `VUE_APP_EZVIZ_TOKEN` 环境变量注入，不再写入源码；`.env` 类文件已加入 `.gitignore`。
- 页面中部分演示视频、图片等静态资源体积较大（`src/assets/video` 约 245MB），后续可迁移到对象存储/CDN。
- 后端地址目前分散在多个组件里硬编码为 `http://localhost:8001`，后续可统一收敛到环境变量或 axios 实例。
- 规控测试页尚未接入完整错误处理和任务状态持久化，可作为下一步优化方向。
