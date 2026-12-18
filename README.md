---
title: Nav
emoji: 🦀
colorFrom: purple
colorTo: yellow
sdk: docker
pinned: false
short_description: 一个现代化的导航网站项目，提供简洁美观的导航界面和强大的后台管理系统,快速访问常用网站和工具
app_port: 3000
---

# Nav-item - 个人导航站

## 项目简介

一个现代化的导航网站项目，提供简洁美观的导航界面和强大的后台管理系统,快速访问常用网站和工具,代码来源于[eooce](https://github.com/eooce),在此基础上改为CF部署网站

## 🛠️ 技术栈

- Vue 3 + Node.js

## ✨ 主要功能

### 前端功能

- 🏠 **首页导航**：美观的卡片式导航界面
- 🔍 **聚合搜索**：支持 Google、百度、Bing、GitHub、站内搜索
- 📱 **响应式设计**：完美适配桌面端和移动端
- 🎨 **现代化UI**：采用渐变背景和毛玻璃效果
- 🔗 **友情链接**：支持友情链接展示
- 📢 **广告位**：支持左右两侧广告位展示

### 后台管理功能

- 👤 **用户管理**：管理员登录、用户信息管理
- 📋 **栏目管理**：主菜单和子菜单的增删改查
- 🃏 **卡片管理**：导航卡片的增删改查
- 📢 **广告管理**：广告位的增删改查
- 🔗 **友链管理**：友情链接的增删改查
- 📊 **数据统计**：登录时间、IP等统计信息

### 技术特性

- 🔐 **JWT认证**：安全的用户认证机制
- 🗄️ **SQLite数据库**：轻量级数据库，无需额外配置
- 📤 **文件上传**：支持图片上传功能
- 🔍 **搜索功能**：支持站内搜索和外部搜索
- 📱 **移动端适配**：完美的移动端体验

## ⚙️ 环境变量及配置说明

### 环境变量

| 变量名 | 变量值 | 非空 |
| :---: | :---: | :---: |
| ADMIN_USERNAME | 管理员用户名（默认: admin） | FALSE |
| ADMIN_PASSWORD | 管理员密码（默认: 123456） | FALSE |
| JWT_SECRET | 令牌密钥 | FALSE |

## 🚀 部署指南

### 源代码部署

#### 1. 克隆项目

```bash
git clone https://github.com/jmh9966/nav-item.git
cd nav-item
```

#### 2. 安装后端依赖

```bash
npm install
```

#### 3. 构建前端

```bash
cd web && npm install && npm run build
```

#### 4. 启动后端服务

```bash
# 在项目根目录
cd ..
# 初始化本地 D1 数据库
npx wrangler d1 execute nav-db --local --file=./sql/文件.sql
# 启动
npx wrangler pages dev web/dist --d1=nav-db=2a5977ca-60c1-4fc6-b2ed-a9e5a964e992
```

#### 6. 访问应用

- 前端地址：http://localhost:3000
- 后台管理：http://localhost:3000/admin
- 默认管理员账号：admin / 123456

### CF部署

```bash
# 初始化远程（生产）数据库
npx wrangler d1 execute nav-db --remote --file=./xxx.sql
# 创建远程项目
npx wrangler pages project create nav
# 设置生产环境密钥
npx wrangler pages secret put JWT_SECRET --project-name nav
# 部署 Pages 项目
npx wrangler pages deploy web/dist --project-name nav
```

## 🤝 贡献指南

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 👨‍💻 作者

**eooce** - [GitHub](https://github.com/eooce)

## 🙏 致谢

感谢所有为这个项目做出贡献的开发者！

---

⭐ 如果这个项目对你有帮助，请给它一个星标！