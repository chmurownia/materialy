# 9. CloudFront – dystrybucja z originem w S3

*AWS, część 3.* Udostępnij stronę z prywatnego bucketu S3 światu przez CloudFront, bez publikowania bucketu.

## Czym jest CloudFront

**Amazon CloudFront** to sieć dostarczania treści (CDN). Kopie Twoich plików są buforowane (cache) w setkach lokalizacji brzegowych (*edge locations*) na całym świecie. Użytkownik pobiera plik z najbliższej lokalizacji, więc strona ładuje się szybciej, a S3 dostaje mniej zapytań.

Pojęcia, które zobaczysz w konsoli:

- **Distribution (dystrybucja):** konfiguracja CloudFront z własnym adresem `*.cloudfront.net`.
- **Origin (źródło):** miejsce, z którego CloudFront pobiera pliki. U nas jest to bucket S3.
- **Behavior (zachowanie):** reguły obsługi żądań, np. przekierowanie HTTP na HTTPS i czas cache.
- **OAC (Origin Access Control):** mechanizm, który pozwala tylko CloudFront czytać z prywatnego bucketu.

Przepływ: **użytkownik** → (HTTPS) → **CloudFront** → (OAC) → **prywatny bucket S3**.

!!! info "Dlaczego nie publikujemy bucketu wprost"

    Publiczny bucket pozwala każdemu pobierać pliki bez ograniczeń, a Ty płacisz za cały transfer. Przy CloudFront bucket pozostaje prywatny, a ruch idzie przez dystrybucję, która dodaje HTTPS i cache.

## Zanim zaczniesz

Potrzebujesz bucketu z plikiem `index.html` z [poprzedniej strony](s3-general-purpose.md). Bucket ma zostać **prywatny** (*Block all public access* włączone).

## Krok 1. Utwórz dystrybucję

