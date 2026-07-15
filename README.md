# Darklove Local AI Module

[![Build and test](https://github.com/petrofi/darklove-local-ai-module/actions/workflows/ci.yml/badge.svg)](https://github.com/petrofi/darklove-local-ai-module/actions/workflows/ci.yml)
![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Minimal_API-512BD4)
![Local AI](https://img.shields.io/badge/AI-Local%20%26%20Private-2E7D32)
![Tests](https://img.shields.io/badge/tests-46-blue)

**Darklove Local AI Module**, Microsoft staj çalışması kapsamında geliştirilen;
Türkçe metinlerdeki duygusal işaretleri cihaz üzerinde analiz eden, gizlilik
odaklı bir ASP.NET Core uygulamasıdır.

Sistem birincil analiz için LM Studio veya Ollama üzerinde çalışan açık kaynaklı
yerel modelleri kullanır. Model kullanılamadığında servis durmaz; açıklanabilir
kural tabanlı analiz otomatik olarak devreye girer. Web arayüzü ayrıca Arduino
Uno ve AD8232 sensöründen gelen canlı sinyali Web Serial API ile okuyabilir ve
yaklaşık kalp ritmi özetini yerel sohbet modeline bağlam olarak iletebilir.

> [!IMPORTANT]
> Bu proje tıbbi teşhis, tedavi veya profesyonel psikolojik destek amacıyla
> kullanılamaz. AD8232 hobi/prototip amaçlı bir biyopotansiyel sensörüdür.
> Göğüs ağrısı, bayılma, nefes darlığı, kendine zarar verme riski veya başka bir
> acil durumda uygulamaya güvenmek yerine **112'yi arayın** ve profesyonel destek alın.

## İçindekiler

- [Öne çıkan özellikler](#öne-çıkan-özellikler)
- [Mimari](#mimari)
- [Hızlı başlangıç](#hızlı-başlangıç)
- [Windows CMD istemcisi](#windows-cmd-istemcisi)
- [Yerel model yapılandırması](#yerel-model-yapılandırması)
- [AD8232 ve Arduino kurulumu](#ad8232-ve-arduino-kurulumu)
- [API kullanımı](#api-kullanımı)
- [Test](#test)
- [Proje yapısı](#proje-yapısı)
- [Güvenlik ve gizlilik](#güvenlik-ve-gizlilik)
- [Dokümantasyon](#dokümantasyon)
- [Kaynaklar ve atıf](#kaynaklar-ve-atıf)

## Öne çıkan özellikler

- Türkçe metinler için `sadness`, `anxiety`, `hope`, `anger`, `neutral` ve
  `mixed` duygu sınıfları
- LM Studio ve Ollama üzerinden tamamen yerel model çalıştırma
- Model kataloğunu görüntüleme, model seçme ve web arayüzünden model indirme
- LM Studio indirmelerinde boyut, hız ve yüzde ilerlemesi
- JSON Schema ile sınırlandırılan ve uygulama tarafında doğrulanan model çıktısı
- Model hatalarında otomatik `rule-based-fallback`
- Kriz ifadelerinde modeli çağırmadan çalışan deterministik güvenlik politikası
- Açıklanabilir kural skorları, eşleşen ifadeler ve model skorları
- Arduino Uno + AD8232 için Web Serial API üzerinden canlı sinyal okuma
- Yaklaşık BPM, ritim durumu ve sinyal kalitesini sohbet bağlamına ekleme
- Türkçe web arayüzü, Swagger UI, OpenAPI, health check ve ProblemDetails desteği
- Birim ve HTTP entegrasyon senaryolarını kapsayan 46 otomatik test
- Kullanıcı metnini saklamayan ve uzak model adreslerini reddeden gizlilik yaklaşımı

## Mimari

```mermaid
flowchart LR
    A["Web arayüzü / CMD / API istemcisi"] --> B["ASP.NET Core Minimal API"]
    H["Arduino Uno + AD8232"] -->|"Web Serial API"| A
    B --> C["Deterministik güvenlik kontrolü"]
    C --> D{"Kriz ifadesi var mı?"}
    D -->|"Evet"| E["Güvenli yanıt ve 112 yönlendirmesi"]
    D -->|"Hayır"| F{"Yerel model hazır mı?"}
    F -->|"Evet"| G["LM Studio / Ollama"]
    F -->|"Hayır"| I["Kural tabanlı fallback"]
    G --> J["Doğrulanan JSON sonuç"]
    E --> K["API yanıtı"]
    I --> K
    J --> K
```

Uygulama tek bir ASP.NET Core sürecinde API endpointlerini ve `wwwroot`
altındaki web arayüzünü sunar. Ayrı bir frontend kurulumu veya Node.js derleme
adımı gerekmez. Yerel model entegrasyonları `IOpenSourceModelClient` arayüzünün
arkasında tutulur; güvenlik ve kriz politikaları modelden bağımsız çalışır.

Ayrıntılı tasarım kararları için [mimari belgesine](docs/architecture.md) bakın.

## Hızlı başlangıç

### Gereksinimler

| Gereksinim | Zorunluluk | Açıklama |
| --- | --- | --- |
| [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) | Zorunlu | API'yi derlemek ve çalıştırmak için |
| [LM Studio](https://lmstudio.ai/) veya [Ollama](https://ollama.com/) | İsteğe bağlı | Yerel yapay zekâ modeli için; yoksa kural tabanlı analiz çalışır |
| Chrome veya Edge | AD8232 için zorunlu | Web Serial API desteği için |
| Arduino IDE | AD8232 için zorunlu | Arduino kodunu karta yüklemek için |

Kurulumdan önce SDK'yı doğrulayın:

```powershell
dotnet --version
```

Çıktının `10.x` ile başlaması gerekir.

### 1. Projeyi indirin

```powershell
git clone https://github.com/petrofi/darklove-local-ai-module.git
cd darklove-local-ai-module
```

Git kullanmıyorsanız GitHub üzerindeki **Code > Download ZIP** seçeneğiyle
projeyi indirip arşivi açabilirsiniz.

### 2. Bağımlılıkları yükleyin

```powershell
dotnet restore Darklove.LocalAI.slnx
```

### 3. Uygulamayı çalıştırın

```powershell
dotnet run --project backend/Darklove.LocalAI.Api --launch-profile http
```

### 4. Tarayıcıda açın

| Ekran | Adres |
| --- | --- |
| Web uygulaması | <http://localhost:5019> |
| Swagger UI | <http://localhost:5019/swagger> |
| Health check | <http://localhost:5019/api/health> |
| OpenAPI belgesi | <http://localhost:5019/openapi/v1.json> |

> [!TIP]
> LM Studio veya Ollama kurulu değilse uygulama yine açılır. Duygu analizi
> istekleri açıklanabilir kural tabanlı yöntemle karşılanır.

## Windows CMD istemcisi

Windows'ta en kolay kullanım için proje kökündeki `darklove.cmd` dosyasına çift
tıklayın veya CMD/PowerShell içinde çalıştırın:

```cmd
darklove.cmd
```

İstemci API çalışmıyorsa otomatik olarak başlatır ve yalnızca kendi başlattığı
API sürecini çıkışta kapatır.

| Komut | Açıklama |
| --- | --- |
| `analiz` | O ana kadarki sohbet geçmişini analiz eder |
| `analiz <metin>` | Sohbet geçmişine ek metin ekleyerek analiz yapar |
| `modeller` | Bilgisayardaki yerel modelleri listeler |
| `durum` | Aktif model sağlayıcısının durumunu gösterir |
| `şartlar` | Kullanım şartlarını ve güvenlik notlarını gösterir |
| `yardım` | Kullanılabilir komutları listeler |
| `çıkış` | İstemciyi kapatır |

Tek mesaj gönderip çıkmak için:

```cmd
darklove.cmd -Once "Bugün biraz kaygılı hissediyorum."
```

## Yerel model yapılandırması

### LM Studio

Geliştirme profili varsayılan olarak LM Studio kullanır:

```json
{
  "LocalModel": {
    "Enabled": true,
    "Provider": "lmstudio",
    "Endpoint": "http://localhost:1234",
    "Model": "qwen/qwen3-vl-30b",
    "TimeoutSeconds": 300,
    "AutoStartRuntime": true
  }
}
```

1. LM Studio'yu kurun ve en az bir sohbet modelini indirin.
2. Uygulamayı `http` profiliyle başlatın.
3. Web ekranındaki **Yerel model yöneticisi** bölümünü açın.
4. Yüklü modeli seçip **Yükle ve kullan** düğmesine basın.

`AutoStartRuntime` etkin olduğunda uygulama LM Studio'nun yerel `lms` aracını
kullanarak çalışma zamanını başlatmayı dener. Model indirirken lisansını ve
donanım gereksinimlerini ayrıca kontrol edin.

### Ollama

Ollama kullanmak için uygulamayı aynı terminalde aşağıdaki ortam değişkenleriyle
başlatın:

```powershell
$env:LocalModel__Enabled = "true"
$env:LocalModel__Provider = "ollama"
$env:LocalModel__Endpoint = "http://localhost:11434"
$env:LocalModel__Model = "qwen3:4b"

dotnet run --project backend/Darklove.LocalAI.Api --launch-profile http
```

Kalıcı yapılandırma için
[`appsettings.Development.json`](backend/Darklove.LocalAI.Api/appsettings.Development.json)
dosyasındaki `LocalModel` bölümünü düzenleyebilirsiniz.

> [!NOTE]
> Güvenlik nedeniyle model endpointi yalnızca `localhost`, `127.0.0.1` veya
> `::1` olabilir. Uzak model sunucuları uygulama başlangıcında reddedilir.

## AD8232 ve Arduino kurulumu

Web arayüzündeki **Kalp ritmine duyarlı yerel sohbet** bölümü, Arduino seri
portuna doğrudan tarayıcı üzerinden bağlanır. Backend tarafında seri port
sürücüsü veya ek NuGet paketi gerekmez.

Bu bölümdeki bağlantı şeması, elektrot görseli, Seri Çizici örneği ve Arduino
kodu [Robolink Akademi'nin AD8232 eğitiminden](https://akademi.robolinkmarket.com/ad8232-kalp-atis-hizi-sensoru-kullanimi-arduino/)
alınmış ve proje kullanım akışına göre açıklanmıştır.

### Gerekli parçalar

- Arduino Uno veya uyumlu bir kart
- AD8232 kalp atış hızı sensör modülü
- Üç elektrot pedi ve AD8232 elektrot kablosu
- Dişi–erkek jumper kablolar
- Arduino USB kablosu
- Arduino IDE
- Masaüstü Chrome veya Edge

### Devre bağlantısı

![AD8232 sensörünün Arduino Uno ile bağlantı şeması](docs/images/ad8232-arduino-uno-wiring.png)

*Görsel: [Robolink Akademi — AD8232 Kalp Atış Hızı Sensörü Kullanımı](https://akademi.robolinkmarket.com/ad8232-kalp-atis-hizi-sensoru-kullanimi-arduino/)*

| AD8232 pini | Arduino Uno pini | Görev |
| --- | --- | --- |
| `GND` | `GND` | Ortak toprak |
| `3.3V` | `3.3V` | Sensör beslemesi |
| `OUTPUT` | `A0` | Ham analog sinyal |
| `LO-` | `D11` | Elektrot bağlantı kontrolü |
| `LO+` | `D10` | Elektrot bağlantı kontrolü |

`SDN` pini bu örnekte kullanılmaz. AD8232 modülünü kaynak eğitimde belirtildiği
gibi **3.3 V** ile besleyin; bağlantıları USB kablosunu takmadan önce kontrol edin.

### Elektrot yerleşimi

![AD8232 elektrotlarının vücut üzerindeki örnek yerleşimi](docs/images/ad8232-electrode-placement.png)

*Görsel: [Robolink Akademi — AD8232 Kalp Atış Hızı Sensörü Kullanımı](https://akademi.robolinkmarket.com/ad8232-kalp-atis-hizi-sensoru-kullanimi-arduino/)*

- `RA`: sağ kol veya sağ göğüs tarafı
- `LA`: sol kol veya sol göğüs tarafı
- `RL`: sağ bacak, karın veya alt gövde referans noktası

Elektrotları temiz ve kuru cilde, görseldeki renk/eşleşme düzenini ve modül
üzerindeki `RA`, `LA`, `RL` etiketlerini takip ederek yerleştirin. Elektrotlardan
biri temas etmiyorsa Arduino seri çıktısında `!` görülür; web arayüzü bunu
**elektrot teması yok** olarak gösterir.

### Arduino kodu

Aşağıdaki kodu Arduino IDE'de yeni bir sketch içine yapıştırıp karta yükleyin:

```ino
void setup() {
  Serial.begin(9600);
  pinMode(10, INPUT); // LO+
  pinMode(11, INPUT); // LO-
}

void loop() {
  if ((digitalRead(10) == 1) || (digitalRead(11) == 1)) {
    Serial.println('!');
  } else {
    Serial.println(analogRead(A0));
  }

  delay(1);
}
```

*Kod kaynağı: [Robolink Akademi — AD8232 Kalp Atış Hızı Sensörü Kullanımı](https://akademi.robolinkmarket.com/ad8232-kalp-atis-hizi-sensoru-kullanimi-arduino/)*

Kodu yükledikten sonra Arduino IDE'de **Araçlar > Seri Çizici** ekranını açın ve
baud hızını `9600` seçin. Sağlıklı bağlantıda aşağıdakine benzer, düzenli tepe
noktaları olan bir sinyal görülür:

![Arduino Seri Çizici üzerinde örnek AD8232 sinyali](docs/images/ad8232-serial-plotter.png)

*Görsel: [Robolink Akademi — AD8232 Kalp Atış Hızı Sensörü Kullanımı](https://akademi.robolinkmarket.com/ad8232-kalp-atis-hizi-sensoru-kullanimi-arduino/)*

### Web arayüzünde kullanma

1. Arduino kodunu karta yükleyin.
2. Arduino IDE'deki Seri Monitör ve Seri Çizici pencerelerini kapatın; seri portu
   aynı anda yalnızca bir uygulama kullanabilir.
3. Arduino'yu USB ile bilgisayara bağlayın.
4. Darklove uygulamasını başlatıp <http://localhost:5019> adresini Chrome veya
   Edge ile açın.
5. **Kalp ritmine duyarlı yerel sohbet** bölümünde baud değerini `9600` bırakın.
6. **Arduino'ya bağlan** düğmesine basıp tarayıcı izin penceresinde Arduino'nun
   seri portunu seçin.
7. Canlı sinyal, yaklaşık BPM, ritim durumu ve sinyal kalitesinin görünmesini bekleyin.
8. Ritim özetinin yerel sohbet modeline eklenmesini istiyorsanız **Sohbet
   cevaplarında kalp ritmi bağlamını kullan** seçeneğini etkinleştirin.

### Sık karşılaşılan sorunlar

| Sorun | Kontrol |
| --- | --- |
| Seri port listede görünmüyor | USB kablosunu, kart sürücüsünü ve farklı bir USB portunu kontrol edin |
| Port açılamıyor | Arduino IDE Seri Monitör/Çizici pencerelerini kapatın |
| Sürekli `!` geliyor | `LO+`, `LO-` kablolarını ve üç elektrot temasını kontrol edin |
| Grafik çok gürültülü | Elektrot temasını düzeltin, hareketi azaltın ve USB güç gürültüsünü kontrol edin |
| BPM görünmüyor | Yeterli ve kararlı örnek toplanmasını bekleyin; bağlantı şemasını tekrar doğrulayın |
| Bağlan düğmesi çalışmıyor | Masaüstü Chrome/Edge kullanın ve sayfayı `localhost` üzerinden açın |

> [!WARNING]
> Uygulamadaki BPM ve ritim etiketleri yaklaşık değerlerdir; klinik EKG sonucu
> değildir ve sağlık kararı vermek için kullanılamaz.

## API kullanımı

### Endpointler

| Yöntem | Endpoint | Açıklama |
| --- | --- | --- |
| `POST` | `/api/emotion/analyze` | Metindeki duygusal işaretleri analiz eder |
| `POST` | `/api/chat` | Yerel modelle sohbet yanıtı üretir |
| `GET` | `/api/model/status` | Yerel model çalışma zamanının durumunu verir |
| `GET` | `/api/models/` | Kullanılabilir yerel modelleri listeler |
| `PUT` | `/api/models/selected` | Seçilen modeli yükler ve etkinleştirir |
| `POST` | `/api/models/downloads` | Model indirme işi başlatır |
| `GET` | `/api/models/downloads/{jobId}` | Model indirme ilerlemesini verir |
| `GET` | `/api/health` | API sağlık durumunu verir |

Tüm istek ve yanıt şemaları için uygulama çalışırken Swagger UI'ı açın:
<http://localhost:5019/swagger>.

### Duygu analizi örneği

```powershell
$body = @{
  userText = "İçimde ağır bir hüzün var."
} | ConvertTo-Json

Invoke-RestMethod `
  -Method Post `
  -Uri "http://localhost:5019/api/emotion/analyze" `
  -ContentType "application/json; charset=utf-8" `
  -Body $body
```

Örnek model yanıtı:

```json
{
  "detectedEmotion": "sadness",
  "confidence": 0.86,
  "scores": {
    "sadness": 0,
    "anxiety": 0,
    "hope": 0,
    "anger": 0
  },
  "matchedKeywords": {},
  "riskLevel": "none",
  "needsSupportWarning": false,
  "motivationMessage": "Bugün zor geçiyor olabilir...",
  "analysisMethod": "open-source-model",
  "model": "qwen/qwen3-vl-30b",
  "modelScores": {
    "sadness": 0.86,
    "anxiety": 0.08,
    "hope": 0.02,
    "anger": 0.01,
    "neutral": 0.03
  }
}
```

Model kullanılamazsa aynı sözleşme korunur ve yanıt şu alanlarla yöntemi açıklar:

```json
{
  "analysisMethod": "rule-based-fallback",
  "model": "qwen/qwen3-vl-30b",
  "fallbackReason": "model-unavailable"
}
```

`scores` kural eşleşme sayılarını, `modelScores` ise modelin `0–1` aralığındaki
duygu skorlarını temsil eder.

## Test

Tüm çözümü derleyip 46 testi çalıştırmak için:

```powershell
dotnet build Darklove.LocalAI.slnx
dotnet test Darklove.LocalAI.slnx --no-build
```

Testler gerçek model indirmeden sahte LM Studio ve Ollama HTTP yanıtlarıyla;
duygu kurallarını, kriz politikasını, model yanıt doğrulamasını, fallback
davranışını, model yönetimini, web arayüzünü ve API sözleşmelerini doğrular.

CI iş akışı her `main` push'unda ve pull request'te restore, Release build ve
test adımlarını GitHub Actions üzerinde çalıştırır.

## Proje yapısı

```text
darklove-local-ai-module/
├── backend/Darklove.LocalAI.Api/       # Minimal API, servisler ve web arayüzü
│   ├── Features/EmotionAnalysis/       # Endpoint, sözleşme, model ve servisler
│   ├── Infrastructure/Health/          # Health check endpointi
│   └── wwwroot/                        # Türkçe web uygulaması
├── tests/Darklove.LocalAI.Api.Tests/   # Birim ve entegrasyon testleri
├── docs/                               # Mimari, rapor, yol haritası ve sunum notları
├── scripts/darklove-cli.ps1            # PowerShell sohbet istemcisi
├── darklove.cmd                        # Windows tek tık başlatıcı
└── Darklove.LocalAI.slnx               # .NET çözüm dosyası
```

## Güvenlik ve gizlilik

- Kullanıcı metni bulut servisine gönderilmez.
- Kullanıcı metni uygulama loglarına yazılmaz ve kalıcı olarak saklanmaz.
- Model endpointi yalnızca loopback adresi olabilir.
- Kriz tespiti ve güvenli kullanıcı mesajları deterministik uygulama kodunda tutulur.
- Model yalnızca izin verilen şemada sınıflandırma ve sohbet çıktısı üretir.
- Geçersiz model yanıtında API durmaz; kural tabanlı sonuç döner.
- Seri port seçimi tarayıcı izni gerektirir ve port bilgisi backend'de saklanmaz.
- AD8232 verisi yalnızca yaklaşık sohbet bağlamıdır; tıbbi karar mekanizmasına dönüşmez.

## Dokümantasyon

- [Mimari](docs/architecture.md)
- [Türkçe teknik rapor](docs/technical-report-tr.md)
- [Proje yol haritası](docs/project-roadmap.md)
- [Haftalık çalışma günlüğü](docs/weekly-log.md)
- [Sunum notları](docs/graduation-presentation-notes.md)

## Kaynaklar ve atıf

AD8232 bağlantı şeması, elektrot yerleşimi, Seri Çizici görseli ve Arduino örnek
kodu aşağıdaki eğitim içeriğinden alınmıştır:

- Ecehan Çivril, [“AD8232 Kalp Atış Hızı Sensörü Kullanımı — Arduino”](https://akademi.robolinkmarket.com/ad8232-kalp-atis-hizi-sensoru-kullanimi-arduino/),
  Robolink Akademi (erişim: 15 Temmuz 2026).

Kaynak içerikte de belirtildiği üzere biyomedikal sensörler tıbbi teşhis veya
tedavi amacıyla kullanılmamalıdır.

---

Bu depo Microsoft staj çalışması kapsamında; yerel yapay zekâ, açıklanabilir
duygu analizi, güvenli API tasarımı ve donanım–yazılım entegrasyonunu tek bir
uygulanabilir prototipte göstermek amacıyla geliştirilmiştir.
