# MythTable MVP 功能规格

> 版本：0.1.0 | 规则系统：COC 7版

## 产品定位

**一句话描述**：AI 辅助的在线 COC 跑团工具

**目标用户**：
- KP（守秘人）：想要更轻松地准备和主持模组
- PL（玩家）：想要便捷的线上跑团体验

**核心差异化**：AI 场景生成（而非手动准备所有内容）

---

## 功能规格

### 1. 角色卡系统

#### 1.1 数据模型

```typescript
interface COCCharacter {
  // 基础信息
  id: string;
  userId: string;
  name: string;
  occupation: string;
  age: number;
  gender: string;
  birthplace: string;
  residence: string;
  portrait?: string;  // 头像 URL
  
  // 基础属性 (3d6*5 或 2d6+6*5)
  characteristics: {
    str: number;  // 力量
    con: number;  // 体质
    siz: number;  // 体型
    dex: number;  // 敏捷
    app: number;  // 外貌
    int: number;  // 智力
    pow: number;  // 意志
    edu: number;  // 教育
    luck: number; // 幸运
  };
  
  // 衍生属性
  derived: {
    hp: number;      // 生命值 = (CON + SIZ) / 10
    maxHp: number;
    mp: number;      // 魔法值 = POW / 5
    maxMp: number;
    san: number;     // 理智值 = POW
    maxSan: number;  // 99 - 克苏鲁神话技能
    mov: number;     // 移动力
    db: string;      // 伤害加值
    build: number;   // 体格
  };
  
  // 技能
  skills: Record<string, number>;  // 技能名 -> 点数
  
  // 背景故事
  backstory: {
    description: string;
    ideology: string;
    significantPeople: string;
    meaningfulLocations: string;
    treasuredPossessions: string;
    traits: string;
  };
  
  // 装备
  equipment: string[];
  
  // 状态
  status: 'alive' | 'unconscious' | 'dying' | 'dead' | 'insane';
  
  createdAt: Date;
  updatedAt: Date;
}
```

#### 1.2 功能点

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 随机生成属性 | P0 | 按 COC 7版规则 |
| 手动调整属性 | P0 | 带合法性校验 |
| 职业选择 | P1 | 影响职业技能点 |
| 技能点分配 | P0 | 职业技能 + 兴趣技能 |
| 背景故事填写 | P2 | 可选 |
| 头像上传 | P1 | 用于 Token |
| 角色卡导出 | P2 | PDF 格式 |

---

### 2. 房间系统

#### 2.1 数据模型

```typescript
interface Room {
  id: string;
  code: string;         // 6位房间码
  name: string;
  hostId: string;       // KP 用户ID
  password?: string;    // 可选密码
  maxPlayers: number;   // 2-8
  status: 'waiting' | 'playing' | 'ended';
  
  // 房间设置
  settings: {
    isPublic: boolean;
    allowSpectators: boolean;
    voiceEnabled: boolean;
  };
  
  createdAt: Date;
  updatedAt: Date;
}

interface RoomMember {
  id: string;
  roomId: string;
  userId: string;
  characterId?: string;  // 绑定的角色卡
  role: 'kp' | 'player' | 'spectator';
  isOnline: boolean;
  joinedAt: Date;
}
```

#### 2.2 功能点

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 创建房间 | P0 | |
| 房间码加入 | P0 | 6位字母数字 |
| 邀请链接 | P0 | 可分享的 URL |
| 在线状态 | P0 | 实时显示 |
| 踢出玩家 | P1 | KP 权限 |
| 房间设置 | P1 | |

---

### 3. 骰子系统

#### 3.1 指令格式

```
基础骰: /r 1d100, /r 3d6, /r 1d10+5
技能检定: /rc 60 (目标值60的检定)
奖励骰: /rb 60 (带奖励骰)
惩罚骰: /rp 60 (带惩罚骰)
理智检定: /san 1/1d6 (成功损失1点，失败损失1d6)
对抗检定: /vs (发起对抗)
```

#### 3.2 检定结果

| 结果 | 条件 | 显示 |
|------|------|------|
| 大成功 | 骰出 01 | 🎉 大成功！|
| 极难成功 | ≤ 目标值/5 | ⭐ 极难成功 |
| 困难成功 | ≤ 目标值/2 | ✨ 困难成功 |
| 成功 | ≤ 目标值 | ✅ 成功 |
| 失败 | > 目标值 | ❌ 失败 |
| 大失败 | 骰出 96-100 且失败 | 💀 大失败！|

---

### 4. 地图系统

#### 4.1 功能点

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 上传地图背景 | P0 | 支持 jpg/png |
| 网格覆盖 | P1 | 可开关、可调密度 |
| 缩放平移 | P0 | 鼠标滚轮+拖拽 |
| 玩家 Token | P0 | 显示角色头像 |
| Token 拖拽 | P0 | 玩家控制自己的 |
| Token 同步 | P0 | 实时广播位置 |
| NPC Token | P1 | KP 添加和控制 |
| 文字标注 | P2 | |

#### 4.2 技术约束

- 地图最大尺寸：4096 x 4096 px
- 单张图片最大：5MB
- Token 尺寸：40-80px

---

### 5. AI 场景生成

#### 5.1 输入输出

**输入**（KP 提供）：
```
模组类型：调查/战斗/社交
时代背景：1920s / 现代 / 其他
主题关键词：古宅、失踪、邪教...
场景数量：1-5
```

**输出**：
```typescript
interface GeneratedScene {
  title: string;
  description: string;      // 场景描述（可读给玩家）
  privateNotes: string;     // KP 笔记（隐藏）
  npcs: {
    name: string;
    description: string;
    attitude: string;
    secrets: string;
  }[];
  clues: {
    location: string;
    content: string;
    skillRequired?: string;
  }[];
  possibleEvents: string[];
}
```

#### 5.2 功能点

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 场景生成 | P0 | 基于关键词 |
| 场景编辑 | P0 | KP 可修改 |
| 场景发布 | P0 | 展示给玩家 |
| 重新生成 | P1 | 不满意可重试 |
| 场景模板 | P2 | 保存常用设定 |

---

### 6. 聊天与语音

#### 6.1 文字聊天

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 公共聊天 | P0 | 所有人可见 |
| 私聊 | P1 | KP 与单个玩家 |
| 骰子结果 | P0 | 自动插入 |
| 表情 | P2 | |

#### 6.2 语音（Milestone 6）

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 房间语音 | P0 | 8人同时 |
| 静音 | P0 | 自己 |
| 音量调节 | P1 | |
| 说话指示 | P1 | 显示谁在说话 |

---

## 非功能需求

### 性能

| 指标 | 目标 |
|------|------|
| 首屏加载 | < 3s |
| 骰子响应 | < 200ms |
| Token 同步延迟 | < 500ms |
| 同时在线 | 支持 100 房间 |

### 兼容性

| 平台 | 支持程度 |
|------|----------|
| Chrome (Desktop) | 完全支持 |
| Firefox (Desktop) | 完全支持 |
| Safari (Desktop) | 基本支持 |
| Chrome (Mobile) | 完全支持 |
| Safari (iOS) | 基本支持 |

### 安全

- 用户认证必须
- 房间密码加密存储
- API Rate Limiting
- 输入内容 XSS 防护

---

## 暂不实现（Out of Scope）

以下功能在 MVP 中**不做**：

- DND 5E 规则
- 动态光照 / 战争迷雾
- 3D 骰子动画
- 模组市场
- 付费功能
- 原生 App
- 多语言
