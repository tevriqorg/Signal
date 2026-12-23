# AGENTS — P6｜Signal（公开源码仓）

> 本仓库是 `P6｜Signal` 的公开源码仓库（`public-source` + `private-companion` 双面路由）。
> 公开协作与构建规则遵循 `tevriqorg/context` 公开安全基线（`SIGNING_POLICY` / `OPEN_SOURCE_POLICY` / `REPOSITORY_POLICY`）。

## 仓库边界

- **本仓库承载**：Android / Server 源码、公开测试、CI 工作流与发布产物；
- **私有需求 / 设计 / 部署真相**：统一由私有伴生路径管理（不在此公开仓写入任何私网域名、内部 IP、设备信息、密钥或原始数据）；
- **App 签名**：遵循统一 Fail-Closed 原则，严禁提交 `.jks` / `.keystore` / `signing.properties` 或静默回退 `debug.keystore`；
- **隐私与分支**：禁止提交真实姓名、私人邮箱或 `.local` 提交身份；PR / Commit 说明附来源标识（不追加到仓库文件正文末尾），短期分支合并后删除。
