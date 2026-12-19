# 🚀 DeepSlide

**"Siz konuşun, sunumunuz sizi takip etsin."**

DeepSlide, sunum yaparken slayt değiştirmek için kumanda, fare veya klavye kullanma derdini ortadan kaldıran **yapay zeka ve ses kontrollü** bir sunum platformudur.

Siz sadece anlatmak istediğiniz konuyu doğal bir şekilde konuşursunuz; DeepSlide söylediklerinizi anlık olarak dinler, neyden bahsettiğinizi anlar ve ilgili slaytı akıcı bir geçişle ekrana getirir.

🔗 **[Canlı Demo](https://deepslide.1takimstartuplar.com/)** · **[Lisans (BSL 1.1)](LICENSE)**

---

## 🤔 Ne İşe Yarar?

Klasik sunumlarda konuşmacı sık sık *"Bir sonraki slayta geçebilir miyiz?"* demek zorunda kalır veya elindeki kumandaya odaklanıp anlatım akışını kaybeder.

**DeepSlide bu sorunu şöyle çözer:**
- Sunumunuzun kontrolü elinizde değil, **sesinizde** olur.
- Slaytlar arasında ileri-geri atlamak için konunun sırasına bağlı kalmazsınız; izleyiciden gelen bir soruya yanıt verirken o konudan bahsettiğiniz anda ilgili slayt otomatik açılır.
- Görsel ve sunum dosyalarınızı tek tek etiketlemenize gerek kalmaz; yapay zeka her slaytı inceleyip anahtar kelimeleri sizin yerinize çıkarır.

### Kimler İçin Uygun?
- **Öğretmenler ve akademisyenler:** Ders anlatırken tahtadan veya anlatımdan kopmadan slaytları yönetmek için.
- **Konuşmacılar ve eğitmenler:** Sahne üzerinde kumanda taşımadan daha doğal ve akıcı sunumlar yapmak için.
- **Girişimciler ve ekipler:** Yatırımcı sunumlarında ve toplantılarda soru-cevap kısmını hızlı ve etkileyici yönetmek için.
- **İçerik üreticileri:** Sunumlarını kaydedip otomatik özet, alt yazı ve paylaşılabilir bağlantılar üretmek için.

---

## 🔄 Nasıl Çalışır?

1. **Sunumunuzu hazırlayın:** Görsellerinizi veya PPTX dosyanızı yükleyin, isterseniz sunum sihirbazıyla sıfırdan oluşturun.
2. **Yapay zeka slaytları analiz etsin:** Sistem her slaytın ne hakkında olduğunu anlar ve otomatik olarak tetikleyici anahtar kelimeler üretir (isterseniz düzenleyebilirsiniz).
3. **Konuşmaya başlayın:** Sunum modunda mikrofonunuzu açın. Konuştuğunuz kelimeler eşleştikçe ilgili slayt yumuşak yakınlaştırma ve kaydırma efektleriyle ekrana gelir.
4. **İzleyicilerle etkileşim kurun ve paylaşın:** Canlı alt yazı açın, QR kod ile quiz başlatın, sunumunuzu kaydedip özetini ve paylaşım bağlantısını gönderin.

---

## ✨ Neler Yapabilir?

### 🎙️ Sesle Kontrol ve Akıcı Sunum Deneyimi
- **Konuşmaya göre otomatik geçiş:** Söylediğiniz anahtar kelimeleri ve ifadeleri yakalayarak ilgili slaytı anında açar.
- **Sınırsız tuval (Infinite Canvas):** Klasik slayt geçişleri yerine Prezi tarzı yakınlaştırma ve kaydırma animasyonlarıyla dinamik anlatım.
- **Konuşmacı notları ve prova modu:** Sunum öncesinde prova yapıp hazırlık düzeyinizi ve akışınızı kontrol etme imkanı.

### 🤖 Yapay Zeka Desteği
- **Otomatik anahtar kelime çıkarımı:** Yüklediğiniz görsellerin içeriğini analiz edip uygun anahtar kelimeleri otomatik önerir.
- **Bulut veya yerel yapay zeka:** İsterseniz Google Gemini gibi bulut modellerini, isterseniz Ollama üzerinden bilgisayarınızda çalışan yerel modelleri kullanabilirsiniz.
- **Sunum sihirbazı:** Konu ve taslak bilgilerinden hızlıca sunum yapısı oluşturmaya yardımcı olur.
- **Otomatik özet:** Sunum bittiğinde konuşmalarınızdan öne çıkan noktaları özetleyip e-posta ile paylaşmanızı kolaylaştırır.

### 👥 İzleyici Etkileşimi
- **Canlı alt yazı:** Konuşmalarınızı gerçek zamanlı olarak ekranda yazılı gösterir (TR/EN).
- **AI destekli quiz / yarışma:** Slayt içeriğinden otomatik sorular üretir; izleyiciler **QR kod** okutarak telefonlarından canlı katılabilir.

### 🎥 Kayıt, Paylaşım ve Analiz
- **Sunum kaydı:** Tarayıcı üzerinden sunumunuzu kaydedip bağlantı ile paylaşabilirsiniz.
- **Klip ve dikey dışa aktarım:** Sunumdan paylaşılabilir kısa kesitler ve sosyal medya uyumlu dikey çıktılar oluşturmaya yönelik altyapı.
- **Canlı yayın desteği:** LiveKit altyapısı ile yayın odaklı akışlar.
- **Arşiv ve analizler:** Geçmiş sunumlarınızı ve sunum performans istatistiklerinizi tek yerden takip edebilirsiniz.

---

## 🛠️ Kullanılan Teknolojiler

| Alan | Teknolojiler |
| --- | --- |
| **Arayüz ve Framework** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, shadcn/ui |
| **Animasyon ve Durum Yönetimi** | Motion, Zustand |
| **Veritabanı ve Kimlik Doğrulama** | Firebase (Auth, Firestore) |
| **Yapay Zeka** | Google Gemini (`@google/genai`), OpenAI SDK, Ollama (yerel modeller) |
| **Ses ve Alt Yazı** | Web Speech API / sunucu destekli konuşma işleme |
| **Dosya, Medya ve Yayın** | Cloudflare R2 (`@aws-sdk/client-s3`), CloudConvert (PPTX), LiveKit |
| **Ödeme Altyapısı** | iyzico, Stripe |
| **Test** | Playwright (E2E), Vitest |

---

## 💻 Kendi Bilgisayarınızda Çalıştırma

### Gereksinimler
- **Node.js** (18 veya üzeri önerilir)
- **npm**

### Kurulum Adımları

```bash
# 1. Repoyu indirin
git clone https://github.com/EmrePirinc/DeepSlide.git
cd DeepSlide

# 2. Bağımlılıkları yükleyin
npm install

# 3. Geliştirme sunucusunu başlatın
npm run dev
```

Uygulama varsayılan olarak `http://localhost:3000` adresinde açılır.

> **Not:** Firebase Admin, ödeme (iyzico) ve e-posta (Resend) gibi harici servislerin çalışması için `.env.local` dosyasına ilgili anahtarların eklenmesi gerekir. Adım adım kurulum detayları için [SETUP_CHECKLIST.md](SETUP_CHECKLIST.md) dosyasına göz atabilirsiniz.

### Faydalı Komutlar

```bash
npm run dev        # Geliştirme sunucusu
npm run build      # Production derlemesi
npm run start      # Production sunucusu
npm run lint       # Kod kontrolü (ESLint)
npm run type-check # TypeScript tip kontrolü
npm run test:e2e   # Uçtan uca testler (Playwright)
```

---

## 📄 Lisans

Bu proje **Business Source License 1.1 (BSL 1.1)** ile lisanslanmıştır.

- Kodu inceleyebilir, öğrenebilir ve ticari olmayan amaçlarla kullanabilirsiniz.
- Lisans kapsamında rakip bir ticari sunum servisi / AI sunum servisi olarak sunulması yasaktır.
- `2030-04-08` tarihinde lisans otomatik olarak **Apache License 2.0**'a dönüşür.

Tüm detaylar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.

---

© 2026 Emre Pirinc
