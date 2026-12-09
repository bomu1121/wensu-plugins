# wensu-plugins

文溯（Wensu）插件市场索引。规范源在 GitHub，宿主默认从 jsDelivr 镜像拉取：

```text
https://cdn.jsdelivr.net/gh/bomu1121/wensu-plugins@main/catalog.json
```

并校验同目录的 `catalog.json.sig`（Ed25519）。当前签名 keyId 为 `wensu-plugins-2027`；`wensu-plugins-2026` 继续被宿主信任，用于验证更早发布的 release。规范源：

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
5. 增量更新索引时不要整表重建：用宿主仓库的 `npm run catalog:advance`（`tools/advance-catalog.mjs`）。它只替换本地 `dist/registry.json` 版本严格高于线上的插件块，其余 release 块逐字节保留；重新打包过的旧插件字节不同，整表重建会让已发布签名失效。每条新版本都必须有 `dist/<zip>.sig.json` 和真实的 `publishedAt`。

6. 推送后刷新 jsDelivr 缓存（分支内容默认缓存约 12 小时）：

   ```text
   https://purge.jsdelivr.net/gh/bomu1121/wensu-plugins@main/catalog.json
   https://purge.jsdelivr.net/gh/bomu1121/wensu-plugins@main/catalog.json.sig
   ```

## 密钥轮换（2026-12-09）

`wensu-plugins-2026` 的私钥生成在另一台机器上，没有随仓库或索引迁移，导致索引无法刷新。宿主从 P455 起同时信任：

- `wensu-plugins-2027`：当前签名密钥，索引和后续 release 用它签；
- `wensu-plugins-2026`：历史密钥，只用于验证已经发布的 release。

release 块（`version` / `zip` / `sha256` / `signature` / `size` / `publishedAt`）在轮换时保持逐字节不变，因此旧包不需要重签，也不会因为换索引密钥而失效。只允许改写展示字段（摘要、描述、分类、关键词、截图）。

## 换行与签名

`catalog.json` 和 `catalog.json.sig` 已在 `.gitattributes` 中标记为 `-text`。签名覆盖原始字节，任何换行转换（`core.autocrlf`）都会让验签失败；不要在检出后重新格式化这两个文件。

## 签名载荷

release 签名覆盖：

```text
"wensu-plugin-v1\0" + id + "\0" + version + "\0" + sha256 + "\0" + minAppVersion
```

索引签名覆盖 `catalog.json` 原始字节。私钥不进入本仓库。
