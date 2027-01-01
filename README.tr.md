<p align="center"><a href="README.md">English</a></p>

<h1 align="center">Feather Pedals</h1>

<p align="center"><strong>Pedala istediğin kadar bas.</strong><br>
Klavye ve fareyle kademeli gaz, fren ve debriyaj; fareyle ya da A/D ile direksiyon.</p>

<p align="center"><img src="images/feather-loop-tr.gif" width="680" alt="Tuşlara basınca uygulamadaki tüy doluyor: W tek başına gaz %75; Z basılıyken tüy boş durur, W de basılınca gaz %35; Shift + W gaz %100; Ctrl + S fren %50; sonra debriyaj %75 ve %100"></p>

<p align="center"><a href="https://github.com/fefbrk/feather-pedals/releases/latest"><img src="images/download-tr.svg" alt="Feather Pedals'ı Windows 10/11 (64 bit) için ücretsiz indir"></a></p>

https://github.com/user-attachments/assets/f543bc5e-6f6b-4f80-9aed-a440af8811c8

## Tüy ne gösteriyor?

O anda her pedala ne kadar bastığını.

- **Sağ yan:** gaz
- **Sol yan:** fren
- **Ortadaki sap:** debriyaj

Her yanda 100 çizgi var, her çizgi %1. Gaza %35 basınca sağdaki 35 çizgi turuncu olur. Debriyaja basınca sap aşağıdan yukarıya beyaza boyanır.

## Ne yapar?

- **Kademeli gaz ve fren.** W (gaz) ve S (fren) pedala %75 basar. Yanında Shift'i tutarsan %100, Ctrl %50, Z %35, Alt %25, `<` %10 olur. Bu kademeleri değiştirebilir, kendi tuşlarını ekleyebilirsin.
- **Ayarlanabilen debriyaj.** Farenin orta tuşu debriyaja tam basar. Yan tuş 2 ise seçtiğin kadar basar: %10 ile %90 arası, varsayılan %75. İkisini de başka tuşlara atayabilirsin.
- **Yumuşak pedallar.** Gaz, fren ve debriyajın basma ve bırakma süreleri ayrı ayrı ayarlanır (0–1000 ms).
- **Fareyle ya da A/D ile direksiyon.** Direksiyonu fareyle çevir ya da A ve D tuşlarına geç.
- **Yalnız oyununda çalışır.** Tuşların ve faren, yalnız seçtiğin oyun öndeyken sanal direksiyona gider.

![Tuşlar sayfası: gaz ve fren kademeleri, debriyaj ayarları ve kısayollar](images/keys-tr.png)

Uygulama Türkçe ve İngilizcedir.

## Direksiyon ve pedallar oyunun üstünde

Feather Pedals oyunun üstüne direksiyon ve pedal göstergesi çizebilir; her birinin ayrı açma anahtarı var. **Direksiyon** sayfasında düğmesine bastığın parça eklenir, yeniden basınca çıkar. İstediklerini birlikte göster.

- **Direksiyon göstergesi:** Direksiyon, Yay
- **Pedal göstergesi:** Tüy, Çubuk

Sürerken **Ctrl+J** ile gizleyip geri getirebilirsin.

![Örnek bir yolun üstünde direksiyon ve pedal göstergeleriyle Yerini ayarla ekranı](images/indicators-tr.jpg)

*Yerini ayarla ekranı. Yol, uygulamanın kendi örnek sahnesidir; bir oyun değildir.*

Aynı sayfada **Yerini ayarla**'ya bas, sonra bir parçaya tıklayıp istediğin yere sürükle. Her parçanın yeri ve boyutu (%50–180) ayrıdır. **Direksiyon dönüşü** ayarını oyundaki dereceyle aynı yap: 180° ile 1440° arası, varsayılan 900°. Bu ayar yalnız direksiyonun görüntüsünü değiştirir, arabanın dönüşünü etkilemez.

Göstergeler gerçek tam ekranda görünmeyebilir. O zaman oyunu çerçevesiz pencerede aç.

## Kurulum

