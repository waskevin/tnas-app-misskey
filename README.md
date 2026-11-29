# Misskey for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://misskey.io/
- Docker 镜像：`misskey/misskey:2026.11.1`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

本 Compose 按上游 `compose_example.yml` 结构包含 Misskey、PostgreSQL 18 和 Redis 7，宿主端口 14563 映射到容器 3000。首次部署必须替换 `POSTGRES_PASSWORD` 与 `config/misskey.yml` 中的数据库密码和实例 URL；`files`、`db`、`redis` 均持久化。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
