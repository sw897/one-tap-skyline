# 工程架构与规格地图 · Architecture & Specification Map

本文档梳理 `one-tap-skyline` 的代码分层、双交付目标边界，以及 `AGENTS.md` 中核心产品与安全约束在源码中的具体落点，便于新开发者或 Coding Agent 在修改前快速建立全局心智模型。

> 面向最终用户的玩法与部署入口请见 [README.md](../README.md)、[部署说明](deployment.md) 与 [GitHub Pages 模拟试玩说明](pages-demo.md)；本地运行与测试命令请见 [CONTRIBUTING.md](../CONTRIBUTING.md)。

## 1. 仓库目录与职责边界

```text
one-tap-skyline/
├── AGENTS.md                  # 仓库级工程红线：产品不变量、隐私与 Git 规范、验证分层
├── CONTRIBUTING.md            # 本地运行、检查命令与 Agent 协作约束
├── docs/
│   ├── architecture.md        # 本文档：代码分层、双目标隔离与规格落点
│   ├── testing-and-verification.md # 25 个测试文件的四层验证矩阵与验收边界
│   ├── agentic-coding-walkthrough.md # 面向教学与复盘的六阶段工程拆解
│   ├── deployment.md          # Node / Docker / 共享 Caddy 网关 / 备份恢复运维说明
│   └── pages-demo.md          # GitHub Pages 静态模拟试玩目标边界
├── src/
│   ├── core/                  # 纯确定性核心域（零 DOM / 零网络 / 零数据库依赖）
│   │   ├── tower.ts           # 楼体几何、层高、裁切与校验（全系统唯一几何定义）
│   │   ├── game.ts            # 60 秒单指状态机、X/Z 逐层换向、速度与连击反馈
│   │   ├── trace.ts           # 操作轨迹解析与确定性重放（服务端防作弊校验底座）
│   │   ├── city.ts            # 个人最佳替换、并列排名、楼名清理与颜色分配
│   │   ├── layout.ts          # 六街区、76 个展示位布局与滨海岛屿地形
│   │   ├── facade.ts / photo.ts / presentation.ts / roads.ts / island.ts / ...
│   ├── render.ts / city-scene.ts / city-camera.ts / ambient.ts / ferris-wheel.ts
│   │                          # Three.js 3D 渲染与大屏巡游场景（复用 src/core/）
│   ├── ui.ts & src/ui/        # 手机交互、音效、照片编辑、时钟与更新提示
│   ├── shared/                # 路径前缀作用域（app-scope.ts）、协议与客户端封装
│   ├── server/                # 共享游戏服务端业务逻辑（与具体存储实现解耦）
│   │   ├── service.ts         # HTTP API 路由、同源/体积校验、轨迹重放提交
│   │   ├── store.ts           # 城市快照、76 展示位竞位与同分先达排序
│   │   ├── daily-reset.ts     # 北京时间午夜日切、补切与残留文件清理
│   │   ├── photos.ts / photo-codec.ts # 可选照片草稿、转码与落盘管理
│   │   └── boundary.ts / policy.ts / cache.ts
│   └── node/                  # Node.js 运行时适配（本地 SQLite、本地文件与存储身份校验）
│       ├── runtime.ts / database.ts / files.ts
│       └── storage-identity.ts # `.game-id` 卷身份校验，防止误挂或误清存储
├── db/schema.ts & drizzle/    # Drizzle SQLite 表结构（8 张业务/基础设施表 + 4 份迁移）
├── node-web/                  # 交付目标 A 入口：完整多人活动版前端
├── pages-web/                 # 交付目标 B 入口：隔离的 GitHub Pages 单机模拟试玩
├── scripts/
│   ├── build-node.mjs         # Node / Docker 生产构建脚本
│   ├── gateway.py             # 共享 Caddy 网关受控切换（admission/maintenance/open）
│   └── game_data.py           # 离线冻结备份与受控恢复脚本（带 SHA-256 校验）
├── tools/build-pages.mjs      # GitHub Pages 静态构建脚本
├── deploy/ & compose.yaml     # Docker、Caddy、Nginx 模板与环境变量样例
├── .github/workflows/pages.yml # 固定 Commit SHA 的静态试玩自动构建与发布流水线
└── tests/                     # 22 个 TS 测试 + 2 个 Python 运维测试 + 1 个 Playwright 冒烟脚本
```

## 2. 一套核心，两套隔离交付目标

为避免“公开在线试玩”污染“完整多人活动部署”，仓库在核心层共享代码，但在构建入口、运行状态与 CI 权限上严格隔离：

