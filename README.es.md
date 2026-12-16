![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>Versiones</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/es/docs/mining/getting-started">Inicio rápido</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/es/docs/mining/cli-reference">CLI</a><br>
  <a href="README.md">English</a> &nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;
  <a href="README.zh.md">中文</a> &nbsp;
  <strong>Español</strong> &nbsp;
  <a href="README.pt.md">Português</a> &nbsp;
  <a href="README.de.md">Deutsch</a> &nbsp;
  <a href="README.fr.md">Français</a> &nbsp;
  <a href="README.tr.md">Türkçe</a>
</p>

**AETRON Miner** ejecuta tareas de inferencia y entrenamiento de modelos de IA en tu equipo. Cuando la red le asigna una verificación, el minero repite parte de los cálculos de otro minero y comprueba el resultado. [Cómo funciona la minería →](https://docs.aetron.io/es/docs/mining/overview)

## Descargas

| Plataforma | Versión | Archivos |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [Paquete][archive] · [SHA256][sums] · [Firma][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [Instalador de escritorio (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [Instalador (.exe)][exe] |

El paquete para **Linux** incluye la interfaz de línea de comandos (CLI), el demonio y el ejecutor firmado. Guarda el paquete, las sumas de verificación y la firma en el mismo directorio para la instalación.

El paquete para **macOS** incluye la aplicación de escritorio. Abre el instalador y luego inicia **AETRON Miner** desde Aplicaciones. La primera vez que se abre, la aplicación descarga el entorno de inferencia.

En **Windows**, instala el programa con una cuenta estándar en NTFS. El instalador no incluye firma Authenticode. [Verifica el SHA-256][win] antes de abrirlo.

## Instalación en Linux

Usa Ubuntu 22.04 o Debian 12, o versiones posteriores, con `libgomp1`. Reserva al menos 40 GB de espacio en disco y [comprueba la compatibilidad de la GPU y del controlador](https://docs.aetron.io/es/docs/mining/installation) antes de elegir un modelo.

> [!IMPORTANT]
> Ejecuta el demonio con una cuenta de usuario sin privilegios. Por defecto, el entorno aislado bloquea la inferencia si el demonio se ejecuta como root. Si ya lo ejecutas como root, lee las [instrucciones de actualización][linux] antes de instalar. El instalador no migra tu cartera automáticamente.

### 1. Descarga, verifica e instala el cliente

Descarga los tres archivos de Linux en un directorio vacío con los enlaces anteriores o ejecuta allí estos comandos.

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
<summary><strong>Verificar la firma e instalar la versión 0.0.16 con Bash</strong></summary>

Ejecuta este bloque en el mismo directorio. Antes de extraer el paquete, el script comprueba la clave de publicación, la firma Ed25519 de `SHA256SUMS` y la suma de verificación del paquete. Si falla alguna comprobación, la instalación se detiene.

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

Deberías ver `Signature Verified Successfully` y el nombre del paquete seguido de `OK`. El instalador comprueba los 15 archivos e instala el cliente en `~/.local`.

</details>

Si ya tienes el cliente instalado, conserva tu perfil y omite el asistente de configuración. Para actualizarlo, consulta la sección 10 de `docs/CLI_LINUX.md` en el paquete verificado.

### 2. Configura un minero nuevo

Ejecuta los comandos uno por uno. Antes de ejecutar `init`, comprueba que el entorno haya superado la prueba automática. El asistente guarda la red, la ruta del modelo y la configuración de la caché en `~/.aetron-miner/config.toml`.

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. Elige una tarea e inicia el motor

Sigue la [guía de configuración de la cartera y registro](https://docs.aetron.io/es/docs/mining/getting-started) para crear o importar una cartera, desbloquearla y unirte a un Neuronet. Guarda la frase de recuperación sin conexión. Elige una tarea cuyo modelo quepa en la memoria de la GPU y revisa el coste indicado. **El registro tiene un coste en AET.**

Una vez registrado, descarga el modelo de la tarea antes de aceptar trabajos.

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## Supervisión

Ejecuta `aetron-miner` sin argumentos para abrir la interfaz interactiva del terminal.

| Comando | Qué muestra |
| --- | --- |
| `aetron-miner status` | Red, estado de la minería y trabajos completados |
| `aetron-miner doctor` | Qué impide que el minero reciba trabajos |
| `aetron-miner logs` | Registros del demonio en tiempo real |
| `aetron-miner rewards` | Recompensas disponibles para reclamar |

Para detener el motor y el demonio, ejecuta `aetron-miner stop`. Si el contador de trabajos sigue en cero, consulta la [guía de diagnóstico](https://docs.aetron.io/es/docs/mining/troubleshooting).

---

El cliente oficial es de código cerrado. Descarga los paquetes desde [Releases][releases]. Los archivos **Source code** que genera GitHub solo contienen documentación.

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
