# SunY 学习笔记库

<!-- 本文件位于 notes/ 下，所有链接均使用相对本文件的仓库内路径。 -->

个人技术学习笔记的集中仓库，仓库地址：`https://github.com/GoDev-Sun-Y/git`，本地路径：`C:\Users\29710\Desktop\fileArea\git`。

## 项目介绍

这里收录的是 SunY 在学习 Go 后端、云原生与运维过程中积累的笔记，把 XMind 脑图、Markdown 文字笔记、Docker Compose 部署文件和截图资料按主题放在一起，统一版本管理，便于跨设备同步和长期检索。

**内容规模**：`notes/` 下共 167 个文件 —— 81 份 `.xmind` 脑图、34 份 `.md` 文字笔记、11 份 `.yml` Compose 部署文件、2 份 HTML 教程、39 张图片（PNG/JPG）。

**组织原则**：按内容定位划分顶层域，脑图与文字笔记同主题放在一起，不再按载体分目录。

| 目录 | 定位 | 文件数 | 主要内容 |
| --- | --- | ---: | --- |
| `command_line/` | 命令行操作，核心是「怎么敲命令」 | 75 | Docker、Kubernetes、Linux、Git / PowerShell / WSL 等 |
| `database/` | 服务组件，核心是「部署/使用什么服务」 | 6 | MySQL、Redis、ES + Kibana、Kafka |
| `idea/` | 编程语言与框架，核心是「怎么写代码」 | 52 | Go 语言基础/组件/微服务、前端与标记语言 |
| `misc/` | 不属于上述三者的杂项 | 24 | 工具、网络、服务器、SSH、网页收藏、面试八股 |
| `images/` | 全站图片资源 | 9 | 供各主题 Markdown 相对引用 |

**命名约定**：特殊字符（`&&`、空格、括号、间隔号）统一替换为 `-`，中文保留。例如 `CR（自定义资源） && CRD(...)` → `CR-CRD.xmind`。

**二进制策略**：`.gitattributes` 中 `.xmind` 与图片标记为 binary，避免 Git 对二进制做换行转换。`.gitignore` 排除编辑器缓存、系统文件及 `.workbuddy/`，另单独忽略 `1panel相关知识与指令.xmind`。

---

## 笔记索引

### 一、`command_line/` — 命令行操作（75）

#### Docker（23）

脑图：

- [docker.xmind](<command_line/docker/docker.xmind>)
- [docker-command.xmind](<command_line/docker/docker-command.xmind>)
- [docker-compose.xmind](<command_line/docker/docker-compose.xmind>)
- [docker-deploy.xmind](<command_line/docker/docker-deploy.xmind>)
- [dockerFile.xmind](<command_line/docker/dockerFile.xmind>)

文字笔记：

- [docker基础.md](<command_line/docker/docker基础.md>)
- [dockerfile介绍.md](<command_line/docker/dockerfile介绍.md>)
- [Docker网络-小白完整版.md](<command_line/docker/Docker网络-小白完整版.md>)
- [安装docker.md](<command_line/docker/安装docker.md>)
- [docker私有仓库介绍.md](<command_line/docker/docker私有仓库介绍.md>)

Compose 部署文件：

- 整站部署：[xmind-deploy/docker-compose.yml](<command_line/docker/docker-compose-file/xmind-deploy/docker-compose.yml>)
- 按服务拆分（`xmind-deploy-per-service/`）：[elasticsearch](<command_line/docker/docker-compose-file/xmind-deploy-per-service/elasticsearch/docker-compose.yml>)、[kafka](<command_line/docker/docker-compose-file/xmind-deploy-per-service/kafka/docker-compose.yml>)、[kibana](<command_line/docker/docker-compose-file/xmind-deploy-per-service/kibana/docker-compose.yml>)、[mongodb](<command_line/docker/docker-compose-file/xmind-deploy-per-service/mongodb/docker-compose.yml>)、[mysql](<command_line/docker/docker-compose-file/xmind-deploy-per-service/mysql/docker-compose.yml>)、[nacos](<command_line/docker/docker-compose-file/xmind-deploy-per-service/nacos/docker-compose.yml>)、[portainer](<command_line/docker/docker-compose-file/xmind-deploy-per-service/portainer/docker-compose.yml>)、[redis](<command_line/docker/docker-compose-file/xmind-deploy-per-service/redis/docker-compose.yml>)
- Zabbix 监控：[7.0 说明](<command_line/docker/zabbix7.0监控部署/README.md>) / [compose](<command_line/docker/zabbix7.0监控部署/docker-compose.yml>)、[8.0 说明](<command_line/docker/zabbix8.0监控部署/README.md>) / [compose](<command_line/docker/zabbix8.0监控部署/docker-compose.yml>)

