# Supabase Docker 部署项目总结

## 项目概述

本项目是基于 Docker Compose 的 Supabase 自托管部署方案，提供完整的后端即服务（BaaS）功能栈。

## 问题诊断与解决历程

### 初始问题

**时间：** 2026-05-03

**症状：**
- `supabase-analytics` (logflare) 容器无法启动
- 容器状态显示 `health: starting` 但持续失败
- 多个服务（storage、auth、realtime、vector、pooler）不断重启

### 根本原因分析

通过日志分析发现两个关键问题：

1. **网络隔离问题（初期）：**
   ```
   tcp connect (db:5434): non-existing domain - :nxdomain
   ```
   - 临时数据库容器 `supabase-db-tmp` 在错误的网络（bridge）中
   - 其他服务在 `supabase_default` 网络中
   - 服务无法通过主机名 `db:5434` 解析数据库

2. **数据库认证失败（核心问题）：**
   ```
   FATAL 28P01 (invalid_password) password authentication failed for user "supabase_admin"
   ```
   - 数据库中 `supabase_admin` 用户密码与 `.env` 配置不匹配
   - `postgres` 用户不是超级用户（`rolsuper = f`），无法修改保留角色
   - `roles.sql` 初始化脚本未包含 `supabase_admin` 密码设置

### 解决方案

**采取的措施：**

1. **停止所有服务：**
   ```bash
   docker compose down
   ```

2. **备份并删除旧数据库：**
   ```bash
   mv volumes/db/data volumes/db/data.old.20260503_202613
   ```

3. **重新初始化数据库：**
   ```bash
   docker compose up -d
   ```
   - 触发数据库完全重新初始化
   - 使用 `.env` 中的正确密码创建所有用户
   - 所有服务成功连接数据库

### 最终状态

✅ **所有核心服务正常运行：**

| 服务名称 | 状态 | 功能 |
|---------|------|------|
| supabase-db | healthy | PostgreSQL 数据库 |
| supabase-analytics | healthy | 日志分析服务 (Logflare) |
| supabase-auth | healthy | 用户认证服务 (GoTrue) |
| supabase-storage | healthy | 文件存储服务 |
| supabase-meta | healthy | 数据库元数据 API |
| supabase-rest | running | REST API (PostgREST) |
| supabase-realtime | starting | 实时订阅服务 |
| supabase-pooler | healthy | 连接池 (Supavisor) |
| supabase-kong | healthy | API 网关 |
| supabase-studio | healthy | Web 管理界面 |
| supabase-imgproxy | healthy | 图片处理服务 |
| supabase-edge-functions | running | Edge Functions 运行时 |

⚠️ **已知问题：**
- `supabase-vector` 容器持续重启（不影响核心功能）

## 技术架构

### 服务组件

```
┌─────────────────────────────────────────────────────────┐
│                    Kong API Gateway                      │
│                   (Port: 8000/8443)                      │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┼────────────┬──────────────┐
        │            │            │              │
   ┌────▼───┐  ┌────▼────┐  ┌───▼────┐   ┌─────▼─────┐
   │ Studio │  │  Auth   │  │  REST  │   │  Storage  │
   │  Web   │  │ GoTrue  │  │PostgREST│   │    API    │
   └────────┘  └─────────┘  └────────┘   └───────────┘
                     │            │              │
                ┌────┴────────────┴──────────────┴────┐
                │      PostgreSQL Database (5434)      │
                │         + Supavisor Pooler           │
                └──────────────────────────────────────┘
```

### 端口映射

- **8000**: HTTP API 入口（Kong）
- **8443**: HTTPS API 入口（Kong）
- **5434**: PostgreSQL 数据库（内部）
- **6543**: 连接池事务端口（内部）

### 数据持久化

```
volumes/
├── db/
│   ├── data/           # PostgreSQL 数据目录
│   ├── init/           # 初始化脚本
│   ├── roles.sql       # 用户角色定义
│   ├── jwt.sql         # JWT 配置
│   └── webhooks.sql    # Webhook 配置
├── storage/            # 文件存储
├── functions/          # Edge Functions
└── logs/              # 日志文件
```

## 配置说明

### 环境变量配置

**关键配置项：**

1. **数据库配置：**
   - `POSTGRES_PASSWORD`: 所有数据库用户的统一密码
   - `POSTGRES_PORT`: 5434（避免与系统 PostgreSQL 冲突）
   - `POSTGRES_HOST`: db（Docker 网络内部主机名）

2. **安全密钥：**
   - `JWT_SECRET`: JWT 令牌签名密钥
   - `ANON_KEY`: 匿名访问密钥
   - `SERVICE_ROLE_KEY`: 服务角色密钥（绕过 RLS）
   - `VAULT_ENC_KEY`: 数据加密密钥

