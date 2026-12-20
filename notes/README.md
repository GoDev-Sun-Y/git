# Notes

学习笔记统一索引。XMind 脑图与文字笔记按主题放在一起，不再按载体分目录。

四个顶层域按内容定位划分：

- `command_line/`：命令行操作，核心是「怎么敲命令」
- `database/`：服务组件，核心是「部署/使用什么服务」
- `idea/`：编程语言，核心是「写代码的语法和框架」
- `other/`：不属于上面三者的内容
- `images/`：全站图片资源，被各主题 md 统一引用

## 目录结构

```text
notes/
├── command_line/
│   ├── git/            Git 脑图 + 文字笔记
│   ├── linux/          Linux 命令、目录、环境配置、上线问题、1Panel
│   ├── shell/          PowerShell、CMD、bat、终端 AI Pi
│   ├── docker/         Docker 脑图 + compose 部署文件 + Zabbix 7/8 监控
│   ├── kubernetes/     K8s 脑图（Pod、Service、CRD 等）+ 旧版 K8s 文字笔记
│   │   └── beginners/  K8s 入门文字笔记 + yaml 示例
│   ├── wsl-vm/         WSL、虚拟机（脑图 + 踩坑笔记）
│   └── misc/           CI/CD、Go 命令行操作
│
├── database/
│   ├── mysql/          MySQL 脑图 + MySQL 公式/笔记
│   ├── redis/          Redis
│   ├── elasticsearch/  ES + Kibana
│   └── kafka/          Kafka
│
├── idea/
│   ├── go/
│   │   ├── fundamentals/   语言概念、标准库、内置函数、fmt、第三方包
│   │   ├── frameworks/     gin、gorm、go-redis、client-go、middleware、pkg
│   │   ├── microservices/  微服务框架与项目实践
│   │   └── 文字笔记         Go 基础文字笔记
│   ├── python/         Python 脚本基础
│   ├── frontend/       npm、uniapp
│   └── markup/         Markdown、YAML、正则表达式（脑图 + 文字笔记）
│
├── other/
│   ├── ai/             AI agent、视频生成工具
│   ├── tools/          ApiPost、edge 插件、DSH、工具下载
│   ├── bookmarks/      收藏的网页
│   ├── career/         面试八股文、全栈技术栈
│   ├── server/         1Panel 服务器实例搭建（含截图）
│   ├── ssh/            SSH 公钥生成指南（含截图）
│   └── network/        网络配置笔记（含截图）
│
└── images/             全站图片，供各 md 相对引用
```

## 文件命名

- 特殊字符已规范化：`&&`、空格、括号、间隔号统一替换为 `-`，中文保留。
- 例：`CR（自定义资源） && CRD(...)` → `CR-CRD.xmind`。

## 图片引用

所有 md 的图片统一指向 `images/`，使用相对路径。例如：

- `command_line/git/readme.md` → `../../images/git工作流程图.jpg`
- `command_line/kubernetes/01基础概念/readme.md` → `../../../images/kub.png`

移动 md 文件时需同步调整相对层级。
