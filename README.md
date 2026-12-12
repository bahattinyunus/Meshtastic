![Meshtastic Tactical Banner](assets/banner.png)

# 📡 Meshtastic Taktik Komünikasyon Ağı: Yeni Nesil Otonom Mesh Ekosistemi

<div align="center">
  <img src="https://img.shields.io/badge/System_Status-Combat_Ready-brightgreen?style=for-the-badge&logo=opsgenie" alt="Status" />
  <img src="https://img.shields.io/badge/Encryption_Standard-AES--256--CTR-red?style=for-the-badge&logo=linux-foundation" alt="Security" />
  <img src="https://img.shields.io/badge/Network_Protocol-LoRa__Mesh-orange?style=for-the-badge&logo=antenna" alt="Protocol" />
  <img src="https://img.shields.io/badge/Operational_Region-EU868-blue?style=for-the-badge&logo=map" alt="Region" />
  <img src="https://img.shields.io/badge/Dev_Standard-IT_Architect-purple?style=for-the-badge" alt="Standard" />
</div>

---

## 🗺️ Taktiksel Vizyon, Stratejik Derinlik ve Operasyonel Kapsam

Modern dijital çağda "bağlılık" (connectivity), bireyler ve kurumlar için sadece bir konfor unsuru olmaktan çıkıp, operasyonel sürekliliğin ve hayatta kalma stratejilerinin temel taşı haline gelmiştir. Geleneksel iletişim altyapıları (GSM, Wi-Fi, Uydu); merkezi bir otoriteye, karmaşık fiziksel tesislere ve dış dünyadan gelecek manipülasyonlara karşı kırılgandır. **Meshtastic Taktik Komünikasyon Ağı**, bu bağımlılığı temelinden sarsarak, altyapı bağımsızlığının ve merkeziyetsizliğin zirvesini temsil eder. Bu proje, donanım düzeyinde güç tasarrufu sağlayan LoRa teknolojisini, matematiksel olarak kanıtlanmış mesh algoritmaları ile birleştirerek, hiçbir dış müdahaleye ihtiyaç duymayan otonom bir "iletişim okyanusu" inşa eder.

Afet yönetimi süreçlerinde saniyelerin kritik olduğu anlarda, arama-kurtarma operasyonlarının kaotik sahalarında veya ulusal güvenliğin gerektirdiği sessiz sınır devriyelerinde; verinin sadece akışı değil, "kesintisizliği" ve "egemenliği" hayati önem taşır. Bu depodaki implementasyon, geleneksel sistemlerin kapasite yetersizliği veya altyapısal çöküş nedeniyle devre dışı kaldığı kritik eşikte, iletişimin bayrağını devralmak üzere zanaatkar bir vizyonla tasarlanmıştır. Bu sistem, sadece bir mesajlaşma aracı değil; konumun, telemetrinin ve stratejik aklın sahada görünür kılındığı bir dijital farkındalık katmanıdır.

---

## 🛡️ Stratejik Güvenlik Mimarisi ve İleri Kriptografi

Ağın güvenliği, Meshtastic protokolünün en güçlü olduğu ve bu projede en çok derinleşilen alanlardan biridir. "Zero Trust" (Sıfır Güven) felsefesine dayalı olarak kurgulanan güvenlik katmanları, veriyi kaynaktan hedefe kadar tam bir zırh içine alır:

### 1. Donanım Seviyesinde Kriptografik Zırhlama
Tüm veri paketleri, merkezi işlem biriminden çıkmadan hemen önce donanım hızlandırmalı **AES-256-CTR** algoritması ile şifrelenir. Bu mod, her paket için eşsiz bir sayaç (counter) kullanarak, aynı anahtarın farklı paketlerde dahi olsa benzer çıktılar üretmesini engeller ve "replay attacks" (tekrar saldırıları) gibi sofistike siber tehditlere karşı ağını korur. RF sinyalinin spektrum üzerinde yakalanması, veri içeriğinin deşifresi için pratik olarak trilyonlarca yıllık bir işlem gücü gerektirir ve bu da sistemi askeri düzeyde bir gizliliğe taşır.

