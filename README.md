# FRP Admin - 多用户多节点管理系统

## 项目简介

FRP Admin 是一个基于 FRP（Fast Reverse Proxy）的多用户多节点管理系统，提供完整的内网穿透服务管理平台，支持多用户管理多个 FRP 节点，实现内网穿透服务的商业化运营。

## 技术栈

### 后端
- Go 1.21+
- Gin - Web 框架
- GORM - ORM
- MySQL 8.0+ - 主数据库
- Redis 6.0+ - 缓存
- Viper - 配置管理
- Zap - 日志
- JWT - 认证

### 前端
- Vue 3 + TypeScript
- Element Plus
- Vite

## 功能特性

- 多用户管理
- 多节点管理
- 隧道管理（TCP、UDP、HTTP、HTTPS、STCP 等）
- 套餐管理
- 订单管理
- 支付集成（微信、支付宝、易支付）
- 公告管理
- 新闻/文章管理
- 流量统计
- 系统监控

## 快速开始

### 环境要求

- Go 1.21+
- MySQL 8.0+
- Redis 6.0+
- Node.js 18+ (前端开发)

### 安装

```bash
# 克隆项目
git clone https://github.com/yourname/frp-admin.git
cd frp-admin

# 安装依赖
go mod download

# 配置
cp configs/config.yaml.example configs/config.yaml
# 编辑 config.yaml 配置数据库、Redis 等

# 运行数据库迁移
# TODO: 添加迁移命令

# 运行
make run
```

### 编译

```bash
# 编译所有平台
make build-all

# 仅编译当前平台
make build
```

## 项目结构

```
frp-admin/
├── cmd/                    # 应用入口
│   ├── server/            # 服务器入口
│   └── frpc-tool/         # 客户端工具
├── internal/              # 内部模块
│   ├── handler/          # HTTP 处理器
│   ├── service/          # 业务逻辑
│   ├── model/            # 数据模型
│   ├── repository/       # 数据访问
│   ├── middleware/       # 中间件
│   └── frp/              # FRP 集成
├── pkg/                   # 公共包
│   ├── config/           # 配置管理
│   ├── jwt/              # JWT 工具
│   ├── response/         # 响应格式
│   ├── logger/           # 日志工具
│   ├── utils/            # 工具函数
│   └── validator/        # 验证器
├── web/                   # 前端代码
│   ├── admin/            # 管理后台
│   └── user/             # 用户前台
├── configs/               # 配置文件
├── scripts/               # 脚本
├── docs/                  # 文档
└── migrations/            # 数据库迁移
```

## 开发

### 运行开发服务器

```bash
make dev
```

### 运行测试

```bash
make test
```

### 代码规范

```bash
# 格式化代码
make fmt

# 代码检查
make lint
```

## 部署

### 宝塔面板部署

参见 [部署文档](docs/deploy.md)

### Docker 部署

```bash
docker-compose up -d
```

## 文档

- [开发文档](../开发文档.md)
- [API 文档](docs/api.md)
- [部署文档](docs/deploy.md)

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！

## 联系方式

- 作者：Your Name
- 邮箱：your.email@example.com
- 网站：https://your-website.com
