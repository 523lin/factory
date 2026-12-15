# 工厂业务协同管理系统（v0.6.0）

> **交付状态：M 必做与 F 加分项全部完成并通过本机验收**（建单 → 采购 → 到货 → 电镀 → 生产 → 质检/返工 → 包装 → 发货 → 完成，加库存/利润/附件/导出/通知/看板/异常/审计/弱网/深色主题）。
>
> 质量证据：后端 46 文件 268 用例、前端 2 文件 10 用例全部通过；管理员流程更正面板、六角色页面巡检、深色/浅色主题切换均通过 Edge 实测。A33 干净环境与 A34 备份恢复保留为历史版本记录（见 `tests/reports/`）。

## 0. 考核官首次打开（Windows）

先完成一次初始化；之后双击项目根目录的 **`启动系统.bat`** 即可。

更短的一页版步骤和演示账号表见 **`考核官快速开始.md`**。

**最简单的方式**：确保 PostgreSQL 已启动 → 双击项目根目录的 **`首次初始化.bat`** → 按提示输入本机 PostgreSQL 密码。脚本会自动安装依赖、创建 `factory_dev`/`factory_test` 库、生成 `.env`（随机 `SESSION_SECRET`）、执行迁移和 `seed:demo`、构建并启动，最后打开 `http://localhost:5173/`。后续启动只需双击 `启动系统.bat`。

下面是不使用脚本时的手动步骤：

1. 从 GitHub 克隆或解压源码包，进入项目根目录。
2. 安装依赖（以下命令在项目根目录执行）：

   ```powershell
   cd backend
   pnpm install
   pnpm prisma generate
   cd ..\frontend
   pnpm install
   ```

3. 确保 PostgreSQL 已启动；如果还没有 `factory_dev` 库，先创建空库（例如在 psql 执行 `CREATE DATABASE factory_dev;`）。回到项目根目录（`cd ..`），复制 `.env.example` 为 `.env`，填写 PostgreSQL 连接、`SESSION_SECRET` 和合成演示账号（见 §3）。
4. 初始化数据库：

   ```powershell
   cd ..\backend
   pnpm migrate:deploy
   pnpm seed:demo
   cd ..
   ```

5. 在项目根目录**双击 `启动系统.bat`**（或执行 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\run-prod.ps1`）。脚本会构建、启动后端 3000 和前端 5173，并自动打开浏览器。
6. 访问 **`http://localhost:5173/`**。

说明：`启动系统.bat` 只负责启动，不会替你安装依赖或自动填写 `.env`；首次初始化请用 `首次初始化.bat` 或完成上面第 2–4 步。考核官如果只拿到部署包（没有源码），请按 `docs/operations.md` 的部署包手工命令启动；推荐使用 GitHub 源码仓库或源码包。

## 1. 环境要求

| 组件 | 版本（实测） | 说明 |
| --- | --- | --- |
| Node.js | v26.13.1 | 需要 22+ |
| pnpm | 12.23.0 | 统一使用 pnpm，不要混用 npm |
| PostgreSQL | 18.7 | 本机 127.0.0.1:5432；库 `factory_dev` / `factory_test` |
| 浏览器 | Edge / Chrome 现代版本 | 前端为 React SPA |

端口：后端 `127.0.0.1:3000`，前端 `localhost:5173`（Vite 只监听 IPv6 localhost，访问请用 `http://localhost:5173`，不要用 `127.0.0.1:5173`）。

## 2. 安装

```powershell
# 后端
cd backend
pnpm install
pnpm prisma generate        # 干净安装必须执行（Prisma 客户端不在仓库里）

# 前端
cd ..\frontend
pnpm install
```

## 3. 配置

复制 `.env.example` 为 `.env`（**不要提交 `.env`**），至少填写：

