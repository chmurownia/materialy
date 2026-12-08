# 11. Route 53 – utworzenie rekordu

*AWS, część 5.* Utwórz rekord, który kieruje nazwę w domenie zespołu na dystrybucję CloudFront.

## Co zbudujemy

Utworzysz nazwę `<imie>.<nazwa-zespolu>.chmurownia.org`, która wskaże na Twoją dystrybucję CloudFront z [poprzedniej lekcji](cloudfront-s3.md). Zamiast `<imie>` wpisz swoje imię (małymi literami, bez polskich znaków), a zamiast `<nazwa-zespolu>` nazwę swojego zespołu. Tak samo w całym ćwiczeniu.

!!! note "Założenie o strefie"

    Ćwiczenie zakłada, że na koncie istnieje strefa hostowana (*hosted zone*) o nazwie `<nazwa-zespolu>.chmurownia.org`. Jeśli Twoja strefa nazywa się inaczej, zmień nazwy odpowiednio. Prowadzący poda właściwą.

![Rekord A typu Alias w Route 53 wskazujący na dystrybucję CloudFront](assets/route53-alias.svg)

## Zanim zaczniesz

Potrzebujesz:

- działającej dystrybucji CloudFront z poprzedniej lekcji,
- jej adresu `*.cloudfront.net` (znajdziesz go w CloudFront, w kolumnie *Domain name*),
- dostępu do strefy w Route 53.

## Krok 1. Otwórz swoją strefę

1. Zaloguj się przez [malek.awsapps.com/start](https://malek.awsapps.com/start/) i otwórz konsolę AWS.
2. W wyszukiwarce wpisz **Route 53** i otwórz usługę.
3. W menu po lewej wybierz **Hosted zones**.
4. Kliknij nazwę swojej strefy `<nazwa-zespolu>.chmurownia.org`.
5. Zobaczysz listę rekordów. Powinny już być na niej rekordy **NS** i **SOA**. Nie zmieniaj ich.

## Krok 2. Utwórz rekord

1. Kliknij **Create record**.
2. Jeśli konsola zapyta o metodę, wybierz **Switch to wizard** (kreator) albo zostaw domyślną z polem *Routing policy*: **Simple routing**.
3. W polu *Record name* wpisz swoje imię, np. `jan`. Pełna nazwa to `<imie>.<nazwa-zespolu>.chmurownia.org`.
4. W polu *Record type* wybierz **A – Routes traffic to an IPv4 address and some AWS resources**.
5. Włącz przełącznik **Alias**.
6. W polu *Route traffic to* wybierz **Alias to CloudFront distribution**.
7. W polu poniżej wybierz swoją dystrybucję z listy (adres `*.cloudfront.net`).
8. Zostaw *Evaluate target health* wyłączone. Dla CloudFront nie ma ono znaczenia.
9. Kliknij **Create records**.

!!! tip "Nazwa bez przedrostka"

    Jeśli pole *Record name* zostawisz puste, rekord obejmie apeks strefy, czyli `<nazwa-zespolu>.chmurownia.org`. Alias do CloudFront działa też tam. My używamy imienia, dzięki czemu każdy uczeń ma własną nazwę w strefie zespołu.

!!! warning "Dystrybucja nie pojawia się na liście"

    Lista pokazuje tylko dystrybucje, które mają ustawioną nazwę alternatywną (*Alternate domain name*) pasującą do rekordu. Jeśli Twojej dystrybucji nie ma na liście, dokończ [konfigurację CloudFront](cloudfront-domena.md) i wróć do tego kroku. Zamiast wybierać z listy, możesz też wpisać adres `*.cloudfront.net` ręcznie.

## Krok 3. Sprawdź rekord

1. Zmiana w Route 53 zwykle jest widoczna w ciągu około minuty.
2. Sprawdź nazwę w terminalu:

    === "Bash / Zsh"

        ```bash
        dig <imie>.<nazwa-zespolu>.chmurownia.org +short
        ```

    === "PowerShell"

        ```powershell
        Resolve-DnsName <imie>.<nazwa-zespolu>.chmurownia.org
        ```

3. W odpowiedzi zobaczysz kilka adresów IP. To adresy lokalizacji brzegowych CloudFront.

!!! warning "Strona jeszcze się nie otworzy"

    Samo utworzenie rekordu nie wystarczy. CloudFront odrzuci żądanie z nieznaną nazwą, a przeglądarka ostrzeże o certyfikacie. Obie sprawy załatwimy na kolejnych stronach: certyfikat w ACM i nazwa w dystrybucji.

## Najczęstsze problemy

| Objaw | Przyczyna | Co zrobić |
|---|---|---|
| `NXDOMAIN` w `dig` | rekord w złej strefie lub literówka | sprawdź nazwę rekordu i strefę |
| Brak adresów w odpowiedzi | zmiana jeszcze się nie rozeszła | odczekaj kilka minut i powtórz |
| Nie można wybrać dystrybucji | brak nazwy alternatywnej w CloudFront | skonfiguruj dystrybucję lub wpisz adres ręcznie |

## Sprzątanie

Rekord możesz zostawić do następnych ćwiczeń. Rekord Alias do zasobów AWS nie generuje opłat za zapytania. Opłata za strefę i tak jest naliczana.

[← Opis Route 53](route53-opis.md){ .md-button }
[Dalej: ACM – opis →](acm-opis.md){ .md-button .md-button--primary }
