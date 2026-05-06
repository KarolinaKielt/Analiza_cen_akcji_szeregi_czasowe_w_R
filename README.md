# 📈 Analiza cen akcji — szeregi czasowe w R

Projekt analityczny zrealizowany w R Markdown, obejmujący kompleksową analizę szeregów czasowych cen akcji dwóch spółek giełdowych — **Tesla (TSLA)** i **Meta (META)** — za rok 2023. Analiza obejmuje eksplorację danych, dekompozycję, modelowanie trendu, wygładzanie oraz prognozowanie przy użyciu modeli Holta-Wintersa i ARIMA.

---

## 👥 Autorki

**Karolina Kiełt** & **Emilia Kłoczko** – [@KarolinaKielt](https://github.com/KarolinaKielt)

---

## 📋 Zawartość repozytorium

| Plik | Opis |
|------|------|
| `Projekt.Rmd` | Kod źródłowy analizy w R Markdown |
| `Projekt.html` | Wyrenderowany raport HTML z wynikami i wykresami |

---

## 🎯 Cel projektu

Przeprowadzenie pełnej analizy szeregów czasowych cen akcji z uwzględnieniem:
- eksploracji i wizualizacji danych giełdowych,
- wykrywania trendu i sezonowości,
- modelowania i prognozowania przyszłych cen.

---

## 📊 Dane

Dane pobrane automatycznie z serwisu [Yahoo Finance](https://finance.yahoo.com) za pomocą pakietu `tseries` (`get.hist.quote`).

| Spółka | Ticker | Okres | Obserwacje |
|---|---|---|---|
| Tesla | `TSLA` | 01.01.2023 – 01.01.2024 | 250 sesji |
| Meta Platforms | `META` | 01.01.2023 – 01.01.2024 | 250 sesji |

**Atrybuty:** `Open`, `Close`, `High`, `Low` (ceny w USD).

---

## 🔍 Zakres analizy

Dla każdej z dwóch spółek wykonano identyczny pipeline analityczny:

### 1. Eksploracja danych
- Podstawowe statystyki opisowe
- Interaktywny wykres liniowy cen zamknięcia (Plotly)
- Histogram i wykres ramka-wąsy
- Wykres funkcji gęstości

### 2. Analiza autokorelacji (ACF)
- ACF dla oryginalnego szeregu — identyfikacja trendu
- ACF po różnicowaniu — identyfikacja sezonowości

### 3. Dekompozycja szeregu czasowego
- Dekompozycja addytywna (`decompose`) na: trend, sezonowość, reszty

### 4. Wygładzanie i modelowanie trendu
- Wygładzanie metodą **ruchomej średniej** (rząd 12)
- Wygładzanie **wykładniczą średnią ważoną** (mi = 0.9)
- **Aproksymacja wielomianowa** trendu z doborem stopnia wielomianu kryterium AIC (TSLA: stopień 8, META: stopień 6)

### 5. Prognozowanie — Holt-Winters
- Model Holta-Wintersa z sezonowością addytywną
- Prognoza na 20 kolejnych notowań z przedziałem ufności 95%

### 6. Modelowanie reszt
- Test Ljunga-Boxa (korelacja reszt)
- Testy normalności: Shapiro-Wilka, Lilliefors, Anderson-Darling
- Test Dickeya-Fullera (stacjonarność)

### 7. Model ARIMA
- Automatyczny dobór rzędów modelu (`auto.arima`)
- Wizualizacja dopasowania modelu

---

## 📦 Wymagane pakiety

```r
install.packages(c(
  "tseries",
  "tidyverse",
  "knitr",
  "plotly",
  "forecast",
  "nortest"
))
```

---

## 🚀 Uruchomienie

```r
# Otwórz Projekt.Rmd w RStudio i kliknij "Knit"
# lub z konsoli:
rmarkdown::render("Projekt.Rmd")
```

> **Uwaga:** Dane są pobierane na żywo z Yahoo Finance podczas renderowania raportu — wymagane jest połączenie z internetem.

---

## 🛠️ Technologie

![R](https://img.shields.io/badge/R-%23276DC3.svg?style=flat&logo=r&logoColor=white)
![R Markdown](https://img.shields.io/badge/R_Markdown-grey?style=flat&logo=r)

- **[tseries](https://cran.r-project.org/package=tseries)** — pobieranie danych giełdowych i testy stacjonarności (ADF)
- **[forecast](https://pkg.robjhyndman.com/forecast/)** — modele ARIMA i Holt-Winters
- **[plotly](https://plotly.com/r/)** — interaktywne wykresy
- **[nortest](https://cran.r-project.org/package=nortest)** — testy normalności (Lilliefors, Anderson-Darling)
- **[tidyverse](https://www.tidyverse.org/)** — przetwarzanie danych
- **[knitr](https://yihui.org/knitr/)** — generowanie raportu
