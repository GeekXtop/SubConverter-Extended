# local-customizations 分支维护手册

`master` 为纯上游镜像；fork 全部自研改动维护在 `local-customizations`，push 自动触发 GHCR `linux/amd64` 镜像发布。

## 分支定位

- `master`：跟随 `upstream/master`，不做本地修改。
- `local-customizations`：基于最新 `master` 变基维护，含四类定制：
  1. **remote policy**：置空示例配置默认外部模板，移除 `settings.cpp` 硬编码远程默认与 `rulesets.toml` 远程条目；reload 时清空 `defaultExtConfig`。
  2. **GHCR 分发**：`.github/workflows/build-fork-ghcr.yml` 发布 `ghcr.io/geekxtop/subconverter-extended`（`linux/amd64`）。
  3. **部署配置**：`docker-compose.yml` 指向 fork GHCR 镜像与 `MANAGED_CONFIG_PREFIX`。
  4. **测试与文档**：`tests/test_default_remote_policy.py`、`tests/test_fork_ghcr_workflow.py`、`tests/test_verify_amd64_manifest.py` 与本手册。

## 上游同步策略

- 先建本地备份：`git branch backup/local-customizations-pre-sync-<YYYYMMDD> local-customizations`。
- 同步 `master` 必须重置而非合并（上游曾重写历史，merge 会污染 merge-base）：
  `git fetch upstream --tags && git checkout master && git reset --hard upstream/master && git push --force-with-lease origin master`（并补推缺失的上游标签）。
- 变基只重放 fork 提交，务必指定**旧 `master` 提交哈希**作为上游起点：
  `git rebase --onto master <旧master> local-customizations`。
- 每次同步后核对 `master` 上的 `settings.cpp`、`pref.example.*`、`rulesets.toml`，确认远程默认动机是否仍需保留。

## GHCR 镜像构建与 Actions 治理

- 触发：push 到 `local-customizations`（豁免 `README*.md`、`docker-compose.yml`、`docs/**`）或手动 `workflow_dispatch`。
- 流程（全套 Node 24 Action：`checkout@v7`、`setup-buildx-action@v4`、`login-action@v4`、`build-push-action@v7`）：Python 单测 → 依赖快照校验 → 构建 `ci-<sha>` → 内联容器冒烟测试（`TZ=Asia/Shanghai`、无 COCR 产物、COCR 路由 404）→ 校验分支头未前进 → 晋升 `latest` / `local-customizations` / `sha-<sha>` → 校验 amd64 manifest。
- 工作流治理：仓库级已禁用 9 个上游工作流，仅保留 `build-fork-ghcr.yml` 与 `cleanup-workflows.yml` 为 `active`；**不要删除** Git 内的上游 `.yml` 文件，以免破坏 `master` 纯镜像与变基零冲突。
- 脆弱依赖提醒：`scripts/ci/docker-build-args.sh` 与 `scripts/ci/dependency_snapshot.py` 仍共用上游文件；若上游移除或重构，应直接收编为 fork 自有。

## 局域网部署（192.168.100.105）

- 主机：`root@192.168.100.105`（Ubuntu），目录 `/root/SubConverter-Extended`，容器 `SubConverter-Extended`，镜像 `ghcr.io/geekxtop/subconverter-extended:latest`。
- 更新：`ssh root@192.168.100.105 "cd /root/SubConverter-Extended && docker compose pull && docker compose up -d"`。
- 核验：容器 `Up`、镜像 `revision` 标签匹配目标 SHA、`curl -s http://localhost:25500/version` 返回 200、容器内无 `/base/Custom_OpenClash_Rules` 且对应路由返回 404。
- 回滚：在 `docker-compose.yml` 中将镜像固定为 `ghcr.io/geekxtop/subconverter-extended@sha256:<旧digest>` 后 `docker compose up -d`。
- 网络备注：在 `192.168.100.1` Fake-IP（`198.18.0.0/15`）环境中需保持 `security.profile = "lan"`；若切换为 `public` 或 `strict`，SSRF 校验会拦截 `198.18.0.0/15` 外部请求。

## 维护台账

| 日期 | 事项 | 摘要 |
| --- | --- | --- |
| 2026-12-11 | 上游同步 + CI 治理 + 105 部署 | 上游 `620bb2e` (`v1.11.4`) → `9f5b856` (`v1.13.0`)（+80 提交，12 标签）；17 提交 `--onto` 零冲突变基，备份 `backup/local-customizations-pre-sync-20261211` (`5b77fe1`)；禁用 9 个上游工作流并升级 `build-fork-ghcr.yml` 至 Node 24 Action；移除 `docs/superpowers/` 并精简手册；105 容器更新至 `local-1b4c3f372a4b`（GHCR 索引 `sha256:37013b13…`，通过本机代理拉取后 `docker load` 导入）并验收通过。 |
| 2026-11-11 | 上游同步 + 105 部署 | 上游 `9c95d23` → `620bb2e` (`v1.11.4`)（+31 提交，8 标签），14 提交零冲突变基，备份 `backup/local-customizations-pre-sync-20261111` (`1fec0b2`)；105 容器更新至 `local-6d8644b54778`（`sha256:206f4c13…`）并通过核验。 |
| 2026-10-27 | 历史重写同步 + CI 修复 + 部署 | 上游强推重写后改用 `master` reset + `--onto` 重放 11 个 fork 提交；内联容器冒烟步骤替代上游已删本地 action；105 更新至 `local-b8e6d0786f0a`（`sha256:dd7c78ed…`）。 |
