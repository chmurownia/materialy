# 13. ACM – certyfikat dla CloudFront

*AWS, część 7.* Utwórz certyfikat pasujący do nazwy z rekordu Route 53 i zweryfikuj go przez DNS.

!!! warning "Region: `us-east-1`, nie `us-east-2`"

    Certyfikat dla CloudFront musi leżeć w regionie **US East (N. Virginia) – `us-east-1`**. CloudFront nie widzi certyfikatów z innych regionów, w tym z `us-east-2` (Ohio). Cały ten krok wykonaj w `us-east-1`.

![Certyfikat z us-east-1 jest widoczny dla CloudFront, certyfikat z us-east-2 nie](assets/acm-region.svg)

## Zanim zaczniesz

Potrzebujesz:

- strefy w Route 53 `<nazwa-zespolu>.chmurownia.org` i rekordu z [poprzedniej lekcji](route53-rekord.md),
- nazwy, dla której wystawiasz certyfikat: `<imie>.<nazwa-zespolu>.chmurownia.org`.

Nazwa w certyfikacie musi być dokładnie taka, jak nazwa rekordu.

## Krok 1. Przełącz region

1. Zaloguj się przez [malek.awsapps.com/start](https://malek.awsapps.com/start/) i otwórz konsolę AWS.
2. W prawym górnym rogu kliknij nazwę regionu i wybierz **US East (N. Virginia) us-east-1**.
3. W wyszukiwarce wpisz **Certificate Manager** i otwórz usługę.
4. Upewnij się, że w rogu nadal widzisz `N. Virginia`.

## Krok 2. Poproś o certyfikat

1. Kliknij **Request certificate**.
2. Wybierz **Request a public certificate** i kliknij **Next**.
3. W polu *Fully qualified domain name* wpisz `<imie>.<nazwa-zespolu>.chmurownia.org`.
4. W polu *Validation method* wybierz **DNS validation**.
5. W polu *Key algorithm* zostaw **RSA 2048**.
6. Kliknij **Request**.

!!! tip "Certyfikat na wiele nazw"

    Jeśli chcesz obsłużyć też samą nazwę `<nazwa-zespolu>.chmurownia.org`, kliknij **Add another name to this certificate** i dodaj ją. Zamiast tego możesz dodać nazwę wildcard `*.<nazwa-zespolu>.chmurownia.org`, która obejmuje wszystkie poddomeny, ale nie sam apeks.

## Krok 3. Dodaj rekord weryfikacyjny w Route 53

1. Na liście certyfikatów kliknij ID swojego certyfikatu. Status to **Pending validation**.
2. W sekcji **Domains** zobaczysz rekord CNAME potrzebny do weryfikacji (*CNAME name* i *CNAME value*).
3. Kliknij **Create records in Route 53**.
4. Zaznacz swoją nazwę i kliknij **Create records**.

!!! note "Brak przycisku „Create records in Route 53”"

    Przycisk nie pojawi się, jeśli strefa jest na innym koncie lub jej nazwa nie pasuje do nazwy z certyfikatu. Wtedy skopiuj *CNAME name* i *CNAME value* i dodaj rekord typu CNAME ręcznie w Route 53.

## Krok 4. Poczekaj na wystawienie

1. Odśwież stronę certyfikatu co minutę lub dwie.
2. Status zmieni się z **Pending validation** na **Issued**. Zwykle trwa to kilka minut.
3. Dla nazwy w sekcji *Domains* zobaczysz status **Success**.

!!! danger "Nie usuwaj rekordu weryfikacyjnego"

    Rekord CNAME stworzony przez ACM zostaw w strefie. ACM używa go do automatycznego odnawiania certyfikatu. Jeśli go usuniesz, certyfikat przestanie się odnawiać.

## Najczęstsze problemy

| Objaw | Przyczyna | Co zrobić |
|---|---|---|
| Certyfikat długo w *Pending validation* | brak rekordu CNAME w strefie | sprawdź w Route 53, czy rekord istnieje i jest w tej strefie |
| Status *Failed* | weryfikacja trwała ponad 72 godziny | usuń certyfikat i poproś o nowy |
| Certyfikatu nie widać w CloudFront | certyfikat jest w innym regionie niż `us-east-1` | utwórz certyfikat w `us-east-1` |
| Błąd uprawnień | rola SSO ma ograniczenia | zgłoś prowadzącemu |

## Co dalej

Certyfikat jest gotowy, ale nie jest jeszcze przypisany do dystrybucji. To zrobimy na następnej stronie.

[← ACM – opis](acm-opis.md){ .md-button }
[Dalej: domena w CloudFront →](cloudfront-domena.md){ .md-button .md-button--primary }
