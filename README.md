# WattWorth HA 安装目录

应用源码和镜像已公开，安装与更新无需 GitHub 令牌或容器仓库凭据。

## 安装

1. HA：设置 → 应用 → 安装应用 → 右上角菜单 → 仓库。
2. 添加 https://github.com/jiangte2000/wattworth-ha-index 。
3. 找到 WattWorth 热水管理并安装。当前版本 0.1.2，支持 amd64、aarch64。
4. 保留原来的本地 WattWorth 应用，先备份 HA。并行安装后核对原有实体、费率、温度传感器、暂停时段和温控状态，再切换侧边栏入口。
5. 在仓库版应用页按需开启自动更新。每台独立 HA 都需首次接入；同一台 HA 的各客户端共用应用版本。

此应用需要已经安装的 WattWorth HA 后台和实体；不安装或重置原有后台与运行配置。不同来源的应用安装 ID 和 Ingress 入口会变化，不要先卸载旧应用。

源码：https://github.com/jiangte2000/wattworth-ha-app
镜像：ghcr.io/jiangte2000/wattworth-dashboard

## 后续发布

先构建并发布对应标签的镜像，成功后再更新本目录的 config.json 版本。仅提交源码不会立即让所有设备更新；HA 需要检查更新并下载新版本。本目录仅包含版本和镜像位置，不包含各台 HA 的实际设置。


## 0.1.2 配套后台升级

本版在实体控制中新增累计用电量、实时功率和实时电流。现有 HA 后台需要一次单文件升级并手动重启 HA，详情：[后台升级说明](https://github.com/jiangte2000/wattworth-ha-app/blob/main/backend/README.md)。应用更新不会修改自定义集成；后台未升级时，新字段会禁用并提示升级，原设置保留。
