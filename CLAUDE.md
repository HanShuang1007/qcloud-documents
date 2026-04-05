# CLAUDE.md — qcloud-documents

## Repository Overview

This is **Tencent Cloud's official documentation repository** (`qcloud-documents`). It contains ~42,000+ Markdown files covering technical documentation for Tencent Cloud products, APIs, and services. Content is primarily in **Chinese (Simplified)**.

## Directory Structure

```
qcloud-documents/
├── api/                  # API reference documentation (~20 categories)
│   ├── API 3.0/          # Structured API 3.0 docs (DTS, MySQL, VPC, etc.)
│   ├── API文档公用部分/    # Shared/common API documentation components
│   ├── 大数据与AI/        # Big Data & AI APIs
│   ├── 数据库/            # Database APIs
│   ├── 存储与CDN/         # Storage & CDN APIs
│   ├── 安全服务/          # Security service APIs
│   ├── 计算与网络/        # Compute & Network APIs
│   └── ...               # Other service-category API docs
├── product/              # Product documentation (~50 categories)
│   ├── 大数据与AI/        # Big Data & AI (largest: 106+ subdirectories)
│   ├── 数据库/            # Databases
│   ├── 安全服务/          # Security services
│   ├── 计算与网络/        # Compute & Networking
│   ├── 存储与CDN/         # Storage & CDN
│   ├── 容器/              # Containers
│   ├── 域名与网站/        # Domains & Websites
│   ├── 开发者工具/        # Developer tools
│   └── ...               # Other product categories
├── 产品/                  # Additional product category folder
├── 开发者资源/            # Developer resources
├── 接口说明/              # Interface documentation
└── .github/workflows/    # CI/CD (security check on PRs to master)
```

## File Formats and Conventions

### Primary format: Markdown (.md)
- All documentation content is written in Markdown
- Chinese filenames and directory names are standard (e.g., `创建PostgreSQL实例.md`)
- `_intl` suffix indicates international/English versions (e.g., `API 概览_intl.md`)

### Metadata files
- `_category_.json` — directory ordering metadata: `{"position": N}`
- `category_i18n.json` — internationalization metadata for API categories

### Naming conventions
- Directories use Chinese category names (e.g., `大数据与AI`, `云数据库`)
- `0-废弃文件` / `0废弃文档` — deprecated/archived content (prefix `0`)
- `_Drafts/` — draft content folders
- Numbered prefixes for ordering within some products (e.g., `1.产品简介`)

## Documentation Structure Patterns

### Product docs (`product/`) typically contain:
- **产品简介** — Product introduction
- **快速入门** — Quick start guide
- **操作指南** — User/operation guide
- **常见问题** — FAQ
- **最佳实践** — Best practices
- **购买指南** — Purchasing guide
- **动态与公告** — Updates & announcements

### API docs (`api/`) typically contain:
- **接口描述** — Interface description
- **请求** — Request format with syntax examples
- **响应** — Response format with JSON structures
- **错误码** — Error codes
- **实际示例** — Practical examples

## Markdown Style Guide

When editing or creating documentation:

- Use `##` for main sections, `###` for subsections
- Use blockquotes (`>`) for important notes, tips, and warnings
- Use Markdown tables for parameters, specifications, and error codes
- Images are hosted on Tencent Cloud CDN (`qcloudimg.tencent-cloud.cn`)
- Code blocks use triple backticks with language identifiers
- Cross-document links use absolute URLs to `cloud.tencent.com`

## CI/CD

- **Security check** runs on all PRs to `master` — scans for leaked secrets/keys
- Workflow: `.github/workflows/safety.yml`

## Git Workflow

- Primary branch: `master`
- PRs target `master` and must pass the security key check
- Commit messages typically start with `Update` or `Create` followed by the filename

## Key Guidelines for AI Assistants

1. **Language**: Documentation content is in Chinese. Maintain Chinese when editing existing docs. Use the same terminology as surrounding files.
2. **Do not change filenames** unless explicitly asked — many files are referenced by external systems.
3. **Preserve image URLs** — images use Tencent Cloud CDN hosting; do not alter image links.
4. **No build system** — this is a pure documentation repo with no package manager, build tools, or linting. Changes are Markdown-only.
5. **Respect directory hierarchy** — content is organized by service category > product > doc type. Place new files in the correct category path.
6. **Avoid committing secrets** — the CI pipeline checks for leaked keys. Never include API keys, tokens, or credentials.
7. **Large repo** — ~42,000+ files across 9,600+ directories. Use targeted searches rather than broad scans.
