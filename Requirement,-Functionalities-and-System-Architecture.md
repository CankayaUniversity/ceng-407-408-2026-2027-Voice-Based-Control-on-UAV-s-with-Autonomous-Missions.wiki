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
- Yer Kontrol istasyonu, yakalanan ses verilerine açılıp kapatılabilen, algoritması (DSP veya RNNoise) ve seviyesi seçilebilen gürültü filtreleme uygulayabilmelidir. [S]
- Yer Kontrol istasyonu, sesli komut oturumu açık unutulduğunda belirlenen maksimum süre sonunda kaydı otomatik durdurmalı ve operatöre uyarı vermelidir. [S]
- Yer Kontrol istasyonu, mikrofonun donanım formatından bağımsız olarak ses verilerini otomatik olarak 16 kHz Mono PCM formatına dönüştürebilmelidir. [M]
- Yer Kontrol istasyonu, mikrofon testi devam ederken sesli komut kaydı başlatıldığında testi otomatik sonlandırmalı ve operatöre bildirim vermelidir. [S]
- Yer Kontrol istasyonu, fiziksel mikrofon bulunmayan ortamlarda yapay ses verileri ile test edilebilmelidir. [S]
- Yer Kontrol istasyonu, sesli komut butonunu yalnızca geçerli bir mikrofon algılandığında arayüzde göstermeli ve bağlı araç ya da konuşma modeli olmadığında pasif tutmalıdır. [M]
- Yer Kontrol istasyonu, sesli komut kaydını klavye üzerinden basılı tutularak kullanılan ve değiştirilebilen bir kısayol tuşu ile başlatıp durdurabilmelidir. [M]
- Yer Kontrol istasyonu, model dizinindeki konuşma tanıma modellerini otomatik algılamalı ve seçilen modele uygun motoru otomatik çalıştırmalıdır. [M]
- Yer Kontrol istasyonu, konuşma tanıma modelini kayıt başladığında belleğe hazırlamalı ve boşta kaldığında bellekten otomatik kaldırabilmelidir. [S]
- Yer Kontrol istasyonu, Sesli Komut Ayarları > Speech Recognition (STT) > Test Speech Recognition üzerinden sesten metne dönüşümü ve eşleşen komut/komut dizisini, araca komut göndermeden operatöre gösterebilmelidir. [S]
- Yer Kontrol istasyonu, Türkçe ve İngilizce doğal dil komutlarından regex kurallarına dayanmadan eylem tipi ve parametre çıkarımı (hız, mesafe, irtifa, yön, hedef vb.) yapabilmelidir. [M]
- Yer Kontrol istasyonu, yüksek seviye ve bileşke görevleri aracın anlık durumuna göre deterministik sembolik genişletme katmanı üzerinden sıralı komut dizisine dönüştürebilmelidir. [S]
- Yer Kontrol istasyonu, yerel NLU modellerini arayüzü bloklamadan arka plan iş parçacığında çalıştırmalı ve farklı yerel NLU motorlarını ortak bir arayüz üzerinden değiştirebilmelidir. [M]
- Yer Kontrol istasyonu, Sesli Komut Ayarları üzerinden yerel doğal dil anlama (NLU) modellerini ve yerleşik kural tabanlı eşleyiciyi listeleyebilmeli, operatörün model seçebilmesini sağlamalı ve seçilen modele uygun ayrıştırma motorunu çalışma zamanında otomatik değiştirebilmelidir. [M]
- Yer Kontrol istasyonu, komut alanı dışındaki (OOD) veya belirsiz transkriptleri güven eşiği ile reddedebilmelidir. [M]
- Sistem, STT aşamasını pasif bırakarak Türkçe ve İngilizce standart bir kıyaslama veri seti üzerinden yerel NLU motorlarının doğruluk, gecikme ve bellek metriklerini ölçebilmelidir. [S]
- Yer Kontrol istasyonu, onay penceresinde listelenen komut dizisindeki adımların operatör tarafından tek tek devre dışı bırakılabilmesini veya tekrar etkinleştirilebilmesini sağlamalıdır. [S]
- Yer Kontrol istasyonu, onaylanan sesli komut dizisinin adım bazlı yürütme durumunu (beklemede, yürütülüyor, tamamlandı, başarısız ve başarısızlık sebebi) sol alt köşede açılıp kapanabilen bir görev takip penceresinde gerçek zamanlı gösterebilmeli ve aktif komut yokken listenin temizlenebilmesini sağlamalıdır. [S]
- Yer Kontrol istasyonu, sesli komut sonuç ve uyarılarını kullanıcı etkileşimini engellemeyen ve belirlenen süre sonunda kendiliğinden kapanan bir bildirim (toast) bileşeni ile gösterebilmelidir. [S]
- Sistem, NLU aşamasını devre dışı bırakarak Türkçe ve İngilizce standart bir ses kıyaslama veri seti üzerinden yerel konuşma tanıma motorlarının doğruluk, halüsinasyon, gecikme ve bellek metriklerini ölçebilmelidir. [S]
- Yer Kontrol istasyonu, konuşma tanıma öncesinde ses kaydındaki sessizlikleri yerel ses etkinliği algılama (VAD) ile kırpabilmeli, ses seviyesini normalize edebilmeli ve konuşma içermeyen kayıtları reddederek halüsinasyon üretimini önleyebilmelidir. [M]


