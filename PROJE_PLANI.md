# Cansız Manken Fotoğrafından Gerçek Mankenli Stüdyo Görseline Dönüşüm (SaaS) — Ürün ve Teknik Yol Haritası

Bu doküman, e-ticaret ürün görsellerini **cansız manken (ghost mannequin)** çekimlerinden, **gerçek mankenle stüdyo ortamında çekilmiş gibi** fotogerçekçi çıktılara dönüştüren bir yapay zeka platformunun (aylık üyelik modeliyle) uçtan uca tasarımını özetler.

## 1) Ürün Vizyonu

Amaç: Kullanıcının yüklediği kıyafet fotoğraflarını, beden oranları gerçekçi, farklı etnik görünüm ve poz seçeneklerine sahip **50 farklı sanal manken** üzerinde, tutarlı ışık/stüdyo estetiğiyle üretmek.

### Hedef kullanıcılar
- Butik ve orta ölçekli e-ticaret satıcıları
- Moda markaları (katalog üretim maliyeti yüksek olanlar)
- Ajanslar ve içerik stüdyoları

### Temel değer önerisi
- Geleneksel çekime göre daha düşük maliyet ve daha hızlı üretim
- Tek üründen çoklu model/poz varyantı
- Ürün detayının ve beden oranının korunması

## 2) MVP (İlk 8-12 Hafta)

### MVP özellikleri
1. Görsel yükleme (JPG/PNG/WebP)
2. Otomatik kıyafet segmentasyonu
3. 10 sanal manken seçeneği (MVP’de 50 yerine 10 ile başla)
4. 3 stüdyo arkaplanı + ışık preset’i
5. 1024x1024 ve 1536x2048 çıktı
6. Kuyruk tabanlı işleme ve indirme
7. Abonelik: Basic/Pro paketleri

### MVP kalite kriterleri
- Kumaş dokusunun korunması
- Dikiş/logo/print kaybının minimum olması
- Deforme kol-bacak/ellerin düşük oranı
- Ürün rengi sapmasının kontrolü (Delta E takip metriği)

## 3) Teknik Mimari (Öneri)

### 3.1 Genel bileşenler
- **Frontend:** Next.js + Tailwind
- **Backend API:** FastAPI veya NestJS
- **Worker katmanı:** GPU kuyruk işleyicileri (Celery/RQ/Temporal)
- **Depolama:** S3 uyumlu obje depolama
- **DB:** PostgreSQL
- **Ödeme:** Stripe
- **Kimlik:** Clerk/Auth0/Supabase Auth

### 3.2 Üretim (Inference) hattı
1. Girdi doğrulama ve arka plan analizi
2. Kıyafet parsing + maskeleme (segmentation)
3. Pose/beden uyarlama (garment warping)
4. Diffusion tabanlı üretim (ControlNet/IP-Adapter + inpainting)
5. Detay koruma/refiner geçişi
6. Otomatik kalite skoru (blur, artifact, renk, anatomi)
7. Sonuçların kullanıcıya sunumu

### 3.3 Model stratejisi
- Temel model: SDXL tabanlı üretim hattı
- Kontrol sinyalleri: Pose map, depth, edge map
- Kimlik/ürün koruma: referans odaklı conditioning (IP-Adapter)
- Sonradan artırma: LoRA/adapter ile moda-domain iyileştirmesi

## 4) “50 Farklı Manken” Tasarımı

### Önerilen parametrik model havuzu
- Cinsiyet sunumu: kadın/erkek/unisex
- Boy aralıkları: kısa/orta/uzun
- Beden yapıları: XS–XXL oranlarını temsil eden gerçekçi antropometrik aralıklar
- Ten/saç/stil çeşitliliği
- Poz kütüphanesi: önden, 45°, profil, yürüyüş, detay pozu

> İlk sürümde 50 tam profil yerine “10 ana profil x 5 varyasyon” yaklaşımı kalite kontrolünü kolaylaştırır.

## 5) Eğitim ve Veri Gereksinimleri

### Veri tipleri
- Cansız manken ürün fotoğrafları
- Gerçek manken stüdyo fotoğrafları
- Ürün-bölge etiketleri (üst, alt, elbise, dış giyim)
- Poz/iskelet etiketleri

### Kritik nokta
- Telif ve model izinleri net olmalı
- Ticari kullanım lisansları doğrulanmalı
- Marka logo/ürün taklidi ihlali tetiklenmemeli

