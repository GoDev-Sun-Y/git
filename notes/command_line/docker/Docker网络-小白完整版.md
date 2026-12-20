# Docker 网络 · 小白完整版（从零讲透 + 三形态全部案例）

> 这份文档假设你**完全不懂网络**，从"网络到底是什么"讲起，每个命令都配：要解决什么问题 → 逐行解释 → 怎么验证成功 → 出错了怎么排查。
> 三形态 = 同一套底层能力在不同深度的用法：基础（能连能隔离）→ 进阶（跨主机/编排/精控）→ 骚操作（把网络当工具）。
> 生成日期：2026-12-17。所有命令可直接照抄；`大写词`（如 `NAME`、`IMG`）按需替换。
>
> 阅读建议：**第 0 章一定要先看**，否则后面命令里的"网桥、网关、DNS、NAT"你会一头雾水。

---

# 第 0 章 · 补课：网络到底是什么

## 0.1 一句话建立直觉

把 Docker 的世界想象成一栋**公寓楼**：

- **容器** = 一间间独立公寓（每个应用住一间）。
- **网络（network）** = 连接这些房间的**走廊 + 门牌号系统 + 收发室**。
- 没有走廊，房间就是孤岛——出不去，别人也进不来。
- `docker network` 就是在**盖走廊、编门牌、定谁和谁能互通**。

你要操作的 network，本质就是"**给一组房间定一套通信规则**"。

## 0.2 六个必备词（不懂这些，后面全是天书）

### ① IP 地址 —— 门牌号
每台联网的设备都有一个地址，形如 `172.17.0.2`。别人要找你，先得知道这个号。
- 类比：你家的门牌号"幸福小区 3 栋 502"。
- Docker 里：容器一启动，Docker 就给它分配一个 IP（默认网段 `172.17.x.x`）。

### ② 端口（port）—— 房间里的具体窗口
一个 IP 上可以开很多"服务窗口"，用端口号区分。比如 `80` 是网页、`3306` 是 MySQL、`22` 是 SSH。
- 类比：门牌号找到楼，端口号找到"具体哪个窗口办事"。
- 完整地址写法：`IP:端口`，如 `192.168.1.10:8080`。
- Docker 里：`-p 8080:80` 就是"把宿主机的 8080 窗口，接到容器的 80 窗口"。

### ③ 子网掩码（subnet mask）—— 划小区的边界
形如 `255.255.255.0`，或写成 `/24`。它决定"哪些 IP 算同一个小区（同一个网段）"，同一个小区内能直接喊门牌号互通，跨小区要找网关。
- 类比：它定义了"幸福小区"的范围，3 栋和 4 栋直接能走到，去隔壁小区得出门。
- Docker 里：`docker network create --subnet 172.28.0.0/16 mynet` 就是自己规划一个小区。

### ④ 网关（gateway）—— 小区出口
你想去小区外面（比如上网），得先走到"出口保安室"，它由网关 IP 担任，通常是网段的第一个地址，如 `172.17.0.1`。
- 类比：出小区要过的大门。
- Docker 里：默认 bridge 的网关是 `docker0` 网卡的 IP。

### ⑤ DNS —— 通讯录（把名字翻译成门牌号）
人记不住 IP，所以有了 DNS：输入名字 `db`，它帮你查到 `172.17.0.3`。
- 类比：你不用背朋友电话，通讯录里点名字就拨出去了。
- **Docker 里非常关键**：自定义网络自带一个 DNS，让容器之间能**用容器名互访**（喊 `db` 就到）。默认的 bridge 没有这个能力，只能靠 IP——这是小白第一大坑。

### ⑥ NAT / 端口映射 —— 小区门卫转发
容器用的是内网 IP（如 `172.17.0.2`），外面的人看不到。NAT 就像门卫：外面的人访问宿主机的 `8080`，门卫偷偷转交给容器的 `80`，容器回话再由门卫转回去。
- 类比：你给快递员留小区门口的代收点，代收员再送到你家。
- Docker 里：`-p 8080:80` 背后的技术就是 iptables 做的 NAT（具体叫 DNAT）。

## 0.3 Linux 的四个魔法（Docker 网络的底层积木）

Docker 没发明新技术，它把 Linux 内核已有的能力包装成简单命令。理解这四块，你就会明白"network 到底是什么"：

| 底层能力 | 英文 | 是什么 | 生活类比 | Docker 里对应 |
| --- | --- | --- | --- | --- |
| 网络命名空间 | netns | 给每个容器一份**独立**的网络栈（独立网卡/IP/路由），互不干扰 | 每间公寓有自己独立的水电表 | 一个容器 = 一个 netns |
| 虚拟网线 | veth pair | 成对出现的虚拟网卡，一端在容器里，一端插在宿主机的网桥上，像一根两头通的水管 | 从公寓接到楼道总箱的网线 | 容器网卡 ↔ docker0 |
| 网桥 | bridge | 宿主机上的**虚拟交换机**，把所有容器的 veth 连起来，让它们互通 | 楼道里的总接线箱/交换机 | 默认网桥 `docker0` |
| iptables/NAT | netfilter | Linux 的"流量规则表"，决定包往哪走、要不要改地址、允不允许过 | 小区门卫 + 交通警察 | `-p` 端口映射、网络隔离 |

**把它们串起来理解一次通信（容器 web 访问容器 db）：**
1. web 想找 `db` → DNS 把 `db` 翻译成 `172.17.0.3`。
2. 数据包从 web 的网卡（veth 一端）出来，插到宿主机的网桥 `docker0`（veth 另一端）。
3. 网桥一看目标是 `172.17.0.3`，转发到 db 的 veth，db 收到。
4. 全过程不经过外网，快且隔离。

**容器访问百度（出网）：**
1. 目标 IP 不在本网段 → 走网关 `docker0`（`172.17.0.1`）。
2. iptables 做 MASQUERADE（源地址伪装），把容器的内网 IP 换成宿主机 IP。
3. 数据从宿主机真实网卡出去，回来再按记录转回容器。**这就是 NAT 出网。**

> 记住这句：Docker network = netns（隔离）+ veth（连线）+ bridge（互通）+ iptables（出入规则）。你后面所有命令，本质都是在操作这四样东西。