<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

### Sürü
- Sürü Dronelar, herhangi bir sürü lideri veya merkezi koordinatör olmaksızın tamamen dağıtık eşler arası (P2P) gossip mimarisinde çalışmalıdır. [M]
- Sürü Dronelar birbiriyle çarpışmayı önlemelidir. [S]
- Sürü Dronelar engeller ile çarpışmayı önlemelidir. [S]
- Sürü Dronelar desteklenen formasyon tiplerini uygulayarak hareket edebilmelidir. [S]
- Sürü Dronelar herhangi bir formasyon tipi olmadan yakınlık koruyarak hareket edebilmelidir. [S]
- Sürü Dronelar joystick ile hareket ettirilebilmelidir. [S]
- Sürü Dronelar waypointler üzerinden bir yol planı belirleyebilir ve onu takip edebilmelidir. [S]
- Sürü bir moda sahip olmalıdır ve üyelerin hepsi bu moda senkronlanmalıdır. [S]
- Sürü Dronelar alt gruplara ayrılabilmelidir. [C]
- Sürü Dronelar alan tarama yapabilmelidir. [C]
- Sürü Dronelar, otopilotun iç döngüsüne MAVLink Offboard üzerinden hız ve ivme feed-forward sağlayan Dağıtık Model Öngörülü Kontrolcü (DMPC) ile yönlendirilmelidir. [M]
- Sürü Dronelar, hesaplama yükünü azaltmak amacıyla öngörülen MPC yörünge adımlarını gossip tabanlı olarak paylaşmalı ve çarpışma önlemede harici kısıt olarak kullanmalıdır. [S]
- Sürü Dronelar, multikopter eylemsizlik gecikmesini içeren birinci dereceden gecikme modeli ile modellenmelidir. [M]
- Sürü kontrolcüsü, aktif sürü moduna göre maliyet fonksiyonunu parametrik olarak uyarlamalıdır. [S]
- Sürü Dronelar, ilk aşamada tek bir sürü olarak aynı moda senkronize çalışmalı, ilerleyen aşamalarda alt sürülere ayrılarak bağımsız görev icra edebilmelidir. [S]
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

### Desteklenen Sürü Modları
- Hold (Konum Koruma) [M]
- Takeoff (Kalkış) [M]
- Formation (Geometrik Formasyon) [S]
- Cohesion (Geometrik Kısıt Olmadan Yakınlık Koruma) [S]
- Land (İniş) [M]
- Joystick Control (Operatör Hız Vektörü ile Sürü Kontrolü) [M]
- Mission - Path Planning (Yol Planı Takibi - Faz 2) [C]
- Mission - Area Scan (Alan Tarama - Faz 2) [C]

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
**Tanım:** Yer Kontrol İstasyonu, 500 milisaniyeden kısa olan sesli komut kayıtlarını sesten metine dönüştürme işlemine sokmamalı ve operatöre "Voice Command is too short to recognize" uyarısı vermelidir.

**REQ-CORE-005** <br>
**Tanım:** Yer Kontrol İstasyonu, kaydedilen ses verilerine arka plan gürültüsünü azaltmak için gerçek zamanlı gürültü filtreleme uygulayabilmelidir.

**REQ-CORE-006** <br>
**Tanım:** Yer Kontrol İstasyonu, 500 milisaniyeden uzun olan ses kayıtlarını sesten metine dönüştürebilmelidir.

