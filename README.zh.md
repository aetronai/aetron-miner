![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>发布版本</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/zh/docs/mining/getting-started">快速入门</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/zh/docs/mining/cli-reference">CLI</a><br>
  <a href="README.md">English</a> &nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;
  <strong>中文</strong> &nbsp;
  <a href="README.es.md">Español</a> &nbsp;
  <a href="README.pt.md">Português</a> &nbsp;
  <a href="README.de.md">Deutsch</a> &nbsp;
  <a href="README.fr.md">Français</a> &nbsp;
  <a href="README.tr.md">Türkçe</a>
</p>

**AETRON Miner** 利用你的硬件执行 AI 模型的推理和训练任务。收到网络分配的验证任务时，矿工会重新执行其他矿工的部分计算，核对结果。[了解挖矿原理 →](https://docs.aetron.io/zh/docs/mining/overview)

## 下载

| 平台 | 版本 | 文件 |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [压缩包][archive] · [SHA256][sums] · [签名][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [桌面版安装包 (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [安装程序 (.exe)][exe] |

**Linux** 压缩包中包含命令行工具（CLI）、守护进程和已签名的运行器。安装时，请将压缩包、校验和文件及签名文件放在同一目录中。

**macOS** 安装包中包含桌面应用。打开安装包，完成安装后从“应用程序”文件夹启动 **AETRON Miner**。首次启动时，应用会下载推理环境。

在 **Windows** 上，请用普通用户账户将程序安装到 NTFS 分区。安装程序没有 Authenticode 签名。打开前请[核对 SHA-256][win]。

## 在 Linux 上安装

使用 Ubuntu 22.04 或 Debian 12 及以上版本，安装 `libgomp1`，并预留至少 40 GB 磁盘空间。选择模型前，请先[检查 GPU 和驱动程序是否兼容](https://docs.aetron.io/zh/docs/mining/installation)。

> [!IMPORTANT]
> 请使用普通用户账户运行守护进程。沙箱默认禁止以 root 身份运行推理任务。如果守护进程当前以 root 身份运行，请在安装前阅读[升级说明][linux]。安装程序不会自动迁移钱包。

### 1. 下载、验证并安装

新建一个空目录，通过上方链接将三个 Linux 文件下载到该目录，或在该目录中执行以下命令。

```bash
(
  set -e
  url=https://github.com/aetronai/aetron-miner/releases/download/0.0.16
  curl -fLO "$url/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz"
  curl -fLO "$url/SHA256SUMS"
  curl -fLO "$url/SHA256SUMS.sig"
)
```

<details>
<summary><strong>使用 Bash 验证签名并安装 0.0.16</strong></summary>

在同一目录中执行以下命令。解压前，脚本会检查发布密钥、`SHA256SUMS` 的 Ed25519 签名和压缩包的校验和。任何一项检查失败，安装都会停止。

```bash
(
  set -euo pipefail
  test "$(id -u)" -ne 0 || { echo "Use a non-root account" >&2; exit 1; }
  archive=aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
  export AETRON_RELEASE_KEY_FINGERPRINT=d1a447f32140c55c9bc1875ebe842ba21635fb7817bb1b6d270b01d2c71c66c6
  cat > aetron-release.pub.pem <<'EOF'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA61YiCA2dUGThcicpyIzdZ+pvZtECrN+cvg1PWB0NbuY=
-----END PUBLIC KEY-----
EOF
  openssl pkey -pubin -in aetron-release.pub.pem -outform DER |
    sha256sum | grep -F "$AETRON_RELEASE_KEY_FINGERPRINT"
  unhex() { printf '%b' "$(tr -d ' \n' | sed 's/../\\x&/g')"; }
  b2sum -l 256 SHA256SUMS | cut -d ' ' -f 1 | unhex > SHA256SUMS.digest
  unhex < SHA256SUMS.sig > SHA256SUMS.sig.bin
  openssl pkeyutl -verify -pubin -inkey aetron-release.pub.pem -rawin \
    -in SHA256SUMS.digest -sigfile SHA256SUMS.sig.bin
  awk -v file="$archive" '$2 == file { print $1 "  " file }' SHA256SUMS |
    sha256sum -c -
  tar -xzf "$archive"
  cd "${archive%.tar.gz}"
  ./verify.sh
  ./install.sh
)
```

验证通过后，你会看到 `Signature Verified Successfully`，压缩包文件名后会显示 `OK`。安装程序会检查全部 15 个文件，并将客户端安装到 `~/.local`。

</details>

如果已经安装过客户端，请保留现有配置并跳过设置向导。升级步骤见已验证压缩包中 `docs/CLI_LINUX.md` 的第 10 节。

### 2. 配置新矿工

逐条执行以下命令。运行 `init` 前，请确认环境已通过自检。设置向导会将网络、模型路径和缓存设置保存到 `~/.aetron-miner/config.toml`。

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. 选择任务并启动引擎

按照[钱包和注册指南](https://docs.aetron.io/zh/docs/mining/getting-started)创建或导入钱包，解锁后加入一个 Neuronet。请离线保存助记词。选择任务时，确认 GPU 显存足以容纳模型，并核对注册费用。**注册会扣除 AET。**

注册成功后，先下载任务所需的模型，再开始接收作业。

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## 监控运行状态

直接运行 `aetron-miner`，不加任何参数，即可打开交互式终端界面。

| 命令 | 显示内容 |
| --- | --- |
| `aetron-miner status` | 网络、挖矿状态和已完成的作业数 |
| `aetron-miner doctor` | 矿工无法接收作业的原因 |
| `aetron-miner logs` | 守护进程的实时日志 |
| `aetron-miner rewards` | 可领取的奖励 |

执行 `aetron-miner stop` 可停止引擎和守护进程。如果已完成的作业数一直为零，请参阅[故障排查指南](https://docs.aetron.io/zh/docs/mining/troubleshooting)。

---

官方客户端是闭源软件。请从 [Releases][releases] 下载安装包。GitHub 自动生成的 **Source code** 压缩包仅包含文档。

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
