# Hava istasyonu web paneli

Hava istasyonunun Supabase'e yazdığı ölçümleri sekmeler halinde gösterir: özet,
sıcaklık ve nem, rüzgâr, yağış, basınç, günlük özet, tahmin ve sulama, cihaz
durumu ve tüm kayıtlar (CSV indirme). Çiy noktası, hissedilen sıcaklık, buhar
basıncı açığı ve basınç eğilimi ölçülmez, sayfada hesaplanır.

Yayın adresi: https://fatsabilsemcografya-bot.github.io/hava-istasyonu-paneli/

Sayfa her dakika yenilenir. `main` dalına gönderilen değişiklik birkaç dakika
içinde yayına çıkar.

## Ayar
`ayarlar.js` Supabase adresini ve **publishable** (yalnız okuma) anahtarı tutar.
Yoksa `ayarlar.example.js` dosyasını `ayarlar.js` adıyla kopyalayıp doldurun.
Gizli (secret / service_role) anahtar buraya YAZILMAZ.

## Veri gelmezse
Sayfa örnek veri göstermez. Sunucuya ulaşılamazsa kırmızı, son ölçüm 30 dakikadan
eskiyse sarı uyarı çıkar.

## Gizlilik
Sayfa ve bu depo herkese açıktır. Publishable anahtar 23 Aralık 2026'da denendi:
yalnızca ölçüm, tahmin ve komut tablolarını okuyabiliyor; yazma, değiştirme ve silme
kapalı, `devices` tablosu (cihaz adı ve yeri) okunamıyor. `devices` için okuma izni
açmayın. Wi-Fi bilgisi, geçit anahtarı ve `secrets.h` buraya konmaz.