**REQ-CORE-007** <br>
**Tanım:** Yer Kontrol İstasyonu, başarısız sonuçlanan sesten metine dönüşümlerinde operatöre "Voice Command is Failed" uyarısı vermelidir.

**REQ-CORE-008** <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komuttan elde edilen metin üzerinden aracın anlık durumunu dikkate alarak tekil komut veya sıralı komut dizisi eşleşmesi yapabilmelidir.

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
**Tanım:** Yer Kontrol İstasyonu, son koşula sahip olan komutların son koşul kontrolü 3000 milisaniyeyi aşarsa komutu başarısız kabul etmelidir.

**REQ-CORE-017** <br>
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan her bir komutun ön koşullarını, ilgili komut çalıştırılmadan hemen önce kontrol etmelidir.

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
**Tanım:** Yer Kontrol İstasyonu, işletim sisteminde algılanan mikrofonları listelemeli ve operatörün sesli komutlar için kullanılacak mikrofonu seçebilmesini sağlamalıdır.

**REQ-CORE-072** <br>
**Tanım:** Yer Kontrol İstasyonu, Sesli Komut Ayarları üzerinden gürültü filtrelemenin açılıp kapatılabilmesini, filtre açıkken gürültü bastırma algoritmasının (DSP veya RNNoise, varsayılan: DSP) ve filtreleme seviyesinin (Düşük, Orta, Yüksek) seçilebilmesini sağlamalı ve bu tercihleri kalıcı olarak saklamalıdır.

**REQ-CORE-073** <br>
**Tanım:** Yer Kontrol İstasyonu, canlı ses akışını anlık olarak dinleyicilere aktarabilmeli ve gerektiğinde durdurabilmelidir.

**REQ-CORE-074** <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komut kaydı belirlenen maksimum süreyi (varsayılan 15 saniye) aştığında kaydı otomatik olarak durdurmalı, operatöre zaman aşımı uyarısı vermeli ve bu sürenin (5, 10, 15, 20, 30 saniye) yapılandırılmasına izin vermelidir.

**REQ-CORE-075** <br>
**Tanım:** Yer Kontrol İstasyonu, bellek taşmasını önlemek amacıyla ses kaydı 60 saniyeye ulaştığında kaydı otomatik olarak sonlandırmalıdır.

**REQ-CORE-076** <br>
**Tanım:** Yer Kontrol İstasyonu, mikrofonun donanım formatından bağımsız olarak yakalanan tüm ses verilerini otomatik olarak 16 kHz, 16-bit Mono PCM formatına dönüştürmelidir.

**REQ-CORE-077** <br>
**Tanım:** Yer Kontrol İstasyonu, mikrofon testi devam ederken sesli komut kaydı başlatıldığında testi otomatik olarak durdurmalı, operatöre uyarı vermeli ve sesli komut kaydını başlatmalıdır.

**REQ-CORE-078** <br>
**Tanım:** Yer Kontrol İstasyonu, fiziksel mikrofon bulunmayan ortamlarda yapay ses verilerini girdi olarak kabul edebilmelidir.

**REQ-CORE-079** <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komut butonunu yalnızca sistemde aktif bir mikrofon algılandığında arayüzde görünür kılmalı ve bağlı aktif bir araç bulunmadığında pasif tutmalıdır.

**REQ-CORE-080** <br>
**Tanım:** Yer Kontrol İstasyonu, klavye üzerindeki değiştirilebilir bir kısayol tuşuna (varsayılan: 'P') basılı tutularak ses kaydının başlatılmasını ve tuş bırakıldığında durdurulmasını desteklemelidir.

**REQ-CORE-081** <br>
**Tanım:** Operatör, konuşma tanıma dilini (İngilizce veya Türkçe) seçebilmelidir.

**REQ-CORE-082** <br>
**Tanım:** Yer Kontrol İstasyonu, model dizininde bulunan konuşma tanıma modellerini otomatik olarak tarayarak operatörün seçimine sunmalıdır.

**REQ-CORE-083** <br>
**Tanım:** Yer Kontrol İstasyonu, seçilen konuşma tanıma modeline uygun çalıştırma motorunu operatör müdahalesi gerektirmeden otomatik olarak belirlemelidir.

**REQ-CORE-084** <br>
**Tanım:** Yer Kontrol İstasyonu, kullanılabilir herhangi bir konuşma tanıma modeli bulunamadığında sesli komut butonunu pasif duruma getirmelidir.