### 2. Çoklu Kanal İzolasyonu ve Trafik Segmentasyonu
Ağ, tek bir veri yolu yerine mantıksal olarak birbirinden izole edilmiş çoklu kanal yapısını destekler:
- **Primary Tactical Channel:** Sahadaki tüm aktif birimlerin ana veri yükünü ve telemetri bilgisini taşıyan, en yüksek şifreleme katmanına sahip "gizli" omurga.
- **Administrative Control Channel:** Sadece ağ yöneticilerinin erişebildiği, cihazların uzaktan konfigürasyonu (OTA) ve yetkilendirmesi için kullanılan özel imza katmanlı iletişim yolu.
- **Emergency & SOS Channels:** Hayati tehlike anlarında şifreleme bariyerlerini minimize ederek, çevredeki tüm uyumlu cihazlarla anlık bağ kuran, düşük gecikmeli acil durum protokolleri.

### 3. Dinamik Anahtar Yönetimi ve PSK Güvenliği
Ağdaki her düğüm, "Pre-Shared Key" (PSK) denilen önceden paylaşımlı anahtarlar aracılığıyla doğrulanır. Bu anahtarlar, sistemin donanım güvenliği modüllerinde (Flash Encryption gibi) koruma altındadır. Fiziksel bir saldırı durumunda dahi, anahtarların cihazın dışına sızdırılması teknik olarak son derece zorlaştırılmıştır. Bu sayede, ağa dahil olan her cihazın meşruiyeti, matematiksel bir kesinlikle onaylanmış olur.

---

## 🏗️ Hiyerarşik Teknik Mimari ve Stratifiye Sistem Tasarımı

Ağ verimliliğini maksimize etmek ve paket çarpışmalarını minimize etmek amacıyla, proje "Elite Command" standartlarına uygun hiyerarşik bir yapıda kurgulanmıştır. Bu yapı, binlerce metrekarelik alanlarda dahi gecikmesiz veri akışını garanti eder:

### A. Stratejik Omurga Katmanı (Backbone / Silent Routers)
Bu katman, ağın coğrafi menzilini belirleyen kilit taşlarıdır. Genellikle dağ zirveleri, kuleler veya bina çatıları gibi yüksek irtifalı noktalara konumlandırılan cihazlardır.
- **Operasyonel Mod:** `ROUTER` modu ile kendi üzerinden kaynaklanan trafiği minimize eder, sadece gelen paketlerin otonom tekrarına odaklanır.
- **Donanım Konfigürasyonu:** Ultra düşük gürültülü amplifikatörler (LNA) ve RF girişimini engelleyen özel filtreler ile donatılmıştır. Güneş paneli desteği ile aylarca insan müdahalesi olmadan çalışabilirler.

### B. Taktiksel Saha Operatörleri (Field Units / Tactical Ops)
Personel, araç veya sensörler tarafından taşınan, ağın interaktif uç noktalarıdır.
- **Operasyonel Mod:** `CLIENT` modu ile enerji tasarrufunu öncelerken, anlık durum güncellemelerini merkeze iletir.
- **Gelişmiş Entegrasyon:** ATAK (Android Team Awareness Kit) protokolü üzerinden aktarılan PLI (Position Location Information) verileri, operasyon alanının dijital ikizini oluşturur.

### C. Komuta Kontrol ve Bridge Düğümleri (C2 Interface / Gateways)
Mesh ağındaki otonom verinin, geleneksel IP ağları veya internet dünyasıyla buluştuğu stratejik geçitlerdir.
- **İşlevsellik:** MQTT protokolü aracılığıyla verileri merkezi bir veritabanına loglar (InfluxDB/PostgreSQL) ve web tabanlı durum panellerine (Dashboard) canlı akış sağlar.
- **Stratejik Rol:** Tüm ağın sağlık durumunu, sinyal kalitesini (SNR) ve batarya seviyelerini merkezi olarak izleme olanağı tanır.

