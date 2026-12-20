# Zabbix 8.0 LTS 部署说明

配套文件：同目录 `docker-compose.yml`。**不改动**原有 `xmind-deploy/docker-compose.yml`。

## 一、启动前确认

在 WSL 终端里执行：

```bash
# 1) 确认原有栈的网络已存在（必须是 1panel-network）
docker network ls | grep 1panel-network

# 2) 确认 8080 / 10051 / 10050 没被占用
ss -ltnp | grep -E ':8080|:10051|:10050' || echo "端口空闲"

# 3) 确认目录里有 mysql:8.0 镜像（zabbix 数据库复用它）
docker images | grep -E 'mysql|zabbix'
```

如果第 1 步没有输出，说明 `xmind-deploy` 还没启动过，先把它 `docker compose up -d` 起来。

## 二、启动

WSL 里进到本目录（Windows 路径走 `/mnt/c/...`，或直接把 `docker-compose.yml` 复制到 `xmind-deploy/` 旁边再执行），然后：

```bash
docker compose -f docker-compose.yml up -d
docker compose -f docker-compose.yml ps
```

看初始化进度（第一次会自动建 zabbix 库表，约 1~2 分钟）：

```bash
docker logs -f zabbix-server
# 看到 "database setup" / "Zabbix server started" 即可 Ctrl+C
```

四个容器都 `Up` 后访问：

- 地址：`http://localhost:8080`
- 账号：`Admin`，密码：`zabbix`

首次登录后会提示改密码，按提示改即可。

## 三、版本说明

- 默认标签 `${ZBX_TAG:-alpine-8.0-latest}`（Zabbix 当前 LTS，8.0）。
- 如果你之前已经拉了 **7.0** 的镜像，两种办法任选：
  1. 启动时指定：`ZBX_TAG=alpine-7.0-latest docker compose -f docker-compose.yml up -d`
  2. 把 `docker-compose.yml` 里所有 `alpine-8.0-latest` 改成 `alpine-7.0-latest`
- **Server / Web / Agent2 三者的版本必须一致**，不要混。

## 四、这个环境做了什么

| 容器 | 作用 | 端口 |
|---|---|---|
| `zabbix-mysql` | Zabbix 专用 MySQL 8.0（独立库 `zabbix`，带 `log_bin_trust_function_creators=1`） | 不对外暴露 |
| `zabbix-server` | 采集、触发器、告警核心 | 10051 |
| `zabbix-web` | Nginx + PHP 前端 | 8080 |
| `zabbix-agent2` | Agent2，内置 Docker/MySQL/Redis/MongoDB 插件 | 10050 |

- `zabbix-agent2` 已加入 `zabbix-net` 和 `1panel-network`，可以直接用容器名访问：
  `redis:6379`、`mysql8:3306`、`mongodb:27017`、`kafka:9092`、`elasticsearch:9200`、`kibana:5601`、`nacos:8848`、`portainer:9000`。
- `zabbix-agent2` 挂载了 `/var/run/docker.sock`（只读），用于「Docker by Zabbix agent 2」模板自动发现容器。
- 所有时区已设为 `Asia/Shanghai`。

## 五、常见问题

| 现象 | 原因 / 处理 |
|---|---|
| `network 1panel-network declared as external, but could not be found` | 原 `xmind-deploy` 还没启动，或网络名不是 `1panel-network`（先 `docker network ls` 确认） |
| `port is already allocated` 8080 | 8080 被占用了，把 `zabbix-web` 的 `"8080:8080"` 改成 `"8081:8080"` |
| web 打不开 / 502 | 等 zabbix-server 初始化完，看 `docker logs zabbix-server`；server 没起来时 web 会一直 502 |
| agent2 采不到 Docker 数据 | 确认 `/var/run/docker.sock` 挂载成功、`user: "0:0"` 还在；`docker exec zabbix-agent2 ls -l /var/run/docker.sock` |
| 图表时间差 8 小时 | 检查 server/web 的 `TZ` / `PHP_TZ` 是否都是 `Asia/Shanghai`（本文件已配） |
| 想停止/清理 | `docker compose -f docker-compose.yml down`（加 `-v` 会删数据卷，慎用） |

## 六、下一步

环境起来后，进入界面按这个顺序配：

1. **Data collection → Hosts → Create host**：
   - Host name：`zabbix-agent2`
   - 添加 Agent interface：IP/DNS 填 `zabbix-agent2`，端口 `10050`
   - Templates 添加 `Docker by Zabbix agent 2`（以及 `Linux by Zabbix agent active` 等）
2. Redis / MySQL8 / MongoDB：再建 Host（template 填各自模板），地址直接用容器名：
   - MySQL：`mysql8` 3306，root / root
   - Redis：`redis` 6379，无密码
   - MongoDB：`mongodb` 27017，admin / 123456
3. ES / Kibana / Nacos / Portainer：用 HTTP agent 或 Web scenario 采。
