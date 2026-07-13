# blog

Go 语言博客练习项目：基于 Gin + GORM 的 RESTful API，支持用户认证、文章与评论、文件上传（本地 / 阿里云 OSS），以及按 IP 的固定窗口限流。

## 技术栈

| 类别 | 选型 |
|------|------|
| Web 框架 | [Gin](https://github.com/gin-gonic/gin) |
| ORM | [GORM](https://gorm.io/) + MySQL |
| 认证 | JWT（`golang-jwt/jwt/v5`） |
| 密码 | bcrypt |
| 日志 | logrus |
| 对象存储 | 本地磁盘 / 阿里云 OSS SDK |

## 功能概览

- **用户认证**：注册、登录、获取个人资料；密码自动哈希；JWT（默认 24 小时过期）
- **文章**：创建 / 更新 / 删除（需登录且仅作者可改删）；公开列表与详情（分页）
- **评论**：登录后发表评论；公开按文章拉取评论列表（分页）
- **文件存储**：统一 `Storage` 接口，支持本地目录与阿里云 OSS（上传 / 下载 / 删除）
- **API 限流**：固定窗口，每个 IP 每分钟最多 100 次请求
- **中间件**：请求日志、Recovery、全局 panic 处理

## 目录结构

```
blog/
├── cmd/main.go          # 应用入口
├── config/              # 数据库、上传存储初始化
├── controllers/         # 业务处理器（auth / post / comment / upload）
├── middleware/          # JWT 鉴权、限流、日志、错误处理
├── models/              # User / Post / Comment
├── routes/              # 路由注册
├── storage/             # 本地与 OSS 存储实现
├── utils/               # JWT、统一响应
├── migrate/             # 独立迁移入口（可选）
└── scripts/             # 辅助脚本
```

## 环境要求

- Go 1.25+
- MySQL 5.7+ / 8.x（需先创建空库，例如 `golang_blog`）

## 快速开始

### 1. 配置环境变量

在项目根目录创建 `.env`（已加入 `.gitignore`，勿提交密钥）：

```env
# 服务
PORT=8080
JWT_SECRET=请替换为足够长的随机字符串

# MySQL
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=golang_blog

# 文件存储：local | oss
STORAGE=local
FAILEPATH=./uploads

# 当 STORAGE=oss 时填写
OSS_URL=oss-cn-hangzhou.aliyuncs.com
OSS_ACCESS_KEY=
OSS_KEY_SECRET=
OSS_BUCKET_NAME=
```

> 说明：`FAILEPATH` 为代码中使用的环境变量名（本地存储根目录）。  
> 当前 `cmd/main.go` 中 `godotenv.Load` 使用了绝对路径，若本机路径不同，请改成项目根目录的 `.env`，或改为 `godotenv.Load()` 从工作目录加载。

### 2. 安装依赖并运行

```bash
go mod tidy
go run ./cmd/main.go
```

启动成功后默认监听 `http://localhost:8080`。健康检查：

```bash
curl http://localhost:8080/health
```

应用启动时会通过 GORM `AutoMigrate` 自动创建 / 更新 `users`、`posts`、`comments` 表。

## API 一览

基础路径：`/api/v1`  
需要登录的接口请在请求头携带：`Authorization: Bearer <token>`

### 认证

| 方法 | 路径 | 鉴权 | 说明 |
|------|------|------|------|
| POST | `/api/v1/auth/register` | 否 | 注册（username ≥3、email、password ≥6） |
| POST | `/api/v1/auth/login` | 否 | 登录，返回 JWT 与用户信息 |
| GET | `/api/v1/profile` | 是 | 当前用户资料 |

### 文章

| 方法 | 路径 | 鉴权 | 说明 |
|------|------|------|------|
| GET | `/api/v1/post` | 否 | 文章列表，`page` / `page_size` |
| GET | `/api/v1/post/:id` | 否 | 文章详情（含评论） |
| POST | `/api/v1/posts` | 是 | 创建文章 |
| PUT | `/api/v1/posts/:id` | 是 | 更新自己的文章 |
| DELETE | `/api/v1/posts/:id` | 是 | 删除自己的文章 |

### 评论

| 方法 | 路径 | 鉴权 | 说明 |
|------|------|------|------|
| POST | `/api/v1/post/:post_id/comments` | 是 | 发表评论 |
| GET | `/api/v1/comments/post/:post_id` | 否 | 评论列表，`page` / `page_size` |

### 文件

| 方法 | 路径 | 鉴权 | 说明 |
|------|------|------|------|
| POST | `/api/v1/file/upload` | 否 | `multipart/form-data`，字段名 `file` |
| GET | `/api/v1/file/download/:filename` | 否 | 下载文件 |
| DELETE | `/api/v1/file/delete/:filename` | 否 | 删除文件 |

### 统一响应格式

多数业务接口返回：

```json
{
  "code": 200,
  "message": "success",
  "data": {}
}
```

限流触发时返回 HTTP `429`，提示请求过于频繁。

## 示例请求

**注册**

```bash
curl -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","email":"alice@example.com","password":"secret1"}'
```

**登录**

```bash
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"secret1"}'
```

**创建文章**

```bash
curl -X POST http://localhost:8080/api/v1/posts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"title":"Hello","content":"第一篇文章"}'
```

**上传文件**

```bash
curl -X POST http://localhost:8080/api/v1/file/upload \
  -F "file=@./demo.txt"
```

## 后续可扩展

当前 README 对应已实现能力；原笔记中计划/已落地的方向包括：

1. API 限流（固定窗口，已实现）
2. 文件系统（本地 / OSS，已实现）