1. Zaloguj się przez [malek.awsapps.com/start](https://malek.awsapps.com/start/) i otwórz konsolę AWS.
2. W wyszukiwarce wpisz **CloudFront** i otwórz usługę. CloudFront jest usługą globalną, więc nie wybierasz dla niej regionu.
3. Kliknij **Create distribution**.
4. Jeśli konsola zapyta o plan cenowy, wybierz najtańszy dostępny (np. **Free**), jeśli prowadzący nie poda innego.
5. W polu *Distribution name* wpisz nazwę, np. `strona-twoj-login`.
6. W wyborze typu źródła (*Origin type*) wskaż **Amazon S3**.
7. W polu *S3 origin* kliknij **Browse S3** i wybierz swój bucket.
8. Zaznacz opcję **Allow private S3 bucket access to CloudFront** (zalecana). Konsola utworzy wtedy Origin Access Control.
9. W ustawieniach domyślnego zachowania (*Viewer protocol policy*) wybierz **Redirect HTTP to HTTPS**.
10. Pozostałe ustawienia zostaw domyślne i kliknij **Create distribution**.

!!! warning "Nie wybieraj adresu „website endpoint”"

    Jako origin wybierz bucket z listy, a nie adres w postaci `bucket.s3-website-region.amazonaws.com`. Ten drugi działa tylko z publicznym bucketem i nie współpracuje z OAC.

!!! note "Wygląd konsoli"

    Kreator tworzenia dystrybucji bywa zmieniany. Jeśli nazwy opcji różnią się od opisu, szukaj odpowiedników: źródło S3, prywatny dostęp przez OAC, przekierowanie na HTTPS.

## Krok 2. Ustaw domyślny plik

Bez tego adres główny (`/`) zwróci błąd, bo CloudFront nie wie, który plik pokazać.

1. Otwórz utworzoną dystrybucję i wejdź w zakładkę **General** (w nowszej konsoli: ustawienia dystrybucji).
2. Kliknij **Edit** (lub **Edit settings**).
3. W polu **Default root object** wpisz `index.html`.
4. Zapisz zmiany (**Save changes**).

## Krok 3. Zezwól CloudFront na odczyt z bucketu

Jeśli konsola nie dodała polityki sama, zrobisz to ręcznie. Wygenerowana polityka pojawia się w komunikacie lub w ustawieniach źródła (**Copy policy**).

1. Otwórz dystrybucję, wejdź w *Origins*, zaznacz origin i kliknij **Edit**. Kliknij **Copy policy**.
2. Kliknij **Go to S3 bucket permissions** (lub otwórz bucket w S3).
3. Wejdź w zakładkę **Permissions** → **Bucket policy** → **Edit**.
4. Wklej skopiowaną politykę i kliknij **Save changes**.

Polityka wygląda podobnie do poniższej. Twoja będzie miała własną nazwę bucketu, numer konta i identyfikator dystrybucji:

```json
{
  "Version": "2008-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::NAZWA-BUCKETU/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::NUMER-KONTA:distribution/ID-DYSTRYBUCJI"
        }
      }
    }
  ]
}
```

Warunek `AWS:SourceArn` sprawia, że bucket czyta **tylko Twoja dystrybucja**. Inna dystrybucja, nawet w CloudFront, nie dostanie dostępu.

## Krok 4. Poczekaj na wdrożenie i sprawdź stronę

1. Wróć do listy dystrybucji. W kolumnie *Last modified* zobaczysz **Deploying**. Wdrożenie trwa zwykle kilka minut.
2. Gdy pojawi się data zamiast „Deploying”, skopiuj **Distribution domain name**, np. `d111111abcdef8.cloudfront.net`.
3. Otwórz w przeglądarce `https://d111111abcdef8.cloudfront.net` (z Twoją nazwą domeny).
4. Zobaczysz swoją stronę `index.html`. Bucket nadal jest prywatny, a adres `Object URL` z S3 dalej zwraca *Access Denied*.

## Aktualizacja strony i cache

CloudFront przechowuje kopie plików. Po wgraniu nowej wersji do S3 możesz przez pewien czas widzieć starą. Wymuś odświeżenie przez **invalidation**:

1. Otwórz dystrybucję i wejdź w zakładkę **Invalidations**.
2. Kliknij **Create invalidation**.
3. W polu ścieżek wpisz `/*` i potwierdź.

!!! tip "Koszty invalidation"

    Pierwsze 1000 ścieżek miesięcznie jest bezpłatne, a `/*` liczy się jako jedna ścieżka. Do ćwiczeń to wystarczy.

## Typowe problemy

| Objaw | Przyczyna | Co zrobić |
|---|---|---|
| `AccessDenied` (XML) po wejściu na adres | brak lub błędna polityka bucketu | sprawdź politykę z kroku 3: nazwa bucketu, numer konta, ID dystrybucji |
| `AccessDenied` tylko na adresie głównym `/` | brak domyślnego pliku | ustaw *Default root object* na `index.html` |
| Widać starą wersję strony | cache w CloudFront | utwórz invalidation `/*` |
| Nie działa adres po utworzeniu | wdrożenie trwa | poczekaj, aż status przestanie być *Deploying* |
| `404` dla istniejącego pliku | zła wielkość liter lub nazwa klucza | porównaj klucz obiektu w S3 z adresem URL (S3 rozróżnia wielkość liter) |

## Sprzątanie

Dystrybucję trzeba najpierw wyłączyć, a dopiero potem usunąć.

1. Zaznacz dystrybucję, kliknij **Disable** i poczekaj na zakończenie wdrożenia.
2. Kliknij **Delete**.
3. Usuń bucket S3 (**Empty**, a potem **Delete**), jeśli nie jest już potrzebny.

!!! info "Co dalej"

    Adres `*.cloudfront.net` jest długi i trudny do zapamiętania. Na kolejnej części podepniemy własną nazwę domeny przez **Route 53**.

[← S3 General purpose](s3-general-purpose.md){ .md-button }
[Na stronę główną](index.md){ .md-button .md-button--primary }