## 6) Yasal ve Etik Çerçeve (Mutlaka)

- Kullanıcı sözleşmesinde “üretilen görsel sentetiktir” maddesi
- Uygunsuz/yanıltıcı kullanım için içerik politikası
- Platforma yüklenen görseller için KVKK/GDPR uyumu
- Mümkünse output metadata/watermark politikası

## 7) Abonelik ve Fiyatlandırma Örneği

- **Starter:** Aylık 300 üretim, sınırlı model/çözünürlük
- **Growth:** Aylık 2.000 üretim, tüm model havuzu
- **Scale:** Özel kota, API erişimi, öncelikli kuyruk

Ek gelir:
- Kredi bazlı ekstra üretim
- Kurumsal beyaz etiket (white-label)

## 8) Operasyonel Metrikler

- Üretim başına GPU maliyeti
- Ortalama üretim süresi (p50/p95)
- Başarılı üretim oranı
- Tekrar üretim (regeneration) oranı
- İptal/iadeye etkisi (müşteri KPI)

## 9) Uygulama Yol Haritası

### Faz 1 (0-2 ay)
- MVP arayüz + yükleme + temel üretim pipeline
- 10 model profili
- Stripe abonelik

### Faz 2 (2-4 ay)
- Model havuzunu 50 profile çıkarma
- Daha iyi pose kontrolü
- Marka bazlı style preset’ler

### Faz 3 (4-6 ay)
- API ürünü
- Toplu üretim (bulk)
- Otomatik A/B varyant üretimi

## 10) Hızlı Başlangıç (Pratik Öneri)

1. Önce “tek kategori” seç (ör. kadın üst giyim)
2. 500-2.000 kaliteli örnekle domain validasyonu yap
3. En iyi 2-3 pipeline’ı karşılaştır (kalite + maliyet)
4. Sadece kalite eşiğini geçen çıktıları kullanıcıya göster
5. İlk müşterilerden geri bildirimle model havuzunu genişlet

---

## Sonuç

Bu fikir teknik olarak yapılabilir ve ticari olarak güçlüdür. Başarı için en kritik faktörler:
- Ürün detayını bozmadan fotogerçekçilik,
- Beden/poz gerçekçiliği,
- Hızlı ve öngörülebilir GPU maliyeti,
- Yasal/etik çerçevenin en baştan doğru kurulmasıdır.

## 11) Tam Olarak Nasıl Başlamalısın? (İlk 30 Gün)

Aşağıdaki plan, tek başına veya küçük bir ekiple en hızlı şekilde doğrulama yapman için tasarlandı.

### Gün 1-3: Nişi daralt ve başarı kriterini yaz
- Sadece **tek ürün kategorisi** seç: ör. kadın tişört.
- Başarı ölçütü tanımla:
  - Çıktıların en az %70’i “kullanıma hazır” olsun.
  - Üretim süresi görsel başına < 60 sn.
  - Renk sapması kabul edilebilir aralıkta kalsın.
- 20 örnek ürün görseli topla (farklı açı ve kalite seviyeleriyle).

### Gün 4-7: Basit prototip (no-code'a yakın)
- Basit bir arayüz kur (tek sayfa yükleme + sonuç gösterimi).
- Arka planda hazır bir diffusion pipeline bağla (SDXL + ControlNet + inpainting).
- Başlangıçta sadece 3 model profili kullan (50 değil).
- Çıktıları otomatik klasörleyip karşılaştırmalı inceleme ekranı oluştur.

### Gün 8-14: Kalite iyileştirme döngüsü
- Her çıktı için şu 5 etiketi işaretle:
  1. Anatomi doğru mu?
  2. Kumaş detayı korundu mu?
  3. Logo/yazı bozuldu mu?
  4. Renk doğru mu?
  5. Genel e-ticaret uygunluğu var mı?
- Kötü çıktılardan “hata havuzu” oluştur, prompt/pipeline’ı buna göre güncelle.
- En çok hatalı 2 alanı hedefleyip iterasyon yap (ör. eller ve yaka bölgesi).

### Gün 15-21: Ödeme ve üyelik altyapısı
- Stripe ile 2 paket aç:
  - Basic: aylık düşük kota
  - Pro: daha yüksek kota + öncelikli kuyruk
- Kullanıcı paneline kalan kredi/kota göstergesi ekle.
- Görsel işleme kuyruğu koy (senkron bekletme yerine async işleme).

