![AETRON Miner](assets/miner.svg)

<p align="center">
  <a href="https://github.com/aetronai/aetron-miner/releases"><strong>Sürümler</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/tr/docs/mining/getting-started">Hızlı başlangıç</a> &nbsp;·&nbsp;
  <a href="https://docs.aetron.io/tr/docs/mining/cli-reference">CLI</a><br>
  <a href="README.md">English</a> &nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;
  <a href="README.zh.md">中文</a> &nbsp;
  <a href="README.es.md">Español</a> &nbsp;
  <a href="README.pt.md">Português</a> &nbsp;
  <a href="README.de.md">Deutsch</a> &nbsp;
  <a href="README.fr.md">Français</a> &nbsp;
  <strong>Türkçe</strong>
</p>

**AETRON Miner**, donanımınızda yapay zekâ modelleri için çıkarım ve eğitim görevleri yürütür. Ağ bir doğrulama görevi verdiğinde madenciniz başka bir madencinin hesaplamalarının bir bölümünü tekrarlayıp sonucu kontrol eder. [Madencilik nasıl çalışır? →](https://docs.aetron.io/tr/docs/mining/overview)

## İndirmeler

| Platform | Sürüm | Dosyalar |
| --- | --- | --- |
| Linux x86_64 | [0.0.16][linux] | [Arşiv][archive] · [SHA256][sums] · [İmza][sig] |
| macOS 26+ · Apple Silicon | [0.0.16][mac] | [Masaüstü yükleyicisi (.pkg)][pkg] |
| Windows x64 | [0.0.16][win] | [Yükleyici (.exe)][exe] |

**Linux** paketinde komut satırı arayüzü (CLI), arka plan hizmeti (daemon) ve imzalı çalıştırıcı bulunur. Kurulum için arşivi, sağlama toplamlarını içeren dosyayı ve imza dosyasını aynı dizinde tutun.

**macOS** paketi masaüstü uygulamasını içerir. Yükleyiciyi açın, ardından Uygulamalar klasöründen **AETRON Miner**’ı başlatın. Uygulama ilk açılışta çıkarım ortamını indirir.

**Windows** üzerinde standart kullanıcı hesabıyla bir NTFS sürücüsüne kurun. Yükleyicide Authenticode imzası yoktur. Açmadan önce [SHA-256 değerini doğrulayın][win].

## Linux kurulumu

Ubuntu 22.04, Debian 12 veya bu dağıtımların daha yeni bir sürümünü kullanın. `libgomp1` paketini kurun ve diskte en az 40 GB boş alan ayırın. Model seçmeden önce [GPU ve sürücü uyumluluğunu kontrol edin](https://docs.aetron.io/tr/docs/mining/installation).

> [!IMPORTANT]
> Arka plan hizmetini normal bir kullanıcı hesabıyla çalıştırın. Varsayılan korumalı alan ayarları, hizmet root olarak çalıştığında çıkarımı engeller. Hizmeti hâlihazırda root olarak çalıştırıyorsanız kurulumdan önce [güncelleme notlarını][linux] okuyun. Yükleyici cüzdanınızı otomatik olarak taşımaz.

### 1. İstemciyi indirin, doğrulayın ve kurun

Yukarıdaki bağlantılardan üç Linux dosyasını da boş bir dizine indirin veya aynı dizinde aşağıdaki komutları çalıştırın.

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
<summary><strong>Bash ile imzayı doğrulayın ve 0.0.16 sürümünü kurun</strong></summary>

Bu komutları aynı dizinde çalıştırın. Betik, arşivi açmadan önce sürümün imzalama anahtarını, `SHA256SUMS` dosyasının Ed25519 imzasını ve arşivin sağlama toplamını doğrular. Herhangi bir kontrol başarısız olursa kurulum durur.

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

Doğrulama başarılı olduğunda `Signature Verified Successfully` iletisini ve arşiv adının yanında `OK` ifadesini görürsünüz. Yükleyici 15 dosyanın tamamını kontrol eder ve istemciyi `~/.local` dizinine kurar.

</details>

İstemci zaten kuruluysa mevcut profilinizi koruyun ve kurulum sihirbazını atlayın. Güncelleme adımları için doğrulanmış arşivdeki `docs/CLI_LINUX.md` dosyasının 10. bölümüne bakın.

### 2. Yeni bir madenci yapılandırın

Komutları tek tek çalıştırın. `init` komutunu çalıştırmadan önce ortamın otomatik testi geçtiğinden emin olun. Sihirbaz ağ seçimini, model yolunu ve önbellek ayarlarını `~/.aetron-miner/config.toml` dosyasına kaydeder.

```bash
export PATH="$HOME/.local/bin:$PATH"
aetron-miner --version
aetron-miner env install
aetron-miner env status
aetron-miner init
aetron-miner daemon start
```

### 3. Bir görev seçin ve motoru başlatın

Bir cüzdan oluşturmak veya içe aktarmak, kilidini açmak ve bir Neuronet’e katılmak için [cüzdan ve kayıt kılavuzunu](https://docs.aetron.io/tr/docs/mining/getting-started) izleyin. Kurtarma ifadenizi çevrimdışı saklayın. Modeli GPU belleğine sığan bir görev seçin ve gösterilen ücreti kontrol edin. **Kayıt sırasında hesabınızdan AET kesilir.**

Kayıt tamamlandıktan sonra iş kabul etmeye başlamadan önce görevin modelini indirin.

```bash
aetron-miner models prepare
aetron-miner engine start
aetron-miner status
```

## İzleme

Etkileşimli terminal arayüzünü açmak için `aetron-miner` komutunu parametre vermeden çalıştırın.

| Komut | Gösterdiği bilgiler |
| --- | --- |
| `aetron-miner status` | Ağ, madencilik durumu ve tamamlanan işler |
| `aetron-miner doctor` | Madencinin iş almasını engelleyen sorunlar |
| `aetron-miner logs` | Arka plan hizmetinin anlık günlükleri |
| `aetron-miner rewards` | Talep edilebilecek ödüller |

Motoru ve arka plan hizmetini durdurmak için `aetron-miner stop` komutunu çalıştırın. İş sayacı sıfırda kalırsa [sorun giderme kılavuzuna](https://docs.aetron.io/tr/docs/mining/troubleshooting) bakın.

---

Resmî istemci kapalı kaynaklıdır. Paketleri [Releases][releases] sayfasından indirin. GitHub’ın otomatik oluşturduğu **Source code** arşivlerinde yalnızca belgeler bulunur.

[releases]: https://github.com/aetronai/aetron-miner/releases
[linux]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[mac]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[archive]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-linux-x86_64-0.0.16-f66addb.tar.gz
[sums]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS
[sig]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/SHA256SUMS.sig
[pkg]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-slim-0.0.16-arm64.pkg
[win]: https://github.com/aetronai/aetron-miner/releases/tag/0.0.16
[exe]: https://github.com/aetronai/aetron-miner/releases/download/0.0.16/aetron-miner-0.0.16-windows-x86_64-setup.exe
