<h1 align="center">TabHub</h1>
<p align="center">一个美观、实用的个人书签导航网站</p>
<p align="center">
  <img src="https://img.shields.io/badge/Vue-3.x-4FC08D?logo=vue.js" alt="Vue">
  <img src="https://img.shields.io/badge/Express-4.x-000000?logo=express" alt="Express">
  <img src="https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma" alt="Prisma">
  <img src="https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss" alt="Tailwind">
  <img src="https://img.shields.io/badge/Docker-Supported-2496ED?logo=docker" alt="Docker">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## ✨ 功能特性

| 功能 | 说明 |
|------|------|
| 🏠 站点导航 | 按分类展示书签，支持关键词搜索 |
| 📁 分类管理 | 多级分类结构，支持拖拽排序 |
| 🔗 站点管理 | 增删改查站点，支持 Excel 批量导入 |
| 🎨 自动获取图标 | 添加站点时自动抓取 favicon 并转存到本地 |
| 🌙 暗色模式 | 亮色/暗色主题一键切换 |
| ✨ 粒子背景 | Canvas 粒子动画动态背景 |
| 🔐 后台管理 | JWT 登录鉴权，分类/站点/设置统一管理 |
| ⚙️ 站点个性化 | 自定义 Logo、站点名称 |
| 📱 响应式布局 | 完美适配桌面端和移动端 |

## 🛠 技术栈

| 层级 | 技术 |
|------|------|
| 前端框架 | Vue 3 + Vite |
| 状态管理 | Pinia |
| 路由 | Vue Router |
| UI 框架 | Tailwind CSS + Element Plus |
| 后端框架 | Express.js |
| ORM | Prisma |
| 数据库 | SQLite |
| 认证 | JWT + bcryptjs |
| 部署 | Docker + Docker Compose + Nginx |

## 📁 项目结构

```
tab/
├── client/                    # 前端（Vue 3 + Vite）
│   ├── src/
│   │   ├── api/               # API 请求封装
│   │   ├── composables/       # 组合式函数
│   │   ├── router/            # 路由配置
│   │   ├── stores/            # Pinia 状态管理
│   │   └── views/             # 页面组件
│   ├── nginx.conf             # 生产环境 Nginx 配置
│   └── Dockerfile
├── server/                    # 后端（Express + Prisma）
│   ├── prisma/
│   │   ├── schema.prisma      # 数据模型
│   │   └── seed.js            # 种子数据
│   ├── src/
│   │   ├── middlewares/       # 中间件（JWT 认证）
│   │   ├── routes/            # 路由
│   │   ├── services/          # 服务层（图标抓取等）
│   │   └── index.js           # 应用入口
│   ├── uploads/               # 上传文件存储
│   └── Dockerfile
└── docker-compose.yml         # Docker 编排
```

## 🚀 快速开始

> **环境要求：** Node.js >= 18

### 本地开发

```bash
# 1. 启动后端
cd server
npm install
npm run dev          # → http://localhost:3001

# 2. 启动前端（新开终端）
cd client
npm install
npm run dev          # → http://localhost:5173
```

> 前端已配置 Vite 代理，`/api/*` 请求自动转发到后端 `3001` 端口。

### 初始化管理员账号

```bash
cd server
npm run db:seed
```

默认管理员账号：`qidabaobei` / `qidabaobei123`

### Docker 一键部署

```bash
docker compose up -d
```

访问 `http://<服务器IP>:8080` 即可使用。

## 📡 API 概览

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|:--:|
| POST | `/api/auth/login` | 用户登录 | |
| GET | `/api/health` | 健康检查 | |
| GET | `/api/categories` | 获取分类列表 | |
| POST | `/api/categories` | 创建分类 | ✅ |
| PUT | `/api/categories/:id` | 更新分类 | ✅ |
| DELETE | `/api/categories/:id` | 删除分类 | ✅ |
| GET | `/api/sites` | 获取站点列表 | |
| POST | `/api/sites` | 创建站点 | ✅ |
| PUT | `/api/sites/:id` | 更新站点 | ✅ |
| DELETE | `/api/sites/:id` | 删除站点 | ✅ |
| POST | `/api/icons/fetch` | 抓取网站图标 | ✅ |
| GET | `/api/settings` | 获取站点设置 | |
| PUT | `/api/settings` | 更新站点设置 | ✅ |
| POST | `/api/upload` | 上传文件 | ✅ |

## 📄 License

MIT
