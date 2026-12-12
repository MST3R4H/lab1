# Program Copernicus – obliczanie wskaźnika NDVI

## 1. Cel ćwiczenia

Celem ćwiczenia było zapoznanie się z danymi satelitarnymi programu Copernicus oraz wykorzystanie programu QGIS do obliczenia wskaźnika NDVI. Dodatkowo przeprowadzono analizę ortofotomapy CIR i obliczono statystyki strefowe dla wybranych obszarów.

## 2. Wykorzystane narzędzia i dane

- Copernicus Browser – dane satelitarne Sentinel-2,
- QGIS – przetwarzanie i analiza danych przestrzennych,
- Geoportal – ortofotomapa wysokorozdzielcza CIR,
- Raster Calculator – obliczanie wskaźnika NDVI,
- Zonal Statistics – obliczanie statystyk dla wybranych obszarów.

## 3. Wskaźnik NDVI

NDVI (Normalized Difference Vegetation Index) to znormalizowany różnicowy wskaźnik wegetacji, który pozwala na ocenę występowania i kondycji roślinności na danym obszarze.

Wzór na obliczenie wskaźnika:

```text
NDVI = (NIR - RED) / (NIR + RED)
```

Gdzie:

- **NIR** – bliska podczerwień,
- **RED** – światło czerwone.

Wartości NDVI mieszczą się w przedziale od -1 do 1. Wyższe wartości zazwyczaj wskazują na obecność gęstej i aktywnej roślinności.

## 4. Pobranie danych z programu Copernicus

Na platformie Copernicus Browser wybrano interesujący obszar i wyszukano zobrazowanie satelitarne Sentinel-2. Następnie w zakładce **Analytical** pobrano dwie warstwy spektralne w formacie TIFF (32-bit float).

| Pasmo | Zakres spektralny | Natywna rozdzielczość przestrzenna |
| --- | --- | --- |
| B04 | Światło czerwone (RED) | 10 m |
| B08 | Bliska podczerwień (NIR) | 10 m |

<!-- Tutaj można dodać zrzut ekranu z Copernicus Browser. -->
<!-- ![Pobieranie danych](images/copernicus.png) -->

## 5. Obliczenie NDVI w QGIS

W programie QGIS utworzono nowy projekt, dodano mapę podkładową i zaimportowano wcześniej pobrane warstwy B04 oraz B08.

Następnie za pomocą narzędzia **Raster > Raster Calculator** obliczono wskaźnik NDVI. Przykładowa formuła dla warstw o nazwach B04 i B08:

```text
("B08@1" - "B04@1") / ("B08@1" + "B04@1")
```

W wyniku obliczeń otrzymano nową warstwę rastrową przedstawiającą rozkład wartości NDVI. W ustawieniach warstwy wykorzystano opcję **Symbology > Singleband pseudocolor**, aby przedstawić wartości wskaźnika za pomocą kolorów.

<!-- Tutaj można dodać zrzut ekranu mapy NDVI. -->
<!-- ![NDVI z danych Sentinel-2](images/ndvi_sentinel.png) -->

## 6. Analiza ortofotomapy CIR

W kolejnym etapie pobrano ortofotomapę wysokorozdzielczą CIR z serwisu Geoportal.

Obrazowanie CIR (Color Infrared) przedstawia dane w barwach umownych z wykorzystaniem bliskiej podczerwieni. Roślinność silnie odbijająca promieniowanie NIR jest widoczna w odcieniach czerwieni, co ułatwia jej odróżnienie od pozostałych powierzchni.

| Obrazowanie | Kanał czerwony | Kanał zielony | Kanał niebieski |
| --- | --- | --- | --- |
| RGB | RED | GREEN | BLUE |
| CIR | NIR | RED | GREEN |

Po zaimportowaniu ortofotomapy do QGIS ponownie wykorzystano kalkulator rastra. Kanał pierwszy odpowiadał bliskiej podczerwieni, a kanał drugi światłu czerwonemu. Przykładowa formuła dla warstwy nazwanej CIR:

```text
("CIR@1" - "CIR@2") / ("CIR@1" + "CIR@2")
```

Otrzymana warstwa pozwala na analizę rozmieszczenia roślinności z większą szczegółowością przestrzenną niż w przypadku danych Sentinel-2.

<!-- Tutaj można dodać zrzuty ekranu ortofotomapy CIR i wynikowej mapy. -->
<!-- ![Ortofotomapa CIR](images/cir.png) -->
<!-- ![NDVI z ortofotomapy CIR](images/ndvi_cir.png) -->

## 7. Statystyki strefowe

W QGIS utworzono tymczasową warstwę wektorową zawierającą poligony reprezentujące wybrane obszary. Następnie wykorzystano narzędzie **Processing Toolbox > Zonal Statistics**, wskazując warstwę poligonową oraz raster z obliczonym wskaźnikiem.

Narzędzie pozwala wyznaczyć m.in. średnią, minimum, maksimum, liczbę pikseli oraz odchylenie standardowe dla każdego obszaru. Wyniki umożliwiają porównanie poziomu wegetacji pomiędzy wybranymi strefami.

<!-- Tutaj można dodać zrzut ekranu tabeli atrybutów z rzeczywistymi wynikami. -->
<!-- ![Statystyki strefowe](images/statystyki.png) -->

## 8. Interpretacja wyników

| Wartość NDVI | Przykładowa interpretacja |
| --- | --- |
| -1 do 0 | Woda, niektóre powierzchnie bez roślinności |
| 0–0,2 | Zabudowa, odsłonięta gleba |
| 0,2–0,4 | Nieliczna roślinność |
| 0,4–0,6 | Umiarkowana roślinność |
| 0,6–1 | Gęsta, aktywna roślinność |

Podane zakresy są orientacyjne i zależą m.in. od rodzaju roślinności, pory roku i właściwości danych wejściowych.

## 9. Wnioski

Wykonane ćwiczenie pozwoliło zapoznać się z praktycznym zastosowaniem danych satelitarnych i ortofotomap do analizy roślinności. Wskaźnik NDVI ułatwia odróżnienie obszarów zielonych od terenów zabudowanych, zbiorników wodnych i odsłoniętej gleby.

Dane CIR pozwalają na bardziej szczegółową analizę przestrzenną niż dane Sentinel-2. Należy jednak pamiętać, że wskaźnik obliczony z nieskalibrowanej radiometrycznie ortofotomapy CIR nie musi być bezpośrednio porównywalny z NDVI obliczonym z danych satelitarnych.

Wykorzystanie statystyk strefowych umożliwia porównywanie wartości wskaźnika dla konkretnych obszarów. Program QGIS pozwala wykonać wszystkie etapy analizy – od importu danych, przez obliczenia i wizualizację, aż po analizę statystyczną.

## 10. Źródła

- [Copernicus Browser](https://browser.dataspace.copernicus.eu/)
- [Geoportal](https://www.geoportal.gov.pl/)
- [QGIS](https://qgis.org/)
- [NASA Earthdata – NDVI](https://www.earthdata.nasa.gov/topics/land-surface/normalized-difference-vegetation-index-ndvi)
