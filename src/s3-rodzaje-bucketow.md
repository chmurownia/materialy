# 7. Amazon S3 – rodzaje bucketów

*AWS, część 1.* Poznaj usługę S3 i cztery rodzaje bucketów, które w niej znajdziesz.

## Zaloguj się do AWS

1. Otwórz [malek.awsapps.com/start](https://malek.awsapps.com/start/) i zaloguj się przez SSO.
2. Wybierz swoje konto AWS i rolę, a następnie **Management console**.
3. W wyszukiwarce na górze wpisz **S3** i otwórz usługę.
4. Sprawdź **region** w prawym górnym rogu konsoli. Wszyscy na lekcji pracujemy w tym samym regionie, który poda prowadzący.

## Czym jest S3

**Amazon S3** (*Simple Storage Service*) to usługa do przechowywania plików w chmurze. Pliki nazywamy **obiektami**, a kontenery na nie **bucketami** (z ang. „wiadra”). Nie instalujesz żadnego serwera i nie wybierasz rozmiaru dysku. Płacisz za to, ile danych przechowujesz i ile razy z nich korzystasz.

Obiekt składa się z trzech części:

- **klucza**: nazwy pliku wraz z „ścieżką”, np. `zdjecia/2025/kot.jpg`,
- **danych**: zawartości pliku,
- **metadanych**: dodatkowych informacji, np. typu pliku (`Content-Type`).

!!! info "Do czego użyjemy S3 na lekcji"

    Umieścimy w S3 pliki statycznej strony WWW (`index.html`, obrazki), podobnie jak w GitHub Pages. Przed nią postawimy **CloudFront** (szybka dostawa treści na świecie), a nazwę domeny podepniemy przez **Route 53**.

## Cztery rodzaje bucketów

W konsoli S3 na liście bucketów zobaczysz osobne zakładki dla każdego rodzaju. Każdy rodzaj jest zbudowany z myślą o innym zadaniu.

<div class="grid cards" markdown>

-   :material-bucket: **General purpose buckets** `Uniwersalny`

    ---

    Klasyczny S3. Dowolne pliki, strony WWW, kopie zapasowe, logi, dane aplikacji. **Tego używamy na lekcji.**

    [:octicons-arrow-right-24: Szczegóły](s3-general-purpose.md)

-   :material-folder-network: **Directory buckets** `Szybki`

    ---

    Bardzo niskie opóźnienia (rzędu pojedynczych milisekund). Dane leżą w jednej strefie dostępności. Dla aplikacji, które czytają i zapisują dane bardzo często.

-   :material-table: **Table buckets** `Analityka`

    ---

    Tabele w formacie Apache Iceberg zarządzane przez AWS. Dla analityki: zapytania SQL do dużych zbiorów danych.

-   :material-vector-triangle: **Vector buckets** `AI`

    ---

    Przechowują i przeszukują wektory (reprezentacje liczbowe tekstów, obrazów). Dla wyszukiwania semantycznego i aplikacji z AI.

</div>

## Porównanie

| | General purpose | Directory | Table | Vector |
|---|---|---|---|---|
| **Co przechowuje** | dowolne obiekty (pliki) | dowolne obiekty (pliki) | tabele Apache Iceberg | wektory w indeksach |
| **Główna zaleta** | uniwersalność i najwięcej funkcji | niskie opóźnienia | automatyczna obsługa tabel | wyszukiwanie podobieństwa |
| **Układ danych** | płaski (klucze z prefiksami) | prawdziwe katalogi | przestrzenie nazw i tabele | indeksy wektorowe |
| **Gdzie leżą dane** | wiele stref dostępności | jedna strefa dostępności | zarządza AWS | zarządza AWS |
| **Typowe użycie** | strona WWW, backup, logi | trenowanie modeli ML, analityka w czasie rzeczywistym | hurtownie danych, raporty | RAG, rekomendacje |

## Krótko o każdym rodzaju

### General purpose buckets

Podstawowy i najczęściej używany rodzaj, dostępny od początku istnienia S3. Zapisuje dowolne pliki, dane są kopiowane między co najmniej trzema strefami dostępności w regionie. Obsługuje najwięcej funkcji: wersjonowanie, reguły cyklu życia, replikację, hosting stron statycznych i wiele klas przechowywania. Omawiamy go dokładnie na [następnej stronie](s3-general-purpose.md).

### Directory buckets

Rodzaj stworzony dla **S3 Express One Zone**. Dane są w jednej strefie dostępności, dzięki czemu odpowiedzi są szybsze niż w zwykłym S3. Zamiast płaskiej struktury masz prawdziwe katalogi, a nazwa bucketu ma specjalny sufiks z oznaczeniem strefy, np. `moj-bucket--use1-az4--x-s3`. Jeśli ta strefa ulegnie awarii, możesz stracić dostęp do danych, więc nie nadaje się na jedyną kopię ważnych plików.

### Table buckets

Rodzaj dla **S3 Tables**. Przechowuje dane tabelaryczne w otwartym formacie **Apache Iceberg**. AWS sam zajmuje się utrzymaniem tabel (łączenie małych plików, czyszczenie starych wersji). Tabele odpytasz narzędziami takimi jak Amazon Athena, Redshift czy Apache Spark.

### Vector buckets

Rodzaj dla **S3 Vectors**. **Wektor** to lista liczb opisująca znaczenie tekstu, obrazu lub dźwięku. Zapytaniem „znajdź podobne” wyszukujesz elementy bliskie sobie znaczeniowo, np. dokumenty o podobnej treści. Takie rozwiązania stosuje się w aplikacjach AI, na przykład w RAG (model odpowiada na podstawie Twoich dokumentów).

!!! note "Nowe funkcje"

    Table buckets, Vector buckets i Directory buckets to nowsze rodzaje, więc ich funkcje, limity i dostępność w regionach się zmieniają. Aktualne informacje znajdziesz w [dokumentacji S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html).

## Który wybrać

- Plik, strona WWW, kopia zapasowa, zdjęcia: **General purpose**.
- Bardzo szybki dostęp do danych w jednej strefie: **Directory**.
- Duże dane analityczne zapytywane SQL-em: **Table**.
- Wyszukiwanie po znaczeniu w aplikacji AI: **Vector**.

!!! tip "Zasada na start"

    Jeśli nie wiesz, który rodzaj wybrać, wybierz **General purpose**.

[← Klonowanie repozytorium](klonowanie.md){ .md-button }
[Dalej: General purpose buckets →](s3-general-purpose.md){ .md-button .md-button--primary }
