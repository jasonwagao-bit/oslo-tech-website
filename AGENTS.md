# Oslo Tech Pty Ltd 官网项目规范（AGENTS.md）

结论：本仓库为公开生产代码库，`main` 分支直连线上自动发布。一切改动必须在隔离工作树完成并通过 `./verify` 一键验真，严禁擅自外推远端。

## 1. 架构与语言基线

- 公开仓库 `jasonwagao-bit/oslo-tech-website` 的 `main` 分支连接 Cloudflare Pages 根目录自动发布至 `https://oslo-tech.com`（含 `www` 子域，Cloudflare 托管 DNS 与强制 HTTPS）。
- 全站保持纯静态 HTML 与 CSS、自托管 `/fonts/*.woff2` 字体及零构建步骤，禁止引入第三方追踪脚本或外部 CDN。
- 代码注释与对外网页保持地道专业英文；面向负责人的中文文档与汇报遵循 ASD-STE100 规范。

## 2. 公开企业白名单与零泄密红线

- 对外仅允许披露以下法定企业信息：
  - 法定名称：`Oslo Tech Pty Ltd`（ASIC 注册名 `OSLO TECH PTY LTD`）
  - 企业编号：`ACN 641 506 087` | `ABN 18 641 506 087`
  - 注册办公地址：`Unit 1, 174 Hampden Road, Nedlands, WA 6009, Australia`
  - 邮政地址：`PO Box 3452, Broadway Nedlands, WA 6009, Australia`
  - 官方联系邮箱：`jason@oslo-tech.com`（商务与基础设施）、`admin@oslo-tech.com`（治理、隐私与合规）
- 严禁写入个人住址、本机路径、内网与组网地址、税号（TFN）、证件号、内部底价、未公开客户数据或密钥；`.gitignore` 与泄密门禁由 `./verify` 强制执行。
- 海外算力术语与官网防呆规范见 `docs/enterprise-web-compliance-glossary.md`。

## 3. Orca 课题隔离与协同纪律

- 如果开展复杂改版或文案调整，开工前先用两句话复述本次目标与唯一真卡点。
- 修改前执行 `orca worktree create --name <课题名> --json` 建立隔离子工作树，避免污染 `main`。
- 各工作树共享 `git stash`；暂存未完成工作必须用本地 WIP 提交，严禁裸执行 `git stash pop`、`drop` 或 `clear`。
- 节点变更后执行 `orca worktree set --worktree active --comment '<不超过40字现况>' --json` 更新卡片状态。
- 未经负责人明确授权，严禁删除子工作树、合并 `main`、执行 `git push` 或触发云端部署。

## 4. 一键验真、视觉回归与五要素交付契约

- 每次修改后必须运行 `./verify`（自动执行静态泄密扫描、链接锚点与元数据校验、临时端口 HTTP 端到端探针）；页面内容变更时同步更新 `sitemap.xml` 的 `lastmod` 日期。
- 页面结构或样式变更须用 `orca browser` 访问本地 `localhost:<port>` 检查全部五个路由，确认控制台零报错、零外部请求，且桌面端与 `390x844` 移动端（`860px` 单栏断点）符合 `DESIGN.md`；获准发布后再核验 `https://oslo-tech.com/` 线上可达性。
- 结项汇报必须完整交付以下五要素：
  - 本次目标与唯一真卡点；
  - 明确通过与失败判定标准；
  - 运行 `./verify` 的真实终端输出；
  - 改动文件清单与影响范围；
  - 零泄密核验结果与未擅自外推远端确认。