#### Kubernetes（37）

脑图（27）：

- [kubernetes概念概述.xmind](<command_line/kubernetes/kubernetes概念概述.xmind>)
- [k8s基础.xmind](<command_line/kubernetes/k8s基础.xmind>)
- [minikube.xmind](<command_line/kubernetes/minikube.xmind>)
- [api-版本.xmind](<command_line/kubernetes/api-版本.xmind>)
- [pod豆荚.xmind](<command_line/kubernetes/pod豆荚.xmind>)
- [deployment部署.xmind](<command_line/kubernetes/deployment部署.xmind>)
- [RC-RS.xmind](<command_line/kubernetes/RC-RS.xmind>)
- [StatefulSet有状态应用控制器.xmind](<command_line/kubernetes/StatefulSet有状态应用控制器.xmind>)
- [job任务.xmind](<command_line/kubernetes/job任务.xmind>)
- [service服务.xmind](<command_line/kubernetes/service服务.xmind>)
- [ingress统一网关.xmind](<command_line/kubernetes/ingress统一网关.xmind>)
- [namespace命名空间.xmind](<command_line/kubernetes/namespace命名空间.xmind>)
- [configmap-secret.xmind](<command_line/kubernetes/configmap-secret.xmind>)
- [pv-pvc.xmind](<command_line/kubernetes/pv-pvc.xmind>)
- [probes探针.xmind](<command_line/kubernetes/probes探针.xmind>)
- [limits-quota.xmind](<command_line/kubernetes/limits-quota.xmind>)
- [Taints-Tolerations.xmind](<command_line/kubernetes/Taints-Tolerations.xmind>)
- [networking-网络策略.xmind](<command_line/kubernetes/networking-网络策略.xmind>)
- [ServiceAccount.xmind](<command_line/kubernetes/ServiceAccount.xmind>)
- [RBAC.xmind](<command_line/kubernetes/RBAC.xmind>)
- [CR-CRD.xmind](<command_line/kubernetes/CR-CRD.xmind>)
- [helm.xmind](<command_line/kubernetes/helm.xmind>)
- [kustomize.xmind](<command_line/kubernetes/kustomize.xmind>)
- [log.xmind](<command_line/kubernetes/log.xmind>)
- [工具安装.xmind](<command_line/kubernetes/工具安装.xmind>)
- [ckad-udemy第一次复习.xmind](<command_line/kubernetes/ckad-udemy第一次复习.xmind>)
- [老段试听课.xmind](<command_line/kubernetes/老段试听课.xmind>)

《不完全创建 k8s 教程》（`不完全创建k8s教程/`）：

- [虚拟机安装与配置指南.md](<command_line/kubernetes/不完全创建k8s教程/虚拟机安装与配置指南.md>)
- [01 环境初始化](<command_line/kubernetes/不完全创建k8s教程/01环境初始化/readme.md>)
- [02 Kubernetes 组件](<command_line/kubernetes/不完全创建k8s教程/02kubernetes组件/readme.md>)
- [02 集群镜像](<command_line/kubernetes/不完全创建k8s教程/02集群镜像/readme.md>)
- [03 集群初始化](<command_line/kubernetes/不完全创建k8s教程/03集群初始化/readme.md>)
- [04 安装网络插件](<command_line/kubernetes/不完全创建k8s教程/04安装网络插件/readme.md>)
- [05 服务搭建](<command_line/kubernetes/不完全创建k8s教程/05服务搭建/readme.md>)
- [Kubernetes 基础](<command_line/kubernetes/不完全创建k8s教程/kubenetes基础.md>)
- [踩过的坑](<command_line/kubernetes/不完全创建k8s教程/踩过的坑.md>)
- [here.md](<command_line/kubernetes/不完全创建k8s教程/here.md>)

