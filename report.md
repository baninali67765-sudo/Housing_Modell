# California Housing – modellering som beslutsunderlag

## Mål

En kund vill kunna göra grova värderingar av bostadsområden för att planera investeringar och resurser. Målet är att kunna uppskatta bostadsvärdet baserat på områdets egenskaper.

I detta projekt är målet att prediktera bostadspriser (*median_house_value*) baserat på variabler som inkomst, antal rum och geografisk location. Jag valde regression eftersom target-variabeln är numerisk och problemet handlar om att prediktera ett kontinuerligt värde.

---

## Dataanalys (EDA)

Några viktiga observationer från analysen:

* Median_income har stark positiv korrelation med bostadspris – högre inkomst leder till högre huspris
* Variabler som housing_median_age, total_rooms, total_bedrooms och households har svagare påverkan
* Geografiska variabler (longitude och latitude) har låg linjär korrelation men kan innehålla icke-linjära mönster, t.ex. högre priser nära kusten

---

## Metod

Data delades upp i:

* 80 % träningsdata
* 20 % testdata

Testset används för att simulera ny data, ge en opartisk utvärdering och minska risken för overfitting.

Följande modeller testades:

* Baseline (DummyRegressor) – referensmodell
* Linear Regression – enkel modell
* Ridge – regulariserad linjär modell
* Random Forest – avancerad icke-linjär modell

Utvärderingsmått:

* MAE – genomsnittligt fel
* RMSE – straffar stora fel mer
* R² – förklarad varians

---

## Resultat

| Modell            | RMSE   | R²   |
| ----------------- | ------ | ---- |
| Baseline          | 116946 | ~0   |
| Linear Regression | 69297  | 0.65 |
| Ridge             | 69254  | 0.65 |
| Random Forest     | 48757  | 0.83 |

**Tolkning:**

* Baseline presterar mycket dåligt (förväntat)
* Linear Regression och Ridge ger rimliga resultat men missar komplexa samband
* Random Forest presterar bäst med lägst RMSE och högst R²

Slutlig testprestanda:

* RMSE ≈ 48 000
* R² ≈ 0.83

Det innebär att modellen förklarar cirka 83 % av variationen i bostadspriser.

---

## Rekommendation

Jag rekommenderar Random Forest eftersom:

* den ger mest exakta prediktioner (lägst RMSE)
* den har högst förklaringsförmåga (R²)
* den kan modellera icke-linjära samband

Modellen är därför lämplig för verkliga bostadsdata.

---

## Risker och begränsningar

* Datakvalitet: saknade eller felaktiga värden kan påverka resultatet
* Generalisering: modellen är tränad på California och kan prestera sämre i andra regioner
* Feature leakage: risk om framtida information råkar inkluderas
* Tolkning: Random Forest är svårare att tolka än linjära modeller

---

## Oövervakad inlärning

**Vad är det?**
Metoder utan target-variabel som används för att hitta mönster i data.

**Relevans i detta case:**

* segmentera bostadsområden
* identifiera liknande regioner

**PCA:**

* reducerar dimensioner
* förenklar data
* används för visualisering och preprocessing

**Klustring (t.ex. KMeans):**

* grupperar liknande datapunkter
* kan identifiera olika typer av bostadsområden

**Risker:**

* svårt att tolka kluster
* svårt att välja rätt antal kluster

---

## Självreflektion

Det jag gjorde bra:

* testade flera modeller
* jämförde resultat tydligt
* använde pipeline
* genomförde hyperparameter tuning

Det svåraste:

* hantera kategoriska variabler (ocean_proximity)
* förstå pipeline och preprocessing

Jag bedömer min inlämning som VG eftersom jag:

* jämför flera modeller
* använder korrekt ML-flöde
* optimerar modellen (GridSearch)
* motiverar val av modell och metric
* visar förståelse för risker och metod
