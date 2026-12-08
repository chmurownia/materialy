# 14. CloudFront – własna domena i certyfikat

*AWS, część 8.* Skonfiguruj dystrybucję, aby obsługiwała nazwę `<imie>.<nazwa-zespolu>.chmurownia.org` po HTTPS.

## Co zrobimy

Dotąd strona działała pod adresem `*.cloudfront.net`. Teraz dodasz do dystrybucji:

- **nazwę alternatywną** (*Alternate domain name*, CNAME), czyli `<imie>.<nazwa-zespolu>.chmurownia.org`,
- **certyfikat** z ACM, który tę nazwę obejmuje.

Razem z rekordem Route 53 ze strony 11 całość wygląda tak: **użytkownik** → Route 53 (nazwa) → CloudFront (certyfikat HTTPS) → prywatny bucket S3.

![Architektura: użytkownik, Route 53, CloudFront z certyfikatem ACM i prywatny bucket S3](assets/architektura-domena.svg)

## Zanim zaczniesz

Sprawdź, czy masz:

- działającą dystrybucję CloudFront z originem w S3 ([strona 9](cloudfront-s3.md)),
- rekord Alias w Route 53 ([strona 11](route53-rekord.md)),
- certyfikat w ACM w regionie `us-east-1` ze statusem **Issued** ([strona 13](acm-certyfikat.md)).

## Krok 1. Edytuj dystrybucję

1. Zaloguj się przez [malek.awsapps.com/start](https://malek.awsapps.com/start/) i otwórz konsolę AWS.
2. W wyszukiwarce wpisz **CloudFront** i otwórz usługę.
3. Kliknij ID swojej dystrybucji.
4. W zakładce **General** w sekcji *Settings* kliknij **Edit**.

## Krok 2. Dodaj nazwę alternatywną

1. W polu **Alternate domain name (CNAME)** kliknij **Add item**.
2. Wpisz `<imie>.<nazwa-zespolu>.chmurownia.org`.

## Krok 3. Wybierz certyfikat

1. W polu **Custom SSL certificate** wybierz certyfikat z listy. Zobaczysz tylko certyfikaty z `us-east-1`, które obejmują wpisaną nazwę.
2. W polu *Security policy* zostaw domyślną, zalecaną wartość (np. `TLSv1.2_2021`).
3. Kliknij **Save changes**.

!!! warning "Certyfikatu nie widać na liście"

    Sprawdź trzy rzeczy: czy certyfikat jest w regionie `us-east-1`, czy ma status **Issued** i czy jego nazwa obejmuje dokładnie nazwę wpisaną w kroku 2.

!!! warning "Błąd „CNAMEAlreadyExists”"

    Ta nazwa jest już użyta w innej dystrybucji CloudFront (także na innym koncie). Usuń ją stamtąd albo użyj innej nazwy.

## Krok 4. Poczekaj na wdrożenie

1. Po zapisaniu dystrybucja ma status **Deploying**.
2. Poczekaj, aż w kolumnie *Last modified* pojawi się data. Trwa to zwykle kilka minut.

## Krok 5. Sprawdź stronę

1. Otwórz w przeglądarce `https://<imie>.<nazwa-zespolu>.chmurownia.org`.
2. Powinna wyświetlić się Twoja strona, a przy adresie widoczna jest kłódka.
3. Kliknij kłódkę, aby zobaczyć szczegóły certyfikatu. Wystawcą jest Amazon.
4. Sprawdź też `http://<imie>.<nazwa-zespolu>.chmurownia.org`. Dystrybucja przekieruje na HTTPS, jeśli wybrałeś taką opcję na stronie 9.

Z terminala:

=== "Bash / Zsh"

    ```bash
    curl -I https://<imie>.<nazwa-zespolu>.chmurownia.org
    ```

=== "PowerShell"

    ```powershell
    curl.exe -I https://<imie>.<nazwa-zespolu>.chmurownia.org
    ```

W odpowiedzi szukaj `HTTP/2 200` oraz nagłówka `x-cache` (`Miss from cloudfront` przy pierwszym żądaniu, `Hit from cloudfront` przy kolejnych).

## Najczęstsze problemy

| Objaw | Przyczyna | Co zrobić |
|---|---|---|
| `403 Bad request` od CloudFront | nazwa nie jest dodana w *Alternate domain name* | wróć do kroku 2 |
| Ostrzeżenie o certyfikacie w przeglądarce | nazwa w certyfikacie nie zgadza się z adresem | wystaw certyfikat dla właściwej nazwy |
| `DNS_PROBE_FINISHED_NXDOMAIN` | brak rekordu lub literówka w Route 53 | sprawdź rekord ze strony 11 |
| Widać starą wersję strony | cache w CloudFront | utwórz invalidation `/*` |
| Nazwa wskazuje na inny zasób | stary rekord CNAME w strefie | usuń lub popraw kolidujący rekord |

## Podsumowanie

Na tym etapie masz kompletne rozwiązanie:

1. **S3** przechowuje pliki strony w prywatnym buckecie.
2. **CloudFront** dostarcza je szybko i przez HTTPS.
3. **Route 53** kieruje własną nazwę na dystrybucję.
4. **ACM** zapewnia certyfikat dla tej nazwy.

## Sprzątanie

Po ćwiczeniach:

1. Usuń rekord Alias w Route 53, jeśli nie jest już potrzebny.
2. Wyłącz i usuń dystrybucję CloudFront.
3. Usuń certyfikat w ACM (najpierw musi zniknąć z dystrybucji).
4. Opróżnij i usuń bucket S3.

[← ACM – certyfikat](acm-certyfikat.md){ .md-button }
[Dalej: CI/CD GitHub → S3 →](cicd-github-s3.md){ .md-button .md-button--primary }
