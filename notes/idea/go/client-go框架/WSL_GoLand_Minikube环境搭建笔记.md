# WSL + GoLand + Minikube 环境搭建笔记

## 一、Windows 端准备

### 1. 安装 WSL

以**管理员身份**打开 PowerShell，执行：

```powershell
wsl --install
```

- 默认安装 Ubuntu，如需指定版本：`wsl --install -d Ubuntu`
- 安装完成后**重启电脑**
- 首次启动按提示设置用户名和密码

### 2. 安装 Go（Windows 端）

1. 前往 [go.dev/dl](https://go.dev/dl) 下载 Windows 安装包（`.msi`）
2. 双击安装，默认路径 `C:\Go\`，自动配置 PATH
3. 验证：重新打开 PowerShell，执行 `go version`

### 3. 安装 GoLand（Windows 端）

1. 前往 [jetbrains.com/go](https://www.jetbrains.com/go/) 下载并安装
2. 安装完成后先不急着打开项目

### 4. 安装 Docker（Windows 端 / Docker Desktop）

Minikube 默认使用 Docker 驱动，需先在 Windows 端安装 Docker Desktop 并开启 WSL2 集成。

1. 前往 [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) 下载 Windows 安装包（`.exe`）
2. 双击安装，**勾选 "Use WSL 2 instead of Hyper-V"**（默认已勾选），完成安装
3. 启动 Docker Desktop → **Settings（设置）** → **Resources → WSL Integration**
4. 勾选你的 Ubuntu 发行版（如 `Ubuntu`），点击 **Apply & Restart**
5. 在 WSL 终端验证：

```bash
docker version
docker run --rm hello-world
```

> 看到 `Hello from Docker!` 即说明 Docker 已就绪，Minikube 的 `--driver=docker` 才能正常工作。

### 5. 安装 kubectl（Windows 端，可选）

若希望在 Windows 端直接操作集群，可单独安装 kubectl；纯 WSL 工作流可跳过，直接在 WSL 内安装（见第二节）。

1. 用 PowerShell 下载（请替换版本号）：

```powershell
curl.exe -LO https://dl.k8s.io/release/v1.32.0/bin/windows/amd64/kubectl.exe
```

2. 将 `kubectl.exe` 放入固定目录（如 `C:\kubectl\`），并把该目录加入系统 PATH
3. 重新打开 PowerShell 验证：

```powershell
kubectl version --client
```

---

## 二、WSL 内环境配置

### 1. 安装 kubectl（WSL 内）

```bash
# 下载最新稳定版 kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# 验证
kubectl version --client
```

> 提示：Minikube 自带 `minikube kubectl --` 子命令，但本笔记统一使用独立安装的 kubectl。

### 2. 部署 Minikube

```bash
# 下载安装 Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# 启动集群（使用 Docker 驱动，需先安装 Docker）
minikube start --driver=docker

# 验证
kubectl get nodes
```

### 3. 安装 Go（WSL 内）

```bash
# 下载并解压
wget https://go.dev/dl/go1.27.2.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.27.2.linux-amd64.tar.gz
rm go1.27.2.linux-amd64.tar.gz

# 配置环境变量，写入 ~/.bashrc
cat >> ~/.bashrc << 'EOF'
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
export GOPROXY=https://goproxy.cn,direct
EOF

# 生效并验证
source ~/.bashrc
go version
```

### 4. 创建项目目录

```bash
mkdir -p ~/go_projects/k8s-client-lab
cd ~/go_projects/k8s-client-lab
go mod init k8s-client-lab
```

---

## 三、GoLand 远程连接 WSL

### 步骤

1. 打开 GoLand → 左上角 **File（文件）** → **Remote Development（远程开发）**
2. 选择 **WSL**
3. 在实例列表中选择 **Ubuntu**
4. 点击 **"下载 IDE 并连接"**

### ⚠️ 版本选择要点

| 选项 | 建议 |
|------|------|
| WSL 端 IDE 版本 | **稳定版**（如 `GoLand 2026.2.3`），不要用 EAP 预览版 |
| 版本一致性 | Windows 端和 WSL 端的 GoLand **版本号必须完全一致** |

> 如果 Windows 端装的是稳定版，WSL 端也必须选同一个稳定版；EAP 同理。版本不一致会导致连接失败。

### ⚠️ 工作目录要点

- **项目目录**：指定为 WSL 内当前用户目录下的 Go 项目文件夹
  ```
  /home/你的用户名/go_projects
  ```
- **路径必须全英文**，避免中文或特殊字符导致编译/缓存异常

推荐目录结构：

```
~/go_projects/
└── k8s-client-lab/
    ├── cmd/
    │   ├── ping/
    │   │   └── main.go
    │   └── day3-create/
    │       └── main.go
    ├── go.mod
    └── go.sum
```

### 等待部署完成

- 首次连接时 GoLand 会在 WSL 内下载对应版本的 IDE 后端
- 进度条走完后自动进入远程开发界面
- 底部状态栏显示 WSL 连接标识即表示成功

---

## 四、验证环境

在 GoLand 终端中依次执行：

```bash
# 1. 验证 Go 环境
go version
go env GOPATH

# 2. 验证 K8s 集群
kubectl get nodes
kubectl get pods -A

# 3. 运行测试程序
cd ~/go_projects/k8s-client-lab
go run cmd/ping/main.go
```

预期输出：

```
集群中共有 9 个 Pods
```

---

## 五、常见问题速查

| 问题 | 原因 | 解决 |
|------|------|------|
| 连接后无响应/自动退出 | 旧后端缓存损坏 | `rm -rf ~/.cache/JetBrains/RemoteDev` 后重连 |
| 卡在"下载 IDE" | WSL 网络不通 | 检查 `.wslconfig` 的 `networkingMode`，必要时回退 NAT 模式 |
| 找不到 WSL 实例 | Windows PATH 缺少 `C:\Windows\System32\` | 在系统环境变量 PATH 中补回 |
| `mkdir /gowork: permission denied` | GOPATH 设为系统根目录，普通用户无权限 | 改回 `export GOPATH=$HOME/go` |
| kubeconfig 找不到 | 路径未指定或权限不足 | `chmod 600 ~/.kube/config`，代码中显式指定绝对路径 |
| 版本不一致报错 | Windows 与 WSL 的 GoLand 版本不同 | 两端统一为同一稳定版 |
| 路径含中文导致异常 | 工作目录含中文或特殊字符 | 使用全英文路径 |
| `Failed to translate 'E:\Pi'` | Windows 环境变量 PATH 有残留无效路径 | 清理系统环境变量 PATH 中的无效条目 |

---

## 六、WSL 网络配置（.wslconfig）

文件路径：`C:\Users\你的用户名\.wslconfig`

```ini
[wsl2]
memory=12GB
processors=8
swap=2GB
autoMemoryReclaim=dropCache
# networkingMode=mirrored   # 如遇 VPN/TUN 模式网络不通，注释掉回退 NAT
# autoProxy=true
# dnsTunneling=true
# firewall=true
```

修改后必须执行 `wsl --shutdown` 重启 WSL 才能生效。

### 验证网络

```bash
curl -s -m 5 -o /dev/null -w "%{http_code}" https://www.baidu.com
# 返回 200 即正常
```

---

## 七、速查命令表

```bash
# WSL 彻底重启
wsl --shutdown

# 清理 GoLand 远程后端缓存
rm -rf ~/.cache/JetBrains/RemoteDev

# 修复 kubeconfig 权限
chmod 600 ~/.kube/config

# 验证 Go 环境
go version && go env GOPATH

# 验证网络
curl -s -m 5 -o /dev/null -w "%{http_code}" https://www.baidu.com

# 验证 K8s 连通
kubectl get nodes
kubectl get pods -A

# 运行 client-go 程序
go run cmd/ping/main.go
```

---

## 八、学习路线

| 阶段 | 内容 | 状态 |
|------|------|------|
| Day 1 | 环境搭建：Go + WSL + GoLand + Minikube | ✅ |
| Day 2 | 连通性验证：kubeconfig 加载 + clientset 创建 + List Pod/Node | ✅ |
| Day 3 | 核心资源 CRUD：创建/删除 Pod、Deployment、Service | 📍 |
| Day 4 | Informer 机制与 ListWatch | ⏳ |
| Day 5 | Workqueue + 自定义控制器 | ⏳ |
| Day 6+ | 进阶主题：Leader Election / Dynamic Client / Code Generator | ⏳ |

---

> 📌 每完成一个 Day 的目标，在此文档末尾追加对应的操作记录和代码片段。
