**MoSCoW** -> Gereksinimleri sınıflandırma yöntemi olarak kullanabiliriz.
- Must-Have
- Should-Have
- Could-Have
- Wont-Have

## Fonksiyonellikler
### Sesli Komut
- Yer Kontrol istasyonu, amaç çıkarımı yapabilmelidir. [S]
- Yer Kontrol istasyonu, sesli komutu kayıt edebilmelidir. [M]
- Yer Kontrol istasyonu, kayıtlı sesleri görültü azaltma, kırpma ve benzeri ön işleme yapabilecektir. [M]
- Yer Kontrol istasyonu, sesi metne dönüştürebilmelidir. [M]
- Yer Kontrol istasyonu, metni desteklenenen komutlar ile eşleyebilmelidir. [M]
- Yer Kontrol istasyonu, her eşleşen komut veya komut dizisini operatör onayına sunmalıdır. [M]
- Yer Kontrol istasyonu, eşleşen komutları ilgili araçlara göndermelidir. [M]
- Yer Kontrol istasyonu, eşleşen komutlar hafızaya kayıt edilmeli ve sonraki kullanımlarda doğruluğu arttırmak için kullanılabilmelidir. [C]
- Yer Kontrol istasyonu, üzerinden haritada plan yapılabilmelidir. [C]
- Yer Kontrol istasyonu, sesli komut üzerinden kendi ayarlarını değiştirebilmelidir. [C]
- Yer Kontrol istasyonu, sesli komutları veren kişiyi ayırt edebilmelidir. [C]
- Yer Kontrol istasyonu, tek sesli komut ile birden çok komut eşleşmesini destekleyebilmelidir. [S]
- Yer Kontrol istasyonu, tek sesli komut ile birden çok komut eşleşmesini sırasıyla gerçekleştirebilmelidir. [S]
- Yer Kontrol istasyonu, işletim sistemindeki mikrofonları listeleyebilmeli ve operatörün mikrofon seçebilmesini sağlamalıdır. [S]
- Yer Kontrol istasyonu, yakalanan ses verilerine açılıp kapatılabilen ve seviyesi (Düşük / Orta / Yüksek) seçilebilen gürültü filtreleme uygulayabilmelidir. [S]
- Yer Kontrol istasyonu, sesli komut oturumu açık unutulduğunda belirlenen maksimum süre sonunda kaydı otomatik durdurmalı ve operatöre uyarı vermelidir. [S]
- Yer Kontrol istasyonu, donanım mikrofonunun örnekleme oranı ve kanal sayısından bağımsız olarak ses verilerini yakalama anında otomatik olarak 16 kHz Mono PCM formatına dönüştürebilmelidir. [M]
- Yer Kontrol istasyonu, canlı ses akışı devam ederken sesli komut kaydı başlatıldığında akışı öncelikli kayıt lehine otomatik sonlandırmalı ve operatöre bildirim vermelidir. [S]
- Yer Kontrol istasyonu ses yakalama modülü, fiziksel ses kartı bulunmayan test ortamlarında sentetik ses akışları ile doğrulanabilmelidir. [S]
- Yer Kontrol istasyonu, Push-to-Talk (PTT) sesli komut butonunu yalnızca geçerli bir mikrofon aygıtı mevcut olduğunda arayüzde göstermelidir. [M]
- Yer Kontrol istasyonu, sesli komut kaydını klavye üzerinden basılı tutularak (press-and-hold) tetiklenen ve Ayarlar üzerinden konfigüre edilebilen bir kısayol tuşu (varsayılan: 'P') ile başlatıp durdurabilmelidir. [M]
- Yer Kontrol istasyonu, konuşma tanıma (STT) modellerini soyut bir arayüz (`SpeechToTextInterface`) ve model odaklı fabrika (`SttEngineFactory`) üzerinden yönetmeli; operatörden çalışma zamanı motor tipini (Whisper, ONNX vb.) soyutlayarak seçilen modele uygun motoru otomatik başlatmalıdır. [M]
- Yer Kontrol istasyonu, STT modelini Push-to-Talk kaydı başladığında arka planda belleğe ön-yüklemeli (pre-warm) ve yapılandırılabilir bir boşta kalma süresi (idle timeout) sonunda bellekten otomatik boşaltabilmelidir. [S]
- Yer Kontrol istasyonu, STT model dosyalarını hem Linux hem Windows üzerinde, kurulu (Release) ve doğrudan derleme dizininden çalıştırılan (Debug/IDE) modlarda çok kademeli yol çözümleyici (`SttModelResolver`) ile otomatik bulmalıdır. [M]