### Gün 22-30: Pilot müşteri ve gerçek geri bildirim
- 3-5 butik/e-ticaret satıcısına pilot erişim ver.
- Onlardan şu metrikleri iste:
  - “Gerçek çekim yerine kullanırım” oranı
  - Düzenleme ihtiyacı (Photoshop sonrası)
  - Ürünü yayına alma süresi
- Gelen veriye göre 50 model havuzuna geçiş planını netleştir.

## 12) Başlangıç Teknoloji Seti (Pratik)

- Frontend: Next.js
- Backend: FastAPI
- Kuyruk: Celery + Redis
- Depolama: S3
- Veritabanı: PostgreSQL
- Ödeme: Stripe
- Model tarafı: SDXL + ControlNet + IP-Adapter (MVP düzeyi)

> Hedefin önce “mükemmel teknoloji” değil, **ölçülebilir kaliteye ulaşan çalışan akış** olmalı.

## 13) Gün 1 — Birlikte Başlangıç Planı (Bugün Yapılacaklar)

Bugünkü hedef: **“Ne yapacağın net, ölçülebilir ve yarın devam edilebilir”** bir temel kurmak.

### 13.1 Gün sonu çıktıları (Done tanımı)
Gün sonunda elinde şunlar olmalı:
- Net niş: `kadın tişört` (ilk validasyon kategorisi)
- Başarı metrikleri dokümanı (v0.1)
- 20 örnek görselden oluşan ilk mini veri seti
- Basit klasör yapısı ve isimlendirme standardı

### 13.2 Saat bazlı görev planı (toplam ~6-8 saat)

#### Blok A (60-90 dk): Niş ve sınırlar
- Tek kategori seçimini kilitle: kadın tişört.
- Kapsam dışı öğeleri yaz:
  - Elbise, mont, çok katmanlı kombin yok
  - Aksesuar odaklı çekimler yok
- Neden bu kategori?
  - Kumaş/kalıp dönüşümü nispeten daha yönetilebilir
  - Hızlı kalite karşılaştırması yapılabilir

#### Blok B (90 dk): Başarı metriği kartı
Aşağıdaki metrik kartını doldur:
- Kullanıma hazır çıktı oranı: hedef %70+
- Ortalama üretim süresi: hedef <60 sn/görsel
- Renk tutarlılığı: “insan gözünde belirgin sapma yok” (MVP gözlemsel)
- Anatomik hata oranı: hedef <%15
- Manuel rötuş ihtiyacı: hedef <%30

#### Blok C (120 dk): Veri toplama (20 görsel)
- 20 adet kaynak görsel topla ve etikete ayır:
  - 8 adet iyi kalite (düz açı/iyi ışık)
  - 8 adet orta kalite
  - 4 adet zor örnek (kırışık, düşük ışık, perspektif sorunlu)
- Her görsel için kısa not ekle:
  - Kumaş tipi
  - Baskı/logo var mı?
  - Olası risk (yaka, kol, desen kaybı)

#### Blok D (45 dk): Klasör standardı
Önerilen yapı:
- `data/day1/raw/`
- `data/day1/selected/`
- `data/day1/notes.csv`
- `outputs/day1/`

Dosya isim şablonu:
- `TSHIRT_{id}_{quality}_{angle}.jpg`
- Örnek: `TSHIRT_007_mid_front.jpg`

#### Blok E (45-60 dk): Gün 1 değerlendirme
- En riskli 5 görseli işaretle (nedenleriyle).
- “Yarın prototipe girilecek ilk 10 görsel” listesini çıkar.
- 1 sayfalık özet yaz:
  - Ne iyi gitti?
  - Nerede zorlandın?
  - Yarın hangi teknik deneme yapılacak?

### 13.3 Bugün senden istediğim net aksiyon
1. Kategoriyi **kadın tişört** olarak kilitle.
2. 20 görseli topla ve isimlendirme standardına göre düzenle.
3. `notes.csv` içine her görsel için 1 satır kalite notu ekle.
4. En iyi 10 görseli seçip “Gün 2 prototip seti” olarak ayır.

### 13.4 Hazır şablon (notes.csv sütunları)
- `image_name`
- `quality_level` (high/mid/hard)
- `fabric_type`
- `logo_or_text` (yes/no)
- `risk_note`
- `selected_for_day2` (yes/no)

> Eğer istersen bir sonraki adımda sana **Gün 2 için birebir prompt + pipeline deneme planı** da çıkarayım.
