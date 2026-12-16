# Bir Simyacının Okulu

Kurucu Saniye Talaslı — Zihin Mimarı · Dönüşüm Tasarımcısı

Tek sayfalık, statik tanıtım web sitesi. Derleme gerektirmez: `index.html` dosyasını herhangi bir statik barındırmaya (GitHub Pages, Vercel, Netlify) yüklemek yeterlidir.

## Dosyalar
- `index.html` — sitenin tamamı (stil ve kod dahil)
- `hero.jpg` — masaüstü açılış görseli
- `hero-m.jpg` — mobil açılış görseli (dikey portre)
- `portre.jpg` — kurucu bölümü portresi
- `nefes.jpg` — nefes ve meditasyon bölümü görseli
- `logo.webp` — okul mührü
- `kirmizi-portre.jpg` — kurucu öğretisi görseli
- `somatik-dans.jpg` — Somatik Boşaltım Dansı bölümü görseli
- `barok.jpg`, `psiko-dans.jpg`, `hayat-haritasi.jpg`, `aci-keyif.jpg` — bölüm görselleri
- `kitaplar/` — kitap kapakları
- `imza/` — yazar imza günleri fotoğrafları
- `media/` — nefes egzersizi videosu, Mantralarım ses kayıtları (mantra, dans müziği, meditasyon, nefes) ve fon müziği (`arka-plan-muzigi.mp3`)
- `zihin-kodlama.html` — Zihin Kodlama başvuru formu
- `hakkimda.html` — Hakkımda: “Yıldızların altında büyüyen kız” hikâyesi (`taht.jpg` kapanış görseli)
- `kitaplarim.html` — Kitaplarım ve yazar imza günleri sayfası
- `enstrumanlar.html` — enstrüman eğitimleri sayfası (handpan atölyeleri, şaman davulu, ritim sanatları; sanal handpan ve davul)
- `enstruman/` — enstrüman eğitimleri fotoğrafları
- `yorumlar.html` — müşteri yorumları sayfası. Yeni yorum eklemek için görseli `yorumlar/` klasörüne koyup sayfadaki `const Y=[...]` listesine bir satır ekleyin: `["dosya.jpg","Konu","kısa alıntı"]`
- `rezervasyon.html` — seans rezervasyon talebi formu (doğum tarihi/saati/yeri alanlarıyla)
- `kvkk.html`, `gizlilik-politikasi.html` — KVKK Aydınlatma Metni ve Gizlilik Politikası (taslak; işletme bilgileri tamamlanıp hukuki onay alınacak). `_redirects` ile `/kvkk` ve `/gizlilik-politikasi` adresleri de çalışır.
- `fonts.css`, `fonts/`, `vendor/` — yazı tipleri ve kütüphaneler sitede barındırılır (Google Fonts / CDN bağlantısı yok)
- `ortak.css` — ortak footer (yasal bağlantılar, telif) ve form aydınlatma notları
- `seo.js` — canonical adres, paylaşım görselinin tam adresi ve yapılandırılmış veri (JSON-LD)
- `robots.txt` — arama motorlarına izin; alan adı belli olunca sitemap eklenecek
- `site-shell.js` — kalıcı kabuk: sayfalar bir çerçevede açılır, fon müziği ve sağ alttaki WhatsApp butonu kabukta kalır; böylece sayfa geçişlerinde müzik susmaz
- `form-config.js` — ortak ayarlar: `key` alanına web3forms.com erişim anahtarı (formlar e-postaya gelir), `BSO_WA` alanına WhatsApp numarası (dans ve enstrüman kayıt butonları)

## Bölümler
Kurucu · Geçmişin Sarayı · En Büyük Farkım · Zihni Nasıl Tasarlıyoruz · SİMYA Metodu · Nefes ve Meditasyon · Somatik Boşaltım Dansı · Psiko Dans ve Flow Dans · Eğitimler · Seanslar (nefes pratikleri, rezervasyon) · Hayat Yolu Haritalarınız · Bilinç Haritalarınız · Meditasyon ve Mantralar · Mantralarım · VIP Dönüşüm Paketleri · Numerolojik Analizler · Astrolojik Analizler · İletişim

## Yapılacaklar
- `form-config.js` içine web3forms erişim anahtarını yaz.
- İletişim bölümüne telefon, e-posta ve Instagram bilgilerini ekle.
