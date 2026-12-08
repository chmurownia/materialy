# 12. AWS Certificate Manager (ACM) – opis usługi

*AWS, część 6.* Poznaj usługę, która wystawia i odnawia certyfikaty HTTPS.

## Po co certyfikat

Adres zaczynający się od `https://` oznacza, że ruch między przeglądarką a serwerem jest szyfrowany. Do tego potrzebny jest **certyfikat TLS** (często nazywany SSL). Certyfikat:

- **szyfruje** połączenie, więc nikt po drodze nie podejrzy danych,
- **potwierdza tożsamość**: przeglądarka wie, że nazwa domeny należy do właściciela serwera.

Certyfikat wystawia zaufana instytucja (CA). Bez ważnego certyfikatu przeglądarka pokazuje ostrzeżenie „Połączenie nie jest prywatne”.

## Czym jest ACM

**AWS Certificate Manager (ACM)** to usługa, która:

- **wystawia** certyfikaty publiczne dla Twoich domen,
- **odnawia je automatycznie**, więc nie pilnujesz dat ważności,
- **instaluje je** w usługach AWS, które je obsługują (CloudFront, Application Load Balancer, API Gateway).

Publiczne certyfikaty wystawione w ACM są **bezpłatne**, jeśli używasz ich z usługami AWS zintegrowanymi z ACM.

!!! warning "Klucza prywatnego nie pobierzesz"

    Certyfikatu publicznego z ACM nie wyeksportujesz, aby użyć go np. na własnym serwerze. Działa tylko z usługami AWS.

## Rodzaje certyfikatów

| Rodzaj | Opis |
|---|---|
| **Publiczny** | dla domen w internecie, bezpłatny, odnawiany automatycznie |
| **Importowany** | certyfikat kupiony gdzie indziej, wgrywasz go sam i sam odnawiasz |
| **Prywatny** | dla zasobów wewnętrznych, wymaga osobnej usługi AWS Private CA (płatnej) |

My używamy certyfikatu **publicznego**.

## Weryfikacja domeny

Zanim ACM wystawi certyfikat, musisz udowodnić, że domena należy do Ciebie. Do wyboru są dwie metody:

- **DNS validation (zalecana).** ACM podaje rekord CNAME, który dodajesz do strefy DNS. Gdy istnieje, domena jest zweryfikowana. Rekord zostaw na stałe, bo dzięki niemu certyfikat odnawia się sam. W Route 53 dodasz go jednym kliknięciem.
- **Email validation.** ACM wysyła wiadomość na adresy administracyjne domeny. Wymaga ręcznego potwierdzania.

![Weryfikacja domeny w ACM metodą DNS: rekord CNAME w Route 53 i status certyfikatu](assets/acm-weryfikacja-dns.svg)

## Nazwy w certyfikacie

- **Pojedyncza nazwa:** `jan.zespol.chmurownia.org`.
- **Kilka nazw:** certyfikat może zawierać dodatkowe nazwy.
- **Wildcard:** `*.zespol.chmurownia.org` obejmuje wszystkie poddomeny o jeden poziom niżej (`jan.`, `app.`…), ale **nie** samą nazwę `zespol.chmurownia.org`.

Nazwa w certyfikacie musi zgadzać się z nazwą, pod którą użytkownik wchodzi na stronę.

## Region: CloudFront wymaga us-east-1

ACM jest usługą **regionalną**: certyfikat należy do regionu, w którym go utworzysz. Wyjątkiem jest CloudFront, który pobiera certyfikaty **wyłącznie z regionu US East (N. Virginia), `us-east-1`**.

!!! warning "Certyfikat dla CloudFront w `us-east-1`"

    Jeśli utworzysz certyfikat w innym regionie (np. `us-east-2`), CloudFront nie pokaże go na liście i nie będzie można go przypisać do dystrybucji. Dla innych usług (Load Balancer, API Gateway w trybie regionalnym) certyfikat musi leżeć w regionie danej usługi.

## Statusy certyfikatu

| Status | Znaczenie |
|---|---|
| **Pending validation** | czeka na weryfikację domeny |
| **Issued** | wystawiony, można go używać |
| **Failed** | weryfikacja się nie udała |
| **Expired** | wygasł, certyfikat importowany nie został odnowiony |

Weryfikacja DNS trwa zwykle od kilku do kilkunastu minut. Jeśli certyfikat pozostaje w stanie *Pending validation* ponad 72 godziny, ACM oznaczy go jako *Failed*.

[← Rekord w Route 53](route53-rekord.md){ .md-button }
[Dalej: certyfikat dla CloudFront →](acm-certyfikat.md){ .md-button .md-button--primary }
