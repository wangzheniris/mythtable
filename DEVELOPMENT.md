# MythTable 本地开发指南

## 环境要求

- Node.js 18+
- pnpm 8+
- PostgreSQL 15+ (或使用 Docker)

## 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/YOUR_USERNAME/mythtable.git
cd mythtable
```

### 2. 安装依赖

```bash
pnpm install
```

### 3. 配置环境变量

```bash
cp .env.example .env.local
```

编辑 `.env.local`：

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/mythtable"

# Auth (NextAuth.js)
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key"  # 运行 openssl rand -base64 32 生成

# Google OAuth (可选，MVP 阶段可以先用邮箱登录)
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

# Claude API
ANTHROPIC_API_KEY=""
```

### 4. 启动数据库 (Docker)

```bash
docker run --name mythtable-db \
  -e POSTGRES_USER=mythtable \
  -e POSTGRES_PASSWORD=mythtable \
  -e POSTGRES_DB=mythtable \
  -p 5432:5432 \
  -d postgres:15
```

### 5. 初始化数据库

```bash
pnpm prisma migrate dev
```

### 6. 启动开发服务器

```bash
pnpm dev
```

访问 http://localhost:3000

---

## 常用命令

```bash
# 开发
pnpm dev              # 启动开发服务器
pnpm build            # 构建生产版本
pnpm start            # 启动生产服务器

# 数据库
pnpm prisma studio    # 打开数据库 GUI
pnpm prisma migrate dev    # 运行迁移
pnpm prisma generate  # 生成 Prisma Client

# 代码质量
pnpm lint             # 运行 ESLint
pnpm format           # 运行 Prettier
pnpm typecheck        # TypeScript 类型检查
```

---

## 项目结构

```
mythtable/
├── src/
│   ├── app/                 # Next.js App Router
│   │   ├── (auth)/         # 认证相关页面
│   │   ├── (game)/         # 游戏相关页面
│   │   ├── api/            # API Routes
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── ui/             # 基础 UI 组件
│   │   ├── character/      # 角色卡组件
│   │   ├── room/           # 房间组件
│   │   ├── map/            # 地图组件
│   │   └── dice/           # 骰子组件
│   ├── lib/
│   │   ├── db.ts           # Prisma Client
│   │   ├── auth.ts         # NextAuth 配置
│   │   ├── socket.ts       # Socket.io 客户端
│   │   ├── dice.ts         # 骰子解析器
│   │   └── ai.ts           # Claude API
│   ├── hooks/              # 自定义 Hooks
│   └── types/              # TypeScript 类型
├── prisma/
│   └── schema.prisma       # 数据库 Schema
├── public/                 # 静态资源
└── docs/                   # 项目文档
```

---

## 开发规范

### Git Commit 格式

```
<type>(<scope>): <subject>

type: feat | fix | docs | style | refactor | test | chore
scope: character | room | map | dice | ai | auth | ...
```

示例：
```
feat(character): 添加 COC 属性随机生成
fix(map): 修复 Token 拖拽边界问题
docs: 更新 README
```

### 分支策略

```
main        # 生产环境
└── dev     # 开发环境
    ├── feat/character-card
    ├── feat/room-system
    └── fix/token-sync
```

---

## 常见问题

### Q: Prisma migrate 报错？

确保 PostgreSQL 正在运行，并且 DATABASE_URL 配置正确。

### Q: 如何重置数据库？

```bash
pnpm prisma migrate reset
```

### Q: Socket.io 连接失败？

开发环境下 Next.js 和 Socket.io 需要特殊配置，参考 `src/pages/api/socket.ts`。
