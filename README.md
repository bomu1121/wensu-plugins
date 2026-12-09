# wensu-plugins

文溯（Wensu）插件市场索引。规范源在 GitHub，宿主默认从 jsDelivr 镜像拉取：

```text
https://cdn.jsdelivr.net/gh/bomu1121/wensu-plugins@main/catalog.json
```

并校验同目录的 `catalog.json.sig`（Ed25519，keyId `wensu-plugins-2026`）。规范源：

```text
https://raw.githubusercontent.com/bomu1121/wensu-plugins/main/catalog.json
```

部分网络会重置 `raw.githubusercontent.com`，所以默认走 jsDelivr；签名校验保证镜像内容不可伪造。

## 文件

- `catalog.json`：市场索引，`schemaVersion` 当前为 `1`。
- `catalog.json.sig`：对 `catalog.json` **原始字节**的 detached 签名；重新格式化 JSON 会使签名失效。

## 发布规则

1. 先发布插件仓库的 GitHub Release，确保 ZIP 资产可下载。
2. 以 release 中 **实际 ZIP 字节** 计算 SHA256 并签名；不要用另一台机器重新打包的近似产物代替。
3. 用签名后的 release 数据生成 `catalog.json`，再对索引签 `catalog.json.sig`。
4. 宿主只接受签名有效的索引和市场安装；手动 ZIP 安装仍标注为未签名。
5. 推送后刷新 jsDelivr 缓存（分支内容默认缓存约 12 小时）：

   ```text
   https://purge.jsdelivr.net/gh/bomu1121/wensu-plugins@main/catalog.json
   https://purge.jsdelivr.net/gh/bomu1121/wensu-plugins@main/catalog.json.sig
   ```

## 签名载荷

release 签名覆盖：

```text
"wensu-plugin-v1\0" + id + "\0" + version + "\0" + sha256 + "\0" + minAppVersion
```

索引签名覆盖 `catalog.json` 原始字节。私钥不进入本仓库。