## 0.4 搭建练习环境（先确认能用）

```bash
# 1. 确认 Docker 装好了、能跑
docker version          # 能看到 Client 和 Server 两段版本号就 OK
docker info             # 看整体信息，其中 "Default Bridge" 相关就是默认网段

# 2. 拉几个练习用的小镜像（都很小）
docker pull nginx           # 网页服务器，用来做"被访问的站点"
docker pull alpine          # 极小的 Linux，用来进去 ping / 测试
docker pull busybox         # 另一个极小工具箱（alpine 的备选）

# 3. 跑第一个容器，确认能访问
docker run -d --name first -p 8080:80 nginx
# -d  后台运行（detach），不占住当前终端
# --name first  给它起名叫 first，以后用名字操作它
# -p 8080:80    宿主机 8080 端口 → 容器 80 端口
```
打开浏览器访问 `http://localhost:8080`，看到 "Welcome to nginx!" 就成了。

先别急着往下，**把这行命令的每个词都理解透**，后面所有案例都是它的变体。

### 如果这一步就失败了
| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `docker: command not found` | 没装 Docker | 先去装 Docker Desktop（Win/Mac）或 `apt install docker.io`（Linux） |
| `Cannot connect to the Docker daemon` | Docker 服务没启动 | 启动 Docker Desktop 图标；Linux 用 `sudo systemctl start docker` |
| 端口被占用 `port is already allocated` | 8080 被别的程序占了 | 换个端口，如 `-p 8081:80` |
| 浏览器打不开 | 容器没起来 | `docker ps` 看是否在跑；`docker logs first` 看日志 |

---

# 第 1 章 · 基础形态：让容器能连、能隔离

> 目标：掌握单机上容器之间、容器与外界的通信与隔离。这是 90% 日常使用场景。

## 1.0 基础形态技术栈总览

| 类别 | 内容 | 你要理解到什么程度 |
| --- | --- | --- |
| 内核能力 | netns / veth / bridge / iptables | 知道各自干嘛（见 0.3），不用会手写 |
| Docker 对象 | Network（四大核心对象之一） | 会和 Image/Container/Volume 区分开 |
| 三个基础驱动 | `bridge`（默认）、`host`、`none` | 知道什么时候用哪个 |
| 核心命令 | `network ls/create/inspect/connect/disconnect/rm/prune`、`--network`、`-p` | 能默写 |
| 排障工具 | `docker network inspect`、`ip a`、`ping`、`ss -tlnp` | 出问题知道往哪查 |

### 三种基础驱动怎么选（一张表定生死）
| 驱动 | 容器拿到什么网络 | 适合 | 不适合 |
| --- | --- | --- | --- |
| `bridge` | 独立的内网 IP，经 NAT 出网 | 绝大多数场景，本机多容器协作 | 追求极致网络性能 |
| `host` | 直接用宿主机的网络，没有独立 IP | 性能敏感、需要监听固定端口 | 多容器同端口会冲突、隔离差 |
| `none` | 只有 `lo`（本机回环），完全断网 | 纯离线计算、安全隔离 | 任何需要联网的场景 |

---

## 案例 1：默认 bridge + 端口映射（最基础的一步）

**要解决什么问题**：跑一个网页容器，让宿主机浏览器能访问它。

```bash
docker run -d --name web -p 8080:80 nginx
curl http://localhost:8080
docker network inspect bridge
```

**逐行解释**：
- `docker run`：创建并启动一个容器。
- `-d`：后台运行，不占住终端（不加的话你当前窗口就被 nginx 日志占住）。
- `--name web`：命名，之后 `docker stop web` 这样操作，不用记一长串 ID。
- `-p 8080:80`：端口映射。冒号左边 `8080` 是**宿主机**端口，右边 `80` 是**容器**端口。外界访问宿主机 8080，被 NAT 转到容器 80。
- `nginx`：用的镜像名（本地没有会自动从 Docker Hub 拉）。
- `curl http://localhost:8080`：在宿主机上访问，验证映射成功。
- `docker network inspect bridge`：查看默认网桥的详情，能看到 `web` 容器被分配的内网 IP（如 `172.17.0.2`）。

**怎么验证成功**：
- `curl` 返回一大段 HTML，里面有 `<title>Welcome to nginx!</title>`。
- `docker ps` 里 `web` 状态是 `Up`，端口列显示 `0.0.0.0:8080->80/tcp`。
- `docker network inspect bridge` 的 `"Containers"` 段里能看到 `web` 及其 IP。

**踩坑与排查**：
- 端口占用 → 换 `-p 8081:80`。
- `curl` 没反应 → `docker logs web` 看 nginx 有没有报错；确认防火墙没拦 8080。
- 想深入看 NAT 规则 → `sudo iptables -t nat -L -n | grep 8080`（能看到 DNAT 规则，理解 `-p` 的真相）。

---

## 案例 2：自定义网络 —— 按名字互访（最重要的一节）

**要解决什么问题**：web 容器要访问数据库容器 `db`。用 IP 太脆弱（容器重启 IP 可能变），希望直接喊名字 `db`。

```bash
# 1. 建一个自定义桥接网络
docker network create appnet

# 2. 两个容器都接入这个网
docker run -d --name web --network appnet nginx
docker run -d --name db  --network appnet \
  -e MYSQL_ROOT_PASSWORD=pw mysql:8

# 3. 在 web 容器里按名字访问 db
docker exec -it web sh -c "ping -c 2 db"
docker exec -it web sh -c "getent hosts db"
```

**逐行解释**：
- `docker network create appnet`：新建一个自定义网络，名字叫 `appnet`。Docker 会自动给它分配网段（如 `172.18.0.0/16`）和**内嵌 DNS**。
- `--network appnet`：让容器接入这个网，而不是默认 bridge。
- `-e MYSQL_ROOT_PASSWORD=pw`：给 MySQL 设 root 密码（`mysql:8` 必须设，否则起不来）。
- `docker exec -it web sh -c "..."`：进入 `web` 容器执行一条命令。`-it` 给你一个交互式终端。
- `ping -c 2 db`：发 2 个包测试能否连通 `db`。**这里 `db` 是容器名，不是 IP**——这就是内嵌 DNS 的功劳。
- `getent hosts db`：查 `db` 这个名字解析到哪个 IP，直接验证 DNS。

