# WattWorth 安装目录

此公开目录只包含应用名称、版本、支持的架构和私有镜像地址，不含应用源码、网页、HA 实体设置或访问令牌。

应用源码和镜像保持私有。镜像地址：`ghcr.io/jiangte2000/wattworth-dashboard`。

## 首次接入

1. 在 GitHub 生成有有效期的 Personal access token (classic)，只勾选 read:packages，账号必须有该私有镜像的下载权限。不要勾选 repo、write:packages 或 delete:packages。不要将令牌发到聊天、提交到仓库或写进仓库 URL。
2. HA 设置 → 应用 → 应用商店 → 右上角菜单 → 容器仓库凭据（Registry credentials）。服务器填 ghcr.io，用户名填授权的 GitHub 账号，密码填只读令牌。
3. 在同一菜单的“仓库”添加 https://github.com/jiangte2000/wattworth-ha-index 。
4. 保留现有本地 WattWorth 应用，先备份 HA。并行安装仓库版 WattWorth 热水管理，核对原有温度传感器、继电器、费率和温控设置后，再选择新侧边栏入口。
5. 每台独立 HA 都需要配置下载凭据。令牌过期或撤销后需要更新凭据。

当前应用继续依赖各台 HA 已安装的 WattWorth 后台和实体；它不为全新 HA 安装后端。不要卸载或重置现有自定义集成。

## 后续更新

先在私有源码仓库完成测试，再运行 Publish private WattWorth image。镜像发布成功后，把这里的 config.json 版本改成对应镜像标签。HA 检查到新版本后可以手动更新，或在该应用上开启自动更新。

GitHub 提交不会立即强制所有设备更新；HA 需要检查更新并成功下载镜像。应用更新不应写入 HA 的实体与运行设置。应用源码与持久化存储键必须保持兼容。