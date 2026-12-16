![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>Релизы</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/ru/docs/mining/getting-started">Первый запуск</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/ru/docs/mining/cli-reference">CLI</a><br>
  <a href="README.md">English</a> &nbsp;
  <strong>Русский</strong> &nbsp;
  <a href="README.zh.md">中文</a> &nbsp;
  <a href="README.es.md">Español</a> &nbsp;
  <a href="README.pt.md">Português</a> &nbsp;
  <a href="README.de.md">Deutsch</a> &nbsp;
  <a href="README.fr.md">Français</a> &nbsp;
  <a href="README.tr.md">Türkçe</a>
</p>

**AETRON Miner** выполняет на вашем оборудовании задачи инференса и обучения моделей. Когда сеть поручает проверку, майнер повторяет часть вычислений другого участника и сверяет результат. [Как устроен майнинг →](https://docs.aetron.io/ru/docs/mining/overview)

## Скачать

| Платформа | Версия | Файлы |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [Архив][archive] · [SHA256][sums] · [Подпись][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [Установщик (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [Установщик (.exe)][exe] |

В архиве для **Linux** находятся CLI, демон и подписанный раннер. Для установки сохраните архив, контрольные суммы и подпись в одной папке.

На **macOS** откройте установщик, затем запустите **AETRON Miner** из папки «Программы». При первом запуске приложение скачает окружение для инференса.

На **Windows** установите майнер на диск NTFS от имени обычного пользователя. У установщика нет подписи Authenticode. Перед запуском [сверьте SHA-256][win].

## Установка на Linux

Подойдут Ubuntu 22.04+ или Debian 12+ с пакетом `libgomp1`. Освободите не менее 40 ГБ на диске. Перед выбором модели [проверьте совместимость видеокарты и драйвера](https://docs.aetron.io/ru/docs/mining/installation).

> [!IMPORTANT]
> Запускайте демон от обычного пользователя. При стандартных настройках песочница блокирует инференс от root. Если демон уже работает от root, перед установкой прочитайте [порядок обновления][linux]. Установщик не переносит кошелёк автоматически.

### 1. Скачайте, проверьте и установите клиент

В пустую папку скачайте все три файла для Linux по ссылкам выше или выполните в ней команды ниже.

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
<summary><strong>Проверить подпись и установить 0.0.16 через Bash</strong></summary>

Выполните этот блок в той же папке. Перед распаковкой он проверит ключ релиза, подпись Ed25519 файла `SHA256SUMS` и контрольную сумму архива. При любой ошибке установка прервётся.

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

При успешной проверке вы увидите `Signature Verified Successfully` и имя архива с пометкой `OK`. Установщик проверит все 15 файлов и установит клиент в `~/.local`.

</details>

Уже пользуетесь майнером? Сохраните текущий профиль и пропустите мастер настройки. Порядок обновления приведён в разделе 10 файла `docs/CLI_LINUX.md` из проверенного архива.

### 2. Настройте новый майнер

Выполняйте команды по одной. Перед запуском `init` убедитесь, что окружение прошло самопроверку. Мастер сохранит выбранную сеть, путь к модели и параметры кэша в `~/.aetron-miner/config.toml`.

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. Выберите задачу и запустите движок

По [инструкции по регистрации](https://docs.aetron.io/ru/docs/mining/getting-started) создайте или импортируйте кошелёк, разблокируйте его и выберите нейронет. Храните сид-фразу офлайн. Убедитесь, что модель задачи помещается в видеопамять, и проверьте стоимость. **При регистрации списываются AET.**

После регистрации загрузите модель до приёма первых заданий.

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## Мониторинг

Команда `aetron-miner` без аргументов открывает интерактивное меню в терминале.

| Команда | Что показывает |
| --- | --- |
| `aetron-miner status` | Сеть, состояние майнера и число выполненных заданий |
| `aetron-miner doctor` | Что мешает майнеру получать задания |
| `aetron-miner logs` | Журнал демона в реальном времени |
| `aetron-miner rewards` | Доступные к получению награды |

Чтобы остановить движок и демон, выполните `aetron-miner stop`. Если счётчик заданий остаётся на нуле, откройте [руководство по диагностике](https://docs.aetron.io/ru/docs/mining/troubleshooting).

---

У официального клиента закрытый исходный код. Скачивайте пакеты из раздела [Releases][releases]. В архивах **Source code**, которые GitHub создаёт автоматически, есть только документация.

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