3. **访问配置：**
   - `SUPABASE_PUBLIC_URL`: http://localhost:8000
   - `DASHBOARD_USERNAME`: supabase
   - `DASHBOARD_PASSWORD`: 管理界面密码

### 安全注意事项

⚠️ **生产环境部署前必须修改：**

1. 所有密码和密钥（使用强随机值）
2. `DASHBOARD_PASSWORD`（默认为 123456）
3. 配置 HTTPS 证书
4. 启用防火墙规则
5. 配置 SMTP 邮件服务
6. 设置备份策略

## 使用指南

### 启动服务

```bash
cd /part6/supabase/docker
docker compose up -d
```

### 停止服务

```bash
docker compose down
```

### 查看日志

```bash
# 查看所有服务日志
docker compose logs -f

# 查看特定服务日志
docker compose logs -f supabase-analytics
```

### 访问管理界面

打开浏览器访问：http://localhost:8000

### 数据库连接

```
Host: localhost
Port: 5434
Database: postgres
User: postgres
Password: [.env 中的 POSTGRES_PASSWORD]
```

### 重置数据库

```bash
docker compose down
rm -rf volumes/db/data
docker compose up -d
```

## 备份策略

### 已创建的备份

- **位置：** `backup_20260503_202853/`
- **内容：**
  - 所有 docker-compose 配置文件
  - 数据库初始化 SQL 脚本
  - 项目文档

### 定期备份建议

```bash
# 备份数据库
docker exec supabase-db pg_dump -U postgres postgres > backup_$(date +%Y%m%d).sql

# 备份存储文件
tar -czf storage_backup_$(date +%Y%m%d).tar.gz volumes/storage/

# 备份配置
cp .env .env.backup.$(date +%Y%m%d)
```

## 故障排查

### 常见问题

1. **容器无法启动：**
   - 检查端口占用：`netstat -tulpn | grep -E '8000|5434'`
   - 查看容器日志：`docker logs <container_name>`

2. **数据库连接失败：**
   - 验证 `.env` 中的 `POSTGRES_PASSWORD`
   - 确认数据库容器健康：`docker ps | grep supabase-db`

3. **服务持续重启：**
   - 检查依赖服务状态
   - 查看详细错误日志

### 诊断命令

```bash
# 查看所有容器状态
docker ps -a --filter "name=supabase"

# 检查网络连接
docker network inspect supabase_default

# 验证数据库用户
docker exec supabase-db psql -U postgres -c "\du"
```

## 技术栈版本

- **PostgreSQL**: 15.8.1.085
- **Kong**: 3.9.1
- **GoTrue**: v2.186.0
- **PostgREST**: v14.8
- **Storage API**: v1.48.26
- **Realtime**: v2.76.5
- **Studio**: 2026.04.27
- **Logflare**: 1.36.1
- **Edge Runtime**: v1.71.2

## 项目文件结构

```
/part6/supabase/docker/
├── docker-compose.yml          # 主配置文件
├── docker-compose.*.yml        # 可选扩展配置
├── .env                        # 环境变量（敏感信息）
├── .env.example                # 环境变量模板
├── .gitignore                  # Git 忽略规则
├── PROJECT_SUMMARY.md          # 本文档
├── README.md                   # 官方说明文档
├── CHANGELOG.md                # 版本变更日志
├── reset.sh                    # 重置脚本
├── volumes/                    # 数据持久化目录
│   ├── db/                     # 数据库数据
│   ├── storage/                # 文件存储
│   ├── functions/              # Edge Functions
│   └── logs/                   # 日志文件
├── backup_*/                   # 备份目录
├── dev/                        # 开发环境配置
├── tests/                      # 测试脚本
└── utils/                      # 工具脚本
```

## 维护建议

1. **定期更新镜像：**
   ```bash
   docker compose pull
   docker compose up -d
   ```

2. **监控磁盘空间：**
   - 数据库数据目录
   - 存储文件目录
   - Docker 日志

3. **日志轮转：**
   - 配置 Docker 日志驱动
   - 定期清理旧日志

4. **安全审计：**
   - 定期更新密钥
   - 审查访问日志
   - 检查安全补丁

## 相关资源

- **官方文档**: https://supabase.com/docs/guides/self-hosting/docker
- **GitHub 仓库**: https://github.com/supabase/supabase
- **社区支持**: https://github.com/supabase/supabase/discussions

## 更新日志

### 2026-05-03
- ✅ 解决数据库认证问题
- ✅ 重新初始化数据库
- ✅ 所有核心服务正常运行
- ✅ 创建项目文档和备份
- ⚠️ vector 服务待修复

---

**文档版本**: 1.0
**最后更新**: 2026-05-03 20:29
**维护者**: AI Assistant
