# ZhuaTech LegalAI · 知华 AI 法务审查平台

## 审查任务台账与执行历史

通过正式工作台下达、查询和反馈审查任务。进度取自真实数据；按部门隔离，提交支持回执重放与并发冲突检查。详情关联同部门同编号的核算异常。主管可暂停执行、调整数量与截止日、记录原因并恢复，历史回执保留提交时的进度。升级依次执行 Flyway 至 V4。[操作和回执说明](docs/EXECUTION.md)。

## 责任上限与保障覆盖情景：异常处理与独立复核

在 [专项核算工作台](docs/REVIEW-DESK.md) 查看结果，选择异常条目登记、修正和提交复核。列明补充保险凭证和责任上限核对记录。支持退回重提、逾期筛选和逐版查阅，提交人不能复核自己的记录。执行核算不写库，确认登记后保存选中记录及处置历史。升级需执行 Flyway V2。

## 本次升级：责任上限与保障覆盖情景

按合同金额倍数或固定金额计算责任上限，与保险有效覆盖及预期敞口比较；不输出法律有效性结论。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

**单独执行核算**时：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 本次功能更新：合同条款版本差异

按条款编号对比新增、删除、实质变更和仅排版变更，提供修改前后文本及摘要；不作法律有效性判断。 登录后从「业务计算工具」进入，支持真实后端校验与结果导出。详见[接口、示例与边界说明](docs/AI_BUSINESS_UPGRADE_20261023.md)。本次不改变既有许可及联系方式。

[简体中文](README.md) | [English](README.en.md)

为企业法务提供合同预审、条款比对、风险清单、义务追踪和法律知识检索能力。

由 **上海如静知华信息科技有限公司（知华科技）** 发布维护。官网：[https://www.zhuatech.cn/](https://www.zhuatech.cn/)。

![Java 21](https://img.shields.io/badge/Java-21-6b5146) ![Vue 3](https://img.shields.io/badge/Vue-3-42b883) ![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1) ![License](https://img.shields.io/badge/license-Non--Commercial-ae7d4f)

## 合同审查不应只剩一个风险分数

为企业法务提供合同预审、条款比对、风险清单、义务追踪和法律知识检索能力。

每个风险都关联原始条款、审查口径、修改建议、责任人和最终决策，便于形成可追踪的法务工作底稿。

## 功能全景

- 管理端：企业合同风险控制台、任务台账、计划排期、规则模板、审核决策、资源监控和运营分析。
- H5 工作台：我的任务、资料查询、智能处理、人工反馈、证据查看和问题升级。
- AI 参考能力：`ContractReviewService` 提供“合同条款风险预审”的确定性实现，可替换为企业自有模型。
- 工程能力：JWT 权限、JPA、Flyway、MySQL、演示数据、Docker Compose、响应式 Vue 3 前端。

## 页面预览

### 合同风险控制台

![合同风险控制台](docs/images/legalai-admin.png)

### 合同审核员 H5

![合同审核员 H5](docs/images/legalai-h5.png)

演示账号：管理端 `planner / Demo@2026`，H5 端 `operator / Demo@2026`。截图和演示数据均为虚构内容。

## 本地运行

```bash
cd frontend
npm install
npm run dev:demo
```

浏览器访问 `http://localhost:5173`。后端使用 Java 21、Spring Boot 与 MySQL 8，完整容器方式：

```bash
cp .env.example .env
docker compose up --build
```

Java 包名为 `cn.zhuatech.legalai`，数据库名为 `zhuatech_legalai`。API 摘要见 [docs/api.md](docs/api.md)。

## 使用许可与商业授权

本工程仅限个人学习、研究和非商业技术交流，**不得商用**。企业内部生产使用、SaaS、私有化部署、客户交付、收费培训、品牌替换或商业分发，须事先取得上海如静知华信息科技有限公司书面授权。详细条款见 [LICENSE](LICENSE)。

需要  AI 法务审查平台 私有化部署、模型接入、系统集成或深度定制，请访问[知华科技官网](https://www.zhuatech.cn/)，也可扫码咨询：

| 产品与方案咨询 | 深度开发定制 |
| --- | --- |
| ![微信咨询二维码一](docs/images/zhuatech-wechat-consulting.png) | ![微信咨询二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

SEO：AI法务系统、合同审查、条款风险、法律知识库、Java合同管理源码、知华科技、上海如静知华信息科技有限公司。

## 合同条款偏差

新增 `POST /api/legalai/insights/clause-deviation`，检查责任上限、自动续约、适用法律、数据保护、单方解除和非标条款，输出 `ACCEPT`、`NEGOTIATE` 或 `BLOCK`。

## 企业级 AI 法务审查治理

新增 `POST /api/enterprise/legalai/legal-review-governance`，覆盖来源引用、条款追溯、模型版本、幻觉风险、法域、保密、法律特权和最终审批，返回 `ACCEPT / COUNSEL_REVIEW / BLOCKED`。详见 [AI 法务治理说明](docs/ENTERPRISE_LEGAL_AI_GOVERNANCE.md)。

## 输入对照与版本化快照

在既有「责任上限与保障覆盖情景」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。