<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

### Sürü
- Sürü Dronelar birbiriyle çarpışmayı önlemelidir. [S]
- Sürü Dronelar engeller ile çarpışmayı önlemelidir. [S]
- Sürü Dronelar desteklenen formasyon tiplerini uygulayarak hareket edebilmelidir. [S]
- Sürü Dronelar herhangi bir formasyon tipi olmadan yakınlık koruyarak hareket edebilmelidir. [S]
- Sürü Dronelar joystick ile hareket ettirilebilmelidir. [S]
- Sürü Dronelar waypointler üzerinden bir yol planı belirleyebilir ve onu takip edebilmelidir. [S]
- Sürü bir moda sahip olmalıdır ve üyelerin hepsi bu moda senkronlanmalıdır. [S]
- Sürü Dronelar alt gruplara ayrılabilmelidir. [C]
- Sürü Dronelar alan tarama yapabilmelidir. [C]
- Yer Kontrol istasyonu, sürüleri harita üzerinde görüntüleyebilmelidir. [S]
- Yer Kontrol istasyonu, sürü modunu değiştirebilmelidir. [S]
- Yer Kontrol istasyonu, sürü formasyonunu değiştirebilmelidir. [S]
- Yer Kontrol istasyonu, sürünün durumunu ve verilerini inceleyebilmelidir. [S]
- Sürü üyesi fail-safe durumuna geçince güvenli şekilde sürüden ayrılabilmelidir. [C]
- Sürü yer kontrol istasyonu ile bağlantı kopması durumunda ayarlanan fail-safe'i çalıştırabilmelidir. [C]

### Simülasyon
- Tüm sistem, simülasyon ortamında SITL ile çalışabilmelidir. [M]
- Farklı şehir içi/şehir dışı simülasyon ortamları desteklenmelidir. [C]
- Simülasyon üzerinden yapay arızalar oluşturulabilmelidir. [C]
- Dinamik veya statik nesneli ortamlar desteklenmelidir. [S]

### Hedef Takip
- Yer Kontrol istasyonu, takip edilecek hedef sınıfını seçebilmelidir. [C]
- Drone, kamera görüntüsünde seçilen sınıftaki nesneleri tespit edebilmelidir. [C]
- Drone, tespit edilen hedefi kareler arasında izleyebilmelidir. [C]
- Yer Kontrol istasyonu, takibi başlatma komutunu operatör onayına sunmalıdır. [C]
- Drone, hedefi görüntü merkezinde tutarak belirlenen mesafe ve irtifada takip edebilmelidir. [C]
- Drone, hedefi kaybettiğinde arama davranışına geçebilmelidir. [C]
- Operatör, takibi istediği an durdurabilmelidir. [C]
- Yer Kontrol istasyonu, kamera görüntüsünü tespit kutusu, sınıf adı ve skoruyla gösterebilmelidir. [C]
- Yer Kontrol istasyonu, takip durumunu operatöre gösterebilmelidir. [C]