**怎么验证成功**：
- `ping` 返回 `64 bytes from 172.18.0.x: db ...`，说明按名字连通了。
- `getent hosts db` 输出 `172.18.0.3 db`，名字被解析成 IP。
- `docker network inspect appnet` 里 `web` 和 `db` 都在，各有 IP。

**⚠️ 小白第一大坑（务必记住）**：
按**名字**互访只对**自定义网络**有效！如果你用默认的 bridge（不加 `--network`），容器间**只能靠 IP** 互访，`db` 这个名字解析不了。老的 `--link` 参数早已废弃，别再用。
> 结论：**只要涉及容器互联，就先 `docker network create` 建一个自定义网。**

**踩坑与排查**：
- `ping: db: Name or service not known` → 九成是没用自定义网，或者两个容器不在同一个网。用 `docker inspect web ` 看它连了哪个网。
- MySQL 起不来 → `docker logs db` 看，多半是没设 `MYSQL_ROOT_PASSWORD`。
- 想验证"默认 bridge 真的不能按名访问" → 不加 `--network` 重跑一次，再 ping，会失败，对比着理解最深刻。

---

## 案例 3：隔离 —— 不同网络互相够不到

**要解决什么问题**：把"对外服务的 web"和"存敏感数据的 db"分开，即使 web 被攻破，攻击者也够不到别的网里的数据库。

```bash
# 建第二个网，放一个"外人"容器
docker network create dmznet
docker run -d --name outsider --network dmznet nginx

# 从 web（在 appnet）去 ping outsider（在 dmznet）
docker exec -it web sh -c "ping -c 2 -W 1 outsider"
```

**逐行解释**：
- `dmznet`：另一个独立网络（DMZ 是"隔离区"的意思）。
- `outsider` 接在 `dmznet`，`web` 接在 `appnet`，两者不在同一个网。
- `ping -c 2 -W 1`：发 2 个包，每个最多等 1 秒，避免卡太久。

**怎么验证成功**：
- ping **失败**（`100% packet loss` 或名字解析不了）——这正是想要的结果！说明隔离生效。
- 对比案例 2：同一网能 ping 通，不同网 ping 不通。

**这个能力的实际价值**：
真实部署里，你可以让 `web + api` 在 `frontend` 网，`api + db` 在 `backend` 网。web 够不到 db（因为不在同一个网），只有 api 同时进两个网做桥梁。这样 web 层被攻破，攻击者横向移动到不了数据库——**network 是 Docker 里最主要的隔离边界**。

**踩坑与排查**：
- 如果 ping 通了 → 检查两个容器是不是不小心接到了同一个网；`docker network inspect` 逐个确认。
- 想让某个容器临时能访问另一个网 → `docker network connect dmznet web`（这就是"增删改查"里的 connect）。

---

## 案例 4：host 与 none —— 两个极端

**要解决什么问题**：有些场景不要隔离（要性能/固定端口），有些场景要彻底断网（跑敏感离线任务）。

```bash
# host：容器直接共用宿主机网络，nginx 直接占宿主机 80 端口
docker run --rm --network host nginx
# 此时浏览器直接访问 http://localhost（不带端口）就是它

# none：只有 lo，完全断网，进去验证
docker run -it --rm --network none alpine sh
/ # ip a          # 只有 lo 一个网卡，没有 eth0
/ # ping 8.8.8.8   # 失败，完全出不去
/ # exit
```

**逐行解释**：
- `--network host`：不创建独立 netns，容器直接用宿主机的网络栈。所以不需要 `-p`，nginx 监听 80 就是宿主机的 80。
- `--network none`：给容器一个独立 netns，但里面只有回环网卡 `lo`，没有连任何外部网络。
- `--rm`：容器停止后自动删除（临时测试用）。
- `ip a`：查看网络接口，none 模式下只有 `lo`。

**怎么验证成功**：
- host 模式：`http://localhost` 能开，且 `docker inspect first` 看不到独立 IP（因为它用宿主机的）。
- none 模式：`ip a` 只有 `lo`；ping 任何外部地址都失败。

**⚠️ 安全红线**：
host 模式下容器监听 `0.0.0.0` 等于直接把端口开在宿主机所有网卡上。本库的 QQ 机器人约定里反复强调：OneBot 的 3000 端口绝不能开公网——host 模式下尤其要配合防火墙 / 只绑回环收紧暴露面。

**踩坑与排查**：
- host 模式端口冲突 → 宿主机 80 已被占用就起不来，先 `ss -tlnp | grep :80` 查。
- none 模式装不了东西 → 正常，它断网了；要在里面用工具得先把工具打进镜像。

---

## 1.5 基础形态排错工具箱

| 症状 | 先查什么 | 命令 |
| --- | --- | --- |
| 容器间 ping 不通 | 是不是同一个网？名字对不对？ | `docker network inspect <网名>` 看两边 IP 和加入情况 |
| 端口映射不生效 | 映射写反了？宿主端口占了？ | `docker ps` 看端口列；`ss -tlnp` 看谁占了端口 |
| 容器出不了网 | 网关/DNS 正常吗？ | 进容器 `cat /etc/resolv.conf`、`ip route`、`ping 8.8.8.8` |
| 不知道容器 IP | inspect 看 Networks 段 | `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <容器>` |
| 想看实时流量 | 抓包 | `docker exec -it <容器> sh -c "tcpdump -i eth0"`（镜像里得有 tcpdump） |

---

# 第 2 章 · 进阶形态：跨主机、编排、精细化控制

> 目标：从"单机玩"进阶到"真实项目用"。涉及多网分层、跨主机集群、固定 IP、macvlan。

## 2.0 进阶形态技术栈总览

