## 1. 安装 Docker 和 Docker Compose

下面是 Docker 官方的 apt 安装方法，Ubuntu 和 Debian 都适用：

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
. /etc/os-release
curl -fsSL "https://download.docker.com/linux/$ID/gpg" | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/$ID $VERSION_CODENAME stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

检查是否可用：

```bash
docker --version
docker compose version
sudo docker run --rm hello-world
```

> 🔒 **安全提示**：加入 `docker` 用户组的用户等同于拥有 root 权限。只把你信任的管理账号加进去。



## 2. （内存不足 2GB 时）添加虚拟内存

构建镜像时 Next.js 会占用较多内存。1GB 内存的服务器构建可能出现 `Killed`。先查看：

```bash
free -h
```

看 `Mem:` 一行的 `total`。**不足 2GB 且 `Swap:` 为 0 的话**，添加 2GB 虚拟内存（内存够用的可以跳过本步）：

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

**应该看到** `Swap:` 一行变成 `2.0Gi`。



## 3. 创建配置文件 `.env`

`.env` 里保存**域名、站长账号密码和各种密钥**。下面这条命令会**自动生成**随机的密钥和站长密码，这里只需要改一项域名。

在 `PurpleMoon-main` 目录里，**整段复制**执行：

```bash
cd /opt/purplemoon
APW=$(openssl rand -base64 15 | tr -dc 'A-Za-z0-9' | head -c 16)   # 站长密码，记下来
RPW=$(openssl rand -hex 24)                                        # Redis 密码，只用一次变量
{
  echo "USERNAME=admin"
  echo "PASSWORD=$APW"
  echo "AUTH_SECRET=$(openssl rand -hex 32)"
  echo "CRON_SECRET=$(openssl rand -hex 32)"
  echo "REDIS_PASSWORD=$RPW"
  echo "REDIS_URL=redis://:$RPW@purplemoon-redis:6379"
  echo "DOMAIN=domain.com"
  echo "ENABLE_REGISTER=false"
} > .env
chmod 600 .env
echo "站长密码: $APW"    # 只显示这一次，抄走后不要留在任何文件里
```

要点：REDIS_URL 里的密码和 REDIS_PASSWORD 必须同源（用同一个 $RPW 变量拼），否则应用连 Redis 报 WRONGPASS。

---

## 4. 创建 `docker-compose.yml` 和 `Caddyfile`

所有密钥通过 env_file 注入，compose 里不写任何 ${变量} 插值。应用 CPU 限额按机器实际可用核数填，1 核机填 0.8,核心数增加这里的值也应增加，否则不会增加性能。

### 4.1 `docker-compose.yml`

```bash
cat > docker-compose.yml <<'EOF'
services:
  purplemoon:
    image: ghcr.io/purplesat/purplemoon:pmdc-v2
    container_name: purplemoon
    restart: unless-stopped
    depends_on:
      purplemoon-redis:
        condition: service_healthy
    env_file:
      - .env
    environment:
      - NEXT_PUBLIC_STORAGE_TYPE=redis
      - TRUST_X_FORWARDED_FOR=true
      - TRUSTED_PROXY_HOPS=1
      - COOKIE_SECURE=true
    networks:
      - frontend
      - backend
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp
    mem_limit: 768m
    cpus: 0.8
    pids_limit: 256
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  purplemoon-redis:
    image: redis:7-alpine
    container_name: purplemoon-redis
    restart: unless-stopped
    env_file:
      - .env
    command:
      - sh
      - -c
      - exec redis-server --appendonly yes --requirepass "$$REDIS_PASSWORD" --maxmemory 400mb --maxmemory-policy noeviction
    volumes:
      - redis-data:/data
    networks:
      - backend
    user: "999:999"
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    mem_limit: 512m
    pids_limit: 128
    healthcheck:
      test: ["CMD-SHELL", "redis-cli -a \"$$REDIS_PASSWORD\" --no-auth-warning ping | grep -q PONG"]
      interval: 10s
      timeout: 3s
      retries: 5
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  caddy:
    image: caddy:2
    container_name: purplemoon-caddy
    restart: unless-stopped
    depends_on:
      purplemoon:
        condition: service_healthy
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy-data:/data
      - caddy-config:/config
    networks:
      - frontend
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    security_opt:
      - no-new-privileges:true
    mem_limit: 256m
    pids_limit: 128
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

networks:
  frontend:
    ipam:
      config:
        - subnet: 172.29.0.0/24
  backend:
    internal: true

volumes:
  redis-data:
  caddy-data:
  caddy-config:
EOF
```

### 4.2 `Caddyfile`

```bash
cat > Caddyfile <<'EOF'
{
	servers {
		timeouts {
			read_header 10s
			read_body   30s
			idle        2m
		}
	}
}

domain.com, www.domain.com {
	encode gzip zstd

	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		Referrer-Policy "strict-origin-when-cross-origin"
		X-Frame-Options "SAMEORIGIN"
		-Server
	}

	request_body {
		max_size 10MB
	}

	reverse_proxy purplemoon:3000 {
		flush_interval -1
		header_up X-Forwarded-For {remote_host}
	}
}
EOF
```
其中 header_up X-Forwarded-For {remote_host} 是把客户端伪造的 XFF 覆盖成真实来源 IP — 配合应用侧 TRUST_X_FORWARDED_FOR=true＋TRUSTED_PROXY_HOPS=1，IP 限流才不可绕过。
> 应用容器**没有**设置 `read_only`：本站每次启动都会写 `public/manifest.json`，根文件系统只读会直接启动失败。
>
> 子网 `172.29.0.0/24` 如果与你服务器上已有的网络冲突（`docker network ls` / `ip route` 能看到），换成别的私有网段，并同步修改第 11 节脚本里的 `SUBNET`。



### 5 拉取并启动（第一次需要 3～10 分钟）

```bash
docker compose config -q          # 先验语法，无输出即通过
docker compose pull               # 方式 A 拉 GHCR 镜像（方式 B 则先 docker load 导入）
docker compose up -d
docker compose ps                 # 期望：purplemoon (healthy)、purplemoon-redis (healthy)、purplemoon-caddy Up
```