**REQ-CORE-085** <br>
**Tanım:** Yer Kontrol İstasyonu, kullanılabilir herhangi bir konuşma tanıma modeli bulunamadığında sesli komut tetiklenirse operatöre "Model for voice recognition is not found" uyarısı vermelidir.

**REQ-CORE-086** <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komut tuşuna basıldığı anda konuşma tanıma modelini arka planda belleğe hazırlamalıdır.

**REQ-CORE-087** <br>
**Tanım:** Yer Kontrol İstasyonu, belirlenen boşta kalma süresi dolduğunda konuşma tanıma modelini bellekten otomatik olarak kaldırabilmelidir.

**REQ-CORE-088** <br>
**Tanım:** Operatör, konuşma tanıma modelinin bellekte tutulma süresini yapılandırabilmelidir.

**REQ-CORE-089** <br>
**Tanım:** Operatör, konuşma tanıma işlemi için donanım hızlandırma (GPU) kullanımını açıp kapatabilmelidir.

**REQ-CORE-090** <br>
**Tanım:** Yer Kontrol İstasyonu, donanım hızlandırma kullanılamadığında konuşma tanıma işlemini otomatik olarak işlemci (CPU) üzerinden sürdürmelidir.

**REQ-CORE-101** [S] <br>
**Tanım:** Yer Kontrol İstasyonu, Sesli Komut Ayarları > Speech Recognition (STT) > Test Speech Recognition bölümünde, seçilen konuşma tanıma modeliyle elde edilen metni ve metnin seçili doğal dil anlama (NLU) ayrıştırıcısı tarafından çıkarılan tekil `Mission Intent` veya sıralı `Command Sequence` özetini operatöre göstermelidir. Bu tanılama testi bağlı araç gerektirmemeli; onay penceresi açmamalı veya araca komut göndermemelidir.

**Kabul Ölçütleri:**
- Test, etkin mikrofon ve kullanılabilir konuşma tanıma modeli olduğunda başlatılıp durdurulabilmeli; bağlı araç olmasa da çalışmalıdır.
- Başarılı tanımada metin ile eşleşen komut veya komut dizisi sırasıyla gösterilmeli; metin eşleşmediğinde "No matching command" gösterilmelidir.
- Çok kısa kayıt, başarısız veya boş transkripsiyon durumları test alanında hata olarak gösterilmeli; yeni test başladığında önceki sonuç temizlenmelidir.
- Test, operasyonel sesli komut akışındaki onay ve yürütme aşamalarına girmemeli, hiçbir araca komut göndermemelidir. Araç bağlı değilse gösterilen duruma bağlı özet, komutun uygulanabilirliğinin doğrulanması olarak kabul edilmemelidir.

**REQ-CORE-102** <br>
**Tanım:** Yer Kontrol İstasyonu, doğal dil anlama ve niyet ayrıştırma modellerini kullanıcı arayüzünü bloklamadan arka planda çalıştırmalı; modelin belleğe hazırlanması, belirli bir boşta kalma süresi sonunda bellekten kaldırılması ve donanım hızlandırma kullanılamadığında otomatik olarak işlemci (CPU) üzerinden çalışması özelliklerini desteklemelidir.

**REQ-CORE-103** <br>
**Tanım:** Yer Kontrol İstasyonu, model dizinindeki yerel doğal dil anlama modellerini otomatik olarak algılayıp seçilen modele uygun ayrıştırma motorunu operatör müdahalesi gerektirmeden çalıştırmalı ve farklı yerel ayrıştırma motorlarının sistem mimarisini değiştirmeden birbirinin yerine kullanılabilmesini sağlamalıdır.

**REQ-CORE-104** <br>
**Tanım:** Yer Kontrol İstasyonu, doğal dilde verilen Türkçe ve İngilizce komutlardan sabit kural/düzenli ifadelere (regex) dayanmadan eylem tipini ve sayısal veya anlamsal parametreleri (irtifa, mesafe, yön, hız, baş açısı, hedef araç, görev, formasyon ve alan bilgileri) çıkarabilmelidir.

**REQ-CORE-105** <br>
**Tanım:** Yer Kontrol İstasyonu, yüksek seviyeli ve bileşke görev niyetlerini aracın anlık uçuş durumunu dikkate alarak deterministik bir görev genişletme katmanı üzerinden sıralı komut dizisine dönüştürmeli; atomik komutları ise otomatik genişletmeden doğrudan ön koşul denetimine iletmelidir.