### Desteklenen Komutlar
- Arm/Disarm - Aracı aktifleştirme/deaktifleştirme [M]
- Takeoff - Araca kalkış yaptırma [M]
- Land - Araca iniş yaptırma [M]
- RTL - Aracı eve döndürme [M]
- Hold - Aracı hold moduna alma [M]
- Orbit - Araca orbit yaptırma [S]
- Emergency Stop - Motorları durdurur [S]
- Change Altitude - İrtifayı değiştirme [M]
- Move Position - Anlık konuma göre ileri sağa belirli mesafede gitme [M]
- Move Speed - Belirli bir yönde verilen hızda ilerleme [M]
- Heading - Heading yönünü değiştirme [M]
- Selected Waypoint - Eklenmiş bir waypoint'e gitme [S]
- Set Formation - Sürü formasyon ayarlama [S]
- Set Swarm Mode -  Sürü modunu ayarlama [S]
- Split Swarm - Sürü alt gruba ayırma [C]
- Merge Swarm - Sürüleri birleştirme [C]
- Geofence - Geofence alanı belirleme [C]
- ScanArea - Belirli bir alanı tarama [C]
- Add waypoint - İstenen noktaya waypoint ekleme [C]
- Add Restricted Area - Haritaya Yasaklı alan ekleme [C]
- Start Tracking - Hedef takibini başlatma [C]
- Stop Tracking - Hedef takibini durdurma [C]
- Set Target Class - Takip edilecek sınıfı seçme [C]
- Set Follow Distance - Takip mesafesini ayarlama [C]
- Set Follow Altitude - Takip irtifasını ayarlama [C]

### Desteklenen Formasyonlar
- Kama
- Yatay Düz Çizgi
- Dikey Düz Çizgi
- Kare
- Yuvarlak
- Yay

## Gereksinimler

**TBD** -> Daha sonra belirlenecek

### Sesli Komut
**REQ-CORE-001** <br>
**Tanım:** Yer Kontrol İstasyonu, arayüz üzerinde yer alan bir buton üzerinden operatörün sesli komut verebilmesini sağlamalıdır.

**REQ-CORE-002** <br>
**Tanım:** Operatör, sesli komut tuşuna bastığında ses kaydı başlamalı, tuşu basmayı bıraktığında ses kaydı durmalıdır.

**REQ-CORE-003** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün verdiği sesli komutu 16 kHz, 16-bit Mono PCM formatta geçici olarak kayıt edebilmelidir.

**REQ-CORE-004** <br>
**Tanım:** Yer Kontrol İstasyonu Ses Komut Yöneticisi (`VoiceCommandManager`), 500 milisaniyeden kısa olan sesli komut kayıtlarını konuşma tanıma motoruna göndermeden önce ayıklamalı ve operatöre "Voice Command is too short to recognize" uyarısı vermelidir.


**REQ-CORE-005** <br>
**Tanım:** Yer Kontrol İstasyonu, ses kayıtlarına ve yakalanan ses verilerine modüler bir arayüz (Interface) üzerinden gerçek zamanlı gürültü filtreleme uygulayabilmelidir. Varsayılan filtreleme; alçak frekanslı mekanik ve rüzgar uğultularını bastıran yüksek geçiren filtre (High-Pass Biquad Filter) ile konuşma harici arka plan gürültülerini sönümleyen adaptif gürültü kapısı (Noise Gate) içermelidir ve yeni filtreleme algoritmalarının tak-çıkar entegrasyonunu desteklemelidir. Filtreleme operatör tarafından açılıp kapatılabilmeli ve seçilen bastırma seviyesine (Düşük, Orta, Yüksek) göre uygulanmalıdır.

**REQ-CORE-006** <br>
**Tanım:** Yer Kontrol İstasyonu, 500 milisaniyeden uzun olan ses kayıtlarını arka plan iş parçacığında (`QThread`) çalışan soyut konuşma tanıma arayüzü (`SpeechToTextInterface`) üzerinden tek seferde (batch) metine dönüştürebilmelidir.

**REQ-CORE-007** <br>
**Tanım:** Yer Kontrol İstasyonu, başarısız sonuçlanan sesten metine dönüşümlerinde operatöre "Voice Command is Failed" uyarısı vermelidir.