1. **Feather Pedals'ı kur.** `FeatherPedals-Setup.exe` dosyasını indirip çalıştır. 64 bit Windows 10 ya da 11 gerekir. Windows uyarı gösterirse **Ek bilgi → Yine de çalıştır**'ı seç ([neden?](#windows-neden-bilinmeyen-yayımcı-diyor)).
2. **Sanal direksiyonu kur.** Uygulamada **Sanal direksiyonu kur**'a bas ve Windows'un sorduğu izni onayla. Böylece hareketlerini oyuna ileten ücretsiz sürücü vJoy kurulur.
3. **Oyununu seç.** Oyunu aç, sonra uygulamanın alt çubuğunda **Oyun seç**'e bas. Bunu Feather Pedals'ı her açtığında yaparsın.
4. **Oyunun kontrollerini ayarla.** Cihaz olarak **vJoy**'u seç ve aşağıdaki eksen ve düğmeleri ata. Oyunun kendi W/A/S/D sürüş tuşlarını sil.
5. **Sür.** Duraklatmak ya da devam etmek için **F8**'e bas. Oyun menüsünde fareyi kullanacaksan önce duraklat.

| Kontrol | vJoy'daki yeri |
| --- | --- |
| Direksiyon | X ekseni |
| Gaz | RZ ekseni |
| Fren | RY ekseni |
| Debriyaj | RX ekseni |
| Vites artır (sol tık) | Düğme 1 |
| Vites düşür (sağ tık) | Düğme 2 |

## Sorular

### Windows neden "bilinmeyen yayımcı" diyor?

Feather Pedals'ın kurulum dosyası imzalı değil, bu yüzden Windows açarken uyarabilir. Devam etmek için **Ek bilgi → Yine de çalıştır**'ı seç.

### vJoy nedir, neden gerekiyor?

[vJoy](https://github.com/BrunnerInnovation/vJoy), Windows'a sanal bir oyun kumandası ekleyen ayrı ve ücretsiz bir sürücüdür. Feather Pedals bu kumandayı hareket ettirir, oyun da onu gerçek bir direksiyon gibi okur. Uygulama resmî vJoy kurucusunu indirir ve çalıştırmadan önce imzasını denetler. vJoy'u ilk olarak Shaul Eizikovich geliştirdi ([asıl proje](https://github.com/shauleiz/vJoy)). Feather Pedals, Windows 10 ve 11 için imzalanmış [Brunner sürümünü](https://github.com/BrunnerInnovation/vJoy) kurar.

### Hangi oyunlarda denendi?

Euro Truck Simulator 2, American Truck Simulator ve Assetto Corsa EVO'da denendi. Başka oyunlarda denenmedi.

### Çevrimiçi oyunlarda kullanabilir miyim?

Tek kişilik oyunlar için yapıldı. Çevrimiçi oyunların ve hile korumalarının kendi kuralları vardır, bazıları sanal kumandaları engelleyebilir. Çevrimiçi kullanmadan önce oyununun kurallarına bak.

### Oyun dosyalarımı değiştirir mi?

Hayır. Oyun dosyalarını okumaz ve yazmaz.

### Nasıl güncellerim?

Oyununu kapat, **Ayarlar**'ı aç ve **Güncellemeleri denetle**'ye bas. Yeni sürüm varsa kurmak için aynı düğmeye yeniden bas. Ayarların kalır.

### Nasıl kaldırırım?

Windows Ayarları'ndaki **Yüklü uygulamalar** listesinden **Feather Pedals**'ı kaldır. Ayar dosyan bilgisayarında kalır.

vJoy da kalır. Onu da kaldırmak istersen aynı listeden **vJoy**'u ayrıca kaldır. Başka bir program kullanıyorsa bırak.

### Kopyalayabilir ya da paylaşabilir miyim?

Feather Pedals'ı kullanmak ücretsizdir, ama açık kaynak değildir. İzinsiz kopyalanamaz, değiştirilemez ve yeniden dağıtılamaz. Paylaşmak için bu sayfanın bağlantısını gönder. vJoy ve diğer üçüncü taraf bileşenlerin kendi lisansları vardır.

---

Feather Pedals ücretsizdir. Beğendiysen [bana bir kahve ısmarlayabilirsin](https://buymeacoffee.com/fefbrk).
