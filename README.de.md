![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>Releases</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/de/docs/mining/getting-started">Schnellstart</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/de/docs/mining/cli-reference">CLI</a><br>
  <a href="README.md">English</a> &nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;
  <a href="README.zh.md">中文</a> &nbsp;
  <a href="README.es.md">Español</a> &nbsp;
  <a href="README.pt.md">Português</a> &nbsp;
  <strong>Deutsch</strong> &nbsp;
  <a href="README.fr.md">Français</a> &nbsp;
  <a href="README.tr.md">Türkçe</a>
</p>

**AETRON Miner** führt auf deiner Hardware Inferenz- und Trainingsaufgaben für KI-Modelle aus. Weist das Netzwerk deinem Miner eine Prüfung zu, wiederholt er einen Teil der Berechnungen eines anderen Miners und vergleicht die Ergebnisse. [Mining erklärt →](https://docs.aetron.io/de/docs/mining/overview)

## Downloads

| Plattform | Version | Dateien |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [Archiv][archive] · [SHA256][sums] · [Signatur][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [Desktop-Installer (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [Installationsprogramm (.exe)][exe] |

Das **Linux**-Paket enthält die Kommandozeilenschnittstelle (CLI), den Daemon und den signierten Runner. Lege das Archiv, die Prüfsummendatei und die Signatur für die Installation im selben Verzeichnis ab.

Das **macOS**-Paket enthält die Desktop-App. Öffne das Installationsprogramm und starte anschließend **AETRON Miner** aus dem Ordner „Programme“. Beim ersten Start lädt die App die Inferenzumgebung herunter.

Installiere den Miner unter **Windows** mit einem Standardkonto auf NTFS. Das Installationsprogramm hat keine Authenticode-Signatur. [Prüfe vor dem Öffnen die SHA-256-Prüfsumme][win].

## Installation unter Linux

Verwende Ubuntu ab 22.04 oder Debian ab Version 12 mit `libgomp1`. Plane mindestens 40 GB freien Speicherplatz ein und [prüfe die Kompatibilität von GPU und Treiber](https://docs.aetron.io/de/docs/mining/installation), bevor du ein Modell auswählst.

> [!IMPORTANT]
> Starte den Daemon mit einem normalen Benutzerkonto. Die Sandbox blockiert standardmäßig die Inferenz, wenn der Daemon als root läuft. Falls du ihn bereits als root betreibst, lies vor der Installation die [Hinweise zum Upgrade][linux]. Das Installationsprogramm verschiebt deine Wallet nicht automatisch.

### 1. Client herunterladen, prüfen und installieren

Lade alle drei Linux-Dateien über die obigen Links in ein leeres Verzeichnis herunter oder führe dort die folgenden Befehle aus.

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
<summary><strong>Signatur prüfen und Version 0.0.16 mit Bash installieren</strong></summary>

Führe diesen Block im selben Verzeichnis aus. Vor dem Entpacken prüft das Skript den Signaturschlüssel des Releases, die Ed25519-Signatur von `SHA256SUMS` und die Prüfsumme des Archivs. Schlägt eine Prüfung fehl, bricht die Installation ab.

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

Bei erfolgreicher Prüfung siehst du `Signature Verified Successfully` und den Archivnamen mit dem Zusatz `OK`. Das Installationsprogramm prüft alle 15 Dateien und installiert den Client unter `~/.local`.

</details>

Ist der Client bereits installiert? Behalte dein Profil und überspringe den Einrichtungsassistenten. Die Anleitung zum Upgrade findest du in Abschnitt 10 der Datei `docs/CLI_LINUX.md` im geprüften Archiv.

### 2. Neuen Miner einrichten

Führe die Befehle einzeln aus. Prüfe vor dem Aufruf von `init`, ob die Umgebung den Selbsttest bestanden hat. Der Assistent speichert das Netzwerk, den Modellpfad und die Cache-Einstellungen in `~/.aetron-miner/config.toml`.

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. Aufgabe auswählen und Engine starten

Folge der [Anleitung zu Wallet und Registrierung](https://docs.aetron.io/de/docs/mining/getting-started), um eine Wallet zu erstellen oder zu importieren, sie zu entsperren und einem Neuronet beizutreten. Bewahre deine Wiederherstellungsphrase offline auf. Wähle eine Aufgabe, deren Modell in den GPU-Speicher passt, und prüfe die angezeigten Kosten. **Bei der Registrierung wird eine Gebühr in AET abgebucht.**

Lade nach der Registrierung das Modell für deine Aufgabe herunter, bevor du Aufträge annimmst.

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## Betrieb überwachen

Rufe `aetron-miner` ohne Argumente auf, um die interaktive Terminaloberfläche zu öffnen.

| Befehl | Anzeige |
| --- | --- |
| `aetron-miner status` | Netzwerk, Mining-Status und abgeschlossene Aufträge |
| `aetron-miner doctor` | Mögliche Ursachen für ausbleibende Aufträge |
| `aetron-miner logs` | Protokoll des Daemons in Echtzeit |
| `aetron-miner rewards` | Verfügbare Belohnungen |

Mit `aetron-miner stop` beendest du die Engine und den Daemon. Bleibt der Auftragszähler bei null, hilft die [Anleitung zur Fehlerdiagnose](https://docs.aetron.io/de/docs/mining/troubleshooting).

---

Der offizielle Client ist proprietär. Lade die Pakete unter [Releases][releases] herunter. Die von GitHub erzeugten Archive **Source code** enthalten nur die Dokumentation.

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
