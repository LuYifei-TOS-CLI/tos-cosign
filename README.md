# cosign for TerraMaster TOS

使用 `cosign` 签名并校验文件和容器产物。上游开发者为 The Sigstore Authors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-cosign/releases)

在自己的工作目录里为本地 `artifact.txt` 做离线签名与验证。生成密钥时按提示输入密码。示例验证本地公钥签名，适用于此处没有透明日志记录的离线签名。

```sh
umask 077
cosign generate-key-pair
cosign signing-config create --out offline.json
cosign sign-blob --key cosign.key --signing-config offline.json --bundle bundle.json artifact.txt
cosign verify-blob --key cosign.pub --bundle bundle.json --offline=true --insecure-ignore-tlog=true artifact.txt
```

## 隐私与来源

示例将私钥、公钥和签名包保存在本地。使用镜像仓库、云 KMS 或在线 Sigstore 流程时会连接所选服务，在线透明日志流程可公开记录签名元数据。不要公开私钥。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/sigstore/cosign) · [二进制发行](https://github.com/sigstore/cosign/releases/tag/v3.1.5)