| 类别 | 内容 | 解决什么问题 |
| --- | --- | --- |
| 跨主机驱动 | `overlay`（VXLAN 封装） | 不同物理机上的容器要互通 |
| 真机接入驱动 | `macvlan` / `ipvlan` | 容器要拿真实局域网 IP，像一台物理机 |
| 编排工具 | Docker Compose `networks:`、Swarm | 一条命令起一整套多容器应用 + 自动建网 |
| 精细控制 | 固定 IP `--ip`、多别名 `--network-alias`、自定义 DNS `--dns`、`internal` 网 | 写死地址、多逻辑名、隔离外网 |
| 排障进阶 | `tcpdump`、`nslookup`/`dig`、`curl -v` | 抓包、查 DNS、看完整请求 |

---

## 案例 5：Compose 多网分层（最实用的进阶技巧）

**要解决什么问题**：一个典型 Web 应用有前端、API、数据库三层，要用 network 表达"谁能访问谁"。手写一堆 `docker run` 太乱，用 Compose 一个文件搞定。

**第 1 步**：新建 `docker-compose.yml`，内容如下：
```yaml
services:
  web:
    image: nginx
    networks: [frontend]
    ports: ["8080:80"]
  api:
    image: nginx            # 这里用 nginx 占位演示，实际换成你的 API 镜像
    networks: [frontend, backend]
  db:
    image: mysql:8
    environment:
      - MYSQL_ROOT_PASSWORD=pw
    networks: [backend]

networks:
  frontend:
  backend:
    internal: true          # 这个网没有外网出口
```

**第 2 步**：启动
```bash
docker compose up -d
```

**逐行解释**：
- `services:` 下定义三个服务：web、api、db。
- `networks: [frontend]`：web 只进 `frontend` 网。
- `networks: [frontend, backend]`：api 同时进两个网——它是前后端之间的**桥**。
- `networks: [backend]` + `internal: true`：db 只在 `backend`，且这个网禁外网。
- `ports: ["8080:80"]`：只有 web 对外暴露端口，api/db 不暴露。
- `internal: true`：该网容器**无法访问外网**（但网内互通正常）。

**怎么验证成功**：
- `docker compose ps`：三个服务都在跑。
- `docker network ls`：多了 `xxx_frontend` 和 `xxx_backend` 两个网（前缀是项目名）。
- `docker exec -it <web容器> sh -c "ping -c 2 api"`：通（同在 frontend）。
- `docker exec -it <web容器> sh -c "ping -c 2 db"`：不通（web 不在 backend）——架构隔离生效。
- `docker exec -it <db容器> sh -c "ping 8.8.8.8"`：不通（internal 断外网）。

**为什么这是"标准姿势"**：你不用写任何防火墙规则，光靠 network 的归属关系，就把"web 不能碰 db、db 不能上网"表达清楚了。**network 变成了架构语言。**

**踩坑与排查**：
- `docker compose` 命令找不到 → 老版本用 `docker-compose`（中间有横杠）。
- 改了 yml 不生效 → `docker compose up -d --force-recreate` 重建。
- 想加端口/改配置 → 改 yml 后重跑 `up -d`，Compose 会自动处理差异。
- 想彻底清理 → `docker compose down`（删容器和网络，不删数据卷）。

---

## 案例 6：固定 IP + 网络别名

**要解决什么问题**：某些程序要写死 IP（如配置文件里写 `172.28.0.10`），或者一个服务需要有多个逻辑名字。

```bash
# 建网时指定网段
docker network create --subnet 172.28.0.0/16 fixednet

# 启动时指定 IP，并挂两个别名
docker run -d --name core --network fixednet \
  --ip 172.28.0.10 \
  --network-alias backend \
  --network-alias api.local \
  nginx

# 验证
docker exec -it core sh -c "ip a | grep 172.28"
docker exec -it core sh -c "getent hosts backend"
```

**逐行解释**：
- `--subnet 172.28.0.0/16`：新建网络时自己规划网段（`/16` 表示很大一片地址）。
- `--ip 172.28.0.10`：给容器固定这个 IP（必须在上面网段内，且没被占用）。
- `--network-alias backend` / `api.local`：给容器在这个网里额外挂两个名字，别的容器可以用这两个名字访问它。
- `ip a | grep 172.28`：确认容器真的拿到了固定 IP。

**怎么验证成功**：
- `ip a` 输出里有 `inet 172.28.0.10/16`。
- 同网另一个容器 `ping backend` 或 `ping api.local` 都能通。

**踩坑与排查**：
- `--ip` 报错 `invalid IP` → IP 不在网段内，或忘了先建带 `--subnet` 的网。
- 固定 IP 只能在自定义网上用，默认 bridge 不支持。

---

## 案例 7：overlay 跨主机（Swarm 集群）

**要解决什么问题**：两台不同物理机上的容器，要像在同一个局域网里一样互通。

```bash
# —— 在管理机（manager）上 ——
docker swarm init                      # 初始化集群，记下输出的 join token

# —— 在工作机（worker）上，用上面输出的 token ——
docker swarm join --token TOKEN MANAGER_IP:2377

# —— 回到 manager：建跨主机网络 ——
docker network create --driver overlay --attachable myoverlay

# —— 两台机器上各起一个容器，都接入 myoverlay ——
docker run -d --name c1 --network myoverlay nginx    # 在 manager 上
docker run -d --name c2 --network myoverlay nginx    # 在 worker 上（分别执行）

# 验证：任意一台上 ping 另一个
docker exec -it c1 sh -c "ping -c 2 c2"
```

**逐行解释**：
- `docker swarm init`：把这台机变成集群管理节点。
- `docker swarm join --token ...`：另一台机用 token 加入集群。
- `--driver overlay`：创建一个覆盖网络。
- `--attachable`：允许普通的 `docker run` 容器也能接入（否则只有 Swarm service 能用）。
- 原理：overlay 用 **VXLAN** 技术，把跨主机的容器流量封装在 UDP 包里，通过物理网络传输，对容器来说像在同一个二层网络。

**怎么验证成功**：
- `docker node ls`（manager 上）：能看到两个节点都是 `Ready`。
- `docker network inspect myoverlay` 里能看到两台机器的容器。
- c1 ping c2 通，尽管它们在不同物理机上。

**踩坑与排查**：
- 节点 `join` 失败 → 检查防火墙有没有放行 `2377`（管理）、`7946`（节点通信）、`4789`（VXLAN 数据）这三个端口。
- ping 不通 → 确认建网时加了 `--attachable`。
- 没有两台机器 → 可以用 Docker Desktop 或虚拟机练，学原理即可。

