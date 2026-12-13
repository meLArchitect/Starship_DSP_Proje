# Starship Uçuş Telemetrisinde Gürültü Analizi ve Optimize Edilmiş Sayısal Filtre Tasarımı
# Noise Analysis of Starship Flight Telemetry and Optimized Digital Filter Design

**Dijital Sinyal İşleme dersi ortak projesi / Digital Signal Processing course joint project**
Kırıkkale Üniversitesi EEM / Kırıkkale University EEE · Aralık / December 2026
**İrem Sert** (PSO) · **Melih Demir** (GA)

## Klasör yapısı / Folder structure

| Klasör / Folder | İçerik | Contents |
|---|---|---|
| `00_Makale_Paper` | Ortak makale: `Makale_TR.docx/.pdf` (Türkçe) ve `Makale_EN.docx/.pdf` (İngilizce), iki sütunlu; `Kaynak_Kod_Source/` içinde `node build.js tr\|en` ile yeniden üretilir (`docx` npm paketi gerekir) | Joint paper: `Makale_TR.docx/.pdf` (Turkish) and `Makale_EN.docx/.pdf` (English), two-column; regenerated in `Kaynak_Kod_Source/` with `node build.js tr\|en` (requires the `docx` npm package) |
| `01_Sunum_Presentation` | Sunum: `Sunum_TR.pptx`, `Presentation_EN.pptx` (12 slayt, konuşmacı notlu) | Slides: `Sunum_TR.pptx`, `Presentation_EN.pptx` (12 slides, with speaker notes) |
| `02_Etkilesimli_Sayfa_Interactive_Page` | Animasyonlu özet sitesi, TR/EN dil seçimli; `index.html` tek dosya | Animated summary site with TR/EN switch; single-file `index.html` |
| `03_Kod_Code` | Python kaynak kodu | Python source code |
| `04_Veri_Data` | Kaggle “Starship-Launches-Dataset-ift1-ift8” — IFT-6, 7, 8 | Kaggle dataset — IFT-6, 7, 8 |
| `05_Sonuclar_Results` | Sayısal sonuçlar (CSV/JSON) | Numerical results (CSV/JSON) |
| `06_Sekiller_Figures` | Şekiller, `tr/` ve `en/` (300 dpi) | Figures, `tr/` and `en/` (300 dpi) |

## Kod / Code (`03_Kod_Code`)

| Dosya / File | Görev | Purpose |
|---|---|---|
| `veri.py` | Veri yükleme, 1 Hz ızgara, eksik doldurma, GCV spline referansı | Loading, 1 Hz grid, gap filling, GCV spline reference |
| `analiz.py` | FFT/Welch gürültü analizi | FFT/Welch noise analysis |
| `model.py` | Gürültü modeli, MA/FIR/Butterworth, olay tespiti, metrikler, amaç J | Noise model, MA/FIR/Butterworth, event detection, metrics, objective J |
| `optimizasyon.py` | PSO (İrem) ve GA (Melih) | PSO (İrem) and GA (Melih) |
| `deney.py` | Izgara taraması, 10 GA/PSO koşusu, 200 gerçekleşmeli test | Grid search, 10 GA/PSO runs, 200-realization test |
| `ek_test.py` | İrtifa Butterworth’ün iki havzası, Pareto verisi | Two altitude Butterworth basins, Pareto data |
| `sekiller.py tr\|en` | Tüm şekiller | All figures |

Çalıştırma / Run: `python analiz.py` → `python deney.py` → `python ek_test.py` → `python sekiller.py tr` / `en`
Gerekenler / Requirements: numpy, scipy (≥1.10), pandas, matplotlib.

## Amaç fonksiyonu / Objective

J = RMSE/RMSE_ham + RMSE_d/RMSE_d,ham + τ/5 s + E/5 s

## Ana bulgular / Key findings

| Türkçe | English |
|---|---|
| İrtifa gürültüsü beyaz ve kuantalama kaynaklı (artık σ 0,26–0,29 km; kuram 0,289 km); sinyal < 0,016 Hz. | Altitude noise is white quantization noise (residual σ 0.26–0.29 km; theory 0.289 km); signal < 0.016 Hz. |
| Hız SNR’si 49–56 dB: gerçek zamanlıda filtre uygulamamak en iyisi. | Speed SNR is 49–56 dB: no filter is best in real time. |
| İrtifada Butterworth: J 3,08 → 1,56, olay hatası 5,4 → 1,1 s. | Butterworth for altitude: J 3.08 → 1.56, event error 5.4 → 1.1 s. |
| PSO ve GA 60/60 koşuda ızgara optimumunda; fark anlamlı değil (p = 0,199). | PSO and GA at the grid optimum in 60/60 runs; difference not significant (p = 0.199). |
| Çevrimdışı: sıfır fazlı Butterworth, J = 0,57. | Offline: zero-phase Butterworth, J = 0.57. |