```ini
DATABASE_URL=postgresql://postgres:<密码>@127.0.0.1:5432/factory_dev
TEST_DATABASE_URL=postgresql://postgres:<密码>@127.0.0.1:5432/factory_test
SESSION_SECRET=<至少 32 字符的随机串>
SEED_ADMIN_USERNAME=adm_nkkm
SEED_LOGISTICS_USERNAME=log_94ax
SEED_PRODUCTION_USERNAME=pro_kuey
SEED_QC_USERNAME=qc_8xdq
SEED_PACKING_USERNAME=pack_4772
SEED_DEMO_PASSWORD=123456
UPLOAD_DIR=./var/uploads
UPLOAD_MAX_BYTES=10485760
UPLOAD_MAX_PER_ORDER=5
UPLOAD_ALLOWED_TYPES=application/pdf,image/jpeg,image/png
```

错误配置的行为（实测）：

- 缺少 `SESSION_SECRET`（或短于 32 字符）：后端**启动即失败**，stderr 明确提示 `SESSION_SECRET`，不会用默认弱密钥。
- `DATABASE_URL` 指向不存在的库/密码错：`pnpm migrate:deploy` 以 Prisma 连接错误退出；后端启动后健康检查失败。
- `TEST_DATABASE_URL` 不以 `_test` 结尾：测试直接拒绝运行。

## 4. 初始化数据库

### 4.1 演示库 `factory_dev`（本机演示用）

先确保数据库 `factory_dev` 存在（不存在时创建空库，例如 `CREATE DATABASE factory_dev;`）。

```powershell
cd backend
pnpm migrate:deploy      # 应用全部迁移（只前向，不改历史迁移）
pnpm seed:demo           # 4 部门 / 5 账号 / 2 合成客户；只允许写 factory_dev，可重复执行
```

### 4.2 干净隔离库（复现/验收用）

```powershell
# 先创建空库 factory_p6_clean（或用 tests/tools/db-admin.mjs）
cd backend
$env:DATABASE_URL = "postgresql://postgres:<密码>@127.0.0.1:5432/factory_p6_clean"
pnpm migrate:deploy
$env:P5_ADMIN_USERNAME = "p6_admin"
$env:P5_ADMIN_PASSWORD = "<至少 10 位的随机密码>"
pnpm exec tsx tests/tools/seed-minimal.ts   # 只建 1 管理员 / 1 生产部门 / 1 客户
```

`seed:demo` 拒绝写非 `factory_dev`，干净库请用 `seed-minimal`，避免把演示数据写进验收库。

## 5. 启动与访问

### 5.1 一键启动（推荐）

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\start-dev.ps1
```

脚本按顺序执行并逐步报告：**检查 .env → 清理 3000/5173 → 启动 PostgreSQL → 等待 5432 → 启动后端 → 等待 `/health` 200 → 启动前端 → 等待 `localhost:5173`**。任一步失败会明确提示是哪一步，并打印对应日志的最后 25 行。成功后会打开自检页。

- 首页：`http://localhost:5173`
- 自检页：`http://localhost:5173/status.html`（前端 / 后端 / 数据库三项状态，每 5 秒刷新）
- API：`http://127.0.0.1:3000/api/v1/health`、`/api/v1/ready`
- 日志：`logs\backend-dev.*.log`、`logs\frontend-dev.*.log`
- 停止：`powershell -NoProfile -ExecutionPolicy Bypass -File scripts\stop-dev.ps1`（加 `-StopDb` 同时停数据库）

### 5.2 手动启动

```powershell
# 终端 1：后端
cd backend
pnpm dev                       # 开发模式；或 pnpm build && pnpm start

# 终端 2：前端
cd ..\frontend
pnpm dev
```

访问 `http://localhost:5173`，默认合成演示账号为管理员 `adm_nkkm` / 密码 `123456`；其余角色见 `考核官快速开始.md` 或 `.env` 中的 `SEED_*`。数据库密码和 `SESSION_SECRET` 不随提交包提供。

登录页辅助（仅开发环境）：