#### Linux（4）

- [linux命令.xmind](<command_line/linux/linux命令.xmind>)
- [linux目录及其含义.xmind](<command_line/linux/linux目录及其含义.xmind>)
- [配置环境.xmind](<command_line/linux/配置环境.xmind>)
- [上线遇到的问题与解决方案.xmind](<command_line/linux/上线遇到的问题与解决方案.xmind>)

#### 命令行杂项（11）

脑图：

- [git.xmind](<command_line/misc/git.xmind>)、[CI-CD.xmind](<command_line/misc/CI-CD.xmind>)
- [wsl.xmind](<command_line/misc/wsl.xmind>)、[虚拟机.xmind](<command_line/misc/虚拟机.xmind>)
- [PowerShell-CMD.xmind](<command_line/misc/PowerShell-CMD.xmind>)、[bat批处理文件.xmind](<command_line/misc/bat批处理文件.xmind>)
- [go语言常见的命令行操作.xmind](<command_line/misc/go语言常见的命令行操作.xmind>)、[lua脚本.xmind](<command_line/misc/lua脚本.xmind>)
- [终端ai-Pi.xmind](<command_line/misc/终端ai-Pi.xmind>)

文字笔记：

- [git基础操作.md](<command_line/misc/git基础操作.md>)
- [Pi结构说明-20260913.md](<command_line/misc/Pi结构说明-20260913.md>)

### 二、`database/` — 服务组件（6）

脑图：

- [MySQL.xmind](<database/MySQL.xmind>)
- [redis.xmind](<database/redis.xmind>)
- [es-kibana.xmind](<database/es-kibana.xmind>)
- [kafka.xmind](<database/kafka.xmind>)

文字笔记：

- [MySQL 指令速查笔记.md](<database/MySQL 指令速查笔记.md>)
- [简单介绍.md](<database/简单介绍.md>)（MySQL 数据类型）

### 三、`idea/` — 编程语言与框架（52）

#### Go（45）

基础（`基础/`）：

- 脑图：[go语言编程概念.xmind](<idea/go/基础/go语言编程概念.xmind>)、[标准库.xmind](<idea/go/基础/标准库.xmind>)、[go内置函数.xmind](<idea/go/基础/go内置函数.xmind>)、[fmt包.xmind](<idea/go/基础/fmt包.xmind>)、[第三方包.xmind](<idea/go/基础/第三方包.xmind>)
- 文字：[go语言基础.md](<idea/go/基础/go语言基础.md>)

组件（`组件/`）：

- [gin框架.xmind](<idea/go/组件/gin框架.xmind>)
- [gorm.xmind](<idea/go/组件/gorm.xmind>)
- [go-redis.xmind](<idea/go/组件/go-redis.xmind>)
- [go操作es.xmind](<idea/go/组件/go操作es.xmind>)
- [client-go.xmind](<idea/go/组件/client-go.xmind>)
- [middleware.xmind](<idea/go/组件/middleware.xmind>)
- [pkg.xmind](<idea/go/组件/pkg.xmind>)

专高阶段笔记（`专高阶段笔记/`）：

- 脑图：[go语言微服务框架-专高一.xmind](<idea/go/专高阶段笔记/go语言微服务框架-专高一.xmind>)、[go微服务框架-专高2.xmind](<idea/go/专高阶段笔记/go微服务框架-专高2.xmind>)、[专高三-微服务.xmind](<idea/go/专高阶段笔记/专高三-微服务.xmind>)、[专高四.xmind](<idea/go/专高阶段笔记/专高四.xmind>)、[微服务-智医快线.xmind](<idea/go/专高阶段笔记/微服务-智医快线.xmind>)、[微服务-电商服务.xmind](<idea/go/专高阶段笔记/微服务-电商服务.xmind>)
- ES / Redis 文字笔记：[note-elasticsearch.md](<idea/go/专高阶段笔记/note-elasticsearch.md>)、[note-elasticsearch-v9.md](<idea/go/专高阶段笔记/note-elasticsearch-v9.md>)、[note-redis.md](<idea/go/专高阶段笔记/note-redis.md>)
- ES v9 教程一（含 9 张配图）：[Markdown](<idea/go/专高阶段笔记/es_v9创建、搜索教程/es_v9创建、搜索教程.md>)、[单文件 HTML](<idea/go/专高阶段笔记/es_v9创建、搜索教程/es_v9创建、搜索教程-单文件版.html>)、[美化版 HTML](<idea/go/专高阶段笔记/es_v9创建、搜索教程/es_v9创建、搜索教程-美化版.html>)
- ES v9 教程二（含 8 张配图）：[Markdown](<idea/go/专高阶段笔记/es_v9添加、搜索教程2/es_v9添加、搜索教程.md>)

