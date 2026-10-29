**MoSCoW** -> Gereksinimleri sınıflandırma yöntemi olarak kullanabiliriz.
- Must-Have
- Should-Have
- Could-Have
- Wont-Have

## Fonksiyonellikler
### Sesli Komut
- Yer Kontrol istasyonu, sesli komutu kayıt edebilmelidir.
- Yer Kontrol istasyonu, sesi metne dönüştürebilmelidir.
- Yer Kontrol istasyonu, metni desteklenenen komutlar ile eşleyebilmelidir.
- Yer Kontrol istasyonu, her eşleşen komut veya komut dizisini operatör onayına sunmalıdır.
- Yer Kontrol istasyonu, eşleşen komutları ilgili araçlara göndermelidir.
- Yer Kontrol istasyonu, eşleşen komutlar hafızaya kayıt edilmeli ve sonraki kullanımlarda doğruluğu arttırmak için kullanılabilmelidir.
- Yer Kontrol istasyonu, üzerinden haritada plan yapılabilmelidir.
- Yer Kontrol istasyonu, çoklu görevleri destekleyebilmelidir.
- Yer Kontrol istasyonu, çoklu görevleri sırasıyla gerçekleştirebilmelidir.

<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

### Sürü
- Sürü Dronelar birbiriyle çarpışmayı önlemelidir.
- Sürü Dronelar engeller ile çarpışmayı önlemelidir.
- Sürü Dronelar desteklenen formasyon tiplerini uygulayarak hareket edebilmelidir.
- Sürü Dronelar herhangi bir formasyon tipi olmadan yakınlık koruyarak hareket edebilmelidir.
- Sürü Dronelar joystick ile hareket ettirilebilmelidir.
- Sürü Dronelar waypointler üzerinden bir yol planı belirleyebilir ve onu takip edebilmelidir.
- Sürü bir moda sahip olmalıdır ve üyelerin hepsi bu moda senkronlanmalıdır.
- Sürü Dronelar alt gruplara ayrılabilmelidir.
- Sürü Dronelar alan tarama yapabilmelidir.
- Yer Kontrol istasyonu, sürüleri harita üzerinde görüntüleyebilmelidir.
- Yer Kontrol istasyonu, sürü modunu değiştirebilmelidir.
- Yer Kontrol istasyonu, sürü formasyonunu değiştirebilmelidir.
- Yer Kontrol istasyonu, sürünün durumunu ve verilerini inceleyebilmelidir.
- Sürü üyesi fail-safe durumuna geçince güvenli şekilde sürüden ayrılabilmelidir.
- Sürü yer kontrol istasyonu ile bağlantı kopması durumunda ayarlanan fail-safe'i çalıştırabilmelidir.

### Simülasyon
- Tüm sistem, simülasyon ortamında SITL ile çalışabilmelidir.
- Farklı şehir içi/şehir dışı simülasyon ortamları desteklenmelidir.
- Simülasyon üzerinden yapay arızalar oluşturulabilmelidir.
- Dinamik veya statik nesneli ortamlar desteklenmelidir.

### Desteklenen Komutlar
- Arm/Disarm - Aracı aktifleştirme/deaktifleştirme
- Takeoff - Araca kalkış yaptırma
- Land - Araca iniş yaptırma
- RTL - Aracı eve döndürme
- Hold - Aracı hold moduna alma
- Orbit - Araca orbit yaptırma
- Emergency Stop - Motorları durdurur
- Change Altitude - İrtifayı değiştirme
- Move Position - Anlık konuma göre ileri sağa belirli mesafede gitme
- Move Speed - Belirli bir yönde verilen hızda ilerleme
- Heading - Heading yönünü değiştirme
- Selected Waypoint - Eklenmiş bir waypoint'e gitme
- Set Formation - Sürü formasyon ayarlama
- Set Swarm Mode -  Sürü modunu ayarlama
- Split Swarm - Sürü alt gruba ayırma
- Merge Swarm - Sürüleri birleştirme
- Geofence - Geofence alanı belirleme
- ScanArea - Belirli bir alanı tarama
- Add waypoint - İstenen noktaya waypoint ekleme
- Add Yasaklı Alan - Haritaya Yasaklı alan ekleme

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
**Tanım:** Yer Kontrol İstasyonu, operatörün verdiği sesli komutu *TBD* formatta geçici olarak kayıt edebilmelidir.

**REQ-CORE-004** <br>
**Tanım:** Yer Kontrol İstasyonu, *TBD* süresinden kısa olan ses kayıtlarında operatöre *TBD* uyarısı vermelidir.

**REQ-CORE-005** <br>
**Tanım:** Yer Kontrol İstasyonu, *TBD* süresinden uzun olan ses kayıtlarının başı ve sonunda yer alan sessiz bölümler kırpılmalıdır.

**REQ-CORE-006** <br>
**Tanım:** Yer Kontrol İstasyonu, *TBD* süresinden uzun olan ses kayıtlarını metine dönüştürebilmelidir.

**REQ-CORE-007** <br>
**Tanım:** Yer Kontrol İstasyonu, başarısız sonuçlanan sesten metine dönüşümlerinde operatöre *TBD* uyarısı vermelidir.

**REQ-CORE-008** <br>
**Tanım:** Yer Kontrol İstasyonu, sesli komuttan elde edilen metin üzerinden komut veya komut dizisi eşleşmesi yapmalıdır.

**REQ-CORE-009** <br>
**Tanım:** Yer Kontrol İstasyonu, başarısız metin-komut eşleşmesinde operatöre *TBD* uyarısını vermelidir.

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
**Tanım:** Yer Kontrol İstasyonu, son koşula sahip olan komutların son koşul kontrolü *TBD* süreyi aşarsa başarısız kabul etmelidir.

**REQ-CORE-017** <br>
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşullarını kontrol etmelidir.

**REQ-CORE-018** <br>
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşullarının karşılanmaması durumunda operatöre *TBD* uyarısı vermelidir.

**REQ-CORE-019** <br>
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşulları karşılaması durumunda komutları sırayla uygulamalıdır.

**REQ-CORE-020** <br>
**Tanım:** Yer Kontrol İstasyonu, komut dizisi uygulanırken bir komut başarısız sonuçlanırsa geri kalan komutların uygulanmasını iptal eder.

**REQ-CORE-021** <br>
**Tanım:** Yer Kontrol İstasyonu, komut dizisi uygulanırken bir komut başarısız sonuçlanırsa operatöre *TBD* uyarısı verilir.

**REQ-CORE-022** <br>
**Tanım:** Yer Kontrol İstasyonu, komut veya komut dizisi başarılı olursa operatöre *TBD* uyarısı verilir.

<p align="center">
<img width="400" alt="Voice_State_Diagram" src="https://github.com/user-attachments/assets/a7b8d6d2-d212-4e85-8735-f432c7b4d16e" />
</p>

### Sürü
-

### Hedef Takip

