# 8. S3 – General purpose buckets

*AWS, część 2.* Szczegółowe omówienie podstawowego rodzaju bucketu w S3 i pierwszy własny bucket.

## Najważniejsze cechy

- **Dowolne dane.** Obiekt może mieć od 0 bajtów do **5 TB**. Pojedynczym żądaniem wgrasz plik do 5 GB, większe pliki wgrywa się częściami (*multipart upload*).
- **Trwałość 99,999999999%** (11 dziewiątek). Dane są kopiowane do co najmniej trzech stref dostępności w regionie (wyjątkiem jest klasa One Zone-IA).
- **Region.** Bucket należy do jednego regionu AWS, a dane nie opuszczają go bez Twojej decyzji (np. replikacji).
- **Silna spójność.** Po udanym zapisie lub usunięciu każdy kolejny odczyt widzi aktualny stan.
- **Płaski układ.** Nie ma prawdziwych katalogów. „Foldery” w konsoli to tylko prefiksy w kluczu, np. `zdjecia/2025/kot.jpg`.

## Nazwa bucketu

Nazwa musi spełniać zasady:

- jest **unikalna w całym AWS** (w obrębie partycji), a nie tylko na Twoim koncie,
- ma od 3 do 63 znaków,
- składa się z małych liter, cyfr, kropek i myślników,
- zaczyna się i kończy literą lub cyfrą,
- nie można jej później zmienić.

!!! tip "Pomysł na nazwę"

    Dodaj do nazwy swój login lub inicjały, np. `jan-kowalski-strona-2025`. Dzięki temu unikniesz konfliktu z cudzą nazwą.

## Klasy przechowywania

Klasę ustawia się dla każdego obiektu osobno. Im rzadziej sięgasz po dane, tym tańsze jest przechowywanie, a droższy odczyt.

| Klasa | Do czego |
|---|---|
| **S3 Standard** | dane używane często (domyślna, strony WWW) |
| **S3 Intelligent-Tiering** | dane o nieznanym wzorcu użycia, AWS sam przenosi je do tańszej klasy |
| **S3 Standard-IA** | dane rzadko używane, ale potrzebne od ręki |
| **S3 One Zone-IA** | jak Standard-IA, ale w jednej strefie (taniej, mniejsza odporność) |
| **S3 Glacier Instant Retrieval** | archiwum, odczyt w milisekundach |
| **S3 Glacier Flexible Retrieval** | archiwum, odczyt po minutach lub godzinach |
| **S3 Glacier Deep Archive** | najtańsze archiwum, odczyt po wielu godzinach |

## Funkcje bucketu

<div class="grid cards" markdown>

-   :material-history: **Wersjonowanie**

    ---

    Zachowuje poprzednie wersje obiektu. Pozwala odzyskać plik po przypadkowym nadpisaniu lub usunięciu.

-   :material-timer-sand: **Reguły cyklu życia**

    ---

    Automatycznie przenoszą obiekty do tańszej klasy lub usuwają je po określonym czasie.

-   :material-content-copy: **Replikacja**

    ---

    Kopiuje obiekty do innego bucketu, także w innym regionie lub na innym koncie.

-   :material-web: **Hosting strony statycznej**

    ---

    S3 może serwować `index.html` i inne pliki jak serwer WWW. My użyjemy go razem z CloudFront.

-   :material-lock: **Szyfrowanie**

    ---

    Wszystkie nowe obiekty są domyślnie szyfrowane (SSE-S3). Możesz wybrać własny klucz w KMS.

-   :material-bell-ring: **Powiadomienia o zdarzeniach**

    ---

    Wgranie pliku może uruchomić np. funkcję Lambda.

</div>

## Bezpieczeństwo

Domyślnie bucket jest **prywatny**. Dostęp kontrolujesz kilkoma mechanizmami, które działają razem:

- **Block Public Access.** Blokuje publiczny dostęp do bucketu. Jest włączone domyślnie i zostaw je włączone.
- **Polityka IAM.** Określa, co może robić konkretny użytkownik lub rola, np. użytkownik SSO.
- **Polityka bucketu.** Dokument JSON przypisany do bucketu, który określa, kto i jak może z niego korzystać.
- **Object Ownership.** Ustawienie *ACLs disabled* (domyślne) wyłącza stare listy ACL, więc dostępem zarządzasz tylko politykami.

!!! warning "Nie udostępniaj bucketu publicznie"

    Wiele wycieków danych wynikało z publicznych bucketów. Plików strony nie udostępniamy wprost z S3. Dostęp do nich damy tylko usłudze CloudFront (przez *Origin Access Control*), co pokażemy na następnej lekcji.

## Ceny

Płacisz osobno za:

- **przechowywanie** (za GB w miesiącu, zależnie od klasy),
- **żądania** (np. `PUT`, `GET`, `LIST`),
- **transfer danych na zewnątrz** AWS (wgrywanie do S3 jest darmowe, pobieranie do internetu płatne).

Konto szkolne ma budżet ograniczony, więc usuń zasoby po ćwiczeniach.

## Ćwiczenie: pierwszy bucket

1. Zaloguj się przez [malek.awsapps.com/start](https://malek.awsapps.com/start/) i otwórz konsolę AWS.
2. Sprawdź region w prawym górnym rogu i otwórz usługę **S3**.
3. Kliknij **Create bucket**.
4. W *Bucket type* zostaw **General purpose**.
5. W *Bucket name* wpisz unikalną nazwę, np. `twoj-login-strona-2025`.
6. *Object Ownership* zostaw jako **ACLs disabled**.
7. *Block Public Access settings* zostaw włączone (**Block all public access**).
8. Włącz **Bucket Versioning** (*Enable*).
9. *Default encryption* zostaw jako **SSE-S3**.
10. Kliknij **Create bucket**.
11. Wejdź w bucket, kliknij **Upload → Add files**, wybierz swój `index.html` i kliknij **Upload**.
12. Otwórz wgrany obiekt i sprawdź jego właściwości: klasę przechowywania, rozmiar i *Object URL*.
13. Wejdź w *Object URL* w przeglądarce. Zobaczysz błąd **Access Denied**. To poprawne, bo bucket jest prywatny.
14. Wgraj `index.html` ponownie ze zmienioną treścią. W zakładce **Versions** zobaczysz dwie wersje obiektu.

!!! info "Co dalej"

    Na następnej lekcji udostępnimy ten bucket światu bezpiecznie przez **CloudFront** i podepniemy domenę w **Route 53**.

## Sprzątanie

Bucket z wersjonowaniem musi być pusty, zanim go usuniesz. Przy włączonym wersjonowaniu **Empty** usuwa też wszystkie wersje obiektów.

1. Zaznacz bucket i kliknij **Empty**, potwierdź.
2. Zaznacz bucket i kliknij **Delete**, wpisz jego nazwę.

[← Rodzaje bucketów](s3-rodzaje-bucketow.md){ .md-button }
[Dalej: CloudFront →](cloudfront-s3.md){ .md-button .md-button--primary }
