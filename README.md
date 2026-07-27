# Turbo.az Avtomobil Qiymət Proqnozlaşdırma Modeli

Turbo.az saytından toplanmış 650K+ avtomobil elanı üzərində, LightGBM ilə qiymət proqnozlaşdırma modeli.

## 🎯 Nəticələr

| Metrika | Dəyər |
|---|---|
| Test MAE | 3,286 AZN (11.8%) |
| Baseline MAE | 17,262 AZN (61.9%) |
| **Yaxşılaşma** | **81%** |
| R² Score | 0.9355 |
| Train MAE | 9.2% (overfitting minimal) |

## 📊 Layihənin icmalı

Real, "çirkli" scraped data üzərində uçdan-uca bir maşın öyrənməsi pipeline-ı qurulub:

1. **Data təmizləmə** — merge nəticəsində yaranan dublikatların (653K → 204K sətir) aşkarlanması və düzəldilməsi, real olmayan dəyərlərin (0 il, 120L mühərrik, 9.9M km) təmizlənməsi
2. **Feature engineering** — domain bilgisinə əsaslanan yeni dəyişənlər:
   - `at_gucu` — mühərrik sütunundan çıxarılmış at gücü
   - `istismar_derecesi` — illik orta yürüş (km/yaş)
   - `hesablanmis_vergi` — Azərbaycan idxal aksiz vergisi qanunvericiliyinə əsaslanan hesablama
3. **Data leakage-ın qarşısının alınması** — custom sklearn transformer-lər (`GroupMedianImputer`, `CategoricalPreparer`, `NumericImputer`) yalnız train datasından öyrənir
4. **Modelləşdirmə** — LightGBM + GridSearchCV ilə hyperparameter tuning
5. **Qiymətləndirmə** — baseline müqayisəsi, train/test overfitting yoxlaması, feature importance analizi

## 🗂️ Struktur

```
├── model.ipynb          # Tam pipeline: data təmizləmə, EDA, feature engineering, modelləşdirmə
├── README.md
└── data/                # Data bu repo-ya daxil edilməyib (aşağıya baxın)
```

## 📁 Data haqqında

Fayl ölçüsünə (200K+ sətir) və scraping ToS-a hörmətlə, xam data bu repo-ya daxil edilməyib. Notebook-u işə salmaq üçün, oxşar strukturlu bir CSV faylı `data/cars.csv` yoluna yerləşdirin. Gözlənilən sütunlar: `price`, `Marka`, `Model`, `Buraxılış ili`, `kilometrage_num`, `Mühərrik`, `Sahiblər`, `Yeni`, `Qəzalı` və s.

## 🔍 Əsas tapıntılar

- **At gücü (`at_gucu`)** ən güclü predictor olaraq çıxdı — feature əlavə edildikdən sonra R² 0.85-dən 0.94-ə yüksəldi
- **`Qəzalı` sütunu** underreporting bias-a məruz qala bilər (satıcılar real qəza məlumatını bəyan etməyə həvəsli olmaya bilər) — bu, sütunun aşağı feature importance göstərməsinin bir səbəbi ola bilər
- Target (`price`) dəyişəninə `log1p` transformasiyası tətbiq edilib, çünki paylanma kəskin sağa-çarpıqdır — bu, loss funksiyasının ekstrem dəyərlərə həssaslığını azaldıb

## 🛠️ İstifadə olunan alətlər

Python, pandas, numpy, scikit-learn, LightGBM, matplotlib, seaborn

## ⚠️ Məhdudiyyətlər

- Model 30K-lıq stratifikasiya olunmuş sample üzərində tuning edilib (hesablama effektivliyi üçün)
- `hesablanmis_vergi` sadələşdirilmiş bir formuladır, real vergi qanunvericiliyinin bütün nüanslarını əhatə etmir