---

## 案例 8：macvlan —— 容器当局域网真机

**要解决什么问题**：希望容器直接拿到你家里/公司局域网的 IP（如 `192.168.1.50`），局域网其他设备能像访问一台真实电脑一样访问它。

```bash
# 先查你的宿主机网卡名和网段
ip route | grep default        # 看默认网关，记下网卡名（如 eth0/en0）和网关 IP（如 192.168.1.1）

# 建 macvlan 网络
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  macnet

# 起一个拿真实局域网 IP 的容器
docker run -d --name lanbox --network macnet \
  --ip 192.168.1.50 nginx

# 局域网另一台设备访问 http://192.168.1.50 就能看到 nginx
```

**逐行解释**：
- `-d macvlan`：用 macvlan 驱动，它会给容器分配一个**真实 MAC 地址**，让它在局域网里看起来像一台独立物理机。
- `--subnet` / `--gateway`：填你真实局域网的网段和网关（**按你自己的实际情况改**，不要照抄 `192.168.1.x`）。
- `-o parent=eth0`：指定挂在宿主机哪块物理网卡上（按第一步查到的名字改）。
- `--ip 192.168.1.50`：给容器一个局域网内没被占用的 IP。

**怎么验证成功**：
- 宿主机同网段的另一台设备（手机/另一台电脑）浏览器访问 `http://192.168.1.50`，能看到 nginx 页面。
- `docker exec lanbox ip a`：看到 `192.168.1.50`。

**⚠️ 两个大坑**：
1. **宿主机默认访问不了自己创建的 macvlan 容器**（这是 Linux 内核限制，同一个物理网卡不能既当自己又当虚拟）。解决办法是宿主机再建一个 macvlan 接口做桥接，或干脆从另一台设备访问。
2. 有些路由器不允许一个网口挂多个 MAC 地址，需要在路由器设置里开启"允许 MAC  spoofing / 混杂模式"。

**踩坑与排查**：
- IP 冲突 → 先 `ping 192.168.1.50`，确认没人用再分配给容器。
- `parent` 网卡名写错 → 用 `ip link` 查真实名字（Windows Docker Desktop 里这块较复杂，建议在 Linux 上练）。

---

## 案例 9：自定义 DNS 与 hosts

**要解决什么问题**：想让容器用指定的 DNS 服务器，或临时给某个域名指定 IP（不用改 DNS）。

```bash
docker run -d --name app \
  --dns 8.8.8.8 \
  --add-host internal.local:10.0.0.5 \
  nginx

# 验证
docker exec -it app sh -c "cat /etc/resolv.conf"   # 看 DNS 配置
docker exec -it app sh -c "cat /etc/hosts"         # 看 hosts 条目
```

**逐行解释**：
- `--dns 8.8.8.8`：给容器指定 DNS 服务器（默认继承宿主机的）。
- `--add-host internal.local:10.0.0.5`：往容器的 `/etc/hosts` 加一条固定解析，访问 `internal.local` 就走 `10.0.0.5`。
- `cat /etc/resolv.conf`：容器里 DNS 配置就在这里。

**怎么验证成功**：
- `resolv.conf` 里有 `nameserver 8.8.8.8`。
- `hosts` 文件末尾有 `10.0.0.5 internal.local`。

**用途**：内网服务没 DNS 记录时，用 `--add-host` 临时指IP；或做开发时把某域名指向本地服务。

---

## 2.5 进阶形态排错工具箱

| 症状 | 工具 | 命令 |
| --- | --- | --- |
| DNS 解析不对 | `nslookup` / `dig` | `docker exec -it app sh -c "nslookup db"`（镜像要有工具，或用 netshoot） |
| 想看完整 HTTP 请求 | `curl -v` | `curl -v http://target:8080/api` 看每一步 |
| 抓包看流量 | `tcpdump` | `docker run -it --rm --net=container:app nicolaka/netshoot tcpdump -i eth0` |
| Compose 网络没建出来 | inspect | `docker network ls` 看带项目前缀的网 |
| overlay 跨主机不通 | 查端口 + 查 attachable | 放行 2377/7946/4789；确认 `--attachable` |

---

# 第 3 章 · 骚操作形态：把 network 当工具用

> 目标：把前面学的隔离/共享能力，变成**诊断、代理、审计、安全测试**的工具。
> ⚠️ 这一章的命令请**只在自己的实验环境或明确授权的目标上使用**。

## 3.0 骚操作形态技术栈总览

| 类别 | 内容 | 能干什么 |
| --- | --- | --- |
| 进容器网络栈 | `nsenter -t PID -n`、按 PID 定位 | 不装工具就能进任意容器的网络栈抓包 |
| 共享网络栈 | `--network container:X` | 一个容器"寄生"在另一个容器网络上，做 sidecar 抓包/代理 |
| 专业诊断容器 | `nicolaka/netshoot` | 全家桶工具（tcpdump/dig/traceroute/nmap）挂到任意网络 |
| 安全执行点 | `internal` + 单出口代理 | 让业务容器物理断网，只走可审计的代理 |
| 流量劫持 | macvlan 旁路由、iptables 转发、透明代理 | 让容器当网关，审计/过滤局域网流量 |
| 外联探测 | 自建 DNS / 抓 53 端口 | 摸清一个镜像到底在偷偷连哪些域名 |

---

## 案例 10：netshoot 挂进任意容器网络做诊断

**要解决什么问题**：业务容器很精简（比如 alpine），里面没有 tcpdump/dig 这些工具，出网络问题没法查。

```bash
# 假设已有一个叫 web 的容器在跑
docker run -it --rm --net=container:web nicolaka/netshoot

# 进去后你看到的就是 web 的网络栈，工具齐全：
/ # tcpdump -i eth0 -nn port 80      # 抓 web 的 80 端口流量
/ # dig web                           # 查 DNS
/ # ss -tlnp                          # 看监听端口
```

**逐行解释**：
- `nicolaka/netshoot`：一个专门的网络诊断镜像，内置 tcpdump、dig、nmap、traceroute 等几十种工具。
- `--net=container:web`：**关键**——不新建网络栈，直接共享 `web` 容器的网络栈。所以它看到的是 web 的网卡、IP、端口。
- `--rm`：退出就删，不留垃圾。