---

## 📡 İleri RF Mühendisliği ve Spektrum Optimizasyonu

Ağın sinyal başarısı, tesadüfi değil; radyo dalgalarının fiziksel davranışlarının zanaatkar bir hassasiyetle yönetilmesinin bir sonucudur. Her parametre, sahadaki fiziksel engelleri aşmak için optimize edilmiştir:

| Teknik Parametre | Konfigürasyon Değeri | Taktiksel Avantaj ve Teknik Neden |
| :--- | :--- | :--- |
| **Merkezi Frekans** | 868.125 MHz (EU_868) | Türkiye regülasyonlarına (BTK) %100 uyum; sub-GHz frekansın sunduğu üstün penetrasyon yeteneği. |
| **Spreading Factor (SF)** | SF11 / SF12 | Sinyali zaman düzleminde yayarak, gürültü zemininden (-20dB SNR) veri çekme yeteneği; maksimum menzil. |
| **Bandwidth (BW)** | 125 kHz | Dar bant seçimi ile sinyal yoğunluğunu artırarak "noise floor" etkisini minimize etmek ve duyarlılığı yükseltmek. |
| **Coding Rate (CR)** | 4/8 (Custom Header) | İletilen veriye eklenen hata düzeltme bitleri ile sinyal kirliliğinde dahi paket bütünlüğünü (Integrity) korumak. |
| **Hop Limit** | 3-5 (Hiyerarşik) | Paketlerin ağda sonsuz döngüye girmesini (Broadcast Storm) engelleyen, optimizasyon odaklı sekme sınırı. |

---

## 📂 Mühendislik Odaklı Operasyonel Kullanım Senaryoları

1. **Afet Sonrası Acil İletişim (Post-Disaster Resiliency):** Yıkıcı depremler veya sel felaketleri sonrası GSM servis sağlayıcılarının erişilemez olduğu ilk 72 saatte, mahalleler arası sivil savunma ağlarının kurulması ve koordinasyonun sağlanması.
2. **Endüstriyel Varlık İzleme (IoT & Telemetry):** Kilometrelerce karelik enerji çiftliklerinde, tarım arazilerinde veya maden sahalarında; yüksek maliyetli kablolama yerine otonom RF ağı ile sensör verilerinin (sıcaklık, nem, gaz, voltaj) izlenmesi.
3. **Milisaniyelik Taktiksel Farkındalık (Blue Force Tracking):** Arama-kurtarma ekiplerinin veya saha operasyon birimlerinin harita üzerinde gerçek zamanlı konum takibi, görev bölgelerinin (Geo-fencing) belirlenmesi ve güvenli grup mesajlaşması.
4. **Sivil ve Akademik Araştırmalar (Telemetry Studies):** Yaban hayatı takibi veya meteorolojik balon çalışmaları gibi uç senaryolarda, uydu maliyetlerine katlanmadan uzun menzilli telemetri aktarımı.

---

## 💻 MeshOps Yazılım Mimarı: Python Entegrasyon Katmanı

Projenin teknik gücü sadece donanımdan değil, bu donanımı yöneten `core/mesh_interface.py` yazılım katmanından gelir. Bu katman, karmaşık seri protokolleri basitleştirerek geliştiricilere ve ağ yöneticilerine profesyonel bir kontrol arayüzü sunar:

```python
# Masterclass seviyesinde MeshOps kullanımı
from core.mesh_interface import MeshInterface
import time

# IT Architect standartlarında port konfigürasyonu ve nesne başlatma
# Sistem portu bulamazsa otomatik olarak donanım simülasyonuna geçecektir.
tactical_ops = MeshInterface(port="/dev/ttyUSB0")

if tactical_ops.connect():
    # Ağa otonom bir "Heartbeat" yayını göndererek sistemin online olduğunu onayla
    tactical_ops.send_broadcast("COMMAND_CTR_ACTIVE: All sectors reporting green.")
    
    # Ağdaki tüm düğümleri analiz et ve telemetri verilerini işle
    active_peers = tactical_ops.get_peers()
    print(f"Keşfedilen Aktif Düğüm Sayısı: {len(active_peers)}")
    
    for peer in active_peers:
        # Düğüm sağlığı analizi
        if peer['battery'] < 15:
            print(f"Uyar: {peer['name']} düşük batarya seviyesinde!")
        print(f"ID: {peer['id']} | Call: {peer['name']} | SNR: {peer['snr']}dB")
```

