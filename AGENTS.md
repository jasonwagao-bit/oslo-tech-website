# Oslo Tech Pty Ltd 官网项目规范（AGENTS.md）

本仓库托管 **Oslo Tech Pty Ltd** 官方网站与合规披露页面。所有协作者与智能体修改代码前，必须遵守以下规则。

## 1. 部署架构与域名

- 代码仓库：GitHub 公开仓库 `jasonwagao-bit/oslo-tech-website`（`main` 分支）。
- 托管方式：Cloudflare Pages 静态托管，连接 `main` 分支根目录（`/`）自动发布。
- DNS 与 TLS 证书：由 Cloudflare 托管（自动签发并续期 HTTPS 证书，强制跳转 HTTPS）。
- 官方主域名：`https://oslo-tech.com`（同时绑定 `https://www.oslo-tech.com`）。
- 构建要求：纯静态 HTML 与 CSS，零构建步骤。
- 仓库页面结构：
  - `index.html`：官方首页（服务能力、公司治理信息、联系方式）。
  - `privacy/index.html`：隐私政策（`/privacy/`，遵循澳大利亚 *Privacy Act 1988 (Cth)* 与 Google Play 政策）。
  - `data-deletion/index.html`：账号与数据删除说明页（`/data-deletion/`，满足 Google Play Console 数据删除链接要求）。
  - `terms/index.html`：服务条款（`/terms/`，适用西澳大利亚州法律与澳大利亚消费者法）。
  - `styles.css`：全站共享样式表。

## 2. 隐私与合规红线（强制执行）

本仓库为公开仓库。提交代码或文档前，必须核查以下内容：

- 仅允许使用以下公开企业信息：
  - 法定名称：`Oslo Tech Pty Ltd`（ASIC 注册名 `OSLO TECH PTY LTD`）
  - 企业编号：`ACN 641 506 087` | `ABN 18 641 506 087`
  - 注册办公地址：`Unit 1, 174 Hampden Road, Nedlands, WA 6009, Australia`
  - 邮政地址：`PO Box 3452, Broadway Nedlands, WA 6009, Australia`
  - 官方联系邮箱：`jason@oslo-tech.com`（商务与项目接洽）、`admin@oslo-tech.com`（公司治理、隐私与合规事务）
- 严禁检索、复制、写入或提交以下敏感信息：
  - 任何个人居住街道地址。
  - 税务识别号（TFN）、护照信息、驾照信息或个人身份证明。
  - 私密凭据、API 密钥、客户未公开数据或内部底价账本。

## 3. 变更验证清单

每次修改后，推送到 `main` 分支前必须完成以下检查：

1. 检查全部内部链接（`/privacy/`、`/data-deletion/`、`/terms/`、页内锚点与样式文件）均有效。
2. 检查全部新增与修改文件，确认不含个人住址或敏感标识字段。
3. 保持页面响应式布局与可访问对比度，不引入第三方追踪脚本或外部冗余依赖。
