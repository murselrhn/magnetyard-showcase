# Magnet Yard

Magnet Yard, mobil için geliştirilen tek parmak kontrollü bir hurda toplama oyunu. Aracı sürükleyerek yönlendirir, metal parçaları mıknatısla toplar ve yükü teslimat alanına götürürsün. Teslimattan kazandığın parayla garajda aracını geliştirirsin.

**Durum** · Unity ile geliştirilen oynanabilir prototip

## Oynanış

```mermaid
flowchart LR
    Sur["Aracı sür"] --> Topla["Hurdayı topla"]
    Topla --> Teslim["Yükü teslim et"]
    Teslim --> Kazanc["Ödülü kazan"]
    Kazanc --> Garaj["Aracı geliştir"]
    Garaj --> Sur
```

<p>
  <img src="assets/oynanis.png" alt="İki farklı hurda türünü toplamayı gerektiren görev alanı" width="220" />
  <img src="assets/gorev-sonucu.png" alt="Teslimat değerini, bölüm bonusunu ve kazanılan modülü gösteren görev sonucu" width="220" />
  <img src="assets/garaj.png" alt="Mıknatıs gücü, taşıma kapasitesi ve sürüş hızı yükseltmelerini gösteren garaj" width="220" />
</p>

Görseller Unity Editörü’nde çalışan prototipten alınmıştır.

## Görevler nasıl oluşturuluyor?

Sahanın başlangıç noktası, hurdaların dağılımı ve teslimat alanı Unity’de ayrı bir yerleşim olarak tanımlanıyor. Görev hedefi, süre ve ödül ayrı ayarlanabiliyor. Böylece aynı saha, örneğin belirli bir hurda türünü toplama göreviyle veya iki türü birden teslim etmeyi gerektiren bir görevle kullanılabiliyor.

```mermaid
flowchart LR
    Saha["Saha yerleşimi"] --> Bolum["Oynanabilir bölüm"]
    Kosul["Hedef, süre ve ödül"] --> Bolum
```

Magnet Yard kapalı kaynak bir projedir. Bu depo oyunun oynanışını ve tasarım kararlarını belgeler.
