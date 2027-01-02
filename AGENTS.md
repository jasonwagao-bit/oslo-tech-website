# Oslo Tech Pty Ltd 官网项目规范（AGENTS.md）

本仓库托管 **Oslo Tech Pty Ltd** 官方网站与合规披露页面。所有协作者与智能体修改代码前，必须遵守以下规则。

## 1. 部署架构与域名

- 代码仓库：GitHub 公开仓库 `jasonwagao-bit/oslo-tech-website`（`main` 分支）。
- 托管方式：Cloudflare Pages 静态托管，连接 `main` 分支根目录（`/`）自动发布。
- DNS 与 TLS 证书：由 Cloudflare 托管（自动签发并续期 HTTPS 证书，强制跳转 HTTPS）。
- 官方主域名：`https://oslo-tech.com`（同时绑定 `https://www.oslo-tech.com`）。
- 构建要求：纯静态 HTML 与 CSS，零构建步骤。
- 仓库页面与核心文件结构：
  - `index.html`：官方首页（自研小模型云推理平台与多云调度、企业 AI 系统、隐私优先应用、研发方向、工程实践与公司治理信息）。
  - `trust/index.html`：信任与算力治理披露页（`/trust/`，第一方自用算力承诺、严禁转租转卖声明、混合专享与 Spot 调度采购原则及企业核验入口）。
  - `privacy/index.html`：隐私政策（`/privacy/`，遵循澳大利亚 *Privacy Act 1988 (Cth)* 与 Google Play 政策）。
  - `data-deletion/index.html`：账号与数据删除说明页（`/data-deletion/`，满足 Google Play Console 数据删除链接要求）。
  - `terms/index.html`：服务条款（`/terms/`，适用西澳大利亚州法律与澳大利亚消费者法）。
  - `styles.css` 与 `DESIGN.md`：全站共享样式表与视觉设计规范（自托管 `/fonts/*.woff2` 字体与 `favicon.svg`）。
  - `robots.txt` 与 `sitemap.xml`：搜索引擎抓取与站点地图配置。

## 2. 隐私与合规红线（强制执行）

本仓库为公开仓库。提交代码或文档前，必须核查以下内容：

- 仅允许使用以下公开企业信息：
  - 法定名称：`Oslo Tech Pty Ltd`（ASIC 注册名 `OSLO TECH PTY LTD`）
  - 企业编号：`ACN 641 506 087` | `ABN 18 641 506 087`
  - 注册办公地址：`Unit 1, 174 Hampden Road, Nedlands, WA 6009, Australia`
  - 邮政地址：`PO Box 3452, Broadway Nedlands, WA 6009, Australia`
  - 官方联系邮箱：`jason@oslo-tech.com`（商务与项目接洽）、`admin@oslo-tech.com`（公司治理、隐私与合规事务）
- 严禁检索、复制、写入或提交以下敏感信息：
  - 任何个人居住街道地址或本机私人目录路径。
  - 税务识别号（TFN）、护照信息、驾照信息或个人身份证明。
  - 私密凭据、API 密钥、客户未公开数据或内部底价账本。
- 必须维护 `.gitignore`，确保 `.env`、`.env.*`、`.zcode/`、`.DS_Store` 及本地数据库临时文件不会误入公开提交。

## 3. Orca 协同与质量回归规范

### 3.1 `orca worktree` 课题隔离

- `main` 分支连接 Cloudflare Pages 自动发布。开展首页改版、产品发布文案实验或合规条款修订时，必须先创建独立子工作树，避免直接污染 `main`：
  - 使用 `orca worktree create --name <课题名> --json` 新建隔离分支与工作树。
  - 同一仓库的所有 worktree 共享同一个 `git stash`。暂存未完成工作时，必须使用本地 WIP commit，严禁裸执行 `git stash pop`、`git stash drop` 或 `git stash clear`。
  - 节点变更后，通过 `orca worktree set --worktree active --comment '<不超过40字现况>' --json` 更新工作区侧边栏卡片备注。
  - 课题合并入 `main` 且工作区干净后，由项目负责人决定归档或清理子工作树。智能体不得擅自删除子工作树，也不得未经授权执行 `git push`。

### 3.2 `orca browser` 本地与线上视觉及链接回归

每次调整页面结构、样式或合入发布前，必须使用 Orca 内置浏览器执行可视化与链接回归：

- **本地预览验收**：在仓库根目录启动本地静态服务（如 `python3 -m http.server <port>`），执行 `orca browser tab create --url http://127.0.0.1:<port>/ --json`，依次检查 `/`、`/trust/`、`/privacy/`、`/data-deletion/` 与 `/terms/`。
- **线上回归验收**：推送发布后访问 `https://oslo-tech.com/` 及三个合规子页，核实 HTTPS 跳转、页面内容更新与全部页内锚点及外链可达。
- **零追踪与零报错检查**：运行 `orca browser console --page <id> --limit 50` 与 `orca browser network --page <id> --limit 50`，确认控制台无报错，字体均从本站 `/fonts/` 自托管加载，且无任何第三方追踪请求。
- **响应式与设计规范检查**：结合 `orca browser screenshot` / `full-screenshot` 与 `orca browser viewport --width 390 --height 844 --scale 3 --mobile`，核对桌面端与移动端在 `860px` 断点下的单栏折叠、无横向溢出与对比度，确保符合 `DESIGN.md` 约束。

## 4. 变更验证清单

每次修改后，提交并推送到 `main` 分支前必须完成以下检查：

1. 检查全部内部链接（`/privacy/`、`/data-deletion/`、`/terms/`、页内锚点、字体与样式文件）均有效；如果页面内容发生变更，同步核查 `sitemap.xml` 的 `lastmod` 日期。
2. 检查全部新增与修改文件及 `git diff`，确认不含个人住址、本机私密路径、密钥或敏感标识字段。
3. 使用 `orca browser` 完成桌面端与移动端渲染检查，保持响应式布局与可访问对比度，不引入第三方追踪脚本或外部冗余依赖。
