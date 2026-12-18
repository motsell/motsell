# 自建 n8n 3.4.2 与 Docker Compose 迁移到欧洲 VPS 指南（含结账方式核验）

将自建的 n8n 或 Docker Compose + PostgreSQL 应用迁移到新的 Linux VPS 时，常见故障来自卷名称变化、缺失 `N8N_ENCRYPTION_KEY`，或没有提前做独立的数据库恢复验证。

本文整理了面向 n8n 3.4.2 与 Docker Compose 的迁移核对步骤，以及 MOTSELL 德国、芬兰自维护 Linux VPS 的实时套餐、排队与付款说明。

## 迁移 n8n 与 Docker Compose 前必须核对的四件事

### 1. Compose 项目名引起的卷前缀变化

Docker Compose 默认使用所在目录名作为项目前缀。根据我们公开的 [Compose 项目名对比实验](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md)，同一份 `compose.yaml` 分别放在 `original-workspace` 和 `new-workspace` 目录中解析时，PostgreSQL 命名卷会从 `original-workspace_pgdata` 变为 `new-workspace_pgdata`。如果不指定一致的 `--project-name` 或顶层 `name:`，新 VPS 上的数据库会以空卷启动。

反之，在同一台宿主机上使用显式 `name:` 或 `external: true` 会跳过项目前缀，导致测试项目误连生产数据卷。在切换前，建议在本地导出源与目标的规范化配置（注意：`docker compose config` 会展开环境变量，切勿上传或公开该 JSON）：

```sh
docker compose config --format json > source.json
```

可以使用本地处理数据的[浏览器离线检查工具](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=zh_n8n_docker)或运行 CLI 比对：

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

配置一致只说明命名和挂载结构对齐，仍需通过独立的数据库恢复测试验证数据可用性（可参考开源的 [PostgreSQL 恢复演练仓库](https://github.com/motsell/compose-migration-lab)）。

### 2. 完整备份 n8n 的密钥、数据库与数据卷

仅导出 JSON 工作流无法恢复完整实例。迁移现有 n8n 实例时，需要同时保留：

1. 私有 `.env` 中的原始 `N8N_ENCRYPTION_KEY`，缺少该密钥将无法解密 PostgreSQL 中保存的第三方凭证。
2. PostgreSQL 自定义格式逻辑备份（`pg_dump -Fc`），例如 [MOTSELL n8n Compose 启动模板](https://github.com/motsell/n8n-compose-starter) 使用 `postgres:17-alpine`。
3. 挂载于 `/home/node/.n8n` 的应用卷 `n8n_data`。
4. 若同时迁移 HTTPS 入口，保留 Caddy 配置与证书卷。

### 3. 避免 Docker 空卷初始化覆盖与版本回退误区

在 2026 年 12 月 2 日基于 n8n 3.4.2、PostgreSQL 17.12 与 Caddy 2.11.9 的公开隔离恢复演练中（[验证记录](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)），容器首次创建时 Docker 可能会把镜像内的文件写入空卷，导致恢复脚本因卷非空而中止。向新项目恢复应用卷时，应避免空卷在恢复前被镜像自动填充，且不要通过清空现有生产数据卷来绕过检查。

若计划从 n8n 2.x 升级到 3.4.2，需先在隔离副本演练。3.x 会修改数据库结构，回退 2.x 必须恢复升级前备份到独立数据卷，不能只改回旧镜像标签。使用 npm/npx 安装的实例需先迁至 Docker 再升级 3.x；n8n 1.x 官方支持将于 2026 年 12 月 31 日结束。

### 4. 计算迁移期并存磁盘空间

迁移过程中，系统与 Docker 镜像、压缩备份包、解压后的 PostgreSQL 数据及索引、WAL 与临时文件会同时占用目标磁盘。下单前可通过[迁移磁盘空间计算器（英文）](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=zh_n8n_docker#migration-disk-fit)核对总量，并参考 [n8n VPS 配置指南（英文）](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=zh_n8n_docker)。

## 德国与芬兰 KVM Linux VPS 配置与美元报价

MOTSELL 提供德国（纽伦堡、法尔肯施泰因）和芬兰（赫尔辛基）的自维护 KVM Linux VPS，采用本地 NVMe SSD，交付后提供 IPv4（若数据中心分配则含 IPv6）与 `root` SSH 权限。vCPU 与 10 Gbit/s 冗余主机上行链路为共享资源，不保证单台固定带宽。

| 套餐 | 配置 | 1 个月 | 3 个月 | 6 个月 | 12 个月 |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU · 4 GB RAM · 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU · 8 GB RAM · 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU · 16 GB RAM · 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

入门 4 GB 内存适合轻量 n8n 工作流；若运行大载荷 JSON、无头浏览器或与数据库并行构建，建议对比 8 GB 或 16 GB 套餐。上述套餐均不包含 GPU。

[前往 n8n VPS 套餐页下单（英文）](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=zh_n8n_docker#order) · [查看 Docker VPS 方案（英文）](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=zh_n8n_docker#order) · [全部 Linux VPS 套餐（英文）](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=zh_n8n_docker#order)

## 结账方式核验（Digiseller 与 Alipay China 说明）

首次下单无需提前注册 MOTSELL 账号或预存余额。付款处理完成后，你会收到邮件中的控制台登录链接，可在控制台内选择可用城市和 Linux 镜像（若控制台提供了 Ubuntu 24.04 Docker CE 应用镜像也可直接选用）。

订单通过 Digiseller 结账。2026 年 12 月 18 日实测 Digiseller 商品实时接口（`id_d=2988381`，`v=2`）返回的可用方式包括 `Card`、`Binance Pay`、`USDT`、`Bitcoin`、`Litecoin`、`Ethereum`、`PIX`、`PhonePe (UPI)`、`SberPay`、`Faster Payments System`、`WebMoney`、`PAYMER`、`Gift Card` 与 `Digiseller`；当前实时列表不含 `Alipay China`。

尽管部分英文页面保留了早期方式说明（另见基础版[中文购买说明](vps-alipay.zh-cn.md)），但支付渠道会随地区与时间调整，且不保证特定本地支付或币种可用。付款前请以 Digiseller 结账页面当时实际显示的可选方式、币种与最终金额为准；如需提前确认具体付款方式或发票要求，请在下单前联系 `support@motsell.com`。

## 交付、排队与网络说明

1. 若所选机房容量紧张，订单可能进入排队状态。租期自服务器实际交付时开始计算。
2. VPS 为完全自维护：操作系统安全更新、n8n 与容器升级、域名解析及异地备份均由购买者自行负责。
3. 机房位于德国和芬兰，面向欧洲服务及常规 API/Webhook 自动化。如果你或你的用户主要在中国大陆，请先从实际网络环境测试访问延迟；德国与芬兰机房采用常规欧洲网络路由，未针对中国大陆做线路优化，仅用于合法的常规服务端与应用部署。