**REQ-CORE-106** <br>
**Tanım:** Yer Kontrol İstasyonu, İHA komut kapsamı dışındaki, belirsiz veya hatalı metin girdilerini güven eşiği ve yapısal şema doğrulaması ile reddederek istenmeyen komut üretimini önlemelidir.

**REQ-CORE-107** <br>
**Tanım:** Sistem, konuşma tanıma aşamasını devre dışı bırakarak Türkçe ve İngilizce tekil, parametreli, bileşke, konuşma tanıma gürültülü ve kapsam dışı örnekleri içeren standart bir kıyaslama veri seti üzerinden yerel doğal dil anlama motorlarının doğruluk, parametre çıkarım başarımı, komut dizisi eşleşme oranı, hatalı kabul oranı, gecikme ve bellek tüketimi metriklerini tekrarlanabilir biçimde ölçebilmelidir.

**REQ-CORE-108** [S] <br>
**Tanım:** Yer Kontrol İstasyonu, onay penceresinde listelenen komut dizisindeki her bir adımın başlangıçta seçili gelmesini, operatörün herhangi bir adıma tıklayarak o adımı yürütme listesinden çıkarabilmesini veya tekrar etkinleştirebilmesini sağlamalıdır. Devre dışı bırakılan adımlar dinamik olarak yeniden numaralandırılmalı, aktif adım sayısı güncellenmeli ve operatör onay verdiğinde yalnızca seçili kalan komutlar sırasıyla yürütme hattına iletilmelidir. Tüm adımlar devre dışı bırakıldığında onay butonu pasif tutulmalıdır.

**REQ-CORE-109** [S] <br>
**Tanım:** Yer Kontrol İstasyonu, operatör komut dizisini onayladıktan sonra FlyView sol alt köşesinde tıklanarak açılıp gizlenebilen bir sesli komut görev takip penceresi sunmalı ve komut onaylandığında bu pencereyi otomatik olarak açmalıdır. Liste boş olduğunda pencere içinde `"No active voice command tasks"` metni gösterilmeli; onaylanan adımların durumları ise gerçek zamanlı olarak şu görsel biçimlerle takip edilebilmelidir:
- **Yürütülüyor (`Executing`):** Mavi vurgu ve yanında dönen ilerleme göstergesi.
- **Tamamlandı (`Completed`):** Yeşil vurgu ve tamamlandı simgesi.
- **Beklemede (`Pending`):** Gri vurgu (henüz sırası gelmemiş veya önceki adım başarısız olduğu için çalıştırılmamış adımlar).
- **Başarısız (`Failed`):** Kırmızı vurgu, hata simgesi ve varsa başarısızlık sebebi (`failureReason`).

Pencerede ayrıca bir temizleme (`Clear`) butonu bulunmalı; bu buton yalnızca aktif çalışan bir sesli komut yokken (`!isExecuting` ve liste boş değilken) etkinleştirilmeli ve tıklandığında listedeki öğeleri temizlemelidir.

**REQ-CORE-110** [S] <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komut başarı ve uyarı mesajlarını (`REQ-CORE-004`, `REQ-CORE-007`, `REQ-CORE-009`, `REQ-CORE-018`, `REQ-CORE-021`, `REQ-CORE-022`, `REQ-CORE-085`) bloklayıcı modal pop-up pencereleri açmadan yalnızca arayüzün üst-orta bölümünde, harita ve uçuş kontrollerini engellemeden görsel durum simgesi, kalan süre ilerleme çubuğu ve manuel kapatma seçeneği sunan ve belirlenen süre sonunda (başarı için 3.2 s, uyarı için 4.5 s) otomatik olarak kaybolan bir toast bildirimi ile göstermelidir.

**REQ-CORE-111** [S] <br>
**Tanım:** Sistem, doğal dil anlama (NLU) aşamasını devre dışı bırakarak Türkçe ve İngilizce temiz, gürültülü, İHA alan terminolojili ve konuşma-dışı örnekleri içeren standart bir ses kıyaslama veri seti üzerinden yerel konuşma tanıma motorlarının kelime/karakter hata oranı (WER/CER), alan terimi doğruluğu, halüsinasyon oranı, gecikme (RTF, p50/p95) ve bellek tüketimi metriklerini tekrarlanabilir biçimde ölçebilmelidir.