client-go：

- [WSL_GoLand_Minikube环境搭建笔记.md](<idea/go/client-go框架/WSL_GoLand_Minikube环境搭建笔记.md>)

#### 其他语言与标记（7）

- 脑图：[MarkDown.xmind](<idea/misc/MarkDown.xmind>)、[YAML.xmind](<idea/misc/YAML.xmind>)、[正则表达式.xmind](<idea/misc/正则表达式.xmind>)、[npm前端开发.xmind](<idea/misc/npm前端开发.xmind>)、[uniapp.xmind](<idea/misc/uniapp.xmind>)、[python脚本基础.xmind](<idea/misc/python脚本基础.xmind>)
- 文字：[Markdown 语法.md](<idea/misc/Markdown 语法.md>)

### 四、`misc/` — 杂项（24）

工具与资料：

- [ApiPost快捷键.xmind](<misc/ApiPost快捷键.xmind>)、[edge扩展插件.xmind](<misc/edge扩展插件.xmind>)、[DSH.xmind](<misc/DSH.xmind>)、[编程工具及其下载地址.xmind](<misc/编程工具及其下载地址.xmind>)
- [ai-agent.xmind](<misc/ai-agent.xmind>)、[opus5.5视频生成教程.xmind](<misc/opus5.5视频生成教程.xmind>)、[面试八股文-秘籍.xmind](<misc/面试八股文-秘籍.xmind>)
- [收藏的网页.xmind](<misc/收藏的网页.xmind>) / [收藏的网页.md](<misc/收藏的网页.md>)

服务器 / SSH / 网络（文字 + 截图）：

- [1Panel创建服务器实例指南.md](<misc/server/1Panel创建服务器实例指南.md>)（同目录 3 张截图）
- [码云生成ssh公钥完整指南.md](<misc/ssh/码云生成ssh公钥完整指南.md>)（同目录 9 张截图）
- [network/readme.md](<misc/network/readme.md>)（Windows DNS 截图 5 张 + 工具地址）

### 五、`images/` — 全站图片（9）

[YAML.png](<images/YAML.png>)、[git工作流程图.jpg](<images/git工作流程图.jpg>)、[kub.png](<images/kub.png>)、[kubectl-commend-area.png](<images/kubectl-commend-area.png>)、[windowDNS1.png](<images/windowDNS1.png>)、[windowDNS2.png](<images/windowDNS2.png>)、[windowDNS3.png](<images/windowDNS3.png>)、[windowDNS4.png](<images/windowDNS4.png>)、[windowDNS5.png](<images/windowDNS5.png>)

各主题 Markdown 通过相对路径引用这里或同目录下的配图；移动笔记文件时需同步调整图片相对层级。

---

## 维护约定

- 新增笔记按「内容定位」放进对应顶层域，同名主题下 `.xmind` 与 `.md` 并列，不按载体另建目录。
- 新增文件后同步更新本 README 的索引条目，保持目录、数量与链接一致。
- 文件名避免 `&&`、空格、括号等特殊字符，统一用 `-` 替代；中文保留。
- 图片优先放 `images/` 统一引用；教程专属配图可放教程目录的 `images/` 下。
- 非公开笔记不要提交进仓库，可用 `.gitignore` 单文件忽略，并另行备份（`.gitignore` 只管不进版本控制，不保证文件不被删除）。
