# GLOSSARY

Domain terms and definitions for the 毛玻璃导航 (Glassmorphism Navigation) project.

## Core Terms

| Term | Definition |
|------|------------|
| 导航站 / Navigation site | A curated collection of website links organized by categories |
| 个人导航 / Personal navigation | User-specific navigation data, isolated from public navigation |
| 公共导航 / Public navigation | Shared navigation data visible to all unauthenticated users |
| 分类 / Category | A group of related links (e.g., "Search Engines", "AI Tools") |
| 链接 / Link | A single website entry with title, URL, description, and icon |
| 便签 / Sticky notes | Personal notes stored in cloud for cross-device sync |
| 书签导入 / Bookmark import | Import browser bookmarks (Chrome/Edge/Firefox HTML export) |

## Technical Terms

| Term | Definition |
|------|------------|
| Cloudflare Pages | Hosting platform for static sites and functions |
| Cloudflare KV | Key-value storage for user data persistence |
| _worker.js | Pages Functions handler for API and static file serving |
| 毛玻璃 / Glassmorphism | UI style using `backdrop-filter: blur()` for frosted glass effect |
| API_BASE | Base path for API endpoints (default: `/api`) |

## Architecture

- Pure frontend + Cloudflare Pages Functions (no separate backend server)
- Cloud storage via KV namespace binding `NAV_KV`
- Session management via `_cloudSession` in localStorage
- Password hashing via SHA-256 stored in KV

Add new terms here as the domain evolves.