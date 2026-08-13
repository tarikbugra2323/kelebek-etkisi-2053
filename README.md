# Kelebek Etkisi: 2053 — Zincir Kurucusu

**Oyna → https://raw.githack.com/tarikbugra2323/kelebek-etkisi-2053/main/index.html**

*(GitHub Pages açıldıktan sonra: https://tarikbugra2323.github.io/kelebek-etkisi-2053/)*

COP31 Antalya 2026 için geliştirilen **Gölge Zincir** mekaniğinin dikey dilim demosu.
Tek dosya, bağımlılıksız, HTML5 Canvas. Kioskta, masaüstünde ve mobilde çalışır.

---

## Fikir

Şehir, oyuncu gelmeden çökmeye başlamıştır. Negatif zincir zaten işlemektedir —
gölge kenarlardan içeri yürür ve ışık kendi kendine söner.

Oyuncunun işi iyi bir zincir *başlatmak* değil, kötü olanı **kesmektir**.

> *Yapmadığın şeyin de bir zinciri var.*

Bu çerçeve dört işi birden yapar:

- **Gerilim var, suçlama yok** — zincir oyuncudan önce başlamıştı
- **Karamsarlık değil, metodoloji** — müdahalesiz senaryo, IPCC ve NDC dokümanlarının kullandığı *referans senaryodur*
- **Karşı-olgusal görünür olur** — iklim politikasının asla gösteremediği şey: *önlenen felaket*
- **Veri savunulabilir kalır** — mutlak değer değil, iki senaryo arasındaki **delta** iddia edilir

## Nasıl oynanır

| | |
| :-- | :-- |
| ⚡ **Kıvılcım bırak** | Şarj dolunca şehrin herhangi bir yerine dokun. Zincir oradan yayılır. |
| 💧 **Araziyi oku** | Su zinciri uzağa taşır, koru büyütür, kaya söndürür. |
| ✦ **Zincirleri birleştir** | İki zincir değince **sıçrar** — etki uzak mahallelere kendiliğinden atlar. Oyunun anahtarı bu. |

Seans 70 saniye, 2026 → 2053. Yol boyunca iki **kavşak** kalıcı modifikatör verir
(Tarım / Enerji / Biyoçeşitlilik) ve rastgele olaylar düzeni bozar:
kuraklık yılı, Sıfır Atık yasası, yeni havza, rüzgâr mevsimi.

Sonunda kurtarılan alan yüzdesine göre derece: Altın / Gümüş / Bronz.

## Neden "sıçrama" oyunun merkezinde

İlk sürümde zincirlerin birleşmesi yalnız puan veriyordu. Sonuç: kümelenmek işe yaramıyor,
dağınık oynamak daha iyi oluyordu — yani *eğlenceli hamle kazandıran hamle değildi*, ve
oyuncu onu görmezden gelirdi.

Şimdi birleşme **bedava kapsama** üretiyor: iki zincir değince etki uzak bir noktaya atlıyor.
Eğlence ile strateji aynı hamlede birleşti. Tematik olarak da doğrusu bu — kelebek etkisi
zaten "beklenmedik yerde ortaya çıkan sonuç" demek.

## Veri

Sonuç ekranındaki değerler **senaryo temsilîdir** ve müdahalesiz referans senaryo ile
oynanan senaryo arasındaki **fark** olarak sunulur. Künyeler gerçek kurumsal kaynaklardır:

- **TÜİK** — Sera Gazı Emisyon İstatistikleri 1990–2024
- **DSİ / Tarım ve Orman Bakanlığı** — içme suyu kayıp-kaçak ortalaması
- **ÇŞİDB Sıfır Atık** — geri kazanım ve yutak alanı verileri

Ölçekleme katsayıları Veri Onay Föyü ile teyit edilecektir.
Gösterim biçimi (aralık + künye) nihai standarttır — tek keskin sayı yerine aralık,
her satırın altında kaynak.

## Teknik

- Tek dosya `index.html`, harici bağımlılık yok, build adımı yok
- HTML5 Canvas 2D, izometrik 2.5D, 21×21 tile
- Seed'li dünya üretimi, arazi iletkenlik modeli, sönme/gölge tug-of-war
- Playwright ile uçtan uca test edildi

## Durum

Dikey dilim demosu (v0.2). Denge kabaca ayarlı — rastgele oynayış ~%56,
bilinçli yerleştirme ~%63 kapsama ve 2,3 kat puan üretiyor.
**Kalibrasyon insan playtest'i bekliyor.**

---

**XOX Games** · T.C. Çevre, Şehircilik ve İklim Değişikliği Bakanlığı için
**COP31 Antalya** — 9–20 Kasım 2026, Antalya Expo Center