**REQ-CORE-008** <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komuttan elde edilen metin ve aracın anlık durum bilgisi (`VehicleStateSnapshot`) üzerinden soyut ayrıştırıcı arayüzü (`IntentParserInterface`) aracılığıyla komut veya sıralı komut dizisi (`Command Sequence` / `QList<MissionIntent>`) eşleşmesi yapmalıdır. Doğrudan atomik komutlar tekil olarak eşlenirken, yüksek seviyeli görev niyetleri aracın mevcut durumuna göre hazırlık adımlarını (ör. `ARM` -> `TAKEOFF`) içerecek şekilde sıralı komut dizisine genişletilebilmelidir.

**REQ-CORE-009** <br>
**Tanım:** Yer Kontrol İstasyonu, başarısız metin-komut eşleşmesinde operatöre "Voice Command is Failed" uyarısını vermelidir.

**REQ-CORE-010** <br>
**Tanım:** Yer Kontrol İstasyonu, başarılı metin-komut eşleşmesinde operatöre eşleşen komut veya komut dizisini gösterecek bir pop-up menüsü çıkarmalıdır.

**REQ-CORE-011** <br>
**Tanım:** Operatör, başarılı metin-komut eşleşmesinde kendisine gösterilen pop-up menüsü üzerinden eşleşmeye onay veya red verebilmelidir.

**REQ-CORE-012** <br>
**Tanım:** Komutlar, uygulanması için belirli ön koşullara sahip olabilmelidir.

**REQ-CORE-013** <br>
**Tanım:** Komutlar, başarılı veya başarısız sonuçlanabilmelidir.

**REQ-CORE-014** <br>
**Tanım:** Komutlar, başarı durumlarını kontrol etmek için son koşullara sahip olabilmelidir.

**REQ-CORE-015** <br>
**Tanım:** Yer Kontrol İstasyonu, son koşula sahip olmayan komutların kontrol edilen araca iletilmesini başarılı olarak kabul etmelidir.

**REQ-CORE-016** <br>
**Tanım:** Yer Kontrol İstasyonu, son koşula sahip olan komutların otopilot tarafından kabul edilip hedef durum/uçuş moduna geçişini doğrulayan son koşul kontrolü 3000 milisaniyeyi aşarsa komutu başarısız kabul etmelidir.

**REQ-CORE-017** <br>
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan her bir komutun ön koşullarını, ilgili komut çalıştırılmadan hemen önce (önceki komutun son koşulu tamamlandıktan sonra adım-adım / just-in-time olarak) kontrol etmelidir.

**REQ-CORE-018** <br>
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşullarının karşılanmaması durumunda operatöre "Pre-condition of the command is not satisfied" uyarısı vermelidir.

**REQ-CORE-019** <br>
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşulları karşılaması durumunda komutları sırayla uygulamalıdır.

**REQ-CORE-020** <br>
**Tanım:** Yer Kontrol İstasyonu, komut dizisi uygulanırken bir komut başarısız sonuçlanırsa geri kalan komutların uygulanmasını iptal etmelidir.

**REQ-CORE-021** <br>
**Tanım:** Yer Kontrol İstasyonu, komut dizisi uygulanırken bir komut başarısız sonuçlanırsa operatöre "{X} command is failed while executing" uyarısı vermelidir.

**REQ-CORE-022** <br>
**Tanım:** Yer Kontrol İstasyonu, komut veya komut dizisi başarılı olursa operatöre "Voice command applied" uyarısı vermelidir.

**REQ-CORE-071** <br>
**Tanım:** Yer Kontrol İstasyonu, Ayarlar arayüzü üzerinden işletim sisteminde algılanan mikrofonları listelemeli ve operatörün sesli komutlar için kullanılacak mikrofonu seçebilmesini sağlamalıdır.

**REQ-CORE-072** <br>
**Tanım:** Yer Kontrol İstasyonu, Ayarlar arayüzü üzerinden gürültü bastırma filtresinin açılıp kapatılabilmesini (On/Off toggle) ve filtre açıkken bastırma seviyesinin (Düşük, Orta, Yüksek) seçilebilmesini sağlamalıdır.

