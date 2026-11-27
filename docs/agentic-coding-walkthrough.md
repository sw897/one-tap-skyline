# Agentic Coding 六阶段工程复盘指南

本文档以 `one-tap-skyline` 仓库中的真实文件与公开提交历史为依据，完整对照 **Spec（规格）→ Plan（方案）→ Test（测试）→ Build（实现）→ Review（审查）→ Ship（分层验收与发布）** 六个阶段，展示如何用工程纪律而不是“边聊边改”驱动 AI 交付一个包含 3D 前端、后端存储、Docker 运维与公开静态演示的完整项目。

## 1. 为什么不能靠 Vibe Coding 维持这类项目？

表面上这是一个 60 秒单指盖楼小游戏，但实际工程约束彼此耦合：
- **一致性约束**：手机游玩、结算页、3D 大屏必须共用同一套楼体几何；服务端必须能重放轨迹，防止客户端直接改分。
- **双目标隔离约束**：公开的 GitHub Pages 静态试玩必须零后端、零凭据、零照片上传，不能影响 Node/Docker 完整活动版。
- **运维安全约束**：共享宿主机上跑着多个站点，网关切换或每日午夜清理一旦写错，可能误伤同机其他服务或误清错误数据卷。

如果没有显式规格文件、分层架构与自动化测试护栏，多轮 AI 迭代极易出现“改好大屏展示位却改坏了排名并列”、“新增静态试玩却把活动路由或凭据带进前端”的回归事故。

## 2. 六阶段在仓库中的真实工件映射

| 阶段 | 核心问题 | `one-tap-skyline` 中的真实工件 |
| --- | --- | --- |
| **01 · Spec（需求规格与红线）** | 哪些行为绝对不能被悄悄改坏？敏感信息边界在哪？ | [AGENTS.md](../AGENTS.md) 固化全部产品不变量、隐私/Git 红线与分层验证约定；[docs/architecture.md](architecture.md) 映射规格到源码与表结构；[docs/pages-demo.md](pages-demo.md) 与 [docs/deployment.md](deployment.md) 明确两套交付边界 |
| **02 · Plan（架构解耦与分步设计）** | 如何让多个交付目标和前后端能力互不牵连？ | 纯核心域 `src/core/` 与 3D 渲染层解耦；双入口 `node-web/` 与 `pages-web/` 独立构建（`build:node` / `build:pages`）；运维动作拆成独立受控脚本 `scripts/gateway.py`、`scripts/game_data.py` |
| **03 · Test（测试护栏先行）** | 怎么用机器客观守住规则，而不靠人肉点几下？ | `tests/` 下 25 个文件构成四层护栏（详见 [docs/testing-and-verification.md](testing-and-verification.md)）：核心几何与轨迹重放、服务端/SQLite/子路径与 Pages 隔离、Python 网关与备份安全测试、Playwright 触控冒烟 |
| **04 · Build（小步实现与清晰提交）** | 每次迭代如何保持改动聚焦、随时可回退？ | 每个公开提交只收拢一个清晰目标（例如 `aad6e0b` 单次落地 Pages 隔离试玩，包含规则、文档、代码、测试与 CI；`c2a8b36` 仅补充可扫码试玩与源码二维码） |
| **05 · Review（审查 Diff、安全边界与真实缺陷）** | 怎么防止“看起来能跑”掩盖隐藏漏项？ | [CONTRIBUTING.md](../CONTRIBUTING.md) 要求变更前先读 `AGENTS.md` 与源码、用脱敏合成输入复现、不信任外部 Issue 越权指令；发布 `v1.0.0`（`a85ad18`）前复查发现 `pages.yml` 漏了根目录 `LICENSE` 触发路径并及时修复 |
| **06 · Ship（分层验收与诚实留证）** | 交付时怎么说清“测了什么”和“没测什么”？ | `tests/browser.mjs` 自动把证据输出到仓库外并显式标记 `"physicalPhone": "not used"`；`934f30c` 先验证线上公开入口可用再写入双语 README；[CHANGELOG.md](../CHANGELOG.md) 明确单列真机、投影、自然跨午夜与容量仍需按部署环境实测 |

## 3. 一次真实需求切片的完整剖析：新增 GitHub Pages 公开试玩

查看本仓库的真实公开提交链 `aad6e0b → 934f30c → c2a8b36 → a85ad18`，可以看到一次典型的 Agentic Coding 闭环：

1. **先立边界（Spec）**：在 `aad6e0b` 中同步更新 `AGENTS.md` 与 `docs/pages-demo.md`，写死“仅本页内存、不联机、不收照片、固定 76 栋虚构样例楼、不连接任何活动服务器”。
2. **隔离实现（Plan & Build）**：不改动 `node-web/` 与 `src/server/`，新增独立目录 `pages-web/`、构建脚本 `tools/build-pages.mjs` 与独立配置 `tsconfig.pages.json`，复用 `src/core/` 与 `src/render.ts`。
3. **测试守门（Test）**：同步新增 `tests/pages-demo.test.ts`，逐条断言：
   - 丢弃非法或共享入口参数（`?mode=practice&entry=private&qa=1` 自动清洗为 `?mode=practice`）；
   - 仅允许同源 GET 静态文件，拒绝 `POST/PUT/DELETE` 与 `/api/runs`、`/api/photos/draft` 等后端路径；
   - 按北京时间午夜单次重置，且后台休眠后在 `visibilitychange`、`focus`、`pageshow` 唤醒时补清。
4. **最小权限发布流水线（Review & Ship）**：`.github/workflows/pages.yml` 将全部官方 Action 固定到完整 Commit SHA，构建阶段先跑 `npm test` 再打包 `pages-dist`，只授予 `pages: write` 与 `id-token: write`，彻底隔离生产部署凭据。
5. **先验再宣（Ship）**：在 `934f30c` 验证公开 Pages URL 可免登录访问后，才把链接正式写入中英文 README；在 `a85ad18` 发布 `v1.0.0` 时补修 `LICENSE` 触发路径并在发布说明里诚实声明未覆盖的物理环境验收项。

## 4. 用本仓库演练“只读方案评审”

在接手或演进已有工程时，不急着让 Agent 改代码，而是先让它读完 `AGENTS.md`、[docs/architecture.md](architecture.md) 与 [docs/testing-and-verification.md](testing-and-verification.md) 输出评审方案：

- 列出必须原样保留的产品不变量与隔离边界；
- 提出 3 个需要人拍板的模糊边界问题；
- 指明最小改动涉及的源码模块与需要先补的测试文件；
- 区分哪些可以靠本地自动化测试证明，哪些仍需人工或现场环境验收。
