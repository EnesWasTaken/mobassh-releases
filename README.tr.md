<p align="center">
  <a href="https://github.com/EnesWasTaken/mobassh-releases/releases/latest"><img src="assets/hero.gif" width="100%" alt="MobaSSH: Windows için SSH, dosya ve terminal"></a>
</p>

<p align="center">
  <a href="https://github.com/EnesWasTaken/mobassh-releases/releases/latest"><img alt="Son sürümü indir" src="https://img.shields.io/github/v/release/EnesWasTaken/mobassh-releases?style=for-the-badge&label=indir&color=3d8bfd"></a>
  <img alt="Windows 10, 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge">
  <img alt="Rust" src="https://img.shields.io/badge/dil-Rust-c46a3a?style=for-the-badge">
  <img alt="indirme" src="https://img.shields.io/github/downloads/EnesWasTaken/mobassh-releases/total?style=for-the-badge&label=indirme&color=2f9e62">
</p>

<p align="center"><a href="README.md">English</a> · <b>Türkçe</b></p>

<p align="center">
  Sunucuların için tek pencere: terminal, dosya aktarımı, uzak masaüstü, port yönlendirme<br>
  ve hataları açıklayan bir asistan. Rust ile yazıldı, hemen açılır.
</p>

<p align="center">
  <a href="#kurulum">Kurulum</a> ·
  <a href="#özellikler">Özellikler</a> ·
  <a href="#yapay-zekâ-asistanı">Yapay zekâ</a> ·
  <a href="#karakterler">Karakterler</a> ·
  <a href="#güvenli-mi">Güvenlik</a>
</p>

<p align="center"><img src="assets/terminal.gif" width="92%" alt="MobaSSH terminalinde bir yayınlama işlemi, piksel karakter de birlikte yazıyor"></p>

## Kurulum

