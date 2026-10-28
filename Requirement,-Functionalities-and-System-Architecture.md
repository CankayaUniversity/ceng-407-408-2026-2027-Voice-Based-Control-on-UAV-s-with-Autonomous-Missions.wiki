**MoSCoW** -> Gereksinimleri sınıflandırma yöntemi olarak kullanabiliriz.
- <span style="color: green">Must-Have</span>
- <span style="color: mediumaquamarine">Should-Have</span>
- <span style="color: darkorange">Could-Have</span>
- <span style="color: red">Wont-Have</span>

## Fonksiyonellikler
### Sesli Komut
- Yer Kontrol istasyonu, sesli komutu kayıt edebilmelidir.
- Yer Kontrol istasyonu, sesi metne dönüştürebilmelidir.
- Yer Kontrol istasyonu, metni desteklenenen komutlar ile eşleyebilmelidir.
- Yer Kontrol istasyonu, her eşleşen komut veya komut dizisini operatör onayına sunmalıdır.
- Yer Kontrol istasyonu, eşleşen komutları ilgili araçlara göndermelidir.
- Yer Kontrol istasyonu, eşleşen komutlar hafızaya kayıt edilmeli ve sonraki kullanımlarda doğruluğu arttırmak için kullanılabilmelidir.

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


### Desteklenen Formasyonlar


## Gereksinimler

**TBD** -> Daha sonra belirlenecek

### Sesli Komut
**REQ-CORE-001**
**Tanım:** Yer Kontrol İstasyonu, arayüz üzerinde yer alan bir buton üzerinden operatörün sesli komut verebilmesini sağlamalıdır.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-002**
**Tanım:** Operatör, sesli komut tuşuna bastığında ses kaydı başlamalı, tuşu basmayı bıraktığında ses kaydı durmalıdır.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-003**
**Tanım:** Yer Kontrol İstasyonu, operatörün verdiği sesli komutu *TBD* formatta geçici olarak kayıt edebilmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-004**
**Tanım:** Yer Kontrol İstasyonu, *TBD* süresinden kısa olan ses kayıtlarında operatöre *TBD* uyarısı vermelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-005**
**Tanım:** Yer Kontrol İstasyonu, *TBD* süresinden uzun olan ses kayıtlarının başı ve sonunda yer alan sessiz bölümler kırpılmalıdır.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-006**
**Tanım:** Yer Kontrol İstasyonu, *TBD* süresinden uzun olan ses kayıtlarını metine dönüştürebilmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-007**
**Tanım:** Yer Kontrol İstasyonu, başarısız sonuçlanan sesten metine dönüşümlerinde operatöre *TBD* uyarısı vermelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-008**
**Tanım:** Yer Kontrol İstasyonu, sesli komuttan elde edilen metin üzerinden komut veya komut dizisi eşleşmesi yapmalıdır.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-009**
**Tanım:** Yer Kontrol İstasyonu, başarısız metin-komut eşleşmesinde operatöre *TBD* uyarısını vermelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-010**
**Tanım:** Yer Kontrol İstasyonu, başarılı metin-komut eşleşmesinde operatöre eşleşen komut veya komut dizisini gösterecek bir pop-up menüsü çıkarmalıdır.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-011**
**Tanım:** Operatör, başarılı metin-komut eşleşmesinde kendisine gösterilen pop-up menüsü üzerinden eşleşmeye onay veya red verebilmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-012**
**Tanım:** Komutlar, uygulanması için belirli ön koşullara sahip olabilmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-013**
**Tanım:** Komutlar, başarılı veya başarısız sonuçlanabilmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-014**
**Tanım:** Komutlar, başarı durumlarını kontrol etmek için son koşullara sahip olabilmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-015**
**Tanım:** Yer Kontrol İstasyonu, son koşula sahip olmayan komutların kontrol edilen araca iletilmesini başarılı olarak kabul etmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-016**
**Tanım:** Yer Kontrol İstasyonu, son koşula sahip olan komutların son koşul kontrolü *TBD* süreyi aşarsa başarısız kabul etmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-017**
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşullarını kontrol etmelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-018**
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşullarının karşılanmaması durumunda operatöre *TBD* uyarısı vermelidir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-019**
**Tanım:** Yer Kontrol İstasyonu, onaylanan metin-komut eşleşmesinde yer alan komutların ön koşulları karşılaması durumunda komutları sırayla uygulamalıdır.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-020**
**Tanım:** Yer Kontrol İstasyonu, komut dizisi uygulanırken bir komut başarısız sonuçlanırsa geri kalan komutların uygulanmasını iptal eder.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-021**
**Tanım:** Yer Kontrol İstasyonu, komut dizisi uygulanırken bir komut başarısız sonuçlanırsa operatöre *TBD* uyarısı verilir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-022**
**Tanım:** Yer Kontrol İstasyonu, komut veya komut dizisi başarılı olursa operatöre *TBD* uyarısı verilir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

**REQ-CORE-023**
**Tanım:** Yer Kontrol İstasyonu, komut veya komut dizisi başarılı olursa operatöre *TBD* uyarısı verilir.
<hr style="border: none; height: 1px; background-color: #ccc; margin: 5px 0;" />

### Sürü
-

### Hedef Takip