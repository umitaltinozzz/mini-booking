# 🏗️ AKRAN Projesi - Teknik Mimari ve Özellikler

> Bu döküman, AKRAN projesinin tam yığın (full-stack) mimarisini ve tüm özelliklerinin nasıl çalıştığını kodsuz, günlük konuşma dilinde açıklamaktadır.

---

## 📋 İçindekiler

1. [Genel Mimari](#1-genel-mimari)
2. [Karanlık Tema (Dark Theme)](#2-karanlık-tema-dark-theme)
3. [Çoklu Dil Desteği (i18n)](#3-çoklu-dil-desteği-i18n)
4. [Randevu Alma Süreci](#4-randevu-alma-süreci)
5. [Ödeme Sistemi](#5-ödeme-sistemi)
6. [Fatura Kesimi](#6-fatura-kesimi)
7. [Bildirim Sistemi](#7-bildirim-sistemi)
8. [9 Temel Özellik](#8-9-temel-özellik)
9. [Final CTA Neden Var?](#9-final-cta-neden-var)
10. [Aylık Ödeme ve Abonelik](#10-aylık-ödeme-ve-abonelik)

---

## 1. Genel Mimari

### Sistem Yapısı:

```
┌─────────────────────────────────────────────────────────────────┐
│                         KULLANICI                                │
│                    (Tarayıcı / Mobil)                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      FRONTEND (Ön Yüz)                          │
│                    Next.js 15 + React 19                        │
│           Vercel / Railway üzerinde host ediliyor               │
└─────────────────────────────────────────────────────────────────┘
                              │
                       REST API İstekleri
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND (Arka Plan)                        │
│                   Node.js + Express.js                          │
│                     TypeScript ile yazılmış                     │
└─────────────────────────────────────────────────────────────────┘
          │                   │                    │
          ▼                   ▼                    ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────────┐
│ PostgreSQL  │      │    Redis    │      │  Elasticsearch  │
│  Veritabanı │      │    Cache    │      │     Arama       │
└─────────────┘      └─────────────┘      └─────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKGROUND WORKERS                           │
│              (Arka Plan İş Parçacıkları)                        │
│   - E-posta Gönderici                                           │
│   - SMS Gönderici                                               │
│   - Slot Üretici                                                │
│   - Hatırlatma Zamanlayıcısı                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Kullanılan Teknolojiler:

| Katman | Teknoloji | Açıklama |
|--------|-----------|----------|
| **Frontend** | Next.js 15 (nekst-cey-es) | React tabanlı modern web framework (freymvörk) |
| **Backend** | Node.js + Express (nod-cey-es + ekspres) | JavaScript sunucu tarafı çalışma ortamı |
| **Veritabanı** | PostgreSQL (postgre-es-kyu-el) | İlişkisel veritabanı sistemi |
| **Önbellek** | Redis (redis) | Bellek içi veri deposu, hızlı cache (keş) |
| **Arama** | Elasticsearch (elastik-sörç) | Tam metin arama motoru |
| **Kuyruk** | Bull (bul) | Redis tabanlı iş kuyruğu yöneticisi |
| **ORM** | Prisma (prizma) | Veritabanı erişim katmanı |

---

## 2. Karanlık Tema (Dark Theme)

### Nasıl Çalışıyor?

**Kısa açıklama:** Kullanıcı siteyi açtığında otomatik olarak karanlık tema gösterilir. İsteğe göre aydınlık temaya geçilebilir.

**Frontend Tarafı:**
- "next-themes" (nekst-tims) kütüphanesi kullanılıyor
- Kullanıcının sistem tercihine bakılıyor (telefon/bilgisayar karanlık modda mı?)
- Tema tercihi tarayıcının localStorage (lokal-storey) alanına kaydediliyor
- Sayfa yenilendiğinde kullanıcının son tercihi hatırlanıyor

**Backend Tarafı:**
- Kullanıcı giriş yaptığında tema tercihi PostgreSQL veritabanındaki `user_preferences` (yuzır-preferınsız) tablosuna kaydediliyor
- Farklı cihazlarda aynı tercih senkronize oluyor

**Veritabanı Yapısı:**
```
user_preferences (Kullanıcı Tercihleri Tablosu)
├── user_id        → Kullanıcı kimliği
├── theme          → 'dark' veya 'light'
├── language       → 'tr' veya 'en'
└── updated_at     → Son güncelleme tarihi
```

**CSS Değişkenleri:**
- Karanlık modda: Siyah arka plan (#06080C), yeşil vurgular (#A3E635)
- Aydınlık modda: Beyaz arka plan (#FFFFFF), yeşil vurgular (#84CC16)

---

## 3. Çoklu Dil Desteği (i18n)

### Nasıl Çalışıyor?

**Kısa açıklama:** Site hem Türkçe hem İngilizce kullanılabiliyor. URL yapısına göre dil otomatik değişiyor.

**Frontend Tarafı:**
- "next-intl" (nekst-intl) kütüphanesi kullanılıyor
- Çeviri dosyaları JSON (cey-son) formatında:
  - `messages/tr.json` → Türkçe (287 satır)
  - `messages/en.json` → İngilizce (284 satır)

**URL Yapısı:**
- `akran.shop/tr/` → Türkçe arayüz
- `akran.shop/en/` → İngilizce arayüz
- Varsayılan: Türkçe

**Backend Tarafı:**
- API yanıtlarında dil bilgisi `Accept-Language` (eksept-lengvic) header'ından okunuyor
- Hata mesajları, e-posta şablonları kullanıcının diline göre gönderiliyor
- Veritabanında `locale` (lokel) alanı tutuluyor

**Örnek Çeviriler:**
| Anahtar | Türkçe | İngilizce |
|---------|--------|-----------|
| `Hero.cta_primary` | Hemen Başla | Start Now |
| `FinalCTA.title` | Randevu kaosunu bitir | End the appointment chaos |
| `Navbar.login` | Giriş Yap | Login |

---

## 4. Randevu Alma Süreci

### Akış Diyagramı:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  1. Personel │ ──▶ │  2. Tarih   │ ──▶ │  3. Saat    │
│    Seçimi    │     │   Seçimi    │     │   Seçimi    │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                                               ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  6. Ödeme   │ ◀── │ 5. Bilgiler │ ◀── │ 4. Hizmet   │
│   Ekranı    │     │   Formu     │     │   Seçimi    │
└─────────────┘     └─────────────┘     └─────────────┘
       │
       ▼
┌─────────────┐     ┌─────────────┐
│  7. Fatura  │ ──▶ │  8. Onay    │
│  Görüntüle  │     │   Ekranı    │
└─────────────┘     └─────────────┘
```

### Backend API Endpoint'leri (End-poyntler):

**1. İşletme Bilgilerini Getir:**
```
GET /api/tenants/{slug}
→ İşletme adı, çalışma saatleri, iletişim bilgileri
```

**2. Personel Listesi:**
```
GET /api/tenants/{slug}/staff
→ Personel adları, uzmanlıkları, puanları, müsaitlik durumu
```

**3. Müsait Slotları Getir:**
```
GET /api/tenants/{slug}/slots?date=2026-01-15&staffId=1
→ O gün için boş zaman dilimleri
```

**4. Randevu Oluştur:**
```
POST /api/appointments
Body: { tenantId, staffId, serviceId, date, time, customer }
→ Randevu kaydedilir, onay kodu döner
```

### Veritabanı İşlemleri:

**PostgreSQL Tabloları:**

```
appointments (Randevular)
├── id              → Benzersiz randevu kimliği
├── tenant_id       → İşletme kimliği
├── staff_id        → Personel kimliği
├── service_id      → Hizmet kimliği
├── customer_id     → Müşteri kimliği
├── date            → Randevu tarihi
├── time            → Randevu saati
├── status          → 'pending', 'confirmed', 'cancelled', 'completed'
├── payment_status  → 'pending', 'paid', 'refunded'
├── created_at      → Oluşturulma tarihi
└── updated_at      → Son güncelleme

slots (Zaman Dilimleri)
├── id              → Slot kimliği
├── staff_id        → Personel kimliği
├── date            → Tarih
├── time            → Saat
├── status          → 'available', 'booked', 'blocked'
└── locked_until    → Kilitleme süresi (çift rezervasyon engeli)
```

### Çift Rezervasyon Engeli:

**Nasıl çalışıyor:**
1. Kullanıcı bir saat seçtiğinde o slot 5 dakikalığına **kilitlenir**
2. Redis'te `slot:lock:{slotId}` anahtarı oluşturulur
3. Başka biri aynı slotu seçmeye çalışırsa "Bu saat şu anda başka biri tarafından seçiliyor" mesajı görür
4. Ödeme tamamlanırsa slot kalıcı olarak "booked" (bukd - rezerve) olur
5. 5 dakika içinde ödeme yapılmazsa kilit açılır

---

## 5. Ödeme Sistemi

### Akış:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Kart Bilgisi│ ──▶ │   iyzico    │ ──▶ │  3D Secure  │
│   Girişi    │     │     API     │     │   Doğrulama │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │   Webhook   │
                                        │   Callback  │
                                        └─────────────┘
                                               │
                                               ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Fatura    │ ◀── │  Randevu    │ ◀── │   Ödeme     │
│  Oluşturma  │     │   Onayı     │     │   Başarılı  │
└─────────────┘     └─────────────┘     └─────────────┘
```

### Backend İşlemleri:

**1. Ödeme Başlatma:**
```
POST /api/payments/create
→ iyzico'ya istek gönderilir
→ 3D Secure sayfası URL'i döner
→ Kullanıcı banka sayfasına yönlendirilir
```

**2. Ödeme Sonucu (Webhook - veb-huk):**
```
POST /api/payments/callback
→ iyzico ödeme sonucunu bildirir
→ Başarılıysa randevu onaylanır
→ Fatura oluşturulur
→ Bildirimler gönderilir
```

**Veritabanı Tablosu:**
```
payments (Ödemeler)
├── id              → Ödeme kimliği
├── appointment_id  → Randevu kimliği
├── amount          → Tutar (kuruş cinsinden)
├── currency        → 'TRY'
├── provider        → 'iyzico'
├── provider_id     → iyzico işlem kimliği
├── status          → 'pending', 'success', 'failed', 'refunded'
├── card_last_four  → Kart son 4 hanesi
├── created_at      → Oluşturulma tarihi
└── completed_at    → Tamamlanma tarihi
```

### Güvenlik:
- Kart bilgileri backend'de saklanmıyor
- iyzico tokenization (tokınizasyon) sistemi kullanılıyor
- PCI DSS (pi-si-ay di-es-es) uyumluluğu iyzico tarafından sağlanıyor
- 3D Secure zorunlu (Türkiye'de yasal gereklilik)

---

## 6. Fatura Kesimi

### Akış:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Ödeme     │ ──▶ │   Worker    │ ──▶ │    PDF      │
│   Başarılı  │     │(İş Parçacığı)│     │  Oluşturma  │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │   AWS S3    │
                                        │   Depolama  │
                                        └─────────────┘
                                               │
               ┌───────────────────────────────┴───────────────────────────┐
               ▼                               ▼                           ▼
        ┌─────────────┐                 ┌─────────────┐             ┌─────────────┐
        │  E-posta    │                 │  Kullanıcı  │             │  İşletme    │
        │  Gönderimi  │                 │   Paneli    │             │   Paneli    │
        └─────────────┘                 └─────────────┘             └─────────────┘
```

### Backend İşlemleri:

**Fatura Worker (İş Parçacığı):**
- Ödeme başarılı olduğunda Bull kuyruğuna `invoice:generate` işi eklenir
- Worker PDF oluşturur (Puppeteer veya react-pdf kullanarak)
- PDF, AWS S3 (ey-dabılyu-es es-tri) bulut depolamasına yüklenir
- Fatura URL'i veritabanına kaydedilir

**Veritabanı Tablosu:**
```
invoices (Faturalar)
├── id              → Fatura kimliği
├── invoice_no      → Fatura numarası (seri-sıra)
├── appointment_id  → Randevu kimliği
├── tenant_id       → İşletme kimliği
├── customer_id     → Müşteri kimliği
├── subtotal        → Ara toplam (kuruş)
├── tax_rate        → KDV oranı (20)
├── tax_amount      → KDV tutarı
├── total           → Toplam tutar
├── pdf_url         → PDF dosya linki
├── status          → 'draft', 'sent', 'paid'
├── created_at      → Oluşturulma tarihi
└── sent_at         → E-posta gönderim tarihi
```

**Fatura İçeriği:**
- Fatura numarası (INV-2026010001 formatında)
- İşletme bilgileri (adı, adresi, vergi numarası)
- Müşteri bilgileri (ad, soyad, e-posta)
- Randevu detayları (tarih, saat, personel)
- Hizmet bilgileri (isim, süre, fiyat)
- KDV hesaplaması (%20)
- Toplam tutar
- Ödeme durumu

---

## 7. Bildirim Sistemi

### Genel Yapı:

```
┌─────────────────────────────────────────────────────────────────┐
│                    NOTIFICATION SERVICE                          │
│                   (Bildirim Servisi)                             │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│   E-POSTA   │       │     SMS     │       │  WHATSAPP   │
│  (SendGrid) │       │  (Twilio)   │       │  (Twilio)   │
└─────────────┘       └─────────────┘       └─────────────┘
```

### Background Workers (Arka Plan İş Parçacıkları):

**1. E-posta Gönderici (Email Worker):**
- Bull kuyruğundan `email:send` işlerini alır
- SendGrid (send-grid) API'si ile gönderir
- Şablon bazlı e-postalar (randevu onayı, hatırlatma, iptal)
- Her işletmenin kendi e-posta şablonu olabilir

**2. SMS Gönderici (SMS Worker):**
- Bull kuyruğundan `sms:send` işlerini alır
- Twilio (tvilyö) API'si ile gönderir
- Kısa ve öz mesajlar (karakter sınırı var)

**3. WhatsApp Gönderici (WhatsApp Worker):**
- Twilio WhatsApp Business API kullanır
- Zengin içerikli mesajlar (butonlu, resimli)
- Onaylanmış şablonlar gerekli (Meta politikası)

**4. Hatırlatma Zamanlayıcısı (Reminder Scheduler):**
- Her dakika çalışan cron (kron) işi
- Yaklaşan randevuları kontrol eder
- 24 saat ve 1 saat önce hatırlatma gönderir

### Bildirim Türleri:

| Olay | E-posta | SMS | WhatsApp |
|------|---------|-----|----------|
| Randevu onayı | ✅ | ✅ | ✅ |
| 24 saat önce hatırlatma | ✅ | ✅ | ✅ |
| 1 saat önce hatırlatma | ❌ | ✅ | ✅ |
| Randevu iptali | ✅ | ✅ | ✅ |
| Randevu değişikliği | ✅ | ✅ | ✅ |
| Ödeme başarılı | ✅ | ❌ | ❌ |
| Ödeme başarısız | ✅ | ✅ | ❌ |

### Veritabanı Tablosu:
```
notifications (Bildirimler)
├── id              → Bildirim kimliği
├── user_id         → Kullanıcı kimliği
├── type            → 'appointment_confirmed', 'reminder_24h', vb.
├── channel         → 'email', 'sms', 'whatsapp', 'push'
├── recipient       → Alıcı (e-posta, telefon)
├── subject         → Konu (e-posta için)
├── content         → İçerik
├── status          → 'pending', 'sent', 'delivered', 'failed'
├── provider_id     → 3. parti servis ID'si
├── error_message   → Hata mesajı (varsa)
├── created_at      → Oluşturulma tarihi
└── sent_at         → Gönderim tarihi
```

### WebSocket ile Anlık Bildirimler:

**Nasıl çalışıyor:**
1. Kullanıcı giriş yaptığında WebSocket (veb-soket) bağlantısı açılıyor
2. Socket.IO (soket-ay-o) kütüphanesi kullanılıyor
3. Her işletme kendi "odasına" (room) katılıyor
4. Yeni randevu geldiğinde anında ekranda bildirim çıkıyor

**Olaylar:**
- `new-appointment` → Yeni randevu bildirimi
- `appointment-cancelled` → İptal bildirimi
- `payment-received` → Ödeme bildirimi
- `reminder-sent` → Hatırlatma gönderildi

---

## 8. 9 Temel Özellik

### 8.1. Multi-tenant (Çok Kiracılı) Mimari

**Ne demek:** Tek sistem üzerinde birden fazla işletme bağımsız çalışır.

**Backend'de nasıl sağlanıyor:**
- Her API isteğinde `X-Tenant-Slug` header'ı kontrol edilir
- Tüm veritabanı sorguları `tenant_id` ile filtrelenir
- Prisma middleware (midilveyır) ile otomatik scope (skop) uygulanır
- İşletmeler birbirlerinin verilerini göremez

**Veritabanı Yapısı:**
```
tenants (İşletmeler)
├── id              → İşletme kimliği
├── name            → İşletme adı
├── slug            → URL için kısa isim (asil-berber)
├── sector          → Sektör (barber, restaurant, clinic)
├── settings        → JSON ayarlar
├── subscription_id → Abonelik kimliği
└── created_at      → Kayıt tarihi
```

---

### 8.2. RBAC (Rol Bazlı Erişim Kontrolü)

**Ne demek:** Kimlerin neyi görebileceği rollere göre belirlenir.

**Roller:**
| Rol | Yetkiler |
|-----|----------|
| **Owner (Sahip)** | Her şeyi yapabilir, ayarları değiştirebilir, personel ekleyebilir |
| **Staff (Personel)** | Sadece kendi takvimini görebilir, randevuları yönetebilir |
| **Guest (Müşteri)** | Randevu alabilir, kendi randevularını görebilir |

**Backend'de nasıl uygulanıyor:**
- Her endpoint (end-poynt) için gerekli rol tanımlı
- JWT (cey-dabılyu-ti) token'da kullanıcı rolü yazılı
- Middleware ile her istekte rol kontrolü yapılıyor
- Yetkisiz erişimde 403 Forbidden hatası dönüyor

---

### 8.3. Otomatik Slot Üretimi

**Ne demek:** Çalışma saatlerine göre randevu slotları otomatik oluşur.

**Backend Worker'ı:**
- Her gece 00:00'da çalışan cron işi
- Önümüzdeki 30 gün için slot üretir
- Personel müsaitlik saatlerini alır
- Hizmet sürelerine göre slotları böler
- İzin günlerini ve tatilleri çıkarır

**Algoritma:**
```
1. Personelin çalışma saatlerini al (09:00-18:00)
2. Hizmet süresine göre böl (30 dakika)
3. Sonuç: 09:00, 09:30, 10:00, ... 17:30
4. İzin günlerini çıkar
5. Mevcut randevuları çıkar
6. Kalan slotları "available" olarak kaydet
```

---

### 8.4. Çift Rezervasyon Engeli

**Ne demek:** Aynı personel, aynı saate iki randevu alamaz.

**Nasıl engelleniyor:**
1. **Pessimistic Locking (Kötümser Kilitleme):**
   - Slot seçildiğinde Redis'te kilit oluşturulur
   - 5 dakika boyunca başkası seçemez

2. **Database Transaction (Veritabanı İşlemi):**
   - Randevu kaydederken `SELECT FOR UPDATE` kullanılır
   - Eş zamanlı kayıtlarda sadece biri başarılı olur

3. **Conflict Check (Çakışma Kontrolü):**
   - Kayıt öncesi mevcut randevular kontrol edilir
   - Çakışma varsa 409 Conflict hatası döner

---

### 8.5. Time-off (İzin) ve Özel Günler

**Ne demek:** Personel izinleri ve tatil günleri sisteme girilir, o günler randevuya kapatılır.

**Veritabanı Tablosu:**
```
time_offs (İzinler)
├── id              → Kayıt kimliği
├── staff_id        → Personel kimliği
├── start_date      → Başlangıç tarihi
├── end_date        → Bitiş tarihi
├── type            → 'vacation', 'sick', 'personal', 'holiday'
├── note            → Açıklama
├── created_by      → Kim oluşturdu
└── created_at      → Oluşturulma tarihi
```

**Slot üretiminde:**
- Time-off kayıtları kontrol edilir
- O tarihler için slot üretilmez
- Mevcut slotlar varsa "blocked" yapılır

---

### 8.6. Bildirim Altyapısı

(Yukarıda detaylı anlatıldı - Bölüm 7)

**Kanallar:**
- E-posta (SendGrid)
- SMS (Twilio)
- WhatsApp (Twilio Business API)
- Push Notification (için Firebase Cloud Messaging)

---

### 8.7. Audit Log (Denetim Günlüğü)

**Ne demek:** Kim, neyi, ne zaman değiştirdi? Bunların kaydı tutulur.

**Veritabanı Tablosu:**
```
audit_logs (Denetim Kayıtları)
├── id              → Kayıt kimliği
├── tenant_id       → İşletme kimliği
├── user_id         → Kullanıcı kimliği
├── action          → 'CREATE', 'UPDATE', 'DELETE', 'LOGIN'
├── entity_type     → 'appointment', 'staff', 'service', 'rule'
├── entity_id       → İlgili kaydın kimliği
├── old_value       → Önceki değer (JSON)
├── new_value       → Yeni değer (JSON)
├── ip_address      → IP adresi
├── user_agent      → Tarayıcı bilgisi
└── created_at      → İşlem zamanı
```

**Neler loglanıyor:**
- Randevu oluşturma, iptal, değişiklik
- Kural ve ayar değişiklikleri
- Personel ekleme/silme
- Giriş/çıkış işlemleri
- Fiyat değişiklikleri

---

### 8.8. Raporlama

**Ne demek:** İşletme performansını gösteren istatistikler ve grafikler.

**API Endpoint'leri:**
```
GET /api/reports/dashboard
→ Genel özet (bugünkü randevular, gelir, doluluk)

GET /api/reports/occupancy?period=weekly
→ Haftalık doluluk oranları

GET /api/reports/revenue?start=2026-01-01&end=2026-01-31
→ Gelir raporu

GET /api/reports/staff-performance
→ Personel bazlı performans

GET /api/reports/cancellations
→ İptal oranları ve nedenleri
```

**Hesaplanan Metrikler:**
- Günlük/haftalık/aylık randevu sayısı
- Doluluk oranı (%)
- Ortalama randevu süresi
- İptal oranı
- No-show (gelmeyen) oranı
- Personel bazlı gelir
- En popüler hizmetler
- Yoğun saatler

---

### 8.9. Yapay Zeka Asistanı (Beta)

**Ne demek:** Sistem verileri analiz edip önerilerde bulunur.

**Nasıl çalışıyor:**
1. Geçmiş randevu verilerini analiz eder
2. Kalıpları tespit eder (Salı öğleden sonra yoğun)
3. Öneriler sunar (15 dakika buffer ekle)
4. Tahmini doluluk hesaplar

**Kullanılan Teknoloji:**
- OpenAI GPT-4 API
- Haftalık veri özetleri oluşturulur
- AI'dan öneri istenir
- Öneriler dashboard'da gösterilir

**Örnek Öneriler:**
- "Salı günleri öğleden sonra yoğunluk %85. Ek personel planlaması öneriyorum."
- "Cuma 17:00-18:00 arası boş kalma eğilimi var. İndirimli kampanya düşünebilirsiniz."
- "Ahmet usta'nın ortalama hizmet süresi 35 dakika, slot aralığını genişletmenizi öneriyorum."

---

## 9. Final CTA Neden Var?

### CTA Ne Demek?
**Call To Action (Kol Tu Akşın)** = Harekete Çağrı

Kullanıcıyı bir aksiyon almaya teşvik eden butonlar/bölümler.

### Sayfanın Sonunda Neden Var?

**1. Tüm bilgiyi aldıktan sonra karar anı:**
- Kullanıcı sayfayı baştan sona okudu
- Özellikleri, fiyatları, referansları gördü
- Artık karar verme zamanı

**2. Son izlenim etkisi (Recency Effect):**
- İnsanlar son gördüklerini daha iyi hatırlar
- Sayfa sonundaki mesaj akılda kalır

**3. Dönüşüm oranını artırma:**
- Pazarlamada "conversion rate" (konvörjın reyt) denilen oran
- Ne kadar çok kişi "Ücretsiz Dene" butonuna tıklarsa o kadar iyi

**4. İkna döngüsünü tamamlama:**
- AIDA modeli: Attention (Dikkat) → Interest (İlgi) → Desire (İstek) → Action (Aksiyon)
- Final CTA "Action" aşaması

### Bölümdeki Elemanlar:

| Eleman | Amacı |
|--------|-------|
| "Randevu kaosunu bitir" | Acı noktasını hatırlat |
| "Kuralları tanımla..." | Çözümü özetle |
| "Ücretsiz Dene" butonu | Ana aksiyon |
| "15 Dakika Demo" butonu | Alternatif (karar veremeyenler için) |
| "Kurulum dakikalar içinde" | Engeli kaldır (kolay başlangıç) |

---

## 10. Aylık Ödeme ve Abonelik

### Planlar:

| Plan | Aylık | Yıllık | Tasarruf |
|------|-------|--------|----------|
| **Starter** | ₺299 | ₺2.990 | ₺598 (%17) |
| **Professional** | ₺699 | ₺6.990 | ₺1.398 (%17) |
| **Enterprise** | Özel | Özel | Görüşmeye bağlı |

### Her Planda Neler Var?

**Starter (Başlangıç):**
- 3 personele kadar
- 1 şube
- Aylık 500 randevu
- SMS hatırlatma
- Temel raporlama
- E-posta desteği

**Professional (Profesyonel) - En Popüler:**
- 15 personele kadar
- 3 şubeye kadar
- Sınırsız randevu
- WhatsApp entegrasyonu
- Gelişmiş raporlar
- Öncelikli destek
- API erişimi (temel)

**Enterprise (Kurumsal):**
- Sınırsız personel
- Sınırsız şube
- Özel API entegrasyonları
- SLA garantisi (uptime %99.9)
- Dedicated hesap yöneticisi
- Özel özellik geliştirme
- Kurumsal fatura (şirket içi ödeme)

### Ödeme Akışı:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Plan Seçimi │ ──▶ │ Kayıt Formu │ ──▶ │  14 Gün     │
│             │     │             │     │ Ücretsiz    │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                                               ▼ (14 gün sonra)
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Aktif     │ ◀── │   iyzico    │ ◀── │ Kart Bilgisi│
│  Abonelik   │     │  Düzenli    │     │   Kayıt     │
└─────────────┘     │   Ödeme     │     └─────────────┘
                    └─────────────┘
```

### Subscription (Sübskripşın) Yönetimi:

**Backend nasıl yönetiyor:**

1. **Abonelik Oluşturma:**
   - Kullanıcı kayıt olduğunda `subscriptions` tablosuna kayıt eklenir
   - İlk 14 gün `status: 'trial'` olarak işaretlenir
   - Deneme bitiş tarihi kaydedilir

2. **Otomatik Ödeme:**
   - Deneme bitiminde kart bilgisi istenir
   - iyzico abonelik API'si ile düzenli ödeme kurulur
   - Her ay otomatik ücretlendirme yapılır

3. **Fatura Oluşturma:**
   - Ödeme başarılı olunca fatura kesilir
   - E-posta ile gönderilir
   - Dashboard'dan indirilebilir

4. **Plan Yükseltme/Düşürme:**
   - Kullanıcı istediği zaman plan değiştirebilir
   - Fark hesaplanır (prorate)
   - Yeni dönemden itibaren yeni plan geçerli olur

5. **İptal:**
   - Kullanıcı dönem sonuna kadar kullanmaya devam eder
   - Sonraki ödeme alınmaz
   - Veriler 30 gün daha saklanır

### Veritabanı Tabloları:

```
subscriptions (Abonelikler)
├── id              → Abonelik kimliği
├── tenant_id       → İşletme kimliği
├── plan_id         → Plan kimliği
├── status          → 'trial', 'active', 'cancelled', 'expired'
├── billing_period  → 'monthly', 'yearly'
├── current_period_start → Dönem başlangıcı
├── current_period_end   → Dönem bitişi
├── trial_ends_at   → Deneme bitiş tarihi
├── cancelled_at    → İptal tarihi
└── created_at      → Oluşturma tarihi

subscription_invoices (Abonelik Faturaları)
├── id              → Fatura kimliği
├── subscription_id → Abonelik kimliği
├── amount          → Tutar
├── status          → 'paid', 'pending', 'failed'
├── period_start    → Dönem başı
├── period_end      → Dönem sonu
├── pdf_url         → Fatura PDF linki
├── paid_at         → Ödeme tarihi
└── created_at      → Oluşturma tarihi
```

---

## 📊 Sistem Özeti

### Çalışan Servisler:

| Servis | Teknoloji | Amaç |
|--------|-----------|------|
| **Frontend** | Next.js 15 | Kullanıcı arayüzü |
| **Backend API** | Node.js + Express | İş mantığı |
| **PostgreSQL** | v16 | Ana veritabanı |
| **Redis** | v7 | Cache + Kuyruk |
| **Elasticsearch** | v8 | Hızlı arama |
| **Email Worker** | Bull + SendGrid | E-posta gönderimi |
| **SMS Worker** | Bull + Twilio | SMS gönderimi |
| **WhatsApp Worker** | Bull + Twilio | WhatsApp mesajları |
| **Slot Generator** | Cron Job | Günlük slot üretimi |
| **Reminder Scheduler** | Cron Job | Hatırlatma zamanlama |
| **Invoice Generator** | Bull + Puppeteer | PDF fatura oluşturma |

### Deployment (Dağıtım):

- **Frontend:** Vercel veya Railway
- **Backend:** Railway veya DigitalOcean
- **Database:** Railway PostgreSQL veya Supabase
- **Redis:** Upstash veya Railway
- **Dosya Depolama:** AWS S3 veya Cloudflare R2

---

## 🎤 Birine Anlatırken Kullanabileceğin Özet:

> "AKRAN, işletmeler için geliştirdiğimiz modern bir randevu yönetim platformu. Next.js frontend, Node.js backend ve PostgreSQL veritabanı kullanıyoruz. Multi-tenant mimari sayesinde tek sistem üzerinde binlerce işletme bağımsız çalışabiliyor. Redis ile slot kilitleme yaparak çift rezervasyonu engelliyoruz. Background worker'lar ile e-posta, SMS ve WhatsApp bildirimleri gönderiyoruz. iyzico entegrasyonu ile güvenli ödeme alıyoruz. Elasticsearch ile hızlı arama yapılabiliyor. Sistem Türkçe ve İngilizce destekliyor, karanlık tema mevcut. Aylık abonelik modeliyle çalışıyoruz - Starter, Professional ve Enterprise planlarımız var."

---

*Bu döküman 15 Ocak 2026 tarihinde oluşturulmuştur.*
