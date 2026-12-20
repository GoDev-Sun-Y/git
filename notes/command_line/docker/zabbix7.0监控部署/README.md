# Zabbix 7.0 LTS 本地部署说明

配套文件：同目录 `docker-compose.yml`。只新建文件，**未改动** `xmind-deploy/docker-compose.yml` 与 `/opt/zabbix` 下旧文件。

## 与 8.0 版本的差别

| 项目 | Zabbix 8.0 版 | 本 7.0 版 |
|---|---|---|
| Zabbix 镜像标签 | `alpine-8.0-latest` | `alpine-7.0-latest` |
| 数据库镜像 | 必须 `mysql:8.4` | `mysql:8.0`（复用现有镜像，无需再拉） |
| 其余 | 相同 | 相同 |

Zabbix 7.0 LTS 支持 MySQL 8.0，所以这次不用换数据库镜像。

## 一、启动前（重要：先清掉旧 8.0 环境）

8.0 那套容器的名字、端口、项目名（`zabbix`）与本套完全一样，直接 `up` 会报名字/端口冲突；而且 8.0 初始化的 MySQL 数据卷也不能给 7.0 用。

```bash
# 1) 确认你已拉取的镜像（应当有下面 4 个）
docker images | grep -E "zabbix|mysql"

# 2) 先停掉并删除 8.0 那套（会清掉它的 MySQL 数据卷，目前是空库，可安全清）
#    在原来放 8.0 compose 的目录（如 /opt/zabbix）执行：
cd /opt/zabbix
docker compose down -v

# 3) 确认旧容器/卷都没了
docker ps -a --filter "name=zabbix"
docker volume ls | grep zabbix
```

> 如果之前没在 `/opt/zabbix` 执行，也可以直接按名字删：
> `docker rm -f zabbix-server zabbix-web zabbix-agent2 zabbix-mysql && docker volume rm zabbix_mysql_data`

网络 `1panel-network` 是外部的，`down -v` 不会删它；如果它还不存在（原 `xmind-deploy` 没跑过），需要先启动原 compose，或删掉本文件里 `1panel-network` 两处声明。

## 二、启动

把本目录的 `docker-compose.yml` 放到你在 WSL 里的部署目录（如 `/opt/zabbix/` 覆盖旧文件，或另建 `/opt/zabbix7/`），然后：

```bash
docker compose -f docker-compose.yml up -d
docker ps --filter "name=zabbix"

# 等 MySQL 初始化 + Zabbix 建表（首次 1~2 分钟）
docker logs -f zabbix-server
# 看到 "Zabbix server started" 即可 Ctrl+C
```

浏览器打开 **http://localhost:8080**，账号 **Admin** / 密码 **zabbix**。
登录后仪表盘 **Zabbix server is running** 应为 **Yes**（若刚启动先等 30 秒刷新）。

## 三、接入监控（7.0 界面与 8.0 菜单一致）

1. **Data collection → Hosts → Create host**：Host name `zabbix-agent2`；Templates 加 `Docker by Zabbix agent 2`；Interfaces 加 Agent，Address `zabbix-agent2`，Port `10050`（有 Connect to 选 DNS）。
2. **Redis**：Host name `redis`，Template `Redis by Zabbix agent 2`，Agent 接口指向 `zabbix-agent2:10050`，Macros 里把 `{$REDIS.CONN.URI}` 改成 `tcp://redis:6379`。
   - 前提：`docker ps --filter name=redis` 是 Up；你原 compose 里 `command: redis-server ...` 若导致 Redis 起不来，应改回 `redis-server --appendonly yes --protected-mode no`。
3. **MySQL8**：Host name `mysql8`，Template `MySQL by Zabbix agent 2`，宏里填 `mysql8:3306` / `root` / `root`。
4. **MongoDB**：Host name `mongodb`，Template `MongoDB node by Zabbix agent 2`（或 cluster），宏里填 `admin` / `123456`。
5. ES / Kibana / Nacos / Portainer：用 HTTP agent 或 Web scenario，地址用容器名。

## 四、常见问题

| 现象 | 处理 |
|---|---|
| `Conflict. The container name "/zabbix-server" is already in use` | 旧 8.0 容器没清掉，回到第一步 `docker compose down -v` |
| `network 1panel-network declared as external, but could not be found` | 原 xmind-deploy 没启动过；启动它，或删掉本文件两处 `1panel-network` |
| `port is already allocated` 8080 | 8080 被占，把 zabbix-web 的 `"8080:8080"` 改成 `"8081:8080"` |
| 页面 `Zabbix server is running: No` 超过 1 分钟 | 看 `docker logs --tail 100 zabbix-server`；7.0 + mysql:8.0 不会报版本错误 |
| 想重新初始化 | `docker compose -f docker-compose.yml down -v` 再 `up -d` |
