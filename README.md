![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>Releases</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/docs/mining/getting-started">Quickstart</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/docs/mining/cli-reference">CLI</a><br>
  <strong>English</strong> &nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;
  <a href="README.zh.md">中文</a> &nbsp;
  <a href="README.es.md">Español</a> &nbsp;
  <a href="README.pt.md">Português</a> &nbsp;
  <a href="README.de.md">Deutsch</a> &nbsp;
  <a href="README.fr.md">Français</a> &nbsp;
  <a href="README.tr.md">Türkçe</a>
</p>

**AETRON Miner** runs AI inference and training jobs on your hardware. When the network assigns a verification, your miner repeats part of another miner’s work and checks the result. [How mining works →](https://docs.aetron.io/docs/mining/overview)

## Downloads

| Platform | Release | Files |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [Archive][archive] · [SHA256][sums] · [Signature][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [Desktop installer (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [Installer (.exe)][exe] |

The **Linux** package includes the CLI, daemon and signed runner. Keep the archive, checksums and signature together for installation.

The **macOS** package includes the desktop app. Open the installer, then launch **AETRON Miner** from Applications. The app downloads the inference environment on first launch.

Install **Windows** builds as a standard user on NTFS. The installer has no Authenticode signature. [Check the SHA-256][win] before opening it.

## Linux setup

Use Ubuntu 22.04+ or Debian 12+ with `libgomp1`. Allow at least 40 GB of disk space and [check your GPU and driver](https://docs.aetron.io/docs/mining/installation) before choosing a model.

> [!IMPORTANT]
> Run the daemon as a regular user. The default sandbox blocks inference under root. If you already run the daemon as root, read the [upgrade notes][linux] before installing. The installer leaves your wallet in place.

### 1. Download, verify and install

In an empty directory, download all three Linux files using the links above or these commands.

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
<summary><strong>Verify the signature and install 0.0.16 with Bash</strong></summary>

Run this block in the same directory. It checks the release key, the Ed25519 signature on `SHA256SUMS` and the archive checksum before extraction. Installation stops if any check fails.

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

Expect `Signature Verified Successfully` and an archive name followed by `OK`. The installer checks all 15 files and installs the client under `~/.local`.

</details>

Already installed? Keep your existing profile and skip the setup wizard. See section 10 of `docs/CLI_LINUX.md` in the verified archive for upgrades.

### 2. Set up a new miner

Run these commands one at a time. Check that the environment passes its self-test before running `init`. The wizard saves the network, model path and cache settings in `~/.aetron-miner/config.toml`.

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. Choose a task and start

Follow the [wallet and registration guide](https://docs.aetron.io/docs/mining/getting-started) to create or import a wallet, unlock it and join a Neuronet. Keep your recovery phrase offline. Choose a task whose model fits in GPU memory and review the quoted cost. **Registration spends AET.**

Once registered, download the task’s model before accepting jobs.

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## Monitoring

Run `aetron-miner` without arguments to open the interactive terminal interface.

| Command | What it shows |
| --- | --- |
| `aetron-miner status` | Network, mining state and completed jobs |
| `aetron-miner doctor` | What is preventing the miner from receiving jobs |
| `aetron-miner logs` | Live daemon logs |
| `aetron-miner rewards` | Rewards available to claim |

Use `aetron-miner stop` to shut down the engine and daemon. If the job count stays at zero, see the [troubleshooting guide](https://docs.aetron.io/docs/mining/troubleshooting).

---

The official client is closed source. Use the packages in [Releases][releases]. GitHub’s **Source code** archives contain only documentation.

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