1. [Son sürümden](https://github.com/EnesWasTaken/mobassh-releases/releases/latest) **`MobaSSH-Setup-….exe`** dosyasını indir.
2. Çalıştır. Yalnızca senin kullanıcın için kurulur, yönetici izni istemez.
3. MobaSSH'ı aç. Kısa bir tur, ilk sunucunu nasıl ekleyeceğini gösterir.

Kurulum istemiyor musun? Aynı sayfadaki **`mobassh.exe`** programın tamamıdır, tek dosyadır.

> [!NOTE]
> Dosyalar henüz kod imzalı değil, bu yüzden Windows *"Windows kişisel bilgisayarınızı korudu"* diyebilir.
> Önce [dosyayı doğrula](#güvenli-mi), sonra **Ek bilgi → Yine de çalıştır** seçeneğine bas.

Uygulamanın arayüzü İngilizcedir. Asistan ise sorduğun dilde yanıt verir.

## Yenilikler

<p align="center"><a href="https://github.com/EnesWasTaken/mobassh-releases/releases/tag/v1.1.0"><img src="assets/whats-new-1.1.svg" width="100%" alt="MobaSSH 1.1: altı dil, kayıtlı komutlar, parolasız giriş ve uyarılar"></a></p>

- **Altı dil**: English, Türkçe, Deutsch, Español, Français ve Русский
- **Kayıtlı komutlar**: boşlukları doldur, tek sunucuda ya da birkaçında birden çalıştır
- **Parolasız giriş**: MobaSSH, SSH anahtarını oluşturur ve sunucuna kurar
- **Uyarılar**: disk dolunca, sunucu kopunca ya da uzun süren bir komut bitince haberin olur
- **Otomatik yeniden bağlanma**, baştan yapılan Görev Yöneticisi, ana sayfadan ayarlara kadar yeni bir görünüm

<p align="center"><img src="assets/tour.gif" width="80%" alt="Altı dilde MobaSSH 1.1 turu"></p>

## Özellikler

| | |
| :-- | :-- |
| **Terminaller** | SSH, Telnet, PowerShell, Komut İstemi ve WSL: sekmelerde, yan yana ya da MultiExec ile hepsine birden yazarak |
| **Dosyalar** | Her SSH oturumunun yanında bir SFTP gezgini. Terminaldeki klasörü izler; dosyaları sürükleyip bırakırsın |
| **Düzenleyici** | Sunucudaki dosyayı aç, <kbd>Ctrl</kbd> <kbd>S</kbd> bas, sunucuya kaydedilsin |
| **Uzak masaüstü** | RDP ve VNC aynı pencerede |
| **Port yönlendirme** | Sunucudaki bir portu bilgisayarında ya da kendi portunu sunucuda aç. Bağlantı koparsa kendiliğinden geri gelir |
| **Görev Yöneticisi** | Linux sunucunun işlemci, bellek, disk ve süreçleri; sunucuya bir şey kurmadan |
| **Docker** | Bağlı olduğun sunucunun konteynerleri |
| **Oturumlar** | Klasörler ve arama; PuTTY ve OpenSSH'tan içe aktarma |
| **Görünüm** | Açık ve koyu temalar, sunucuya özel tema, kendi renklerin, hareketli duvar kâğıtları, yağan kar ya da yapraklar |

<p align="center"><img src="assets/themes.gif" width="80%" alt="Temalardan altısı"></p>

## Yapay zekâ asistanı

Önündeki çıktıyı sor ya da bir komut yazdır. Her komutun **Copy** (kopyala) ve **Insert** (terminale koy) düğmesi vardır,
riskli olanlar işaretlenir ve *sen* Enter'a basmadan hiçbir şey çalışmaz.

<p align="center"><img src="assets/assistant.png" width="88%" alt="Asistan, nginx'in neden açılmadığını açıklıyor"></p>

Bağlamak üç adım: kimin yanıtlayacağını seç, anahtarını yapıştır, listeden modeli seç.

| Sağlayıcı | Gereken |
| :-- | :-- |
| Claude (Anthropic) | API anahtarı ya da `ant auth login` ile giriş |
| OpenAI, Gemini, Groq, OpenRouter | API anahtarı |
| Ollama | Hiçbir şey, model kendi bilgisayarında çalışır |
| Özel API | OpenAI uyumlu herhangi bir sunucunun adresi; örneğin LM Studio ya da vLLM |

Asistan isteğe bağlıdır. Sağlayıcı seçmezsen kapalı kalır.

## Karakterler

Yedi piksel karakter: sen yazarken yazar, sevinir, hatalara üzülür, ara verince uyur.
İzin verirsen soruları da yanıtlar. İstemiyor musun? Tek tıkla kapat, terminal sana kalsın.

<p align="center"><img src="assets/pets.gif" width="100%" alt="Hana, Yuki, Rin, Mika, Miku, Teto ve Santa"></p>
<p align="center"><img src="assets/companion.gif" width="52%" alt="Teto diskin dolduğunu açıklıyor"></p>

### Christmas modu

Herkese atkı ve şapka, kar, ışıklar ve uyumlu bir tema. Tek düğmeyle açılır, tek düğmeyle kapanır.

<p align="center"><img src="assets/winter.gif" width="100%" alt="Kışlık giysili karakterler, çam ağacı ve kardan adam"></p>
<p align="center"><img src="assets/christmas.gif" width="80%" alt="Christmas modunda başlangıç sayfası"></p>

## Güvenli mi?

Her `.exe` için sorulması gereken bir soru. İşte kontrol edebileceklerin ve programın yaptıkları.

**İndirdiğin dosyayı doğrula.** Her dosyanın yanında bir `.sha256` dosyası vardır. Şununla karşılaştır:

```powershell
Get-FileHash .\MobaSSH-Setup-*.exe -Algorithm SHA256
```

**Nerelere bağlanır**

- Senin açtığın sunuculara
- Güncelleme için GitHub'a. Kapatabilirsin
- Seçtiğin yapay zekâ sağlayıcısına, yalnızca bir şey sorduğunda. Terminal metni ancak sen eklersen gider; bilinen biçimdeki parola ve anahtarlar önce çıkarılır
- Kendi bilgisayarındaki Discord'a, Rich Presence durumu için. Sunucu adları asla gösterilmez (Ayarlar'dan kapatılabilir)

**Neyi saklar.** Ayarlar ve oturumlar `%APPDATA%\MobaSSH` klasöründedir. Kayıtlı parolalar ve API anahtarları, Windows tarafından senin hesabına özel şifrelenir (DPAPI).

**Kaldırmak için.** Windows Ayarları → Uygulamalar → MobaSSH → Kaldır.

## Güncellemeler

MobaSSH açılırken yeni sürüme bakar ve nelerin değiştiğini gösterir. Güncellemeler kurulmadan önce SHA-256 ile doğrulanır.
**Help → Check for updates** ile kendin de bakabilirsin. Bütün sürümler [sürümler sayfasında](https://github.com/EnesWasTaken/mobassh-releases/releases).

## Soru ve hata bildirimi

[Bir kayıt aç](https://github.com/EnesWasTaken/mobassh-releases/issues/new); ne yaptığını ve ne olduğunu yaz. Ekran görüntüsü çok yardımcı olur, adresleri ve parolaları gizlemeyi unutma.

---

<p align="center"><sub>Hana, Yuki, Rin, Mika · Miku © Crypton Future Media, Teto © TWINDRILL (hayran çizimi)</sub></p>