**怎么验证成功**：
- 在 netshoot 里 `ip a` 看到的 IP，和 `docker inspect web` 里 web 的 IP 一样。
- `tcpdump` 能抓到访问 web 的流量。

**为什么骚**：不用改动业务容器、不用往里装任何工具，就能旁观它的所有网络行为。排查线上问题时非常省事。

---

## 案例 11：nsenter 直接进容器 netns 抓包

**要解决什么问题**：不想额外起容器，想在宿主机上直接对某个容器网卡抓包。

```bash
# 拿到容器的 PID
PID=$(docker inspect -f '{{.State.Pid}}' web)

# 用 nsenter 进入它的网络命名空间执行 tcpdump
sudo nsenter -t $PID -n tcpdump -i eth0 -nn port 80
```

**逐行解释**：
- `docker inspect -f '{{.State.Pid}}' web`：取容器主进程的 PID（宿主机视角）。
- `nsenter -t $PID -n`：进入这个 PID 的**网络命名空间**（`-n` = netns）。进去后执行的命令就像在容器网络里跑。
- `tcpdump -i eth0 -nn port 80`：抓 eth0 上 80 端口的包，`-nn` 表示不解析域名（更快）。

**怎么验证成功**：
- 另开一个终端 `curl http://localhost:8080`（假设 web 映射了 8080），抓包窗口能看到 HTTP 请求包。

**踩坑与排查**：
- `nsenter: command not found` → 安装 `util-linux` 包。
- 权限不足 → 加 `sudo`。

---

## 案例 12：共享网络栈做 sidecar（一个容器寄生在另一个上）

**要解决什么问题**：想让一个辅助容器（如日志/代理/抓包）和主容器共用同一个 IP 和端口空间，像一个进程的两个部分。

```bash
# 主容器：一个持续运行的占位容器
docker run -d --name netholder --network appnet alpine sleep infinity

# sidecar：共享它的网络栈
docker run -it --rm --network container:netholder nicolaka/netshoot sh

# 在 sidecar 里 ip a，看到的是 netholder 的 IP
```

**逐行解释**：
- `sleep infinity`：让容器一直活着不退出，当作网络栈的"持有者"。
- `--network container:netholder`：sidecar 不创建自己的网络，完全复用 netholder 的。
- 两个容器共用 IP 和端口 → sidecar 里 `ss -tlnp` 能看到 netholder 监听的端口。

**怎么验证成功**：
- sidecar 里 `ip a` 和 `docker inspect netholder` 的 IP 一致。
- sidecar 里能直接访问 netholder 能访问的一切。

**⚠️ 限制**：共享网络栈的两个容器**不能监听同一个端口**（会用冲突报错）。这正是 Kubernetes Pod 里多个容器共享网络的实现原理。

---

## 案例 13：internal 网 + 单出口代理（安全隔离）

**要解决什么问题**：让业务容器**物理上无法直连外网**，所有出网必须经过一个代理容器，方便审计、加白名单、做断网演练。

```yaml
# docker-compose.yml
services:
  proxy:
    image: ubuntu/squid:latest      # Squid 代理，官方镜像
    networks: [internal, outside]
  app:
    image: alpine
    command: sleep infinity
    environment:
      - HTTP_PROXY=http://proxy:3128
      - HTTPS_PROXY=http://proxy:3128
    networks: [internal]

networks:
  internal:
    internal: true                  # 断外网
  outside: {}                       # 正常网，可出网
```

```bash
docker compose up -d

# 验证 app 无法直连外网
docker exec -it <app容器> sh -c "ping -c 2 -W 1 8.8.8.8"     # 失败，被隔离
# 但 app 可以通过代理访问（在 app 里配置好 HTTP_PROXY 后 curl）
```

**逐行解释**：
- `proxy` 容器同时进 `internal` 和 `outside` 两个网——它是唯一的"出口"。
- `app` 只进 `internal`（且 internal 断外网），所以它**物理上没有出网路径**。
- `HTTP_PROXY=http://proxy:3128`：告诉 app 的出网流量走 proxy 容器。
- `3128` 是 Squid 默认端口。

**怎么验证成功**：
- app 里直接 `ping 8.8.8.8` 失败（没直连路径）。
- app 里 `curl -I https://example.com`（在配了代理的前提下）能通过代理访问。

**价值**：这是把 network 当**安全策略执行点**用——不是靠应用层"自觉"，而是网络层"根本没路"。恶意软件就算进了 app 容器也外联不出去（除非它找到 proxy）。

---

## 案例 14：iptables DNAT + socat 用户态转发

**要解决什么问题**：理解 `-p` 端口映射的真相（iptables DNAT），并学会用 socat 做灵活转发。

```bash
# 方式 A：手工 iptables 转发（等价于 -p，但你能看到规则）
# 先拿到容器 IP
CIP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web)
sudo iptables -t nat -A PREROUTING -p tcp --dport 9000 -j DNAT --to-destination ${CIP}:80
sudo iptables -t nat -A POSTROUTING -j MASQUERADE
# 访问宿主机 9000 → 被转到容器 80

# 方式 B：socat 用户态转发（更简单，用容器做中转）
docker run -d -p 9001:80 --name relay alpine \
  sh -c "apk add --no-cache socat && socat TCP-LISTEN:80,fork TCP:db:3306"
# 访问 relay 的 9001 → 转发到 db 容器的 3306
```

**逐行解释**：
- `iptables -t nat -A PREROUTING`：在 NAT 表的"路由前"链加规则。
- `--dport 9000 ... DNAT --to-destination ${CIP}:80`：把目标端口 9000 的流量改写到容器 IP 的 80 端口——**这就是 `-p 9000:80` 背后做的事**。
- `POSTROUTING ... MASQUERADE`：出网时伪装源地址，保证回包能回来。
- socat 部分：`TCP-LISTEN:80,fork` 监听 80，`TCP:db:3306` 转发到 db 的 3306。`fork` 表示每个连接开一个进程，支持并发。

**怎么验证成功**：
- 方式 A：访问 `http://localhost:9000` 看到 nginx。
- 方式 B：用 mysql 客户端连宿主机 9001，能连到 db。