**REQ-CORE-073** <br>
**Tanım:** Yer Kontrol İstasyonu, canlı ses akışını (streaming) anlık olarak harici dinleyicilere/modüllere yayınlayabilmeli ve gerektiğinde durdurabilmelidir.

**REQ-CORE-074** <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komut oturum kaydı (PTT) açık kaldığında belirlenen maksimum süre (varsayılan 15 saniye) dolduğunda kaydı otomatik olarak durdurmalı, operatöre zaman aşımı uyarısı vermeli ve bu sürenin Ayarlar arayüzü üzerinden (5, 10, 15, 20, 30 saniye) yapılandırılmasına izin vermelidir.

**REQ-CORE-075** <br>
**Tanım:** Yer Kontrol İstasyonu, ses yakalama motoru seviyesinde bellek taşmasını önlemek amacıyla 60 saniyelik bir bellek güvenliği tavanı uygulamalı ve bu süre aşıldığında donanımsal ses kaydını otomatik olarak durdurmalıdır.

**REQ-CORE-076** <br>
**Tanım:** Yer Kontrol İstasyonu, donanım mikrofonunun tercih edilen formatı veya örnekleme oranı farklı olsa dahi (ör. 44.1 kHz, 48 kHz, stereo), yakalanan tüm ses verilerini yakalama katmanında otomatik olarak 16 kHz, 16-bit Mono PCM formatına dönüştürmeli, gürültü filtreleme ve tüm tüketici modüllere standart kanonik formatta aktarmalıdır.

**REQ-CORE-077** <br>
**Tanım:** Yer Kontrol İstasyonu, canlı ses akışı (streaming / mikrofon testi) devam ederken sesli komut kaydı (Push-to-Talk) başlatıldığında, ses akışını öncelikli ses kaydı lehine otomatik olarak durdurmalı, operatöre akışın kesildiğine dair bilgilendirici uyarı bildirimi yayınlamalı ve sesli komut kaydını başlatmalıdır.

**REQ-CORE-078** <br>
**Tanım:** Yer Kontrol İstasyonu ses yakalama modülü, fiziksel ses kartı bulunmayan ortamlarda (ör. başsız CI test sunucuları) sentetik PCM veya WAV ses akışlarını girdi olarak kabul edebilen bir test arayüzü sağlamalıdır.

**REQ-CORE-079** <br>
**Tanım:** Yer Kontrol İstasyonu, Push-to-Talk (PTT) sesli komut butonunu yalnızca sistemde geçerli ve aktif bir mikrofon aygıtı (`AudioDeviceManager`) algılandığında arayüzde görünür kılmalıdır. Yer Kontrol İstasyonuna bağlı aktif bir İHA (drone) bulunmadığında (`activeVehicleAvailable == false`), PTT butonu ve sesli komut tetikleyicileri pasif (devre dışı/etkisiz) durumda tutulmalı ve ses kaydı başlatılmamalıdır.

**REQ-CORE-080** <br>
**Tanım:** Yer Kontrol İstasyonu, Push-to-Talk (PTT) ses kaydının fiziksel bir klavye tuşuna (varsayılan: 'P' tuşu) basılı tutularak (press-and-hold) başlatılmasını ve tuş bırakıldığında durdurulmasını desteklemelidir. Fiziksel tuş tetikleyicisi de UI butonuyla aynı şekilde bağlı aktif bir İHA bulunmadığında pasif kalmalı ve ses kaydını tetiklememelidir. Bu kısayol tuşu Ayarlar arayüzü üzerinden operatör tarafından değiştirilebilmelidir.