**REQ-CORE-112** [M] <br>
**Tanım:** Yer Kontrol İstasyonu, konuşma tanıma öncesinde ses kaydındaki başlangıç ve bitiş sessizliklerini yerel ses etkinliği algılama (VAD) ile kırpmalı, ses seviyesini normalize etmeli ve konuşma içermeyen kayıtları konuşma tanıma motoruna iletmeden reddederek halüsinasyon üretimini önlemelidir. VAD sessizlik kırpma işlemi sonrasında kısa konuşma parçaları için `REQ-CORE-004`'teki ham 500 ms kayıt alt sınırı yeniden uygulanmaz; hiç konuşma algılanmadığında ise konuşma tanıma çalıştırılmaz ve `REQ-CORE-007` uyarısı verilir.

**REQ-CORE-113** [M] <br>
**Tanım:** Yer Kontrol İstasyonu, Sesli Komut Ayarları içerisinde konuşma tanıma model seçimine paralel bir Doğal Dil Anlama (NLU) yapılandırma bölümü sunmalıdır. Sistem, model dizinindeki desteklenen yerel doğal dil anlama modellerini yerleşik kural tabanlı eşleyici seçeneğiyle birlikte otomatik listelemeli, operatörün seçtiği modele uygun ayrıştırma motorunu çalışma zamanında yeniden başlatma gerektirmeden devreye almalı ve model seçimi, bellek boşta kalma süresi, donanım hızlandırma (CPU geri dönüşlü) ile güven eşiği ayarlarını kalıcı olarak saklamalıdır.



<p align="center">
<img width="400" alt="Voice_State_Diagram" src="https://github.com/user-attachments/assets/a7b8d6d2-d212-4e85-8735-f432c7b4d16e" />
</p>


### Sürü
**REQ-CORE-023** <br>
**Tanım:** Sürü üyeleri, herhangi bir sürü lideri seçimine veya merkezi koordinatöre bağlı olmadan tamamen dağıtık eşler arası (P2P) ağ topolojisinde eşit düğümler olarak çalışmalıdır.

**REQ-CORE-024** <br>
**Tanım:** Sürü üyeleri, aktif üyelik listesini, durum bilgilerini ve mod geçişlerini komşu İHA'lar ile gossip protokolü üzerinden paylaşarak yerel komşuluk tablosunu güncel tutmalıdır.

**REQ-CORE-025** <br>
**Tanım:** Sürüye katılan veya durumu değişen bir üyenin bilgisi, gossip yayılımı üzerinden en fazla 500 milisaniye içerisinde diğer tüm sürü üyelerine senkronlanmalıdır.

**REQ-CORE-026** <br>
**Tanım:** Bir sürü üyesinin sürüden ayrılması, fail-safe durumuna geçmesi veya komşularıyla haberleşmesinin 2000 milisaniye boyunca kesilmesi durumunda diğer üyeler, ilgili aracı yerel komşu listesinden çıkarmalı ve lider seçimine gerek duymaksızın görev icrasına devam etmelidir.

**REQ-CORE-027** <br>
**Tanım:** Komşuluk tablosu güncellendiğinde aktif sürü üyelik listesi en fazla 1000 milisaniye içerisinde tüm bağlı üyeler arasında senkronlanmalıdır.

**REQ-CORE-028** <br>
**Tanım:** Sürü içerisindeki mod, formasyon veya hız vektörü komutları, bir lider üzerinden yönlendirilmek yerine eşler arası (P2P) gossip yayılımı ile tüm üyelere en fazla 500 milisaniye içerisinde ulaştırılmalıdır.

**REQ-CORE-029** <br>
**Tanım:** Diğer tüm sürü üyeleriyle haberleşmesi 3000 milisaniye boyunca kesilen (ağdan izole kalan) bir sürü üyesi, önceden yapılandırılmış güvenli durum davranışını (Hold; ardından yapılandırılabilir süre sonunda RTL veya Land) uygulamalıdır.

**REQ-CORE-030** <br>
**Tanım:** Sürü üyeleri, birbirleriyle çarpışmayı önlemek amacıyla aralarında en az 2.0 metre güvenli ayırma mesafesini korumalıdır.

**REQ-CORE-031** <br>
**Tanım:** Sürü üyeleri, algılanan veya harita üzerinde tanımlanmış engellerle çarpışmayı önlemek amacıyla engellerden en az 2.5 metre güvenli uzaklığı korumalıdır.