- **演示账号折叠卡**：Vite 开发模式（`import.meta.env.DEV`）下显示 5 个用户名（不显示密码），点击“填入”可自动填用户名；生产构建隐藏，后端接口在 `NODE_ENV=production` 时返回 404。
- **登录失败显示请求编号**：页面会显示后端返回的 `requestId`，可与 `logs\` 中的日志对照，区分“账号不存在/密码不匹配/其他错误”。
- **演示前**：用无痕窗口避免浏览器自动填充旧密码；若对外演示，先修改 `.env` 的 `SEED_DEMO_PASSWORD` 并重跑 `pnpm seed:demo`（按 username/code 幂等），再用新密码登录。
- `pnpm seed:demo` 结束时会打印“用户名 + 角色”清单，密码提示去 `.env` 查看，不打印明文。

健康检查：`http://127.0.0.1:3000/api/v1/health` 应返回 `200 {"status":"ok","version":"0.6.0"}`。

> 端口固定为 3000（后端）与 5173（前端）；启动脚本会先清理这两个端口上的残留进程，但不会动 PostgreSQL。前端请始终使用 `http://localhost:5173`，不要用 `127.0.0.1:5173`。

### 5.3 生产模式常驻（长时间演示 / 开机自启）

**最省事：双击仓库根目录 `启动系统.bat`**。它会调用 `run-prod.ps1`：启动/等待 PostgreSQL → 构建后端与前端 → 启动后端 3000 → 启动静态前端 5173 → 成功后打开 `http://localhost:5173/`。

```powershell
# 构建后启动：后端 node dist + 前端静态托管（/api 反代到 3000）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\run-prod.ps1

# 安装/卸载开机自启（当前用户 HKCU Run，无需管理员）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\install-autostart.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\uninstall-autostart.ps1
```

生产模式与开发模式端口相同（3000/5173），访问地址不变；日志在 `logs\backend-prod.*.log`、`logs\static-prod.*.log`、`logs\run-prod.log`。开机自启会在登录后约 30 秒内启动。

## 6. 停止

- 前端/后端：各自终端 `Ctrl+C`。
- PostgreSQL（便携版）：`powershell -NoProfile -ExecutionPolicy Bypass -File D:\Documents\pgsql\pg-stop.ps1`。
- 演示结束务必停后端与数据库，避免端口占用与数据目录被复制。

## 7. 排错

| 现象 | 处理 |
| --- | --- |
| 后端启动提示缺 `SESSION_SECRET` | 在 `.env` 填 ≥32 字符随机串；不要用弱值 |
| Prisma P1001 / 连接被拒绝 | 先启动 PostgreSQL；检查 5432 监听与密码 |
| `pnpm test` 拒绝运行 | `TEST_DATABASE_URL` 必须以 `_test` 结尾 |
| 前端能打开但请求 500/404 | 后端没启动或端口不是 3000；前端必须走 Vite 代理（同源 `/api`） |
| 5173 打不开 | 用 `http://localhost:5173`（IPv6 localhost） |
| 登录 401 | 账号不存在或密码不匹配；重跑 `seed:demo`（幂等） |
| 上传 413/400 | 单文件 ≤10MB、每单 ≤5 个、仅 PDF/JPG/PNG；检查扩展名与真实文件头 |
| 幂等 409 | 同一 `Idempotency-Key` 用在了不同请求体；换键或恢复原请求 |

后端日志为 pino JSON，含 `requestId`；响应头 `x-request-id` 与审计 `requestId` 可关联。

## 8. 数据备份与恢复

本机便携版 PostgreSQL 没有 `pg_dump`，仓库提供基于 `pg` 的导出/恢复工具（A34 已实测）：

```powershell
# 备份（读 factory_dev，不写源库）
$env:DATABASE_URL = "postgresql://postgres:<密码>@127.0.0.1:5432/factory_dev"
node C:\pgsql\tools\db-export.mjs --out C:\backup\p6

# 同时复制附件目录（必须与数据库成对备份）
Copy-Item backend\var\uploads C:\backup\p6\attachments -Recurse

# 恢复到新库（先建库并迁移）
$env:ADMIN_DATABASE_URL = "postgresql://postgres:<密码>@127.0.0.1:5432/postgres"
node backend\tests\tools\db-admin.mjs create factory_p6_restore
$env:DATABASE_URL = "postgresql://postgres:<密码>@127.0.0.1:5432/factory_p6_restore"
cd backend; pnpm migrate:deploy
node tests/tools/db-restore.mjs --in C:\backup\p6 --target $env:DATABASE_URL --yes
```