```text
                    ┌──────────────────────────────────────────┐
                    │   src/core/（纯确定性游戏、几何、轨迹、布局）   │
                    │   src/render.ts & src/city-scene.ts      │
                    └──────────────┬──────────────┬────────────┘
                                   │              │
         ┌─────────────────────────▼────┐    ┌────▼──────────────────────────┐
         │ 交付目标 A：完整多人活动版       │    │ 交付目标 B：GitHub Pages 模拟试玩 │
         │ 入口：node-web/ + src/node/   │    │ 入口：pages-web/               │
         │ 构建：npm run build:node      │    │ 构建：npm run build:pages      │
         │ 运行：Node.js + SQLite + 文件  │    │ 运行：纯静态页（零后端、零凭据）   │
         │ 部署：Docker + Caddy 共享网关  │    │ 部署：GitHub Actions Pages     │
         │ 状态：扫码 entry、共享城市与照片 │    │ 状态：仅本页内存，76 栋虚构样例楼 │
         └──────────────────────────────┘    └───────────────────────────────┘
```

关键解耦原则：
1. **核心规则纯函数化**：`src/core/` 不依赖浏览器 DOM、不直接发网络请求、不绑定 SQLite，可在 Node 原生测试中毫秒级验证几何裁切、状态机与轨迹重放。
2. **服务端轨迹重放**：完整活动版不直接信任客户端上报的层数，而是由 `src/server/service.ts` 调用 `src/core/trace.ts` 按当次 `rulesetId` 与 `geometryVersion` 重放操作轨迹并验证结果。
3. **静态试玩硬隔离**：`pages-web/demo-state.ts` 显式丢弃共享入口与调试参数，`isDemoReadRequest` 拦截任何非 GET 或 `/api/*` 请求；`.github/workflows/pages.yml` 只打包 `pages-dist`，不接触任何活动服务器凭据或 Docker 配置。

## 3. 核心规格不变量 → 源码与数据库落点

修改代码前，可按此表快速定位每条 `AGENTS.md` 红线的具体实现位置：

| 规格红线（来自 `AGENTS.md`） | 核心实现位置 | 关键机制 |
| --- | --- | --- |
| 游玩、结算、3D 城市共用同一套楼体几何；新最佳完整替换旧楼，不拼接局次 | `src/core/tower.ts`、`src/core/city.ts`、`src/render.ts` | `TowerModel` 统一定义每层位置与宽高；刷新最佳时整栋替换 `towerJson` |
| 默认 X/Z 逐层自动换向、单指输入、60 秒有效游玩；Perfect/连击仅作反馈不改分 | `src/core/game.ts`、`src/config.ts` | `axisForFloor` 切换轴向，`place()` 记录 `combo`/`perfectCount` 但分数只计有效层数 |
| 保留全部有效个人最佳；六街区 76 展示位；同分按先达优先占展示位，官方排名允许并列 | `db/schema.ts`、`src/core/layout.ts`、`src/server/store.ts` | `buildings` 表通过 `plotId = -1` 保留未上城作品，`one_city_plot` 局部唯一索引守住展示位唯一性，`achievedOrder` 决定同分展示优先级 |
| 仅接受当日有效扫码 `entry`，同源 JSON 校验与请求体限额 | `src/server/service.ts`、`src/shared/app-scope.ts` | `/api/session` 校对当前城市 `epoch`，`readBody` 校验 `Origin`、`Content-Type` 与 64 KB 上限 |
| 每日北京时间午夜日切，且仅清理业务数据、保留基础设施标记 | `src/server/daily-reset.ts`、`pages-web/demo-state.ts` | 服务端按 `Asia/Shanghai` 校准 `game_clock` 并支持漏切补偿；Pages 端在 `visibilitychange`/`focus`/`pageshow` 唤醒时补清 |
| 启动/迁移/日切前校验卷身份，拒绝错配或非空无标记目录 | `src/node/storage-identity.ts` | `bindStorageIdentity` 在打开 SQLite 前校验 `.game-id`，非空无标记直接抛出 `storage_identity_missing` |
| 共享网关按路径片段受控切换，不得破坏同主机其他站点或共享网络 | `scripts/gateway.py`、`deploy/Caddyfile` | `protected_routes` 比对非本游戏路由完整性；支持 `admission → maintenance → open` 分阶段切流与失败自动回滚 |
| 私有备份与次日人工恢复：冻结一致快照、拒绝符号链接与仓库内路径 | `scripts/game_data.py` | 校验路径必须在仓库和数据卷之外，冻结 SQLite 与照片目录并生成 SHA-256 清单，临近午夜拒绝恢复 |