**REQ-CORE-032** <br>
**Tanım:** Sürü; kama, yatay düz çizgi, dikey düz çizgi, kare, yuvarlak ve yay formasyonlarında hareket edebilmelidir.

**REQ-CORE-033** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen sürünün formasyonunu desteklenen formasyon tiplerinden biriyle değiştirebilmesini sağlamalıdır.

**REQ-CORE-034** <br>
**Tanım:** Sürü üyeleri, formasyon oluşturma ve formasyon değiştirme sırasında üyeler arası ve engellere karşı tanımlanmış güvenli mesafeleri korumalıdır.

**REQ-CORE-035** <br>
**Tanım:** Sürü, belirli bir formasyon uygulamadan, üyeler arası mesafeyi 2.5 metre alt ve 8.0 metre üst sınırları içerisinde tutarak birlikte hareket edebilmelidir.

**REQ-CORE-036** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün joystick üzerinden seçilen sürünün hareketini kontrol edebilmesini sağlamalıdır.

**REQ-CORE-037** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün harita üzerinde waypoint ekleyerek seçilen sürü için sıralı bir yol planı oluşturabilmesini sağlamalıdır.

**REQ-CORE-038** <br>
**Tanım:** Sürü, kendisine iletilen yol planındaki waypointleri tanımlanan sırayla takip edebilmelidir.

**REQ-CORE-039** <br>
**Tanım:** Her sürü, o sürünün çalışma davranışını belirleyen tek bir aktif sürü moduna sahip olmalıdır.

**REQ-CORE-040** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen sürünün aktif modunu desteklenen sürü modlarından (Faz 1: Hold, Takeoff, Formation, Cohesion, Land, Joystick Control; Faz 2: Mission - Path Planning, Mission - Area Scan) biriyle değiştirebilmesini sağlamalıdır.

**REQ-CORE-041** <br>
**Tanım:** Sürü modu değiştirildiğinde, fail-safe durumunda olmayan tüm sürü üyeleri yeni moda en fazla 500 milisaniye içerisinde senkronlanmalıdır.

**REQ-CORE-042** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen sürünün üyelerini belirleyerek sürüyü iki veya daha fazla alt sürüye ayırabilmesini sağlamalıdır.

**REQ-CORE-043** <br>
**Tanım:** Ayrılma sonucunda oluşan her alt sürü, lider seçimine ihtiyaç duymadan kendi içinde eşler arası (P2P) gossip protokolü ile senkronize olmalı ve bağımsız olarak yönetilebilmelidir.

**REQ-CORE-044** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün seçilen iki veya daha fazla sürüyü tek bir sürü altında birleştirebilmesini sağlamalıdır.

**REQ-CORE-045** <br>
**Tanım:** Birleştirme sonucunda oluşan sürü, tüm üyelerin üyelik tablosunu ve aktif sürü modunu eşler arası (P2P) gossip protokolü üzerinden senkronize ederek tek bir sürü olarak hareket etmelidir.

**REQ-CORE-046** <br>
**Tanım:** Yer Kontrol İstasyonu, operatörün harita üzerinde bir tarama alanı tanımlayabilmesini ve bu alanı seçilen sürüye görev olarak atayabilmesini sağlamalıdır.

**REQ-CORE-047** <br>
**Tanım:** Sürü, kendisine atanan tarama alanını, görev için uygun üyeleri arasında CBBA (Consensus-Based Bundle Algorithm) tabanlı dağıtık görev paylaşımı ölçütlerine göre paylaştırabilmelidir.

**REQ-CORE-048** <br>
**Tanım:** Sürü üyeleri, kendilerine atanan tarama bölgelerini en az %95 alan kapsama ve tüm alt bölgelerin tamamlanması ölçütlerine uygun şekilde tarayabilmelidir.

**REQ-CORE-049** <br>
**Tanım:** Yer Kontrol İstasyonu, sürüleri ve bu sürülere ait üyelerin konumlarını harita üzerinde, sürü aidiyetleri ayırt edilebilir şekilde görüntülemelidir.

**REQ-CORE-050** <br>
**Tanım:** Yer Kontrol İstasyonu, seçilen sürünün üyelerini, aktif modunu, formasyonunu ve görev durumunu operatöre gösterebilmelidir.

**REQ-CORE-051** <br>
**Tanım:** Yer Kontrol İstasyonu, seçilen sürü üyelerinin konum, irtifa, hız, batarya ve haberleşme durumu verilerini en fazla 200 milisaniye (en az 5 Hz) güncelleme aralığıyla görüntüleyebilmelidir.