**REQ-CORE-081** <br>
**Tanım:** Yer Kontrol İstasyonu, konuşma tanıma (STT) motorlarını soyut bir arayüz (`SpeechToTextInterface`) ve model odaklı fabrika (`SttEngineFactory`) üzerinden yönetmelidir. Operatör Ayarlar arayüzünden yalnızca konuşma dilini (`en` / `tr`) ve konuşma modelini seçmeli; seçilen modelin gerektirdiği çıkarım motoru (`WhisperEngine`, `OnnxEngine` vb.) kullanıcıdan soyutlanarak otomatik eşlenmelidir.

**REQ-CORE-082** <br>
**Tanım:** Yer Kontrol İstasyonu, STT model dosyalarını hem Linux hem Windows işletim sistemlerinde ve hem kurulu (Release) hem de derleme dizininden doğrudan çalıştırılan (Debug/IDE) ortamlarda çok kademeli yol çözümleyici (`SttModelResolver`: özel kullanıcı yolu -> `QGC_STT_MODEL_DIR` ortam değişkeni -> çalıştırılabilir dosya yanı -> kaynak/build ağacı `models/stt/` -> işletim sistemi uygulama veri dizini) ile otomatik olarak bulmalıdır.

**REQ-CORE-083** <br>
**Tanım:** Yer Kontrol İstasyonu, STT modelini Push-to-Talk tuşuna basıldığı anda (`startRecording`) arka plan iş parçacığında otomatik olarak belleğe ön-yüklemeli (pre-warm), ardışık komutlarda gecikmesiz yanıt için bellekte hazır tutmalı ve yapılandırılabilir bir boşta kalma süresi (idle unload timeout) sonunda bellekten otomatik olarak boşaltabilmelidir.

**REQ-CORE-084** <br>
**Tanım:** Yer Kontrol İstasyonu, STT çıkarımını varsayılan olarak çoklu iş parçacığı sınırlandırılmış CPU SIMD optimizasyonlarıyla çalıştırmalı ve Ayarlar üzerinden isteğe bağlı GPU hızlandırma (`useGpu`, başarısızlık durumunda otomatik CPU geri dönüşlü) seçeneği sunmalıdır.



<p align="center">
<img width="400" alt="Voice_State_Diagram" src="https://github.com/user-attachments/assets/a7b8d6d2-d212-4e85-8735-f432c7b4d16e" />
</p>


### Sürü
**REQ-CORE-023** <br>
**Tanım:** Sürü, kendi içinde kendi sürü liderine karar vermelidir.

**REQ-CORE-024** <br>
**Tanım:** Sürü üyeleri, aynı anda yalnızca bir sürü liderini geçerli kabul etmelidir.

**REQ-CORE-025** <br>
**Tanım:** Sürü lideri seçimi, aday üyelerin liderliğe uygunluğunu belirleyen *TBD* ölçütlerine göre gerçekleştirilmelidir.

**REQ-CORE-026** <br>
**Tanım:** Sürü liderinin sürüden ayrılması, fail-safe durumuna geçmesi veya liderle haberleşmenin *TBD* süre boyunca kesilmesi durumunda sürü, lider seçimini yeniden başlatmalıdır.

**REQ-CORE-027** <br>
**Tanım:** Sürü, lider seçimini başlatıldığı andan itibaren en fazla *TBD* süre içerisinde tamamlamalıdır.

**REQ-CORE-028** <br>
**Tanım:** Seçilen sürü liderinin kimliği, tüm sürü üyelerine iletilmeli ve üyelerin lider bilgisi en fazla *TBD* süre içerisinde senkronlanmalıdır.

**REQ-CORE-029** <br>
**Tanım:** Sürü liderinin seçilememesi durumunda sürü üyeleri, önceden yapılandırılmış *TBD* güvenli durum davranışını uygulamalıdır.

**REQ-CORE-030** <br>
**Tanım:** Sürü üyeleri, birbirleriyle çarpışmayı önlemek amacıyla aralarında en az *TBD* güvenli ayırma mesafesini korumalıdır.

**REQ-CORE-031** <br>
**Tanım:** Sürü üyeleri, algılanan veya harita üzerinde tanımlanmış engellerle çarpışmayı önlemek amacıyla engellerden en az *TBD* güvenli uzaklığı korumalıdır.