恢复后启动服务时把 `UPLOAD_DIR` 指向备份的 `attachments` 目录，即可下载原附件。**不要覆盖源库**；回滚应用版本不等于回滚数据库，见 `docs/delivery.md` 第 6 节。

## 9. 测试

```powershell
cd backend;  pnpm test     # 46 文件 268 用例（真实隔离库 factory_test）
cd frontend; pnpm test     # 2 文件 10 用例（草稿 + 网络错误映射）
```

环境级演练：

```powershell
powershell -File backend/tests/tools/a33-full.ps1      # 干净目录安装/迁移/启动/重启/第二会话/坏配置
powershell -File backend/tests/tools/a34-full.ps1      # 备份→新库恢复→起服务→下载附件
powershell -File frontend/tests/e2e/run-backend-down.ps1  # Edge 验证后端关闭时的错误态
```

## 10. 交付

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/package-release.ps1
```

生成源码包与部署包到 `D:\factory-system-release\`（清单、SHA-256、排除项见 `docs/deployment-artifacts.md`）。源码包根目录带 `index.html` 快速查看页（说明 + 截图 + 文档入口，不是可双击运行的站点）。

- 交付自查：`docs/delivery-checklist.md`
- 交付说明与回滚：`docs/delivery.md`
- 依赖与许可：`docs/dependencies.md`
- AI 协作说明：`docs/ai-usage.md`
- 演示脚本：`docs/demo-script.md`

## 11. 目录与文档

```text
backend/    Fastify + Prisma + 迁移 + 测试 + 测试工具
frontend/   React + Vite 页面与纯函数单测、Edge 浏览器脚本
docs/       架构/接口/数据/权限/状态/运维/交付/依赖/演示/决策
tests/      跨系统测试说明与报告（含 P5/P6 证据日志）
scripts/    发布打包脚本
tasks/      计划与任务清单
```

- [PRD](PRD-factory.md) · [计划](tasks/plan.md) · [任务清单](tasks/todo.md)
- [架构](docs/architecture.md) · [接口合同](docs/api-contract.md) · [数据字典](docs/data-dictionary.md)
- [状态与数量](docs/state-and-quantity.md) · [权限](docs/permissions.md)
- [F 状态总表](docs/f-status.md) · [发布回退与 Schema 兼容](docs/release-rollback.md) · [ADR-003](docs/decisions/ADR-003-f-scope.md)
- [功能状态](docs/feature-status.md) · [追溯](docs/traceability.csv)
- [运行手册](docs/operations.md) · [交付说明](docs/delivery.md) · [交付自查](docs/delivery-checklist.md)

## 12. 已知问题（如实）

1. 当前部署为方案 A（仅本机）；切局域网需按 `docs/operations.md` 调整并重新验证 Cookie/CORS。
2. v0.6.0 未重做“全新 pnpm store 干净安装”；v0.5.1 的 A33 干净安装 / A34 恢复记录保留，v0.6.0 做了全量回归、构建和真实 HTTP/UI 冒烟。
3. 附件不做病毒扫描；软删除保留物理文件，无自动清理任务。
4. 弱网持久队列目前只接入到货登记；其他写操作仍是草稿/手工重试。
5. 导出历史只存元数据，不保存文件本体。
6. 电镀发送/收货的后端已允许管理员与物流；界面入口在管理员订单详情，物流端暂无独立电镀任务页。
7. 流程更正会同步累计数量并写审计，但“完成”状态仍由全部明细发货数量自动推导，没有手工改状态开关。
8. 生产性能/安全渗透未做专门压测；并发与故障注入覆盖见 A32 与测试报告。

5. 导出历史只存元数据，不保存文件本体。
6. 电镀发送/收货的后端已允许管理员与物流；界面入口在管理员订单详情，物流端暂无独立电镀任务页。
7. 流程更正会同步累计数量并写审计，但“完成”状态仍由全部明细发货数量自动推导，没有手工改状态开关。
8. 生产性能/安全渗透未做专门压测；并发与故障注入覆盖见 A32 与测试报告。
