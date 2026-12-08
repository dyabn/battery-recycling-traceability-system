# 项目上下文：新对话开始必读

本文档是给没有历史聊天记录的新 Codex 对话使用的项目说明。它描述当前仓库的真实状态、系统要完成什么、已经完成什么、应该从哪里读取材料，以及如何准备上下文压缩包。

## 1. 项目是什么

项目名称：面向动力电池回收利用企业的流转协同与追溯管理系统。

这是一个面向企业内部管理、支持有限上下游协同的 PC Web 系统。它以电池包为首期最小追踪单位，目标是让一块动力电池从回收接收、登记、验收、入库、库存到后续数据质量治理，都有明确的业务状态、责任主体、生命周期事件和审计记录。

系统不是国家级监管平台，不连接真实监管平台；监管报送只保留模拟报送或文件导出扩展能力。

## 2. 业务主流程

当前已实现的主流程为：

```text
登录
  -> 创建回收批次
  -> 登记电池包
  -> 检查原始编码重复
  -> 必要时进行重复编码人工核实
  -> 将电池加入批次
  -> 提交批次进入待验收
  -> 验收通过 / 待补充资料 / 验收不通过
  -> 补充资料后重新验收
  -> 验收通过后办理入库
  -> 查询当前库存和生命周期追溯
  -> 手工执行数据质量检查
  -> 生成数据质量结果和 OPEN 问题
```

当前 I5 只做到“数据质量检查与问题发现”。问题分配、整改、复核、关闭、看板和治理审计查询属于后续范围，不能因为接口设计存在就认为已经实现。

## 3. 当前开发进度

| 阶段 | 已完成内容 | 当前状态 |
| --- | --- | --- |
| C1 | 项目业务定位和范围边界 | 已确认 |
| C2 | 术语、角色、端到端流程、对象、状态、规则和异常 | 已确认 |
| C3 | 第一条业务切片定义 | 已确认 |
| C4 | 需求、测试设计、低保真原型和评审 | 已确认 |
| 技术设计 V1.0 | 架构、数据库、数据字典、API、安全、部署和技术测试 | 已确认 |
| 数据治理需求 V1.1 | CR-DG-001 数据治理变更需求、测试和原型 | 已确认 |
| 数据治理技术设计 V1.1 | 8 张增量表、治理 API、权限、审计和迁移设计 | 已确认 |
| I0 | Spring Boot、Vue、MySQL/Flyway、CI 工程骨架 | 已完成 |
| I1 | 登录、JWT、RBAC、企业隔离、审计、幂等 | 已完成并复核通过 |
| I2 | 批次、电池登记、重复编码核实、提交待验收 | 已完成并复核通过 |
| I3 | 验收、补充资料、附件、批次验收进度 | 已完成并复核通过 |
| I4 | 待入库、仓库库位、单块入库、当前库存、入库追溯 | 已完成并复核通过 |
| I5 | DQ-001..DQ-007 规则查看、手工检查、结果和 OPEN 问题 | 修改后复核，尚未关闭 |

当前不得做的事：

- 不要关闭 I5；
- 不要启动 I6；
- 不要合并到 `main`；
- 不要修改已执行的 Flyway V1-V6；
- 不要把 I5 未实现的整改、复核、关闭、看板或治理审计查询当成本轮任务；
- 不要重新设计已经确认的 C1-C4、技术设计 V1.0 或数据治理 V1.1。

## 4. 当前仓库状态

- 仓库：`https://github.com/dyabn/battery-recycling-traceability-system.git`
- 本地目录：`D:\\ruanjiankaifajishu\\battery-recycling-traceability-system`
- 当前分支：`feature/first-slice-implementation`
- 当前 HEAD：以 `git rev-parse HEAD` 为准；本次交接时为 `1cbc3ab docs(i5): record fourth review ci evidence [skip ci]`
- 当前状态文件：`project-state.yaml`
- 当前状态：`implementation_progress.current_increment = I5-data-quality-discovery`
- 当前关口：`I5 status = paused-for-review`，`review_result = 修改后复核`
- 最新 I5 代码提交：`aa343a6878df07fddb874d3072df83f9b0d5a302`
- 最新 I5 CI：`https://github.com/dyabn/battery-recycling-traceability-system/actions/runs/38249151302`