**REQ-CORE-032** <br>
**Tanım:** Sürü; kama, yatay düz çizgi, dikey düz çizgi, kare, yuvarlak ve yay formasyonlarında hareket edebilmelidir.

**REQ-CORE-033** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen sürünün formasyonunu desteklenen formasyon tiplerinden biriyle değiştirebilmesini sağlamalıdır.

**REQ-CORE-034** <br>
**Tanım:** Sürü üyeleri, formasyon oluşturma ve formasyon değiştirme sırasında üyeler arası ve engellere karşı tanımlanmış güvenli mesafeleri korumalıdır.

**REQ-CORE-035** <br>
**Tanım:** Sürü, belirli bir formasyon uygulamadan, üyeler arası mesafeyi *TBD* alt ve üst sınırları içerisinde tutarak birlikte hareket edebilmelidir.

**REQ-CORE-036** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün joystick üzerinden seçilen sürünün hareketini kontrol edebilmesini sağlamalıdır.

**REQ-CORE-037** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün harita üzerinde waypoint ekleyerek seçilen sürü için sıralı bir yol planı oluşturabilmesini sağlamalıdır.

**REQ-CORE-038** <br>
**Tanım:** Sürü, kendisine iletilen yol planındaki waypointleri tanımlanan sırayla takip edebilmelidir.

**REQ-CORE-039** <br>
**Tanım:** Her sürü, o sürünün çalışma davranışını belirleyen tek bir aktif sürü moduna sahip olmalıdır.

**REQ-CORE-040** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen sürünün aktif modunu desteklenen *TBD* sürü modlarından biriyle değiştirebilmesini sağlamalıdır.

**REQ-CORE-041** <br>
**Tanım:** Sürü modu değiştirildiğinde, fail-safe durumunda olmayan tüm sürü üyeleri yeni moda en fazla *TBD* süre içerisinde senkronlanmalıdır.

**REQ-CORE-042** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen sürünün üyelerini belirleyerek sürüyü iki veya daha fazla alt sürüye ayırabilmesini sağlamalıdır.

**REQ-CORE-043** <br>
**Tanım:** Ayrılma sonucunda oluşan her alt sürü, kendi liderini seçmeli ve bağımsız olarak yönetilebilmelidir.

**REQ-CORE-044** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen iki veya daha fazla sürüyü tek bir sürü altında birleştirebilmesini sağlamalıdır.

**REQ-CORE-045** <br>
**Tanım:** Birleştirme sonucunda oluşan sürü, lider seçimi kurallarına uygun olarak tek bir sürü lideri belirlemelidir.

**REQ-CORE-046** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün harita üzerinde bir tarama alanı tanımlayabilmesini ve bu alanı seçilen sürüye görev olarak atayabilmesini sağlamalıdır.

**REQ-CORE-047** <br>
**Tanım:** Sürü, kendisine atanan tarama alanını, görev için uygun üyeleri arasında *TBD* iş bölümü ölçütlerine göre paylaştırabilmelidir.

**REQ-CORE-048** <br>
**Tanım:** Sürü üyeleri, kendilerine atanan tarama bölgelerini *TBD* kapsama ve tamamlanma ölçütlerine uygun şekilde tarayabilmelidir.

**REQ-CORE-049** <br>
**Tanım:** Yer Kontrol İstasyonu, sürüleri ve bu sürülere ait üyelerin konumlarını harita üzerinde, sürü aidiyetleri ayırt edilebilir şekilde görüntülemelidir.

**REQ-CORE-050** <br>
**Tanım:** Yer Kontrol İstasyonu, seçilen sürünün liderini, üyelerini, aktif modunu, formasyonunu ve görev durumunu operatöre gösterebilmelidir.

**REQ-CORE-051** <br>
**Tanım:** Yer Kontrol İstasyonu, seçilen sürü üyelerinin konum, irtifa, hız, batarya ve haberleşme durumu verilerini en fazla *TBD* güncelleme aralığıyla görüntüleyebilmelidir.

