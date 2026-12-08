# Hava istasyonu web paneli

Okul hava istasyonunun Supabase'e yazdığı verileri tarayıcıda gösterir:
anlık sıcaklık/nem/rüzgâr/yağış, 24 saat–7 gün grafikleri, son tahmin,
toprak nemi, sulama kararları ve cihazların son görülme zamanı.

## Açmak
`index.html` dosyasına çift tıklayın (Chrome/Edge). Sayfa her dakika yenilenir.

## Ayar
`ayarlar.js` Supabase adresini ve **publishable** (yalnız okuma) anahtarı tutar.
Yoksa `ayarlar.example.js` dosyasını `ayarlar.js` adıyla kopyalayıp doldurun.
Gizli (secret / service_role) anahtar buraya YAZILMAZ.

## Supabase'e ulaşılamazsa
Sayfa kırmızı uyarı verir ve **ÖRNEK VERİ** gösterir. Örnek veri gerçek ölçüm
değildir; rapora veya jüriye gerçek veri gibi sunulmaz.

## İnternette yayınlamak (isteğe bağlı)
Klasör olduğu gibi statik bir siteye (Netlify Drop, GitHub Pages, Vercel)
yüklenebilir. Publishable anahtar okuma yetkisiyle sınırlıdır; yine de
siteyi herkese açmadan önce öğretmenle karar verin.