本次检查时工作区存在两个未跟踪项目文件：`第二次作业/` 和 `第二次作业.zip`。它们没有被本项目实现追踪，不能删除，也不要默认打入系统实现评审包；是否作为课程资料另行提供，需要用户明确决定。

## 5. 系统代码和资料在哪里

### 状态、交接和追踪

- `project-state.yaml`：阶段、关口、基线版本、验证记录和开放问题的权威状态。
- `HANDOFF.md`：较完整的历史交接和实现细节。
- `PROJECT_CONTEXT_FOR_NEW_CHAT.md`：本文件，给新对话快速理解项目。
- `contracts/traceability-index.md`：需求、规则、验收、测试、UI、API、DB、模块和实现追踪。
- `contracts/change-log.md`：阶段变更和评审收口记录。
- `contracts/open-questions.md`：开放问题及处理状态。

### 业务和设计

- `docs/business/`：C2、C3 和数据治理业务基线。
- `docs/requirements/`：C4 和数据治理需求。
- `docs/testing/`：需求测试设计和技术测试设计。
- `docs/design/`：总体设计、架构设计和技术评审记录。
- `docs/database/`：数据库设计和数据字典。
- `docs/api/`：API 设计。
- `docs/security/`：权限、企业隔离、安全和审计设计。
- `docs/deployment/`：部署设计。
- `docs/implementation/`：I1-I5 实现验证记录。

### 接口、数据库和 CI

- `contracts/api/openapi-first-slice.yaml`：第一切片完整 API 契约。
- `contracts/api/openapi-data-governance-v1.1.yaml`：完整数据治理 V1.1 设计契约。
- `contracts/api/openapi-data-governance-i5-runtime.yaml`：I5 实际已实现的运行时接口契约。
- `contracts/database/first-slice-schema-design.sql`：第一切片设计 SQL。
- `contracts/database/data-governance-v1.1-migration.sql`：数据治理 V1.1 设计迁移 SQL。
- `backend/src/main/resources/db/migration/`：实际 Flyway 迁移，当前包含 V1-V7。
- `.github/workflows/implementation-ci.yml`：后端、MySQL 8.4、Flyway、OpenAPI、前端测试和构建 CI。

### 正式代码

- `backend/`：Java 17、Spring Boot 3、Spring Security、JWT、MyBatis-Plus、Flyway 后端。
- `frontend/`：Vue 3、TypeScript、Vite、Element Plus、Pinia、Axios 前端。
- `docker-compose.yml`：本地 MySQL 8.4 运行配置。
- `prototype/`：早期低保真原型，不要把它当作正式前端实现。

## 6. 读取顺序

新对话接手时，建议严格按此顺序读取：

1. `PROJECT_CONTEXT_FOR_NEW_CHAT.md`
2. `HANDOFF.md`
3. `project-state.yaml`
4. `contracts/traceability-index.md`
5. `docs/implementation/i5-data-quality-discovery-verification.md`
6. `docs/design/data-governance-v1.1-technical-review-record.md`
7. `contracts/api/openapi-data-governance-i5-runtime.yaml`
8. `backend/src/test/java/com/batteryrecycling/traceability/i5/I5DataQualityDiscoveryIntegrationTest.java`
9. `frontend/src/views/i5-pages.test.ts`

如果要理解完整业务背景，再读取：

- `docs/business/c2-global-business-baseline.md`
- `docs/business/c3-first-business-slice.md`
- `docs/requirements/c4-first-slice-system-requirements.md`
- `docs/api/first-slice-api-design.md`
- `docs/database/first-slice-database-design.md`
- `docs/database/first-slice-data-dictionary.md`
- `docs/security/first-slice-security-design.md`

## 7. GitHub 能不能作为新对话的材料来源

可以。这个 GitHub 仓库适合提供完整源码、提交历史、分支和 CI 证据：

```text
https://github.com/dyabn/battery-recycling-traceability-system
```

