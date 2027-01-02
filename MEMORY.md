# Oslo Tech Pty Ltd 官网架构备忘（MEMORY.md）

结论：本文件仅记录持久架构事实，不存放密钥、个人隐私或历史流水账。

## 持久架构事实

- **托管与域名**：GitHub 公开仓库 `jasonwagao-bit/oslo-tech-website`（`main` 分支）直连 Cloudflare Pages 根目录自动发布，主域名为 `https://oslo-tech.com`（含 `www` 子域与强制 HTTPS）。
- **设计体系**：视觉规范定义于 `DESIGN.md`（暖纸底色 `#faf9f5`、黑曜石正文 `#141413`、峡湾蓝链接 `#1e4d6b`、零阴影细线排版），全站五路由共用 `/styles.css` 与自托管 `/fonts/*.woff2` 字体。
- **安全与验真**：根目录 `_headers` 声明静态安全响应头与严格 CSP；提交前统一通过 `./verify` 执行泄密扫描、链接元数据核验与本地临时端口 HTTP 探针。
- **合规参考**：公开主体白名单以 `AGENTS.md` 为唯一基准；海外算力合规术语与防呆表见 `docs/enterprise-web-compliance-glossary.md`。
