# Ankara Alt Geçit ve Tünel Sel Riski Analizi

> OpenStreetMap envanteri ve Copernicus DEM GLO-30 ile **Ankara il sınırları içindeki 183 alt geçit/tünel yapısının** sel baskını riskini 0-100 skorla önceliklendiren, şehir genelinde **400 riskli yol kesimini** tarayan açık veri analizi.

🌐 **Canlı harita:** https://darkeaglehome.github.io/ankara-altgecit-sel-riski/Ankara_OSM_Alt_Gecit_Sel_Harita.html

---

## Özet

| Gösterge | Değer |
|----------|-------|
| Alt geçit / tünel yapısı | 183 (101 araç alt geçidi, 45 yaya, 21 tünel, 16 diğer) |
| Çok Yüksek / Yüksek riskli yapı | 2 / 17 |
| Taranan riskli yol kesimi | 400 (22 çok yüksek, 75 yüksek) |
| Ortalama / en yüksek skor | 31,4 / 75 |
| Hidrolojik referans | 5.450 su yolu çizgisi |
| İlçe | 8 (Çankaya 100 yapı, Etimesgut 30, Yenimahalle 25, Mamak 15) |

En riskli yapılar İncesu Deresi (Çankaya) ve Hatip Çayı (Mamak) vadilerinde kümeleniyor.
Ortalama skorda Mamak (49,3) ilk sırada; yapı sayısında Çankaya (100, %55) önde.
Tüm çıktılar Ankara il sınırı poligonuyla kesilmiştir; Overpass kutusuna giren komşu il
kayıtları (21 yapı) analiz dışında bırakılmıştır (`Ankara_OSM_Il_Disi_Ayiklanan.csv`).

## Yöntem

1. **Envanter** — OSM Overpass API'den `tunnel=*` ve `layer<0` etiketli 1.448 way çekilir.
2. **Birleştirme ve sınır filtresi** — Aynı yapının giriş/gövde/çıkış parçaları 80 m ızgarada, aynı tip etiketiyle tek yapıya indirgenir; il sınırı dışında kalan 21 yapı ayıklanır (183 yapı).
3. **Hidroloji** — Her yapının en düşük kotlu noktası DEM üzerinde bulunur; 1,2-1,5 km pencerede Priority-Flood ile çukurlar doldurulur, akış yönü ve birikim alanı (ha) hesaplanır.
4. **Skorlama** — Altı bileşen 0-100 skora ağırlıklandırılır. 2 ha altındaki havzalarda DEM gürültüsüne karşı %30, 2-5 ha aralığında %15 indirim uygulanır.
5. **Yol kesimi taraması** — 1.598.584 yol noktasından düşük kot/düşük rölyef kriteriyle adaylar seçilir, Ankara il sınırı dışı elenir (102.994 aday), 120 m ızgarada 23.818 tekil noktaya indirilir; kentsel yoğunluk ve çukur koşulunu sağlayan 400 nokta hidrolojik modele sokulur.

### Sel Risk Skoru bileşenleri

| Bileşen | Ağırlık | Açıklama |
|---------|---------|----------|
| Çukur derinliği | 0-25 | Yapı kotu ile çevresindeki drenaj çıkış kotu farkı |
| Akış birikimi | 0-25 | Memba havzasında toplanan efektif drenaj alanı (ha) |
| Havza derinliği | 0-12 | Yapının bulunduğu çanağın derinliği |
| Memba eğimi | 0-12 | Üst havuzun ortalama eğimi (%) |
| Dere yakınlığı | 0-10 | En yakın su yoluna mesafe (m) |
| Maruziyet | 0-16 | Yol sınıfı, uzunluk, yaya/araç kullanımı |

### Risk seviyeleri

| Seviye | Skor | Önerilen aksiyon |
|--------|------|------------------|
| 🔴 Çok Yüksek | 70-100 | Saha ölçümü + acil drenaj/pompa projesi |
| 🟠 Yüksek | 55-69 | Detaylı hidrolik model + 1 yıl içinde iyileştirme |
| 🟡 Orta | 35-54 | Periyodik temizlik, izleme, erken uyarı |
| 🟢 Düşük | 20-34 | Bakım programına dahil et |
| ⚪ Çok Düşük | 0-19 | Rutin denetim yeterli |

