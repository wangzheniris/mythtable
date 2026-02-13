# MythTable 🎲

> AI-Powered Online TRPG Platform | 在线跑团工具

MythTable 是一个支持多人在线跑团的 Web 应用，核心特色是 **AI 辅助场景生成**。

## ✨ 核心功能（MVP）

- **角色卡系统** - COC 7版规则，支持属性随机生成与手动调整
- **房间系统** - 创建/加入房间，最多支持 8 名玩家
- **地图与 Token** - 简易 2D 地图，可拖拽角色 Token
- **骰子系统** - 支持 COC 常用骰子指令（1d100, 技能检定等）
- **AI 场景生成** - 基于模组大纲自动生成场景描述和事件

## 🛠️ 技术栈

| 层级 | 技术选型 |
|------|----------|
| 前端 | Next.js 14 + React + TypeScript |
| 样式 | Tailwind CSS |
| 地图渲染 | Konva.js (Canvas 2D) |
| 后端 | Next.js API Routes + Socket.io |
| 数据库 | PostgreSQL + Prisma |
| AI | Claude API |
| 部署 | Vercel + Railway |

## 📁 项目结构

```
mythtable/
├── docs/                   # 项目文档
│   ├── ROADMAP.md         # 开发路线图
│   ├── MVP_SPEC.md        # MVP 功能规格
│   └── TECH_DECISIONS.md  # 技术决策记录
├── src/
│   ├── app/               # Next.js App Router
│   ├── components/        # React 组件
│   ├── lib/               # 工具函数
│   ├── hooks/             # 自定义 Hooks
│   └── types/             # TypeScript 类型
├── prisma/                # 数据库 Schema
└── public/                # 静态资源
```

## 🚀 快速开始

```bash
# 安装依赖
pnpm install

# 配置环境变量
cp .env.example .env.local

# 启动开发服务器
pnpm dev
```

## 📋 开发进度

查看 [ROADMAP.md](./docs/ROADMAP.md) 了解详细开发计划。

## 📄 License

MIT
