# 🏥 Fizik Tedavi Randevu Sistemi

Fizik tedavi üniteleri için tarayıcıda çalışan, kurulum gerektirmeyen randevu yönetim sistemi.

## 🚀 Canlı Demo

GitHub Pages aktif edildikten sonra:
`https://KULLANICI_ADIN.github.io/fiziktedavi-randevu/`

## ✨ Özellikler

- ⚡ **Elektroterapi** — 10 seans, Tekniker, 2 hasta/saat
- 🤸 **Rehabilitasyon** — 15 seans, Fizyoterapist, 1 hasta/saat
- 📅 **Haftalık + Aylık takvim** görünümü
- 🖱️ **Sürükle-bırak** ile randevu taşıma
- 👥 **Hasta + Personel + Saat** seçimi
- 📝 **Hasta notları**
- 🚫 **Resmi tatil** desteği (2025 varsayılanları yüklü)
- 💾 **JSON yedek** alma / geri yükleme
- 📥 **CSV** dışa aktarma (hasta planı + tüm randevular)
- 🖨️ **Yazdırma / PDF** (A4 formatı)
- 🔔 **Toast bildirimleri** (4 sn sonra kaybolur)
- 💻 **Veriler tarayıcıda saklanır** (localStorage)

## 🎯 Temel Kurallar

| Kural | Değer |
|---|---|
| Elektroterapi seans sayısı | 10 |
| Rehabilitasyon seans sayısı | 15 |
| Hasta başlangıç günü | Pazartesi / Salı / Çarşamba |
| Çalışma günleri | Pazartesi – Cuma |
| Saat dilimleri | 08:15, 09:00, 09:45, 10:30, 11:15, 13:30, 14:15, 15:00, 15:30 |
| Fizyoterapist kapasite | 1 hasta/saat |
| Tekniker kapasite | 2 hasta/saat |

## 🚀 Kullanım

1. `index.html` dosyasını Chrome'da aç (çift tıkla)
2. **Hasta & Randevu** sekmesinden:
   - Elektroterapi veya Rehabilitasyon kartından hasta ekle
   - Personel + saat + tarih seç
3. **Takvim** sekmesinden haftalık/aylık görünümü incele
4. **Raporlar** sekmesinden hasta planını yazdır / CSV indir

**Kurulum yok. Sunucu yok. İnternet gerekmez.**

## 🔐 Veri Saklama

Tüm veriler **tarayıcının localStorage**'ında saklanır.

- ✅ Aynı bilgisayar + aynı tarayıcı = kalıcı veri
- ⚠️ Farklı bilgisayar = **JSON Yedek Al / Yükle** ile taşı
- ⚠️ Farklı tarayıcı = veriler ayrı (Chrome ≠ Firefox)
- ⚠️ Tarayıcı verileri temizlenirse = kayıtlar silinir (düzenli yedek al!)

## 📱 Tarayıcı Desteği

- ✅ Chrome (önerilen)
- ✅ Edge
- ✅ Firefox
- ✅ Safari

## 📄 Lisans

MIT — özgürce kullanabilir, değiştirebilir, dağıtabilirsin.

## 🤝 Katkı

Öneri ve hata bildirimleri için issue açabilirsin.

---

**Geliştirme:** Tek dosya HTML/CSS/JavaScript — bağımlılık yok.