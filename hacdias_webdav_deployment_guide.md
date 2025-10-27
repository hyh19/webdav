# Docker 部署 WebDAV 服务器方案

## 部署概述

本方案适用于个人使用/测试环境,使用 Docker 快速部署 WebDAV 服务器,支持基础的文件存储和访问功能。

## 部署步骤

### 1. 准备工作

创建项目目录结构:

```bash
mkdir -p ~/webdav-server/{data,config}
cd ~/webdav-server
```

目录说明:

- `data/`: WebDAV 文件存储目录
- `config/`: 配置文件存储目录

### 2. 创建配置文件

执行以下命令直接创建 `config.yml` 配置文件:

```bash
cat > ~/webdav-server/config/config.yml << 'EOF'
address: 0.0.0.0
port: 6065
directory: /data
permissions: CRUD
debug: false

log:
  format: console
  colors: true
  outputs:
    - stderr

users:
  - username: admin
    password: admin
    permissions: CRUD
EOF
```

配置说明:

- `port: 6065`: 服务监听端口
- `directory: /data`: 容器内数据目录(映射到宿主机 `data/` 目录)
- `permissions: CRUD`: 默认权限(创建、读取、更新、删除)
- `users`: 用户列表,默认用户名和密码均为 `admin`

**匿名访问配置（可选）:**

如需支持匿名只读访问,可使用以下配置:

```bash
cat > ~/webdav-server/config/config.yml << 'EOF'
address: 0.0.0.0
port: 6065
directory: /data
permissions: R
debug: false

log:
  format: console
  colors: true
  outputs:
    - stderr

users: []
EOF
```

配置说明:

- `users: []`: 空用户列表,无需认证即可访问
- `permissions: R`: 设置为只读权限,防止文件被修改或删除
- 匿名访问时无需输入用户名和密码,所有人都可以查看和下载文件

**重要说明:**

- 该配置将使所有人都能无认证访问文件
- 仅限在可信网络环境(如本地局域网)中使用
- 如需关闭匿名访问,恢复原有的 `users` 列表配置

**安全提示:** 匿名访问存在严重安全风险,建议仅在完全可信的内网环境中使用。公网环境下请务必使用账号密码认证。

验证配置文件已创建:

```bash
cat ~/webdav-server/config/config.yml
```

### 3. 拉取 Docker 镜像

```bash
docker pull ghcr.io/hacdias/webdav:latest
```

或使用 Docker Hub:

```bash
docker pull hacdias/webdav:latest
```

### 4. 启动容器

使用以下命令启动 WebDAV 服务:

```bash
docker run -d \
  --name webdav \
  -p 6065:6065 \
  -v ~/webdav-server/config/config.yml:/config.yml:ro \
  -v ~/webdav-server/data:/data \
  --restart unless-stopped \
  ghcr.io/hacdias/webdav:latest -c /config.yml
```

参数说明:

- `-d`: 后台运行
- `--name webdav`: 容器名称
- `-p 6065:6065`: 端口映射(宿主机:容器)
- `-v ~/webdav-server/config/config.yml:/config.yml:ro`: 挂载配置文件(只读)
- `-v ~/webdav-server/data:/data`: 挂载数据目录(读写)
- `--restart unless-stopped`: 自动重启策略
- `-c /config.yml`: 指定配置文件路径

### 5. 验证部署

检查容器状态:

```bash
docker ps | grep webdav
```

查看容器日志:

```bash
docker logs webdav
```

## 访问和使用

### 访问地址

如果使用账号密码认证:

- URL: `http://localhost:6065`
- 用户名: `admin`
- 密码: `admin`

如果使用匿名访问:

- URL: `http://localhost:6065`
- 无需输入用户名和密码(直接连接)

### 客户端连接示例

**macOS Finder:**

1. 打开 Finder
2. 按 `Cmd + K`
3. 输入: `http://localhost:6065`
4. 如果已配置匿名访问,可直接连接;否则输入用户名和密码

**Windows 资源管理器:**

1. 右键"此电脑" → "映射网络驱动器"
2. 输入: `http://localhost:6065`
3. 如果已配置匿名访问,可直接连接;否则输入用户名和密码

**Linux (davfs2):**

```bash
sudo mount -t davfs http://localhost:6065 /mnt/webdav
```

如需匿名访问,在提示输入用户名和密码时直接回车即可。

## 容器管理命令

```bash
# 停止容器
docker stop webdav

# 启动容器
docker start webdav

# 重启容器
docker restart webdav

# 删除容器
docker rm -f webdav

# 查看日志
docker logs -f webdav
```

## 安全建议

1. **修改默认密码**: 编辑 `config.yml`,将 `admin` 密码修改为强密码

2. **匿名访问安全考虑**: 如果启用了匿名访问(`users: []`),请注意以下安全事项:

   - **仅限可信网络**: 匿名访问应在安全的内网或本地环境中使用
   - **只读权限**: 确保全局权限设置为只读(`permissions: R`),防止未授权修改
   - **避免公网开放**: 不要在公网环境下启用匿名访问,否则任何人都可以访问您的文件
   - **监控访问**: 定期查看日志了解访问情况:

     ```bash
     docker logs webdav
     ```

3. **使用加密密码**: 使用 bcrypt 加密密码

   ```bash
   docker run --rm -it ghcr.io/hacdias/webdav:latest bcrypt
   ```

   然后将生成的加密密码更新到配置文件:

   ```yaml
   users:
     - username: admin
       password: "{bcrypt}$2y$10$..."
   ```

4. **限制访问**: 如果只在本地使用,可将 `address` 改为 `127.0.0.1`

## 故障排查

**端口被占用:**

```bash
# 检查端口占用
lsof -i :6065
# 或修改配置文件中的端口号
```

**权限问题:**

```bash
# 确保数据目录有正确的权限
chmod -R 755 ~/webdav-server/data
```

**容器无法启动:**

```bash
# 查看详细日志
docker logs webdav
```

## 参考资料

- 项目 GitHub: <https://github.com/hacdias/webdav>
- Docker Hub: <https://hub.docker.com/r/hacdias/webdav>
- WebDAV 协议: <https://en.wikipedia.org/wiki/WebDAV>