---

## 🛠️ Zanaatkarın Konfigürasyon ve Optimizasyon Matrisi

`configs/example_config.yaml` içindeki her satır, deneysel veriler ve saha tecrübesiyle şekillendirilmiştir. Bu dosyadaki parametreler, sıradan bir kullanıcı ayarının ötesinde, sistem kararlılığını garanti eden kritik eşikleri temsil eder:

- **Smart Position Broadcast:** Cihazın hareket hızına göre konum paylaşım sıklığını otonom ayarlar. Durduğunda saatte bir, hareket halindeyken dakikada bir göndererek pil ömrünü dramatize bir şekilde uzatır.
- **RF Transmit Power (30dBm):** Donanım limitlerinin %100 kullanımı; zorlu coğrafi koşullarda sinyalin engelleri delip geçmesi için rezerve edilmiş güç katmanı.
- **Topology Mute Logic:** Router düğümlerinin gereksiz yerel trafik (BLE/WiFi) üretmesini engelleyerek tüm işlem gücünü RF paket yönlendirmesine tahsis eder.

---

## 👨‍💻 Proje Mimarı, Bilgi Teknolojileri Vizyoneri

<div align="center">

### Bahattin Yunus Çetin

**Bilgi Teknolojileri Mimarı (IT Architect)**

📍 *Trabzon, Of - KTÜ Bilgisayar Mühendisliği Öğrencisi & Teknoloji Geliştiricisi*

Ağ mimarileri, RF haberleşme protokolleri, siber güvenlik ve dağıtık sistemler üzerine fokuslanmış bir mühendis adayı. Teknolojiyi sadece tüketen değil, en uç ve "şebekeden bağımsız" senaryolarda dahi işlevsel kılan sistemler tasarlayan bir geliştiricidir. Bu proje, onun taktiksel bilişim ve iletişim egemenliği vizyonunun bir yansımasıdır.

<br>

<a href="https://github.com/bahattinyunus" target="_blank">
<img src="https://img.shields.io/badge/GitHub-bahattinyunus-181717?style=for-the-badge&logo=github" alt="GitHub" />
</a>
&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/bahattinyunus/" target="_blank">
<img src="https://img.shields.io/badge/LinkedIn-Bahattin%20Yunus%20Çetin-0077B5?style=for-the-badge&logo=linkedin" alt="LinkedIn" />
</a>

</div>

---

> [!IMPORTANT]
> **MİMARİ DİREKTİF:** Bu depo sadece kod içermez; bir iletişim doktrini sunar. Her satır ve her konfigürasyon, sahadaki operasyonel başarıyı garantilemek için yazılmıştır. *Birlikte Güçlüyüz, Bağlantıda Kalalım.*
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<a href="https://github.com/ARAT-DYNAMICS">
  <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING%20%26%20OPEN%20SOURCE-0B1F3A?style=for-the-badge" alt="Arat Dynamics" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-163A5F?style=for-the-badge" alt="Project focus: SİSTEM TASARIMI" />
<img src="https://img.shields.io/badge/OPEN%20SOURCE-ARAT%20DYNAMICS-8B6F47?style=for-the-badge" alt="Open source by Arat Dynamics" />

<br/><br/>

<sub><strong>BUILDING WHAT COMES NEXT</strong></sub><br/>
<sub>Designed &amp; engineered by</sub><br/>
<a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a>
&nbsp;&middot;&nbsp;
<strong>Bahattin Yunus ÇETİN</strong>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
