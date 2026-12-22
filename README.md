# KnowlEdge

Drone'ları sesinden tespit eden, internetsiz çalışan bir uç cihaz uygulaması. USB mikrofondan gelen sesi T3 Gemstone O1 kartında (TI AM67A) gerçek zamanlı sınıflandırır ve drone duyunca alarm verir.

[Demo videosu](https://youtu.be/7eFiA2c9zL8) · [Ayrıntılı proje belgesi](takimlar/knowledge/README.md) · [Ölçümler](takimlar/knowledge/docs/olcum.md) · [Eğitim kaydı](takimlar/knowledge/training/README.md)

```text
USB mikrofon → 0,5 s pencere → log-mel (CPU) → MobileNetV3 (C7x/MMA hızlandırıcı) → son 2 s ortalaması > 0,90 → alarm
```

## Sonuçlar

Hepsi kart üzerinde, internetsiz ölçüldü.

| Ölçüm | Sonuç |
|---|---|
| Klip F1 (410 klip: 176 drone, 234 drone yok) | **0,934** |
| Kesinlik / duyarlılık | 0,937 / 0,932 |
| Pencere başına süre | **27 ms** |
| İlk alarm (ortanca) | 2 s |
| Eğitimde hiç olmayan saha ve drone tipleri | 72 klipte 72 yakalama |

Zayıf yönleri: 100 metreden uzaktaki drone'ların çoğunu kaçırıyor ve trafik gürültüsü drone sesine yaklaşınca yakalama belirgin düşüyor. Ayrıntılar [proje belgesinde](takimlar/knowledge/README.md#sonuçlar).

## Gelişim

| Aşama | Ne değişti? | Test F1 |
|---|---|---:|
| 1 | Yalnız izni açık veriler, gürültü ve rüzgâr örnekleri | 0,853 |
| 2 | Gündelik ses negatifleri, yeni saha verisi, daha kısa karar süresi | 0,928 |
| 3 (v3a) | Yeni drone tipleri, konuşmaların ayıklanması | 0,940 |
| Teslim (v6) | Görülmemiş drone tipleri eklendi, eşik 0,90 | 0,934 |

Aşamaların test paketleri biraz farklı (402, 412, 412 ve 410 klip). v6'da F1 biraz düştü, ama eğitimde hiç duyulmamış drone tiplerini yakalama 73 klipte 27'den 53'e çıktı; bu yüzden teslim için o seçildi. Denenip vazgeçilen yollar da [eğitim kaydında](takimlar/knowledge/training/README.md) duruyor.

## Repo düzeni

| Yol | İçerik |
|---|---|
| [`takimlar/knowledge/src`](takimlar/knowledge/src) | Kartta çalışan uygulama ve canlı panel |
| [`takimlar/knowledge/training`](takimlar/knowledge/training) | Veri hazırlama ve eğitim |
| [`takimlar/knowledge/derleme`](takimlar/knowledge/derleme) | Modeli hızlandırıcı için derleme |
| [`takimlar/knowledge/test-seti`](takimlar/knowledge/test-seti) | 410 kliplik test paketi |
| `olcum/`, `sablon/` | Yarışmanın kendi değerlendirme araçları |

## Ekip

[yunuseozcelik](https://github.com/yunuseozcelik) (kaptan) ve [RdvnUmt](https://github.com/RdvnUmt). [T3 Gemstone Challenge · Edge AI](https://github.com/t3gemstone/challenge-01) yarışması için geliştirildi (Aralık 2026). Kod [MIT](takimlar/knowledge/LICENSE) lisanslı; veri ve model lisansları [proje belgesinde](takimlar/knowledge/README.md#takım-ve-lisans).