**REQ-CORE-052** <br>
**Tanım:** Fail-safe durumuna geçen bir sürü üyesi, diğer üyelerle çarpışmayı önleyen ve kendi fail-safe davranışıyla uyumlu olan *TBD* ayrılma prosedürünü uygulamalıdır.

**REQ-CORE-053** <br>
**Tanım:** Bir üyenin sürüden ayrılması durumunda sürü, üyelik bilgisini en fazla *TBD* süre içerisinde güncellemeli ve formasyon ile görev dağılımını kalan üyelere göre yeniden düzenlemelidir.

**REQ-CORE-054** <br>
**Tanım:** Sürü, Yer Kontrol İstasyonu ile haberleşmenin *TBD* süre boyunca sağlanamaması durumunu bağlantı kaybı olarak algılamalıdır.

**REQ-CORE-055** <br>
**Tanım:** Yer Kontrol İstasyonu ile bağlantı kaybı algılandığında sürü üyeleri, bağlantı kaybı için önceden yapılandırılmış fail-safe davranışını uygulamalıdır.


### Hedef Takip
**REQ-CORE-056** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün takip edilecek hedef sınıfını desteklenen sınıflar arasından seçebilmesini sağlamalıdır.

**REQ-CORE-057** <br>
**Tanım:** Drone, kamera görüntüsünde seçilen sınıfa ait nesneleri TBD güven eşiğinin üzerinde tespit edebilmelidir.

**REQ-CORE-058** <br>
**Tanım:** Tespit işlemi en az TBD kare/saniye hızında çalışmalıdır.

**REQ-CORE-059** <br>
**Tanım:** Operatör, Start Tracking komutuyla takibi başlatabilmelidir.

**REQ-CORE-060** <br>
**Tanım:** Yer Kontrol İstasyonu, Start Tracking komutunu uygulamadan önce operatör onayına sunmalıdır.

**REQ-CORE-061** <br>
**Tanım:** Takip sırasında drone, hedefi görüntü merkezinde tutacak şekilde yönelmeli ve hedefle TBD mesafeyi ve TBD irtifayı korumalıdır.

**REQ-CORE-062** <br>
**Tanım:** Takip sırasındaki hız ve dönüş komutları TBD üst sınırlarla sınırlandırılmalıdır.

**REQ-CORE-063** <br>
**Tanım:** Hedef TBD süre boyunca görülmezse drone arama davranışına geçmelidir.

**REQ-CORE-064** <br>
**Tanım:** Arama TBD süre içinde sonuçlanmazsa drone Hold moduna geçmeli ve operatöre TBD uyarısı vermelidir.

**REQ-CORE-065** <br>
**Tanım:** Operatör, Stop Tracking komutuyla takibi istediği an durdurabilmelidir.

**REQ-CORE-066** <br>
**Tanım:** Operatör modu Hold veya başka bir moda aldığında takip komutlarının gönderimi derhal durmalıdır.

**REQ-CORE-067** <br>
**Tanım:** Yer Kontrol İstasyonu, kamera görüntüsü üzerinde tespit kutusunu, sınıf adını ve skoru göstermeli, takip edilen hedefi ayırt edilebilir şekilde işaretlemelidir.

**REQ-CORE-068** <br>
**Tanım:** Yer Kontrol İstasyonu, takip durumunu (BEKLEMEDE, ARAMA, TAKİP, KAYIP) operatöre göstermelidir.

**REQ-CORE-069** <br>
**Tanım:** Hedef takip, SITL ortamında hareketli bir hedefle test edilebilmeli, hedefin hızı ve yol tipi yapılandırılabilmelidir.

**REQ-CORE-070** <br>
**Tanım:** Takip modülünün komut akışı TBD süreden uzun kesilirse sistem, PX4'ün Offboard kaybı fail-safe davranışını uygulamalıdır.

