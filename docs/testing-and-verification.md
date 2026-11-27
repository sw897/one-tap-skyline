# 测试矩阵与分层验收指南 · Testing & Verification Matrix

`one-tap-skyline` 共有 **25 个测试与验证脚本**（22 个 TypeScript 测试文件、2 个 Python 运维安全测试、1 个 Playwright 浏览器冒烟脚本）。遵循 `AGENTS.md` 中的**分层证据原则**：每一层验证只证明它覆盖的范围，绝不用本地构建或单一冒烟测试冒充目标环境验收。

## 1. 标准运行命令

在仓库根目录执行（完整环境前提见 [CONTRIBUTING.md](../CONTRIBUTING.md)）：

```sh
# 1. TypeScript 核心规则、服务端集成与 Pages 隔离测试（22 个文件）
npm test

# 2. 生产构建校验（TypeScript 类型检查 + Node/Docker 产物打包）
npm run build

# 3. 共享网关与私有备份恢复运维安全测试（2 个 Python 套件，20 个用例）
python3 -B tests/gateway-deploy.test.py
python3 -B tests/game-data.test.py

# 4. 可选：Pages 静态试玩目标构建校验
npm run build:pages -- --base-path /

# 5. 可选：本地浏览器视觉与触控冒烟（需另一终端运行 npm run dev，证据写到仓库外）
npm run test:browser
```

> 说明：`npm test` 在 Node 22.13+ 上使用 `--experimental-transform-types`；部分更高版本 Node 已原生默认开启类型擦除并移除了该标志，如遇 `bad option`，可按当前 Node 版本直接运行 `node --test tests/*.test.ts`。

## 2. 四层自动化测试矩阵

### 第 1 层：纯核心规则与 3D 表现测试（15 个文件）

不依赖数据库、网络或真实浏览器，专门守住数学几何、状态机、排名与视觉布局不变量：

| 测试文件 | 覆盖的规格与不变量 |
| --- | --- |
| `tests/cutting.test.ts` | 楼板裁切几何、对准判定、边缘失误与 X/Z 换向精度 |
| `tests/core.test.ts` | `GameSession` 60 秒计时、暂停恢复、落层状态与连击反馈不影响分数 |
| `tests/trace.test.ts` | 操作轨迹编码解析与确定性重放一致性 |
| `tests/display-slots.test.ts` | 76 展示位满员替换、同分先达优先与官方并列排名 |
| `tests/full-city.test.ts` | 满城 76 栋虚构样例数据完整性与披露约束 |
| `tests/island.test.ts` / `road-network.test.ts` / `wheel-landscape.test.ts` | 岛屿地形、道路网络、摩天轮与景观布局不越界 |
| `tests/appearance.test.ts` / `camera-presentation.test.ts` / `presentation.test.ts` / `rooftop-labels.test.ts` | 楼体配色、阶梯装饰、前三名顶饰、大屏镜头与屋顶标签防遮挡 |
| `tests/audio.test.ts` / `feedback.test.ts` / `batch2.test.ts` | 普通落层/Perfect/失误音效反馈、界面提示与综合规则回归 |

### 第 2 层：服务端、存储、子路径与双目标隔离测试（7 个文件）

使用内存/本地 SQLite 适配（`tests/sqlite-d1.ts`）与真实 HTTP 请求路径，验证前后端接口、隔离与边界：

| 测试文件 | 覆盖的规格与不变量 |
| --- | --- |
| `tests/server.test.ts` | 扫码 `entry` 鉴权、开局/重放提交、照片草稿、限流与同源/体积校验 |
| `tests/node-runtime.test.ts` | Node 运行时、本地 SQLite/文件落盘、`.game-id` 卷身份校验与健康检查路由 |
| `tests/subpath.test.ts` | `GAME_ID` 子路径前缀路由、Cookie 作用域、旧根路径 404 与多实例隔离 |
| `tests/entry-cache.test.ts` | 每日 `entry` 缓存、过期刷新与跨日切换一致性 |
| `tests/pages-demo.test.ts` | Pages 静态目标查询参数清洗、禁止 POST/PUT/DELETE 及 `/api/*`、北京时间午夜与休眠唤醒补清 |
| `tests/shared-client.test.ts` / `release-update.test.ts` | 前端共享客户端协议处理与版本发布更新提示 |

### 第 3 层：运维脚本与共享基础设施安全测试（2 个 Python 文件，20 个用例）

专门守住生产部署中最危险的“误删数据 / 误改共享网关”红线：

| 测试文件 | 用例数 | 覆盖的红线 |
| --- | --- | --- |
| `tests/gateway-deploy.test.py` | 13 | 路径片段生成、非目标站点路由完整性比对、`admission/maintenance/open` 状态机、重载失败自动回滚与停机恢复校验 |
| `tests/game-data.test.py` | 7 | 备份/恢复路径隔离（禁止仓库内或数据卷内）、符号链接拒绝、`.game-id` 核对、SHA-256 校验与临近午夜拒恢复 |

### 第 4 层：本地浏览器与触控冒烟（1 个脚本）

- **`tests/browser.mjs`**（Playwright）：
  - 仅允许指向回环地址（`127.0.0.1` / `localhost`），强制把截图与报告写到仓库外部目录（防止污染 Git）；
  - 桌面端 `1920×1080` 验证满城模拟披露标识（含“模拟”字样）、`76 / 76` 计数且不显示私密活动二维码；
  - 移动端 `390×844` 模拟触控点击 `#start-button` 与 `#drop-button`，断言真实落下一层且零 `pageerror`；
  - 报告中显式写入 `"physicalPhone": "not used"`，明确标注不能替代真机验收。

## 3. 分层验收边界：自动化测试不能替代什么？

在提交 PR、发布版本（如 `CHANGELOG.md`）或交付现场活动前，必须明确区分**已自动验证项**与**仍需目标环境人工实测项**：

| 验收层 | 能证明什么 | 不能替代什么 |
| --- | --- | --- |
| 单元测试（第 1 层） | 裁切算法、状态机、轨迹重放、排名口径与场景布局正确 | 不能证明真实 HTTP 路由、SQLite 持久化、容器权限或移动端渲染正常 |
| 集成与运维测试（第 2–3 层） | 接口边界、卷身份保护、子路径隔离、Pages 静态隔离与网关/备份脚本逻辑安全 | 不能替代真实 HTTPS 证书、宿主机反向代理与真实多实例网络环境 |
| 浏览器冒烟（第 4 层） | 本地构建能渲染 3D 城市并响应触控落层，无脚本报错 | 不能替代不同型号真机触控延迟、低端机 WebGL 帧率、大屏投影色彩与字号可读性 |
| **目标环境实测（人工）** | **真机扫码与触控手感、现场投影清晰度、自然跨北京时间午夜日切、多人并发容量** | 每次正式活动上线前必须按实际部署环境单独核对并留证 |
