```markdown
# Tasarım Sistemi: Dijital Pazar Yeri Vizyonu

Bu döküman, modern oyun pazar yeri estetiğini editorial bir derinlikle birleştiren, yüksek segmentli bir kullanıcı deneyimi rehberidir. Standart grid yapılarının ötesine geçerek, derinlik, kontrast ve tipografik otorite üzerine inşa edilmiştir.

## 1. Tasarımın Kuzey Yıldızı: "The Neon Nocturne" (Neon Gece)

Bu tasarım sisteminin yaratıcı odak noktası, dijital gece hayatının enerjisini profesyonel bir güvenle harmanlayan **"The Neon Nocturne"** felsefesidir. Tasarım, jenerik e-ticaret şablonlarını reddeder; bunun yerine asimetrik yerleşimler, katmanlı yüzeyler ve keskin renk geçişleri kullanarak oyun dünyasının dinamizmini yansıtır.

**Temel Prensipler:**
- **Kasıtlı Derinlik:** Elemanlar birbirinin üzerine biner, statik bir düzen yerine yaşayan bir kompozisyon sunar.
- **Ton Odaklı Ayrım:** Bölümler çizgilerle değil, ışık ve gölge geçişleriyle ayrılır.
- **Tipografik Otorite:** Büyük ölçekli başlıklar ile mikro etiketler arasındaki kontrast, bilgi hiyerarşisini editorial bir şıklıkla sunar.

---

## 2. Renk Paleti ve Uygulama Kuralları

Sistem, derin morlar ve gece mavileriyle (#101221) başlayıp, aksiyon noktalarında neon maviler ve canlı yeşillerle zirveye ulaşır.

### Renk Rolleri
- **Primary (#ADC6FF):** Ana etkileşim ve odak noktaları.
- **Secondary (#9FD580):** Onay, başarı ve güven gerektiren "güvenli bölge" alanları.
- **Surface Tiers:** Derinlik hiyerarşisini oluşturan arka plan katmanları.

### "No-Line" (Çizgisiz Tasarım) Kuralı
Bu sistemde 1px boyutundaki katı kenarlıklar (border) yasaktır. Alanlar arasındaki sınırları belirlemek için yalnızca arka plan rengi değişimleri kullanılır. Örneğin, bir `surface-container-low` bölümü, doğrudan `surface` zemin üzerine oturarak doğal bir ayrım oluşturmalıdır.

### Katman Hiyerarşisi ve Yerleşim
UI'ı düz bir kağıt gibi değil, üst üste binmiş buzlu cam levhalar gibi düşünün:
- **En Alt:** `surface-container-lowest` (#0B0D1B)
- **Ana İçerik Alanı:** `surface` (#101221)
- **Yüzen Kartlar:** `surface-container` (#1D1F2D) veya `surface-container-high` (#272938)

### Glassmorphism ve Doku
Yüzen menülerde veya modal pencerelerde `surface` renkleri yarı şeffaf (örn. %80 opaklık) ve `backdrop-blur` efektiyle kullanılmalıdır. Ana CTA (Call to Action) butonlarında `primary` renk tonundan `primary-container` tonuna hafif lineer gradyanlar ekleyerek "ruhu olan" bir derinlik yaratın.

---

## 3. Tipografi: Plus Jakarta Sans

Oyun dünyasının hızını ve pazar yerinin ciddiyetini yansıtmak için **Plus Jakarta Sans** tercih edilmiştir. Bu font, Poppins'in yuvarlaklığını korurken daha teknik ve premium bir duruş sergiler.

- **Display (Lg/Md):** Büyük duyurular ve kampanya başlıkları. Agresif ve dikkat çekici.
- **Headline & Title:** Ürün isimleri ve kategori başlıkları. `on-surface` rengiyle maksimum kontrast.
- **Body:** Kullanıcı ilan açıklamaları ve teknik detaylar. Okunabilirlik için `on-surface-variant` tonunda, geniş satır aralığıyla (line-height) kullanılmalıdır.
- **Labels:** Mikro detaylar ve oyun istatistikleri. Genellikle `tracking` (harf arası boşluk) değeri artırılarak editorial bir dokunuş kazandırılır.

---

## 4. Elevasyon ve Derinlik (Tonal Layering)

Geleneksel gölgeler yerine tonal katmanlama (Tonal Layering) prensibi esastır.

- **Katmanlama Prensibi:** Bir kartın havada durduğunu hissettirmek için `surface-container-highest` tonu, `surface-container-low` bir zemin üzerine yerleştirilir.
- **Ambiyans Gölgeleri:** Eğer mutlaka bir gölge gerekiyorsa, bu gölge asla siyah olmamalıdır. `on-surface` renginin %4-8 opaklığında, 40px-60px blur değerine sahip, yayılmış bir "ortam ışığı" gölgesi kullanılmalıdır.
- **Ghost Border (Hayalet Kenarlık):** Erişilebilirlik için sınır belirlemek gerekirse, `outline-variant` token'ı %10-20 opaklıkta kullanılmalıdır. %100 opak kenarlıklar tasarımı "ucuzlatır" ve bu sistemde yasaktır.

---

## 5. Bileşen Standartları

### Butonlar
- **Primary:** Hafif gradyanlı, `0.5rem` (DEFAULT) yuvarlaklıkta. Hover durumunda `surface-tint` ile aydınlanır.
- **Secondary:** Kenarlıksız, sadece arka plan rengi değişimiyle (`surface-container-high`) ayrışan sofistike yapılar.

### Kartlar ve Listeler
- **Kural:** Kartlar arasında bölücü çizgi (divider) kullanmayın.
- **Ayrım:** Kartlar arası boşluğu `spacing.6` (1.5rem) ölçeğinde tutun ve her kartı bir üst `surface` seviyesine taşıyarak zeminden ayırın.
- **İlan Kartları:** Ürün görselleri `xl` (1.5rem) yuvarlaklıkla köşelenmeli, metin blokları ise asimetrik olarak yerleştirilmelidir.

### Giriş Alanları (Inputs)
- **Durum:** Focus (odak) durumunda, input alanı bir kenarlıkla değil, `primary` renginde yumuşak bir dış parıltı (glow) ile vurgulanmalıdır. Arka plan `surface-container-lowest` kullanılarak içeriye doğru bir derinlik hissi verilmelidir.

### Oyun Pazarına Özel: "Stat Chips" (İstatistik Çipleri)
Oyun hesaplarının özelliklerini (Seviye, Rank, Skin sayısı) belirtmek için kullanılan çipler, `secondary-container` zemin üzerine `on-secondary-container` metin rengiyle, minimal ikonlarla desteklenerek tasarlanmalıdır.

---

## 6. Yapılması Gerekenler ve Pitfall'lar

### **DO (Yapın)**
- **Negatif Alan Kullanın:** İçerikleri birbirine sıkıştırmayın. `spacing.10` ve üzerini kullanmaktan çekinmeyin.
- **Hiyerarşiyi Renkle Kurun:** En önemli bilgi `on-surface` (parlak beyaz/mavi), ikincil bilgi `on-surface-variant` (gri/mavi) olmalıdır.
- **Mikro Etkileşimler:** Hover durumlarında elemanların sadece rengini değil, ölçeğini de (scale 1.02) hafifçe değiştirin.

### **DON'T (Kaçının)**
- **Saf Siyah Kullanmayın:** `#000000` yerine her zaman paletimizdeki derin lacivert/mor tonlarını (`surface-dim`) tercih edin.
- **Keskin Köşelerden Kaçının:** Oyun dünyasının akışkanlığını yansıtmak için her zaman en az `sm` (0.25rem) yuvarlaklık kullanın.
- **Gürültü Yaratmayın:** Her şeyi ikonla anlatmaya çalışmayın. Tipografinin gücüne ve boşluklara güvenin.

---
*Not: Bu tasarım sistemi, kullanıcının güvenini asimetrik bir zarafet ve teknik mükemmeliyetle kazanmayı hedefler.*```