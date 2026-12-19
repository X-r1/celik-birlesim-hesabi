# Çelik birleşim hesabı

### 👉 [Hesaplayıcıyı aç: x-r1.github.io/celik-birlesim-hesabi](https://x-r1.github.io/celik-birlesim-hesabi/)

Bağlantıya tıklaman yeterli; kurulum ya da üyelik gerekmez, telefonda da çalışır.

Tarayıcıda çalışan, tek dosyalık bir çelik birleşim hesaplayıcısı. EN 1993-1-8 (Eurocode 3) veya ÇYTHYE / AISC 360 (YDKT) ile kapasite ve kullanım oranı verir.

## Sekmeler

- **Bulon grubu:** Eksantrik yükte en çok zorlanan bulon. Elastik yöntem veya ani dönme merkezi (ICR) ile hesaplanır. Ezilme tipi ya da sürtünme tipi birleşim seçilebilir. Bulonlar düzenli ızgarada veya serbest dizilimde yerleştirilebilir. Blok yırtılma ve net kesit kontrolleri yapılır, en ekonomik dizilim otomatik bulunabilir.
- **Kaynak grubu:** Köşe kaynağı grubu (C, ‖, =, □, L, |). Düzlem içi ve düzlem dışı yüklerle çalışır.
- **Pimli birleşim:** Çatal tipi birleşim. Pim kesmesi, levhaların ezilmesi, pim eğilmesi ve bunların birleşik kontrolü yapılır (EN 1993-1-8 Tablo 3.10).
- **Alın levhası:** Moment birleşimi. Bulon sıralarına gelen çekme hesaplanır, levha T-parça yöntemiyle kontrol edilir ve kanırtma bu yöntemle hesaba girer.
- **Taban plakası:** Beton basınç bölgesi, plaka kalınlığı, ankraj çekmesi, beton koni kopması ve kesme kontrolleri.

Her sekmede yük kombinasyonları tablosu ve kopyalanabilir bir hesap özeti bulunur.

## Kullanım

Yukarıdaki bağlantıdan doğrudan kullanabilirsin. İstersen `index.html` dosyasını indirip tarayıcıda da açabilirsin; kurulum gerekmez.

## Kapsam dışı

- Alın levhasında kolon tarafı kontrolleri yapılmaz.
- Ankrajlarda beton kenarına yakınlık etkisi, sıyrılma (pull-out) ve yarılma hesaba katılmaz.
- Kaynakta ana metal kontrolü yapılmaz.
- TBDY 2018 kapasite tasarımı kuralları uygulanmaz.

Kapsam dışı kalan diğer konular sayfanın "Kapsam dışı" bölümlerinde listelenmiştir.

## Uyarı

Bu araç ön boyutlandırma ve kontrol amaçlıdır. Uygulamaya giren bir birleşim, yetkili bir inşaat mühendisi tarafından ilgili yönetmeliğe göre doğrulanmalıdır.
