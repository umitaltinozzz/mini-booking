# 🎯 AKRAN Projesi - Özelliklerin Kolay Anlatımı

> Bu döküman, AKRAN projesinin özelliklerini teknik terimler kullanmadan, günlük konuşma dilinde açıklamaktadır. Birine projeni anlatırken bu metni kullanabilirsin.

---

## 📋 İçindekiler

1. [Karanlık Tema Nasıl Çalışıyor?](#1-karanlık-tema-nasıl-çalışıyor)
2. [Çoklu Dil Desteği Nasıl Sağlanıyor?](#2-çoklu-dil-desteği-nasıl-sağlanıyor)
3. [Randevu Alma Süreci](#3-randevu-alma-süreci)
4. [Ödeme Adımı](#4-ödeme-adımı)
5. [Fatura Kesimi](#5-fatura-kesimi)
6. [Bildirim Sistemi](#6-bildirim-sistemi)
7. [Ana Sayfa Özellikleri (9 Temel Özellik)](#7-ana-sayfa-özellikleri-9-temel-özellik)
8. [Final CTA Neden Var?](#8-final-cta-neden-var)
9. [Aylık Ödeme Sistemi](#9-aylık-ödeme-sistemi)

---

## 1. Karanlık Tema Nasıl Çalışıyor?

**Kısa açıklama:** Kullanıcı siteyi açtığında otomatik olarak karanlık tema (siyah arka plan, açık yazılar) gösterilir. İsterse aydınlık temaya da geçebilir.

**Nasıl çalışıyor:**
- Sistemde "next-themes" (nekst-tims) adlı bir araç kullanıyoruz
- Bu araç, kullanıcının telefon/bilgisayar ayarlarına bakıyor (karanlık mı aydınlık mı tercih etmiş?)
- Varsayılan olarak site karanlık tema ile açılıyor
- HTML etiketine "dark" (dark) sınıfı ekleniyor
- CSS (si-es-es) değişkenleri sayesinde tüm renkler otomatik değişiyor
  - Karanlık modda: Siyah arka plan, yeşil vurgular, açık yazılar
  - Aydınlık modda: Beyaz arka plan, yeşil vurgular, koyu yazılar

**Neden önemli:**
- Göz yorgunluğunu azaltır
- Gece kullanımda rahatsız etmez
- Modern ve şık görünüm sağlar

---

## 2. Çoklu Dil Desteği Nasıl Sağlanıyor?

**Kısa açıklama:** Site hem Türkçe hem İngilizce kullanılabiliyor. URL (yu-ar-el) yapısına göre dil otomatik değişiyor.

**Nasıl çalışıyor:**
- "next-intl" (nekst-intl) adlı bir araç kullanıyoruz
- İki adet çeviri dosyası var:
  - `messages/tr.json` → Türkçe çeviriler (287 satır)
  - `messages/en.json` → İngilizce çeviriler (284 satır)
- URL yapısına göre dil belirleniyor:
  - `akran.shop/tr/` → Türkçe göster
  - `akran.shop/en/` → İngilizce göster
- Varsayılan dil Türkçe olarak ayarlanmış

**Örnek:**
| Türkçe | İngilizce |
|--------|-----------|
| Giriş Yap | Login |
| Hemen Başla | Start Now |
| Randevu kaosunu bitir | End the appointment chaos |

**Neden önemli:**
- Uluslararası kullanıcılara ulaşma imkanı
- Profesyonel görünüm
- Google'da farklı dillerde arama sonuçlarında çıkma

---

## 3. Randevu Alma Süreci

**Kısa açıklama:** Müşteri siteye girip birkaç adımda randevu alabiliyor. Personel seçiyor, tarih seçiyor, saat seçiyor, hizmet seçiyor ve bilgilerini giriyor.

**Adım adım süreç:**

```
1. 👤 Personel Seçimi
   ↓
2. 📅 Tarih Seçimi
   ↓
3. 🕐 Saat Seçimi
   ↓
4. ✂️ Hizmet Seçimi (Saç kesimi, sakal tıraşı vb.)
   ↓
5. 📝 Kişisel Bilgiler (Ad, soyad, telefon, e-posta)
   ↓
6. 💳 Ödeme
   ↓
7. 🧾 Fatura Görüntüleme
   ↓
8. ✅ Onay Ekranı
```

**Mevcut durum:**
- Şu an tüm akış frontend'de (fron-tend - ön yüz) çalışıyor
- Veriler gerçek değil, örnek/demo veriler
- Backend (bek-end - arka plan) henüz bağlı değil
- Yani randevu gerçekten kaydedilmiyor, sadece gösteriliyor

**Özellikler:**
- Pazar günleri kapalı olarak gösteriliyor
- Doluluk durumları personel bazında farklı
- Hizmetlerin süresi ve fiyatı belirtiliyor
- Personellerin puanları ve uzmanlık alanları gösteriliyor

---

## 4. Ödeme Adımı

**Kısa açıklama:** Kullanıcı randevu bilgilerini girdikten sonra ödeme ekranına geçiyor. Kart bilgilerini giriyor ve ödemeyi tamamlıyor.

**Mevcut durum:**
- Ödeme ekranı görsel olarak hazır
- Kart numarası, son kullanma tarihi ve CVV (si-vi-vi) giriliyor
- AMA! Gerçek ödeme işlemi yapılmıyor
- Sadece 2 saniye bekleme simülasyonu var
- Sonra direkt fatura ekranına geçiyor

**Gösterilen bilgiler:**
- Sipariş özeti (hangi hizmet, hangi personel)
- Ara toplam
- KDV (%20)
- Toplam tutar

**İleride ne olmalı:**
- iyzico (iy-zi-ko) veya Stripe (strayp) gibi gerçek ödeme sistemleri bağlanmalı
- 3D Secure (tri-di sekyur) güvenli ödeme desteği eklenmeli
- Kart bilgileri güvenli şekilde işlenmeli

---

## 5. Fatura Kesimi

**Kısa açıklama:** Ödeme tamamlandıktan sonra kullanıcıya fatura gösteriliyor ve indirebiliyor.

**Mevcut durum:**
- Fatura basit bir HTML (eyç-ti-em-el) sayfası olarak oluşturuluyor
- Tarayıcıda yeni sekmede açılıyor
- Kullanıcı yazdırabilir veya PDF olarak kaydedebilir

**Faturada gösterilen bilgiler:**
- Fatura numarası (rastgele oluşturulan)
- Tarih
- Müşteri adı, e-posta, telefon
- Randevu tarihi ve saati
- Personel adı
- Hizmet adı ve süresi
- Ara toplam, KDV, toplam tutar
- "Ödeme Tamamlandı" damgası

**İleride ne olmalı:**
- Profesyonel PDF (pi-di-ef) fatura oluşturma
- E-fatura entegrasyonu (GİB ile)
- Paraşüt veya Logo gibi muhasebe yazılımlarıyla bağlantı

---

## 6. Bildirim Sistemi

**Kısa açıklama:** Randevu hatırlatmaları, onay mesajları gibi bildirimlerin gönderilmesi.

**Mevcut durum:**
- Ayar ekranlarında bildirim toggle'ları (aç/kapa düğmeleri) var
- E-posta, SMS, WhatsApp (votsep) seçenekleri gösteriliyor
- AMA! Gerçekte hiçbir bildirim gönderilmiyor
- Sadece arayüz tasarımı mevcut

**Ayarlardaki seçenekler:**
- Yeni randevu geldiğinde bildir
- Randevu hatırlatması
- Randevu iptal edildiğinde bildir
- Ödeme başarısız olduğunda bildir
- Günlük rapor gönder

**WebSocket (veb-soket) var mı?**
- Hayır, şu an projede WebSocket kullanılmıyor
- WebSocket, anlık bildirimler için kullanılan bir teknoloji
- Mesela birisi randevu aldığında anında ekranda "Yeni randevu!" yazısı çıkması için gerekir

**İleride ne olmalı:**
- E-posta bildirimleri için SendGrid (send-grid) veya Resend (ri-send)
- SMS için Twilio (tvilyö) veya Netgsm
- WhatsApp için Twilio veya Meta Business API (ey-pi-ay)
- Anlık bildirimler için WebSocket veya SSE (es-es-i) eklenebilir

---

## 7. Ana Sayfa Özellikleri (9 Temel Özellik)

Ana sayfadaki "Özellikler" bölümünde 9 kart var. Her birini açıklayalım:

### 7.1. Multi-tenant (malti-tenant) Mimari
**Ne demek:** Çok kiracılı yapı. Yani tek bir sistem üzerinden birden fazla işletme ayrı ayrı çalışabiliyor.

**Örnek:** Hem "Asil Berber" hem "Mamma Mia Restoran" aynı AKRAN sistemini kullanıyor ama birbirlerinin verilerini göremiyor.

**Mevcut durum:** Kısmen var. Frontend'de farklı işletmeler tanımlı ama backend'de tam izolasyon yok.

---

### 7.2. RBAC (ar-bey-ey-si) - Rol ve Yetki
**Ne demek:** Role Based Access Control. Yani kimin neyi görebileceği role göre belirleniyor.

**Roller:**
- **Owner (ovnır):** İşletme sahibi - her şeyi yapabilir
- **Staff (staf):** Çalışan - sadece kendi takvimini görebilir
- **Guest (gest):** Müşteri - sadece randevu alabilir

**Mevcut durum:** Sadece görsel olarak var, gerçek yetki kontrolü yok.

---

### 7.3. Otomatik Slot Üretimi
**Ne demek:** Çalışma saatlerine göre randevu alınabilecek zaman dilimleri otomatik oluşuyor.

**Örnek:** Personel 09:00-18:00 çalışıyorsa ve hizmet 30 dakikaysa, sistem otomatik olarak 09:00, 09:30, 10:00... diye slotlar oluşturur.

**Mevcut durum:** Sabit/statik slotlar kullanılıyor. Gerçek otomatik hesaplama yok.

---

### 7.4. Çift Rezervasyon Engeli
**Ne demek:** Aynı personel, aynı saat için iki farklı randevu alamaz.

**Örnek:** Ahmet ustaya 10:00'da randevu alındıysa, başka birisi de 10:00'ı seçemez.

**Mevcut durum:** Frontend'de bazı saatler "dolu" olarak işaretli ama backend'de gerçek kontrol yok.

---

### 7.5. Time-off (taym-of) ve Özel Günler
**Ne demek:** Personel izin günleri veya tatil günleri işaretlenebiliyor. O günlerde randevu alınamıyor.

**Örnek:** Mehmet usta 15-20 Ocak arası izinli → Bu tarihler takvimde kapalı.

**Mevcut durum:** Sadece görsel tasarım var, gerçek izin sistemi yok.

---

### 7.6. Bildirim Altyapısı
**Ne demek:** Hatırlatma, onay, iptal gibi mesajların gönderilmesi.

**Kanallar:**
- E-posta
- SMS
- WhatsApp

**Mevcut durum:** Toggle düğmeleri var ama gerçek gönderim yok. (Yukarıda detaylı anlattım)

---

### 7.7. Audit Log (odit log)
**Ne demek:** Kim, neyi, ne zaman değiştirmiş? Bunların kaydının tutulması.

**Örnek:**
- 12:04 - Ahmet kuralları güncelledi
- 11:58 - Slot üretimi tamamlandı
- 11:20 - Kullanıcı giriş yaptı

**Mevcut durum:** Görsel olarak "son işlemler" listesi var ama gerçek log tutulmuyor.

---

### 7.8. Raporlama (MVP)
**Ne demek:** Doluluk oranları, gelir, iptal sayıları gibi istatistiklerin gösterilmesi.

**Örnek:** "Bu hafta %78 doluluk, geçen haftaya göre %12 artış"

**Mevcut durum:** Görsel grafikler ve kartlar var ama veriler sahte/demo.

---

### 7.9. Yapay Zeka Asistanı
**Ne demek:** Sistem takvimi analiz edip önerilerde bulunuyor.

**Örnek:** "Salı günleri yoğunluk fazla, 15 dakika buffer (bafır - ara) eklemenizi öneririm."

**Mevcut durum:** Sadece terminal görünümünde örnek prompt/response var. Gerçek AI entegrasyonu yok.

---

## 8. Final CTA Neden Var?

### CTA (si-ti-ey) Ne Demek?
**Call To Action** - Harekete Çağrı. Kullanıcıyı bir şey yapmaya teşvik eden butonlar.

### Final CTA Bölümünün Amacı:

**Ana mesaj:** "Randevu kaosunu bitir."

**Neden sayfanın en sonunda var?**

1. **Son adım motivasyonu:** Kullanıcı tüm sayfayı okuduktan sonra ikna olmuş durumda. Tam o anda harekete geçirmek lazım.

2. **Tekrar hatırlatma:** Belki başta "Hemen Başla" butonunu kaçırmış olabilir. Sayfa sonunda tekrar görmesi lazım.

3. **Psikolojik etki:** İnsanlar bir şeyi okuduktan sonra en sonda gördüklerini hatırlarlar (Recency Effect - yenilik etkisi).

4. **Dönüşüm artırma:** Pazarlama terimiyle "conversion rate" (konvörjın reyt - dönüşüm oranı) artırmak için.

**Bölümdeki elemanlar:**
- 📌 Ana başlık: "Randevu kaosunu bitir."
- 📝 Açıklama: "Kuralları tanımla. Slotlar otomatik oluşsun. Ekip kontrol altında."
- 🟢 Birincil buton: "Ücretsiz Dene" (Demo sayfasına gidiyor)
- ⚪ İkincil buton: "15 Dakika Demo" (Demo videosu/tanıtım)
- ✅ Güven notu: "Kurulum dakikalar içinde. Planı istediğin zaman yükselt."

---

## 9. Aylık Ödeme Sistemi

### Planlar ve Fiyatlar:

| Plan | Aylık Fiyat | Yıllık Fiyat | Hedef Kitle |
|------|-------------|--------------|-------------|
| **Starter (startır)** | ₺299 | ₺2.990 | Küçük ekipler, bireysel |
| **Professional (profeyşınıl)** | ₺699 | ₺6.990 | Büyüyen ekipler |
| **Enterprise (entırprayz)** | Özel | Özel | Kurumsal şirketler |

### Her Planda Ne Var?

**Starter (Başlangıç):**
- 3 personele kadar
- 1 şube
- Aylık 500 randevu
- SMS hatırlatma
- Temel raporlama

**Professional (Profesyonel) - En Popüler:**
- 15 personele kadar
- 3 şubeye kadar
- Sınırsız randevu
- WhatsApp entegrasyonu
- Gelişmiş raporlar
- Öncelikli destek

**Enterprise (Kurumsal):**
- Sınırsız personel
- Sınırsız şube
- API (ey-pi-ay) erişimi
- Özel entegrasyonlar
- SLA (es-el-ey) garantisi
- Dedicated (dedikeytid) hesap yöneticisi

### Aylık/Yıllık Fark:

- Yıllık ödemede **%20 tasarruf** var
- Örnek: Professional planı
  - Aylık: ₺699 × 12 = ₺8.388
  - Yıllık: ₺6.990 (₺1.398 tasarruf!)

### Toggle (Togıl) Nasıl Çalışıyor?

Fiyatlandırma bölümünde "Aylık / Yıllık" seçeneği var:
- Kullanıcı "Yıllık" seçerse fiyatlar yıllık olarak gösteriliyor
- Animasyonlu geçiş yapılıyor
- Yanında "%20 Tasarruf" etiketi çıkıyor

### 14 Gün Ücretsiz Deneme:

- Tüm planlarda 14 gün ücretsiz deneme var
- Kredi kartı bilgisi istenmeden başlanabilir
- Deneme bitince otomatik ücretlendirme başlar

### Mevcut Durum:

⚠️ **ÖNEMLİ:** Tüm bu fiyatlandırma sistemi şu an sadece **görsel**. Gerçek ödeme sistemi bağlı değil. Kullanıcı "Ücretsiz Dene" butonuna tıklarsa demo sayfasına gidiyor, gerçek kayıt yapılmıyor.

---

## 📊 Özet: Ne Var, Ne Yok?

| Özellik | Görsel UI | Gerçek Çalışıyor mu? |
|---------|-----------|---------------------|
| Karanlık Tema | ✅ | ✅ Evet |
| Türkçe/İngilizce | ✅ | ✅ Evet |
| Randevu Akışı | ✅ | ⚠️ Demo verilerle |
| Ödeme Ekranı | ✅ | ❌ Simülasyon |
| Fatura | ✅ | ⚠️ Basit HTML |
| Bildirimler | ✅ | ❌ Gönderilmiyor |
| Multi-tenant | ✅ | ⚠️ Kısmen |
| Rol/Yetki | ✅ | ❌ Kontrol yok |
| Slot Üretimi | ✅ | ❌ Sabit |
| Çift Rezervasyon | ✅ | ❌ Kontrol yok |
| Time-off | ✅ | ❌ Sadece UI |
| Audit Log | ✅ | ❌ Tutulmuyor |
| Raporlama | ✅ | ❌ Sahte veriler |
| AI Asistan | ✅ | ❌ Entegre değil |
| Fiyatlandırma | ✅ | ❌ Ödeme yok |

---

## 🎤 Birine Anlatırken Kullanabileceğin Özet Cümle:

> "AKRAN, işletmeler için modern bir randevu yönetim sistemi. Karanlık tema ve çoklu dil desteği olan, kullanıcı dostu bir arayüze sahip. Müşteriler birkaç tıkla personel, tarih ve saat seçerek randevu alabiliyor. Sistem multi-tenant yapıda, yani tek platformda birden fazla işletme bağımsız çalışabiliyor. Aylık abonelik modeli var - Starter, Professional ve Enterprise planları mevcut. 14 gün ücretsiz deneme sunuluyor. Şu an frontend tamam, backend entegrasyonları devam ediyor."

---

*Bu döküman 15 Ocak 2026 tarihinde oluşturulmuştur.*