## Çıktılar

| Dosya | İçerik |
|-------|--------|
| `index.html` | Proje açılış sayfası |
| `Ankara_OSM_Alt_Gecit_Sel_Harita.html` | İnteraktif harita: 583 nokta (tamamı Ankara il sınırı içinde), 4 ESRI altlık, risk/tip/ilçe filtresi, arama, top-10 listesi, Google Maps + OSM bağlantıları |
| `Ankara_Alt_Gecit_Sel_Risk_Raporu.docx` | Word raporu: yönetici özeti, yöntem, ilk 20 yapı, ilçe değerlendirmesi, mühendislik önerileri, sınırlamalar |
| `Ankara_Alt_Gecit_Sel_Analizi.xlsx` | 5 sayfalık Excel: Özet, Envanter, Riskli Noktalar, İlçe, Metodoloji |
| `Ankara_OSM_Alt_Gecitler.csv` | 183 yapının tam envanteri ve skor bileşenleri |
| `Ankara_OSM_Sel_Riskli_Noktalar.csv` | 449 kayıt: yapılar + 400 yol kesimi, öncelik sıralı |
| `Ankara_OSM_Sel_Ilce_Ozeti.csv` | İlçe bazında özet metrikler |
| `Ankara_OSM_Il_Disi_Ayiklanan.csv` | İl sınırı dışında olduğu için ayıklanan 21 yapı |
| `sel_analiz_ozet.json` | Makine okunur analiz özeti |
| `altgecit_sel_ankara.py` | Analiz motoru (envanter, hidroloji, skorlama) |
| `generate_sel_map_ankara.py` | Harita üreticisi |

## Yeniden üretim

Analiz şu girdileri bekler (telif nedeniyle depoya dahil edilmemiştir):

- `overpass_altgecit_ankara.json`, `overpass_su_ankara.json` — Overpass sorgu çıktıları
- `dem_ankara_utm.tif` — Copernicus DEM GLO-30, UTM 36N
- `../ankara_ilce_sinirlari.geojson` — ilçe sınırları
- `osm_roads_ankara.jsonl` — yol merkez çizgileri (şehir geneli tarama için)

```bash
python altgecit_sel_ankara.py        # envanter + sel riski + yol taraması
python generate_sel_map_ankara.py    # interaktif harita
```

Word/Excel rapor üreticileri ana çalışma alanındaki stil modülünü kullandığı için bu depoda yer almaz; üretilmiş raporlar depoda bulunur.

## Sınırlamalar

- DEM dikey doğruluğu birkaç metre mertebesinde; kesin kot için saha ölçümü gerekir.
- OSM etiketleri eksik/hatalı olabilir; envanter buna bağlıdır.
- Model statik drenaj alanına dayanır; tasarım yağışı ve iklim projeksiyonu içermez.
- Mevcut yağmur suyu hattı, pompa ve menfez kapasitesi veri setinde yoktur.
- Küçük havzalarda DEM gürültüsü yanlış pozitif üretebilir; indirim uygulanmıştır.

> Bu çalışma saha ölçümü içermez; yatırım kararı değil, önceliklendirme ve saha doğrulama programı için gerekçe niteliğindedir.

---

## English

Flood-risk screening for **183 underpass/tunnel structures** inside Ankara province using OpenStreetMap inventory and Copernicus DEM GLO-30. Each structure's lowest point is located on the DEM, flow accumulation is derived with a Priority-Flood model in a 1.2-1.5 km window, and a 0-100 score combines pit depth (25), flow accumulation (25), basin depth (12), upstream slope (12), waterway proximity (10) and exposure (16). City-wide screening covers 400 flood-prone road segments.

**Live map:** https://darkeaglehome.github.io/ankara-altgecit-sel-riski/Ankara_OSM_Alt_Gecit_Sel_Harita.html

Screening-level only — no field measurements. Data © OpenStreetMap contributors, DEM © ESA Copernicus. MIT License.
