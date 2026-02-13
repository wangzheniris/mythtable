# MythTable 技术决策记录

> 记录关键技术选型的原因和权衡

---

## TDR-001: 产品形态选择 PWA Web

**决策**：先做移动端优先的响应式 Web 应用（PWA），而非原生 App

**原因**：
1. 独立开发者，一套代码覆盖所有平台
2. 快速迭代验证，无需等待应用商店审核
3. 分发便捷，URL 即可访问
4. TRPG 核心体验不依赖原生能力
5. PWA 可实现离线访问和桌面图标

**权衡**：
- 放弃：极致的原生体验、推送通知（Web Push 可部分替代）
- 获得：开发速度、迭代灵活性

**后续**：验证成功后可考虑用 Capacitor 包装为原生 App

---

## TDR-002: 前端框架选择 Next.js

**决策**：使用 Next.js 14 (App Router)

**原因**：
1. React 生态成熟，组件库丰富
2. App Router 支持 Server Components，首屏更快
3. API Routes 可做轻量后端，减少部署复杂度
4. Vercel 部署零配置
5. TypeScript 一等支持

**备选方案对比**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| Next.js | 全栈、生态好、部署简单 | 学习曲线 |
| Remix | 数据加载优雅 | 生态较小 |
| Vite + React | 轻量、快速 | 需自建 SSR/后端 |
| Vue/Nuxt | 上手简单 | 个人更熟悉 React |

---

## TDR-003: 地图渲染选择 Konva.js

**决策**：MVP 阶段使用 Konva.js，后续可迁移到 Pixi.js

**原因**：
1. 纯 Canvas 2D，兼容性最好
2. 事件系统完善（拖拽开箱即用）
3. React 集成好（react-konva）
4. 学习成本低
5. 足够满足 MVP 需求

**对比**：

| 方案 | 适合场景 | MVP 适合度 |
|------|----------|-----------|
| Konva.js | 交互式图形、编辑器 | ⭐⭐⭐⭐⭐ |
| Pixi.js | 游戏、动画、高性能 | ⭐⭐⭐⭐ |
| Three.js | 3D 场景 | ⭐⭐ |
| Unity WebGL | 复杂 3D 游戏 | ⭐ |

**迁移路径**：Konva 和 Pixi 概念相似，如需性能优化可低成本迁移

---

## TDR-004: 实时通信选择 Socket.io

**决策**：使用 Socket.io 实现房间内实时通信

**原因**：
1. 成熟稳定，文档完善
2. 自动 fallback（WebSocket → Long Polling）
3. 房间（Room）概念内置
4. 断线重连内置
5. 与 Next.js 集成方案成熟

**备选**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| Socket.io | 成熟、功能全 | 包体稍大 |
| Pusher | 托管服务、零运维 | 收费、依赖第三方 |
| Ably | 同上 | 同上 |
| 原生 WebSocket | 最轻量 | 需自己处理重连、房间 |

---

## TDR-005: 数据库选择 PostgreSQL + Prisma

**决策**：PostgreSQL 作为主数据库，Prisma 作为 ORM

**原因**：
1. PostgreSQL：关系型、JSONB 支持、性能好
2. Prisma：类型安全、迁移工具好、开发体验佳
3. Railway 提供托管 PostgreSQL
4. 数据结构明确（角色卡、房间、用户），适合关系型

**数据模型复杂度**：
- 用户、角色卡、房间之间有明确关系
- 聊天记录可以用 JSONB 存储
- 不需要 MongoDB 的 schema-less 特性

---

## TDR-006: AI 集成选择 Claude API

**决策**：使用 Anthropic Claude API 进行场景生成

**原因**：
1. 长文本生成质量高
2. 中文支持好
3. API 稳定
4. 上下文窗口大，适合放入规则书参考

**Prompt 策略**：
1. System Prompt 包含 COC 世界观和规则摘要
2. 用户输入关键词 → 生成结构化 JSON
3. 温度参数设为 0.7-0.8（创意与一致性平衡）

**成本控制**：
- 场景生成按需触发，非实时
- 缓存常见模板
- 设置每日生成上限

---

## TDR-007: 语音方案选择 Agora / LiveKit

**决策**：使用 Agora（声网）或 LiveKit

**对比**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| Agora | 国内体验好、文档中文 | 收费 |
| LiveKit | 开源可自建、WebRTC | 需要服务器 |
| Daily.co | 简单易用 | 国内速度一般 |

**建议**：
- 国内用户为主 → Agora
- 海外用户为主 → LiveKit 自建
- MVP 阶段先用 Agora 免费额度测试

---

## TDR-008: 部署架构

**决策**：

```
Frontend + API Routes  →  Vercel
WebSocket Server       →  Railway / Fly.io
PostgreSQL            →  Railway / Supabase
Redis (可选)           →  Upstash
```

**原因**：
1. Vercel 对 Next.js 优化最好
2. WebSocket 需要长连接，用独立服务
3. Railway 一键部署 PostgreSQL
4. 初期免费额度足够

**成本预估（MVP 阶段）**：
- Vercel: 免费
- Railway: ~$5/月
- Agora: 免费额度内
- Claude API: ~$10-20/月

---

## 决策变更记录

| 日期 | 决策 | 变更内容 | 原因 |
|------|------|----------|------|
| - | - | - | - |
