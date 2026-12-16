![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>Versions</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/fr/docs/mining/getting-started">Démarrage rapide</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/fr/docs/mining/cli-reference">CLI</a><br>
  <a href="README.md">English</a> &nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;
  <a href="README.zh.md">中文</a> &nbsp;
  <a href="README.es.md">Español</a> &nbsp;
  <a href="README.pt.md">Português</a> &nbsp;
  <a href="README.de.md">Deutsch</a> &nbsp;
  <strong>Français</strong> &nbsp;
  <a href="README.tr.md">Türkçe</a>
</p>

**AETRON Miner** exécute des tâches d’inférence et d’entraînement de modèles d’IA sur votre matériel. Lorsque le réseau lui confie une vérification, votre mineur refait une partie des calculs d’un autre mineur et compare les résultats. [Comprendre le minage →](https://docs.aetron.io/fr/docs/mining/overview)

## Téléchargements

| Plateforme | Version | Fichiers |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [Archive][archive] · [SHA256][sums] · [Signature][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [Programme d’installation (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [Programme d’installation (.exe)][exe] |

Le paquet **Linux** comprend l’interface en ligne de commande (CLI), le démon et le programme d’exécution signé. Pour l’installation, placez l’archive, le fichier des sommes de contrôle et la signature dans le même dossier.

Le paquet **macOS** contient l’application de bureau. Ouvrez le programme d’installation, puis lancez **AETRON Miner** depuis le dossier Applications. Au premier démarrage, l’application télécharge l’environnement d’inférence.

Sous **Windows**, installez le logiciel sur un volume NTFS avec un compte standard. Le programme d’installation ne porte pas de signature Authenticode. [Vérifiez la somme SHA-256][win] avant de l’ouvrir.

## Installation sous Linux

Utilisez Ubuntu 22.04 ou Debian 12, ou une version ultérieure, avec le paquet `libgomp1`. Prévoyez au moins 40 Go d’espace disque libre et [vérifiez la compatibilité du GPU et du pilote](https://docs.aetron.io/fr/docs/mining/installation) avant de choisir un modèle.

> [!IMPORTANT]
> Exécutez le démon avec un compte utilisateur ordinaire. Par défaut, le bac à sable bloque l’inférence si le démon s’exécute en tant que root. Si c’est déjà le cas, consultez les [consignes de mise à jour][linux] avant l’installation. Le programme d’installation ne déplace pas votre portefeuille.

### 1. Télécharger, vérifier et installer le client

Téléchargez les trois fichiers Linux dans un dossier vide à l’aide des liens ci-dessus ou exécutez les commandes suivantes dans ce dossier.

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
<summary><strong>Vérifier la signature et installer la version 0.0.16 avec Bash</strong></summary>

Exécutez ce bloc dans le même dossier. Avant l’extraction, le script vérifie la clé de signature de la version, la signature Ed25519 de `SHA256SUMS` et la somme de contrôle de l’archive. Si une vérification échoue, l’installation s’arrête.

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

Vous devriez voir `Signature Verified Successfully` et le nom de l’archive suivi de `OK`. Le programme d’installation vérifie les 15 fichiers et installe le client dans `~/.local`.

</details>

Si le client est déjà installé, conservez votre profil et passez l’étape de l’assistant de configuration. Pour la mise à jour, consultez la section 10 du fichier `docs/CLI_LINUX.md` dans l’archive vérifiée.

### 2. Configurer un nouveau mineur

Exécutez les commandes une par une. Avant de lancer `init`, assurez-vous que l’environnement a réussi son autotest. L’assistant enregistre le réseau, le chemin du modèle et les paramètres du cache dans `~/.aetron-miner/config.toml`.

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. Choisir une tâche et démarrer le moteur

Suivez le [guide de configuration du portefeuille et d’inscription](https://docs.aetron.io/fr/docs/mining/getting-started) pour créer ou importer un portefeuille, le déverrouiller et rejoindre un Neuronet. Conservez votre phrase de récupération hors ligne. Choisissez une tâche dont le modèle tient dans la mémoire du GPU et vérifiez le coût indiqué. **L’inscription entraîne le prélèvement de frais en AET.**

Une fois votre inscription confirmée, téléchargez le modèle de la tâche avant d’accepter des travaux.

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## Suivi de l’activité

Exécutez `aetron-miner` sans argument pour ouvrir l’interface interactive dans le terminal.

| Commande | Informations affichées |
| --- | --- |
| `aetron-miner status` | Réseau, état du minage et travaux terminés |
| `aetron-miner doctor` | Ce qui empêche le mineur de recevoir des travaux |
| `aetron-miner logs` | Journaux du démon en temps réel |
| `aetron-miner rewards` | Récompenses disponibles |

Pour arrêter le moteur et le démon, exécutez `aetron-miner stop`. Si le compteur de travaux reste à zéro, consultez le [guide de diagnostic](https://docs.aetron.io/fr/docs/mining/troubleshooting).

---

Le client officiel est un logiciel propriétaire. Téléchargez les paquets depuis la page [Releases][releases]. Les archives **Source code** générées par GitHub contiennent uniquement la documentation.

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
