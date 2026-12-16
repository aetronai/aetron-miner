![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>Versões</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/pt/docs/mining/getting-started">Início rápido</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/pt/docs/mining/cli-reference">CLI</a><br>
  <a href="README.md">English</a> &nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;
  <a href="README.zh.md">中文</a> &nbsp;
  <a href="README.es.md">Español</a> &nbsp;
  <strong>Português</strong> &nbsp;
  <a href="README.de.md">Deutsch</a> &nbsp;
  <a href="README.fr.md">Français</a> &nbsp;
  <a href="README.tr.md">Türkçe</a>
</p>

O **AETRON Miner** executa tarefas de inferência e treino de modelos de IA no seu equipamento. Quando a rede lhe atribui uma verificação, o minerador repete parte dos cálculos de outro minerador e confirma o resultado. [Como funciona a mineração →](https://docs.aetron.io/pt/docs/mining/overview)

## Transferências

| Plataforma | Versão | Ficheiros |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [Pacote][archive] · [SHA256][sums] · [Assinatura][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [Instalador da aplicação (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [Instalador (.exe)][exe] |

O pacote para **Linux** inclui a interface de linha de comandos (CLI), o daemon e o executável assinado do runner. Para a instalação, guarde o pacote, as somas de verificação e a assinatura na mesma pasta.

O pacote para **macOS** inclui a aplicação de secretária. Abra o instalador e, em seguida, inicie o **AETRON Miner** a partir da pasta Aplicações. Ao abrir pela primeira vez, a aplicação transfere o ambiente de inferência.

No **Windows**, instale o programa numa unidade NTFS com uma conta de utilizador padrão. O instalador não tem assinatura Authenticode. [Verifique o SHA-256][win] antes de o abrir.

## Instalação no Linux

Utilize o Ubuntu 22.04 ou o Debian 12, ou versões posteriores, com o pacote `libgomp1`. Reserve pelo menos 40 GB de espaço em disco e [verifique a compatibilidade da GPU e do controlador](https://docs.aetron.io/pt/docs/mining/installation) antes de escolher um modelo.

> [!IMPORTANT]
> Execute o daemon com uma conta de utilizador sem privilégios de administrador. Por predefinição, a sandbox bloqueia a inferência quando o daemon é executado como root. Se já o executa como root, leia as [instruções de atualização][linux] antes de instalar. O instalador não migra a sua carteira automaticamente.

### 1. Transferir, verificar e instalar o cliente

Utilize as ligações acima para guardar os três ficheiros da versão Linux numa pasta vazia ou execute os seguintes comandos nessa pasta.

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
<summary><strong>Verificar a assinatura e instalar a versão 0.0.16 com o Bash</strong></summary>

Execute este bloco na mesma pasta. Antes de extrair o pacote, o script verifica a chave de publicação, a assinatura Ed25519 do ficheiro `SHA256SUMS` e a soma de verificação do pacote. Se alguma verificação falhar, a instalação é interrompida.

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

Deverá ver `Signature Verified Successfully` e o nome do pacote seguido de `OK`. O instalador verifica os 15 ficheiros e instala o cliente em `~/.local`.

</details>

Se já tiver o cliente instalado, mantenha o seu perfil e ignore o assistente de configuração. Para atualizar, consulte a secção 10 do ficheiro `docs/CLI_LINUX.md` no pacote verificado.

### 2. Configurar um novo minerador

Execute um comando de cada vez. Antes de executar `init`, confirme que o ambiente passou no teste automático. O assistente guarda a rede, o caminho do modelo e as definições da cache em `~/.aetron-miner/config.toml`.

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. Escolher uma tarefa e iniciar o motor

Siga o [guia da carteira e do registo](https://docs.aetron.io/pt/docs/mining/getting-started) para criar ou importar uma carteira, desbloqueá-la e aderir a um Neuronet. Guarde a frase de recuperação offline. Escolha uma tarefa cujo modelo caiba na memória da GPU e verifique o custo indicado. **O registo implica o pagamento de uma taxa em AET.**

Após o registo, transfira o modelo da tarefa antes de aceitar trabalhos.

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## Monitorização

Execute `aetron-miner` sem argumentos para abrir a interface interativa do terminal.

| Comando | O que mostra |
| --- | --- |
| `aetron-miner status` | Rede, estado da mineração e trabalhos concluídos |
| `aetron-miner doctor` | O que impede o minerador de receber trabalhos |
| `aetron-miner logs` | Registos do daemon em tempo real |
| `aetron-miner rewards` | Recompensas disponíveis para levantamento |

Execute `aetron-miner stop` para parar o motor e o daemon. Se o contador de trabalhos continuar a zero, consulte o [guia de diagnóstico](https://docs.aetron.io/pt/docs/mining/troubleshooting).

---

O cliente oficial é de código fechado. Transfira os pacotes a partir de [Releases][releases]. Os ficheiros **Source code** gerados pelo GitHub contêm apenas documentação.

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
