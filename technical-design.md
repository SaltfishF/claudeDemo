# 轻量任务管理系统 - 技术设计文档

## 1. 系统架构设计

### 1.1 三层架构设计
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│    前端层        │    │    业务逻辑层    │    │    数据访问层    │
│   (WebApp)      │◄──►│   (WebService)   │◄──►│      (DB)       │
│                 │    │                  │    │                 │
│ - React/Vue.js  │    │ - Node.js/Express│    │ - SQLite        │
│ - TypeScript    │    │ - API路由        │    │ - 数据模型      │
│ - 状态管理      │    │ - 业务逻辑       │    │ - 数据操作      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### 1.2 技术组件
- **前端框架**: React 18+ 或 Vue 3+
- **后端框架**: Node.js/Express 或 Python/FastAPI
- **数据库**: SQLite 3.x
- **认证方式**: JWT Token
- **API风格**: RESTful API

## 2. 数据库设计

### 2.1 实体关系图 (ERD)
```
用户 (users) ────┐
                │
                ├─── 任务 (tasks) ────┐
                │                     │
                └─── 团队 (teams) ──── 团队成员 (team_members)
```

### 2.2 数据库表结构

#### 2.2.1 用户表 (users)
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    display_name VARCHAR(100),
    avatar_url VARCHAR(255),
    role VARCHAR(20) DEFAULT 'user', -- 'admin', 'user', 'guest'
    is_active BOOLEAN DEFAULT 1,
    last_login DATETIME,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### 2.2.2 任务表 (tasks)
```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'in_progress', 'completed', 'cancelled'
    priority VARCHAR(10) DEFAULT 'medium', -- 'low', 'medium', 'high', 'urgent'
    due_date DATETIME,
    progress_percent INTEGER DEFAULT 0,
    assignee_id INTEGER REFERENCES users(id),
    creator_id INTEGER REFERENCES users(id) NOT NULL,
    team_id INTEGER REFERENCES teams(id),
    tags VARCHAR(500), -- JSON格式存储标签
    estimated_hours INTEGER,
    actual_hours INTEGER,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 索引优化
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_priority ON tasks(priority);
CREATE INDEX idx_tasks_due_date ON tasks(due_date);
CREATE INDEX idx_tasks_assignee ON tasks(assignee_id);
CREATE INDEX idx_tasks_team ON tasks(team_id);
```

#### 2.2.3 团队表 (teams)
```sql
CREATE TABLE teams (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    logo_url VARCHAR(255),
    created_by INTEGER REFERENCES users(id) NOT NULL,
    is_active BOOLEAN DEFAULT 1,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### 2.2.4 团队成员表 (team_members)
```sql
CREATE TABLE team_members (
    team_id INTEGER REFERENCES teams(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(20) DEFAULT 'member', -- 'owner', 'admin', 'member'
    joined_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (team_id, user_id)
);

CREATE INDEX idx_team_members_user ON team_members(user_id);
```

#### 2.2.5 任务评论表 (task_comments)
```sql
CREATE TABLE task_comments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    task_id INTEGER REFERENCES tasks(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id),
    content TEXT NOT NULL,
    parent_comment_id INTEGER REFERENCES task_comments(id), -- 支持回复
    is_edited BOOLEAN DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_comments_task ON task_comments(task_id);
CREATE INDEX idx_comments_user ON task_comments(user_id);
```

#### 2.2.6 附件表 (attachments)
```sql
CREATE TABLE attachments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    task_id INTEGER REFERENCES tasks(id) ON DELETE CASCADE,
    file_name VARCHAR(255) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    file_size INTEGER,
    mime_type VARCHAR(100),
    uploaded_by INTEGER REFERENCES users(id),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_attachments_task ON attachments(task_id);
```

## 3. API 设计

### 3.1 认证API
- `POST /api/auth/login` - 用户登录
- `POST /api/auth/register` - 用户注册
- `POST /api/auth/logout` - 用户登出
- `POST /api/auth/refresh` - 刷新Token

### 3.2 用户API
- `GET /api/users/profile` - 获取用户信息
- `PUT /api/users/profile` - 更新用户信息
- `GET /api/users` - 获取用户列表（管理员）

### 3.3 任务API
- `GET /api/tasks` - 获取任务列表（支持筛选、分页）
- `POST /api/tasks` - 创建新任务
- `GET /api/tasks/:id` - 获取任务详情
- `PUT /api/tasks/:id` - 更新任务
- `DELETE /api/tasks/:id` - 删除任务
- `POST /api/tasks/:id/comments` - 添加评论

### 3.4 团队API
- `GET /api/teams` - 获取用户所属团队
- `POST /api/teams` - 创建团队
- `GET /api/teams/:id` - 获取团队详情
- `PUT /api/teams/:id` - 更新团队信息
- `POST /api/teams/:id/members` - 添加团队成员

## 4. 安全设计

### 4.1 认证机制
- JWT Token认证
- Token过期时间：24小时
- Refresh Token机制
- 密码加密：bcrypt

### 4.2 权限控制
- 基于角色的访问控制 (RBAC)
- 接口级别的权限验证
- 数据级别的权限过滤

### 4.3 数据安全
- SQL注入防护
- XSS攻击防护
- CSRF保护
- 输入数据验证和清理

## 5. 性能优化

### 5.1 数据库优化
- 合理使用索引
- 查询优化
- 分页查询
- 连接池配置

### 5.2 前端优化
- 代码分割和懒加载
- 图片压缩和优化
- 缓存策略
- 请求合并

### 5.3 后端优化
- API响应缓存
- 数据库查询优化
- 异步处理
- 负载均衡（未来扩展）

## 6. 部署架构

### 6.1 开发环境
- 本地SQLite数据库
- 前后端分离开发
- 热重载开发服务器

### 6.2 生产环境
- 单服务器部署
- Nginx反向代理
- PM2进程管理
- 文件系统存储

### 6.3 监控和日志
- 应用日志记录
- 错误监控
- 性能监控
- 访问日志

## 7. 扩展性考虑

### 7.1 数据库扩展
- 支持迁移到PostgreSQL/MySQL
- 数据迁移方案
- 备份和恢复策略

### 7.2 功能扩展
- 插件架构设计
- Webhook支持
- 第三方集成接口
- 移动端APP支持

## 8. 测试策略

### 8.1 单元测试
- 后端API单元测试
- 业务逻辑测试
- 数据库操作测试

### 8.2 集成测试
- API集成测试
- 端到端测试
- 权限测试

### 8.3 性能测试
- 负载测试
- 压力测试
- 并发测试