**踩坑与排查**：
- 手工 iptables 规则重启会丢（除非持久化）。
- 清理规则：`sudo iptables -t nat -D PREROUTING ...`（把 `-A` 换成 `-D`）。

---

## 案例 15：macvlan 旁路由 —— 容器当局域网网关

**要解决什么问题**：让一个容器变成局域网的网关，局域网其他设备的流量都从这个容器进出，用来做流量审计、过滤、代理。

```bash
# 建 macvlan 网络（按你真实局域网改参数）
docker network create -d macvlan -o parent=eth0 \
  --subnet 192.168.1.0/24 --gateway 192.168.1.1 \
  router_macnet

# 起一个带 NET_ADMIN 权限的容器（能改内核网络参数）
docker run -it --network router_macnet --ip 192.168.1.66 \
  --cap-add NET_ADMIN --name gateway alpine sh

# —— 在容器里 ——
sysctl -w net.ipv4.ip_forward=1                        # 开启 IP 转发
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE   # 伪装出口
# 现在把局域网其他设备的网关指到 192.168.1.66，流量就从这个容器走
```

**逐行解释**：
- `--cap-add NET_ADMIN`：给容器改网络内核参数的权限（默认没有）。
- `sysctl -w net.ipv4.ip_forward=1`：打开 Linux 的转发功能，让它能"帮别人转包"。
- `iptables ... MASQUERADE`：把经过它的流量伪装成自己的 IP 出去。
- 效果：它变成一个"软件路由器"，局域网设备的流量经过它，你可以在上面抓包、审计、过滤。

**怎么验证成功**：
- 把手机 WiFi 的网关手动改成 `192.168.1.66`，手机还能上网 → 旁路由生效。
- 在容器里 `tcpdump` 能看到手机的流量。

**⚠️ 提醒**：这个操作会影响局域网其他设备的上网，只在自己的实验网络里玩；改网关前确认你能改回来。

---

## 案例 16：none + 手工插网线（极致隔离 / 网络实验）

**要解决什么问题**：完全自己控制网络拓扑——从"容器没有网"开始，亲手建一根 veth 把它接到你想接的地方。这是理解 Linux 网络的最佳实验。

```bash
# 起一个完全断网的容器，保持运行
docker run -it --name sandbox --network none alpine sleep infinity

# 拿到它的 PID
PID=$(docker inspect -f '{{.State.Pid}}' sandbox)

# 在宿主机建一对 veth（一根虚拟网线的两头）
sudo ip link add vethhost type veth peer name vethct

# 一头塞进容器的网络命名空间
sudo ip link set vethct netns $PID

# 在容器里把这头启用、配 IP
sudo nsenter -t $PID -n ip link set vethct up
sudo nsenter -t $PID -n ip addr add 10.9.0.2/24 dev vethct

# 宿主机那头也启用、配 IP
sudo ip link set vethhost up
sudo ip addr add 10.9.0.1/24 dev vethhost

# 现在宿主机能 ping 通容器了
ping 10.9.0.2
```

**逐行解释**：
- `ip link add vethhost type veth peer name vethct`：创建一对虚拟网卡 `vethhost` 和 `vethct`，它们像一根网线的两端，从一个进去从另一个出来。
- `ip link set vethct netns $PID`：把 `vethct` 这头放进容器的网络命名空间——相当于把网线一头插进容器。
- `nsenter -t $PID -n ip ...`：在容器网络栈里执行命令，给 `vethct` 启用并配 IP。
- 宿主机的 `vethhost` 配上同网段 IP，两头就能通了。

**怎么验证成功**：
- 宿主机 `ping 10.9.0.2` 通。
- 容器里 `ip a` 能看到 `vethct` 和 `10.9.0.2`。

**价值**：这就是 Docker 底层做的事的"手工版"。亲手做一遍，你就彻底理解 veth + netns 了。想接网桥、加路由、做复杂拓扑都从这里延伸。

---

## 案例 17：观察容器外联域名（摸清镜像在偷偷连谁）

**要解决什么问题**：怀疑某个镜像/容器在偷偷外联（恶意样本分析、供应链安全排查），想知道它都访问了哪些域名。

**方法 A：tcpdump 抓 DNS 查询包（最稳，不依赖额外镜像）**
```bash
# 拿到容器 PID
PID=$(docker inspect -f '{{.State.Pid}}' target)

# 抓它的 53 端口（DNS 查询）
sudo nsenter -t $PID -n tcpdump -i eth0 -nn port 53
# 容器每次解析域名，这里都会显示它查了什么域名
```

**方法 B：自建记录型 DNS，让容器 DNS 指向它**
```bash
# 建一个专用网
docker network create sniffnet

# 起一个 dnsmasq 容器，开启查询日志
docker run -d --name dnslog --network sniffnet \
  --cap-add NET_ADMIN \
  jpillora/dnsmasq --log-queries --no-daemon

# 取 dnslog 的 IP
DNSIP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' dnslog)

# 让目标容器用这个 DNS
docker run -d --name target --network sniffnet --dns $DNSIP nginx

# 制造一些访问，然后看日志
docker exec target sh -c "wget -qO- http://example.com >/dev/null 2>&1 || true"
docker logs dnslog        # 会记录 target 解析过的所有域名
```

**逐行解释**：
- 方法 A：`port 53` 是 DNS 端口。任何域名解析都会发查询包，抓到就能看到域名。
- 方法 B：让容器把 DNS 请求发给一个我们能看日志的服务器（dnsmasq），它把每次查询记下来。
- `--dns $DNSIP`：把目标容器的 DNS 指向我们的记录服务器。

**怎么验证成功**：
- 方法 A：容器访问任意域名时，tcpdump 窗口刷出 `A? example.com` 之类的查询。
- 方法 B：`docker logs dnslog` 里能看到域名查询记录。

**用途**：拿到一个来路不明的镜像，先看它启动后连哪些域名——这是恶意样本分析和供应链排查的常规手法。

---

## 3.5 骚操作形态小结

