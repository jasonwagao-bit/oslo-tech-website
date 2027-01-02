# Oslo Tech Pty Ltd 官网架构备忘（MEMORY.md）

本文件记录仓库的持久架构事实，不存放任何密钥、个人隐私或临时任务状态。

## 托管与发布架构

- **代码仓库**：GitHub 公开仓库 `jasonwagao-bit/oslo-tech-website`（默认分支 `main`）。
- **静态托管**：Cloudflare Pages，直接发布 `main` 分支根目录（`/`），零构建步骤。
- **迁移历史**：2026-12-28 由 GitHub Pages 迁移至 Cloudflare Pages 并移除旧 `CNAME`；根目录仍保留 0 字节 `.nojekyll` 兼容文件。
- **域名与安全**：Cloudflare 托管 DNS 并自动签发 HTTPS 证书，主域名为 `https://oslo-tech.com`（同时绑定 `www.oslo-tech.com`）。

## 站点结构与设计体系

- **五页合规门户**：
  - `/`（`index.html`）：企业首页，展示自研小模型云推理平台与多云 Spot/专享调度能力、企业 AI 系统、`Cleanista`、研发方向、工程实践与西澳公司主体台账。
  - `/trust/`（`trust/index.html`）：基础设施、安全与算力治理披露页（第一方自用承诺、严禁转租转卖、出口合规与供应商采购核验）。
  - `/privacy/`（`privacy/index.html`）：遵循澳大利亚 *Privacy Act 1988 (Cth)*、APPs 与 Google Play 政策的隐私政策。
  - `/data-deletion/`（`data-deletion/index.html`）：Google Play Console 要求的账号与数据删除指引。
  - `/terms/`（`terms/index.html`）：适用西澳大利亚州法律与澳大利亚消费者法（ACL）的服务条款。
- **设计系统**：定义于 `DESIGN.md`（“The Architectural Monograph”），全站共用 `styles.css`，采用暖纸底色（`#faf9f5`）、黑曜石正文（`#141413`）、峡湾蓝链接（`#1e4d6b`）与零阴影细线排版。
- **零外部依赖**：全部字体（`Newsreader`、`Plus Jakarta Sans`、`JetBrains Mono`）以 WOFF2 形式自托管于 `/fonts/`，不引入任何第三方追踪脚本或外部字体 CDN。

## 公开信息边界

- 唯一允许发布的公司注册信息、办公地址、邮政地址与官方邮箱（`jason@oslo-tech.com`、`admin@oslo-tech.com`）以 `AGENTS.md` 为准。
- 严禁向本公开仓库写入个人住址、证件号、税务号、本机私有路径或任何凭据。