但不要只给一句 GitHub 地址然后假定新对话一定会自动读完整仓库。最稳妥的方式是同时提供：

- GitHub 仓库地址；
- 分支名 `feature/first-slice-implementation`；
- 当前 HEAD 的完整提交号，用 `git rev-parse HEAD` 获取；
- 本文件和 `HANDOFF.md`；
- `project-state.yaml`、追踪索引、当前阶段验证记录和当前运行时 OpenAPI；
- 如果需要代码级工作，再附带 `backend/`、`frontend/`、`.github/` 和实际迁移目录。

GitHub 上的历史评审包不是新对话的首选上下文。评审包只用于复核某一个阶段；当前工作应优先读取仓库 HEAD 中的文档和代码。

## 8. 推荐打包内容

### 只需要让新对话了解项目

推荐打包以下文件：

```text
PROJECT_CONTEXT_FOR_NEW_CHAT.md
HANDOFF.md
README.md
project-state.yaml
contracts/traceability-index.md
contracts/change-log.md
contracts/open-questions.md
docs/business/
docs/requirements/
docs/design/
docs/database/
docs/api/
docs/security/
docs/deployment/
docs/implementation/
```

### 需要新对话继续 I5 评审或修复

在上面基础上增加：

```text
contracts/api/openapi-data-governance-i5-runtime.yaml
contracts/api/openapi-data-governance-v1.1.yaml
backend/src/main/java/
backend/src/main/resources/db/migration/
backend/src/main/resources/db/devdata/
backend/src/test/java/
frontend/src/
frontend/package.json
frontend/package-lock.json
frontend/vite.config.ts
.github/workflows/implementation-ci.yml
docker-compose.yml
```

### 推荐的 Git 打包命令

先提交本文件后，从仓库根目录执行：

```powershell
$packagePath = 'new-chat-project-context.zip'
if (Test-Path $packagePath) { Remove-Item -LiteralPath $packagePath }
git archive --format=zip --output=$packagePath HEAD `
  PROJECT_CONTEXT_FOR_NEW_CHAT.md `
  HANDOFF.md `
  README.md `
  project-state.yaml `
  contracts `
  docs `
  backend `
  frontend `
  .github `
  .codex `
  docker-compose.yml
Get-FileHash $packagePath -Algorithm SHA256
```

这个命令只打包 Git 已跟踪内容，不会带入 `node_modules/`、`target/`、`dist/`、`.git/` 和旧评审 ZIP。它也不会带入当前未跟踪的 `第二次作业/` 和 `第二次作业.zip`。

如果新对话只做文档分析，可以不带 `backend/` 和 `frontend/`，压缩包会更小；如果要继续编码或复核，建议保留它们。

## 9. 给新对话的启动提示词

把下面这段和 GitHub 地址或上下文压缩包一起提供：

```text
请先阅读仓库根目录 PROJECT_CONTEXT_FOR_NEW_CHAT.md、HANDOFF.md、project-state.yaml、contracts/traceability-index.md 和 docs/implementation/i5-data-quality-discovery-verification.md。

这是一个动力电池回收利用企业流转协同与追溯管理系统。C1-C4、技术设计 V1.0、数据治理需求/技术设计 V1.1、I0-I4 均已完成；当前处于 I5-data-quality-discovery 的 paused-for-review / 修改后复核状态。

先不要重复设计前置阶段，不要修改 Flyway V1-V6，不要关闭 I5，不要启动 I6。请先根据 project-state.yaml 和 I5 验证记录判断当前真实状态，再说明下一步需要用户确认什么或需要修复什么。
```

## 10. 新对话第一步必须做的检查

```powershell
cd D:\\ruanjiankaifajishu\\battery-recycling-traceability-system
git branch --show-current
git rev-parse HEAD
git status --short
python -c "import yaml; yaml.safe_load(open('project-state.yaml', encoding='utf-8')); print('project-state.yaml: OK')"
```

然后以 `project-state.yaml` 的当前值为准，不要以旧聊天消息、旧压缩包或旧评审结论覆盖仓库实际状态。

