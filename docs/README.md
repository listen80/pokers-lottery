# 年会抽奖（pokers-lottery）

基于 **Vue 2 + Webpack 3 + Node WebSocket** 的年会抽奖全栈项目，包含「参与者端」与「管理端」两套前端，以及一个提供抽奖/签到/步骤状态的 Node WebSocket 服务。

## 功能流程

参与者端与管理端按同一套流程推进：**预热 → 签到 → 抽奖 → 结束**，由管理端控制当前步骤并实时同步给所有在线参与者。

| 环节 | 说明 |
|------|------|
| 预热 | 活动开场展示，等待签到 |
| 签到 | 白名单用户签到，进入抽奖池；可做区域/身份校验 |
| 抽奖 | 按奖品档位开奖，未中奖者可参与「阳光普照」兜底；开奖结果广播给所有在线端 |
| 结束 | 公布中奖名单与活动收尾 |

## 技术栈

| 类别 | 选型 |
|------|------|
| 前端框架 | Vue 2.5 + Vue Router 3 + Vuex 3 |
| UI 组件 | Element UI 2.15（管理端） |
| 构建工具 | Webpack 3 + Babel 6 |
| 实时通信 | nodejs-websocket（服务端），浏览器原生 `WebSocket`（前端） |
| 数据解析 | node-xlsx（读取用户/奖品 Excel） |
| 对象存储 | MinIO（生产环境上传打包产物） |
| 服务端端口 | WebSocket `8082`；前端 dev server `8080` |

## 目录结构

```
pokers-lottery/
├── client/                 # 参与者端前端
│   ├── main.js             # 入口：WebSocket open 后才挂载 Vue
│   ├── App.vue
│   ├── router/             # preheat / signIn / lottery / end 路由
│   ├── store/              # Vuex 状态
│   ├── components/         # 弹窗、按钮、背景、结果对话框等组件
│   ├── pages/              # preheat.vue / signIn.vue / lottery.vue / end.vue
│   └── assets/             # 牌面、烟花、奖品图等静态资源
├── admin/                  # 管理端前端（Element UI）
│   ├── main.js
│   ├── router/             # preheat / signin / lottery / end 路由
│   ├── store/
│   └── pages/
├── server/                 # Node WebSocket 服务（端口 8082）
│   ├── index.js            # 连接管理、心跳、消息分发
│   ├── user.js             # 从 xlsx/users.xlsx 读取白名单
│   ├── prizes.js           # 从 xlsx/prizes.xlsx 读取奖品配置
│   ├── lottery.js          # 抽奖池、开奖、阳光普照、重置
│   ├── signIn.js           # 签到名单、去重、清空
│   └── step.js             # 当前流程步骤（预热/签到/抽奖/结束）状态
├── build/                  # Webpack 配置（base/dev/prod）
├── config/                 # 构建路径与 publicPath 配置
├── xlsx/
│   ├── users.xlsx          # 抽奖白名单（邮箱 / 部门等）
│   └── prizes.xlsx         # 奖品档位、数量、图片、链接等
├── data.json               # 历史活动配置（地理位置等，内含旧示例密钥）
├── upload.js               # 构建后把 dist 产物上传 MinIO
├── upload.sh
├── utils.js
└── index.html              # HTML 模板（双入口由 Webpack 注入）
```

## 本地启动

> 老项目基于 Webpack 3 / Babel 6，建议使用较老的 Node 版本（Node 8/10）运行；Node 22 下依赖安装与构建可能存在兼容问题。

```bash
# 1. 安装依赖
npm install
# 或 yarn

# 2. 启动 WebSocket 服务（8082）
npm run server

# 3. 另开终端启动前端 dev server（8080）
npm run dev

# 一步并行启动服务 + 前端
npm start
```

前端通过 WebSocket 连接后端：

- `http` 页面：`ws://<hostname>:8082`
- `https` 页面：`wss://<hostname>/wss`

连接 `open` 之后前端才会挂载 Vue 实例；后端未启动时页面不会渲染。

## WebSocket 消息类型

服务端在 `server/index.js` 中按消息 `type` 分发：

| 类型 | 方向 | 作用 |
|------|------|------|
| `getWhites` | 前端 → 服务端 | 拉取抽奖白名单 |
| `getPrizes` | 前端 → 服务端 | 拉取奖品列表 |
| `getLottery` | 前端 → 服务端 | 拉取当前抽奖池 |
| `postLottery` | 前端 → 服务端 | 开奖，结果广播全员 |
| `deleteLottery` | 前端 → 服务端 | 清空抽奖池 |
| `getSignIn` | 前端 → 服务端 | 拉取签到名单 |
| `postSignIn` | 前端 → 服务端 | 签到（管理端带 `isAdmin` 可代签） |
| `deleteSignIn` | 前端 → 服务端 | 清空签到名单 |
| `getStep` | 前端 → 服务端 | 拉取当前步骤 |
| `putStep` | 前端 → 服务端 | 切换步骤并广播全员 |
| `getUserInfo` | 前端 → 服务端 | 拉取用户信息（占位） |

## 构建与产物上传

```bash
npm run build
```

- Webpack 打包双入口（`admin.js` / `client.js`）到 `dist/bucket-lottery/`；
- 生产环境 `assetsPublicPath` 指向内部 CDN（`https://deo.shopeemobile.com/shopee/`），打包完成后 `upload.js` 再把产物上传到 MinIO；
- 上传地址、bucket、访问密钥为历史内部配置，外部环境不具备对应权限，本仓库无法复现该上传流程。

## 部署说明（静态预览限制）

本项目是 **前后端一体的全栈应用**：

1. 两套前端都要在 WebSocket 连接 `open` 后才挂载 Vue，缺少后端服务时页面不会渲染；
2. 生产打包资源走内部 CDN / MinIO，仓库内不包含可直接托管的静态产物；
3. 因此不能直接用 GitHub Pages 运行抽奖应用。本仓库以 README.md 作为 Pages 落地介绍页（项目结构 / 技术栈 / 本地启动说明），对应的 Pages 预览地址：`https://listen80.github.io/pokers-lottery/`。

如需本地演示，必须按「本地启动」同时运行 WebSocket 服务与前端 dev server。

## 数据与临时文件

- `xlsx/users.xlsx`、`xlsx/prizes.xlsx`：抽奖白名单与奖品配置，修改后重启服务生效；
- `temp/`：服务运行时生成的抽奖/签到/步骤等 JSON 快照，已在 `.gitignore` 中忽略，首次启动自动创建；
- `data.json`：历史活动的地理位置与应用配置，其中的密钥为旧示例，请勿复用真实凭证。