| 技巧 | 核心命令 | 一句话 |
| --- | --- | --- |
| 旁观流量 | `--net=container:X` + netshoot | 不改业务容器就能抓它的包 |
| 进 netns | `nsenter -t PID -n` | 宿主机直接对容器网卡下手 |
| sidecar | `--network container:X` | 两容器共享 IP/端口（K8s Pod 原理） |
| 安全执行点 | `internal` + 单出口代理 | 物理断外网，只走可审计出口 |
| 流量劫持 | macvlan 旁路由 / iptables | 容器当网关，审计局域网流量 |
| 外联探测 | 抓 53 / 自建 DNS | 摸清容器偷偷连哪些域名 |

---

# 第 4 章 · 总结与下一步

## 三形态一句话回顾
| 形态 | 你学会了什么 | 标志性能力 |
| --- | --- | --- |
| 基础 | 容器能连、能隔离、能出网 | 自定义网按名互访、`-p` 映射、不同网隔离 |
| 进阶 | 跨主机、编排、精控 | Compose 多网分层、overlay、macvlan、固定 IP |
| 骚操作 | 把网络当工具 | nsenter 抓包、共享网栈、internal 单出口、旁路由 |

## 给你的学习路线（小白版）
1. **先把基础章的 4 个案例敲一遍**，每个都亲眼看到"通/不通"的结果。
2. 拿自己的一个小项目（比如一个前端 + 一个后端），用 Compose 案例 5 的模板改造成多网分层。
3. 进阶章按需学：单机器就用不到 overlay/macvlan，先跳过。
4. 骚操作章当"工具箱"收藏，遇到具体问题再回来查。

## 一条贯穿始终的心法
> 所有 Docker 网络操作，本质都是在操 **netns（隔离）+ veth（连线）+ bridge（互通）+ iptables（出入规则）** 这四样东西。命令记不住没关系，记住这张底层图，遇到问题能推导出该用哪个命令。

---

# 附录 A · 命令速查表

```bash
# 网络增删改查
docker network ls                                   # 列出
docker network create NAME                          # 建（默认 bridge 类型）
docker network create --subnet 172.28.0.0/16 NAME   # 建并指定网段
docker network create --driver overlay --attachable NAME  # 建跨主机网
docker network create -d macvlan --subnet=... --gateway=... -o parent=eth0 NAME
docker network inspect NAME                         # 查看详情
docker network connect NAME CONTAINER               # 把容器接进来
docker network disconnect NAME CONTAINER            # 摘出去
docker network rm NAME                              # 删（先摘容器）
docker network prune                                # 清理没用的网

# 容器联网相关
docker run --network NAME ...                       # 接入指定网
docker run -p 宿主端口:容器端口 ...                  # 端口映射
docker run --network host ...                       # 共用宿主机网络
docker run --network none ...                       # 完全断网
docker run --ip 172.28.0.10 --network NAME ...      # 固定 IP
docker run --network-alias ALIAS ...                # 网络别名
docker run --dns 8.8.8.8 ...                        # 指定 DNS
docker run --add-host name:ip ...                   # 加 hosts 条目

# 诊断
docker exec -it C sh -c "ping -c 2 TARGET"          # 测试连通
docker exec -it C sh -c "getent hosts NAME"         # 测 DNS 解析
docker exec -it C sh -c "ip a"                      # 看 IP
docker exec -it C sh -c "cat /etc/resolv.conf"      # 看 DNS 配置
docker run -it --rm --net=container:C nicolaka/netshoot  # 全家桶诊断
docker inspect -f '{{.State.Pid}}' C                # 取 PID
sudo nsenter -t PID -n tcpdump -i eth0              # 进 netns 抓包
```

# 附录 B · 术语对照表

| 中文 | 英文 / 原文 | 白话解释 |
| --- | --- | --- |
| 网络命名空间 | network namespace / netns | 容器独立的网络栈 |
| 虚拟网线 | veth pair | 成对虚拟网卡，连接容器和网桥 |
| 网桥 | bridge | 虚拟交换机，让容器互通 |
| 地址转换 | NAT / DNAT / MASQUERADE | 内外网地址转换，端口映射的真相 |
| 容器网络模型 | CNM (Container Network Model) | Docker 网络的三概念抽象 |
| 沙箱 | Sandbox | 一个容器的网络栈（一个 netns） |
| 端点 | Endpoint | 沙箱接入网络的接口 |
| 覆盖网络 | overlay | 跨主机网络，用 VXLAN 封装 |
| 主机网络 | host | 容器共用宿主机网络栈 |
| 无网络 | none | 只有 lo，完全断网 |
| 内嵌 DNS | embedded DNS | 自定义网里按容器名互访的能力 |
| 内部网络 | internal network | 禁止外网的网 |
| 旁路由 | side router | 容器当局域网网关做流量审计 |

# 附录 C · 常见错误对照表

| 报错 / 现象 | 最可能的原因 | 怎么修 |
| --- | --- | --- |
| `ping: db: Name or service not known` | 用的默认 bridge，没有内嵌 DNS | 建自定义网并让容器都接入 |
| `port is already allocated` | 宿主端口被占 | 换端口，或 `ss -tlnp` 查占用 |
| `--ip` 报 `invalid IP` | IP 不在网段 / 没建带 subnet 的网 | 先 `docker network create --subnet` |
| macvlan 容器宿主机访问不了 | Linux 内核限制 | 宿主机另建 macvlan 接口，或从别的设备访问 |
| `docker compose: command not found` | 老版本 | 用 `docker-compose` |
| overlay 跨主机 ping 不通 | 没加 `--attachable` 或防火墙没放行端口 | 加参数；放行 2377/7946/4789 |
| host 模式端口冲突 | 宿主机已有服务占该端口 | 停掉占用服务或改用 bridge + `-p` |
| internal 网容器还是能上网 | 容器还接了别的网 / 有 host 接口 | `docker inspect` 检查它接了几个网 |

# 附录 D · 一句话记忆

- **network = 给容器盖走廊、编门牌、定谁能找谁。**
- **按名互访只用自定义网，默认 bridge 只能靠 IP。**
- **`-p` 的真相是 iptables 的 DNAT。**
- **隔离靠"不同网不通"，安全靠"没路可走"比"有路但拦"更硬。**
- **一切皆 netns + veth + bridge + iptables。**