**REQ-CORE-052** <br>
**Tanım:** Fail-safe durumuna geçen bir sürü üyesi, diğer üyelerle çarpışmayı önleyen ve kendi fail-safe davranışıyla uyumlu olan ayrılma prosedürünü (dikey +3.0 metre katman ayrımı veya güvenli yatay uzaklaşma, komşulara FAILSAFE yayını ve ardından PX4 RTL/Land) uygulamalıdır.

**REQ-CORE-053** <br>
**Tanım:** Bir üyenin sürüden ayrılması durumunda sürü, üyelik bilgisini en fazla 2000 milisaniye içerisinde güncellemeli ve formasyon ile görev dağılımını kalan üyelere göre yeniden düzenlemelidir.

**REQ-CORE-054** <br>
**Tanım:** Sürü, Yer Kontrol İstasyonu ile haberleşmenin 5000 milisaniye boyunca sağlanamaması durumunu bağlantı kaybı olarak algılamalıdır.

**REQ-CORE-055** <br>
**Tanım:** Yer Kontrol İstasyonu ile bağlantı kaybı algılandığında sürü üyeleri, bağlantı kaybı için önceden yapılandırılmış fail-safe davranışını uygulamalıdır.

**REQ-CORE-091** <br>
**Tanım:** Sürü kontrolcüsü, PX4 otopilotunun iç döngüsünü beslemek üzere MAVLink Offboard modu üzerinden 3 boyutlu hız setpoint'leri ve ivme feed-forward değerleri üretmelidir.

**REQ-CORE-092** <br>
**Tanım:** Sürü üyeleri, merkezi bir koordinatöre bağımlı olmadan bağımsız olarak çalışan Dağıtık Model Öngörülü Kontrolcü (DMPC) algoritması ile yönlendirilmelidir.

**REQ-CORE-093** <br>
**Tanım:** Sürü MPC durum uzayı modelinde ($A$ matrisi), multikopterin eylemsizlik ve yönelim dinamiklerinden kaynaklanan fiziksel ivmelenme gecikmesi birinci dereceden gecikme modeli ($A_{accel} < 1$) ile temsil edilmelidir.

**REQ-CORE-094** <br>
**Tanım:** Sürü üyeleri, her MPC optimizasyon adımında hesapladığı gelecek $N$ adıma ait öngörülen yörünge adımlarını komşu İHA'lar ile gossip/eşler arası (P2P) protokol üzerinden paylaşmalıdır.

**REQ-CORE-095** <br>
**Tanım:** Sürü üyeleri, komşu İHA'lardan gelen öngörülen yörünge adımlarını kendi yerel MPC optimizasyonunda harici kısıt olarak kullanarak karşılıklı niyet tahmini yapmadan çarpışmayı önlemelidir.

**REQ-CORE-096** <br>
**Tanım:** Sürü MPC maliyet fonksiyonu, aktif sürü moduna göre ağırlıkları parametrik olarak değişebilen modüler bir yapıya (hedef takibi, formasyon, yakınlık koruma, çarpışma önleme) sahip olmalıdır.

**REQ-CORE-097** <br>
**Tanım:** Sürü üyeleri, "Cohesion" modunda katı bir geometrik slot veya formasyon kısıtı olmaksızın üyeler arası güvenli mesafe aralığında kalarak birlikte hareket edebilmelidir.

**REQ-CORE-098** <br>
**Tanım:** Sürü, "Joystick Control" modunda Yer Kontrol İstasyonu üzerinden iletilen 3 boyutlu hız vektörünü ortak yönelim girdisi olarak kabul ederek senkronize hareket etmelidir.

**REQ-CORE-099** <br>
**Tanım:** İlk operasyonel fazda (Faz 1) sistem tek bir sürü olarak çalışmalı ve tüm sürü üyeleri aynı anda tek bir aktif sürü modunu (Hold, Takeoff, Formation, Cohesion, Land, Joystick Control) icra etmelidir.

**REQ-CORE-100** <br>
**Tanım:** Sürü üyeleri, kalkış komutunu aldıklarında gelecekteki ortak bir zaman eşiğinde ($T_{sync}$) senkronize olarak yatay kaymayı kilitleyip eşzamanlı dikey tırmanış başlatmalı; hazır olmayan üyeler yerde kalarak arıza durumunu yayınlamalıdır.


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

