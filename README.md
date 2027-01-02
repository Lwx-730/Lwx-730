# Hi, I'm Lwx-730

网络工程专业，喜欢把开源项目**读透、复现、再重写成自己的作品**。专注 Python、网络探测与信息安全，也在往机器学习方向拓展。

> 我的每个项目都走同一条路：读懂原理 → 搭环境 → 复现踩坑 → 自己设计重写 → 自包含测试 + CI → 中文文档 → 上线。下面是这些作品。

## 我的项目

| 项目 | 简介 | 技术栈 | 状态 |
|---|---|---|---|
| [my-port-scanner](https://github.com/Lwx-730/my-port-scanner) | 多线程 TCP 端口扫描器，命令行传参、超时控制、服务名识别、JSON 导出 | Python · `socket` · `ThreadPoolExecutor` | [![CI](https://github.com/Lwx-730/my-port-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-port-scanner/actions) |
| [my-network-scanner](https://github.com/Lwx-730/my-network-scanner) | LAN 存活主机发现，ARP / ICMP / TCP SYN 三模式 + CIDR + MAC 厂商识别 | Python · Scapy · 原始包 | [![CI](https://github.com/Lwx-730/my-network-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-network-scanner/actions) |
| [my-net-audit](https://github.com/Lwx-730/my-net-audit) | 四合一网络探测：TCP 端口状态细分、UDP 判定、ICMP 存活、TTL 推断 OS | Python · Scapy · 并发 | [![CI](https://github.com/Lwx-730/my-net-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-net-audit/actions) |
| [my-digit-classifier](https://github.com/Lwx-730/my-digit-classifier) | 纯 NumPy 手写三层全连接网络，反向传播 + mini-batch SGD 做数字分类 | Python · NumPy · MLP | [![CI](https://github.com/Lwx-730/my-digit-classifier/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-digit-classifier/actions) |
 | [my-cli-json](https://github.com/Lwx-730/my-cli-json) | 把 df/free/uptime/ps 等命令输出解析成结构化 JSON，装饰器自动注册解析器 | Python · 标准库 · CLI| [![CI](https://github.com/Lwx-730/my-cli-json/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-cli-json/actions) |
 | [my-webhook-deploy](https://github.com/Lwx-730/my-webhook-deploy) | 强制 HMAC-SHA256 验签的 GitHub Webhook 自动部署服务，防伪造与命令注入 | Python · HTTP · HMAC | [![CI](https://github.com/Lwx-730/my-webhook-deploy/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-webhook-deploy/actions) |
  | [my-grafana-backup](https://github.com/Lwx-730/my-grafana-backup) | 通过 Grafana API 批量备份/恢复仪表盘、数据源与告警规则，带 manifest 与归档安全校验 | Python · REST API · tar.gz | [![CI](https://github.com/Lwx-730/my-grafana-backup/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-grafana-backup/actions) |
 | [my-ops-panel](https://github.com/Lwx-730/my-ops-panel) | 声明式运维按钮面板：参数白名单、用户组 ACL、PBKDF2 登录、超时杀进程组与执行审计 | Python · HTTP · 单文件 Web UI | [![CI](https://github.com/Lwx-730/my-ops-panel/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/my-ops-panel/actions) |
  
<!--
  如何新增项目（这段注释不会显示在页面上）：
  在上方表格末尾复制一行，替换项目名、简介、技术栈、CI 徽章里的仓库名即可，例如：

  | [新项目名](https://github.com/Lwx-730/新项目名) | 一句话简介 | 技术栈 | [![CI](https://github.com/Lwx-730/新项目名/actions/workflows/ci.yml/badge.svg)](https://github.com/Lwx-730/新项目名/actions) |

  前提：新项目已配置同名 .github/workflows/ci.yml，徽章会自动变绿；
  若还没配 CI，状态列先留空或写 `🚧 WIP`，以后补上徽章即可。
-->

## 技术栈

`Python` · `NumPy` · `Scapy` · `socket` · `ThreadPoolExecutor` · `HMAC-SHA256 ` · `PBKDF2` · `HTTP` · `unittest` · `GitHub Actions` · `Ubuntu 24.04 LTS`

## 关于

- 网络工程专业，正在系统学习网络信息安全与网络工程实践
- 偏好从零实现：先理解底层机制（如原始包、反向传播），再谈用框架
- 每个作品都带自包含单元测试 + GitHub Actions CI + 中文 README（含踩坑记录）
- 欢迎 issue 与交流：https://github.com/Lwx-730
