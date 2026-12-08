# 10. Route 53 – opis usługi

*AWS, część 4.* Poznaj Amazon Route 53: czym jest DNS i co potrafi ta usługa.

## Czym jest DNS

Komputery łączą się ze sobą po adresach IP (np. `203.0.113.10`), a ludzie wolą nazwy (np. `chmurownia.org`). **DNS** (*Domain Name System*) to „książka telefoniczna internetu”, która zamienia nazwę na adres.

Gdy wpisujesz adres w przeglądarce:

1. Przeglądarka pyta serwer DNS (resolver) o adres nazwy.
2. Resolver pyta kolejno serwery nadrzędne, aż trafi do serwera, który odpowiada za Twoją domenę.
3. Ten serwer zwraca odpowiedź (rekord), a przeglądarka łączy się z podanym adresem.

![Przebieg zapytania DNS: przeglądarka, resolver DNS i Route 53, oraz przykładowa strefa z rekordami NS, SOA, A i CNAME](assets/route53-dns.svg)

## Czym jest Route 53

**Amazon Route 53** to usługa AWS, która działa jako autorytatywny serwer DNS. Nazwa pochodzi od portu 53, na którym działa DNS. Route 53 robi trzy rzeczy:

- **Hostuje strefy DNS** i odpowiada na pytania o nazwy.
- **Rejestruje domeny** (można kupić domenę bezpośrednio w AWS).
- **Sprawdza stan zasobów** (health checks) i kieruje ruch tylko do działających.

Route 53 jest usługą globalną, więc nie wybierasz dla niej regionu.

## Najważniejsze pojęcia

<div class="grid cards" markdown>

-   :material-dns: **Hosted zone (strefa)**

    ---

    Kontener na rekordy jednej domeny. Strefa **publiczna** odpowiada w internecie, strefa **prywatna** tylko w wybranej sieci VPC.

-   :material-text-box: **Record (rekord)**

    ---

    Pojedynczy wpis w strefie: nazwa, typ, wartość i czas życia (TTL).

-   :material-swap-horizontal: **Alias**

    ---

    Specjalny rekord Route 53, który wskazuje na zasób AWS (np. CloudFront, S3, Load Balancer) zamiast na adres IP.

-   :material-heart-pulse: **Health check**

    ---

    Okresowo sprawdza, czy adres lub usługa odpowiada, i na tej podstawie wyłącza uszkodzone zasoby z odpowiedzi DNS.

</div>

## Typy rekordów

| Typ | Do czego służy | Przykład wartości |
|---|---|---|
| **A** | nazwa → adres IPv4 | `203.0.113.10` |
| **AAAA** | nazwa → adres IPv6 | `2001:db8::1` |
| **CNAME** | nazwa → inna nazwa | `inna.example.com` |
| **MX** | serwery poczty | `10 mail.example.com` |
| **TXT** | dowolny tekst, np. weryfikacje | `"v=spf1 ..."` |
| **NS** | serwery DNS strefy | `ns-123.awsdns-45.com` |
| **SOA** | dane techniczne strefy | tworzony automatycznie |

Każda nowa strefa ma od razu rekordy **NS** i **SOA**. Nie usuwaj ich.

### Alias a CNAME

- **CNAME** nie może stać na tzw. apeksie strefy (np. sama nazwa `przyklad.pl` bez przedrostka). Zapytania o niego są płatne.
- **Alias** działa także na apeksie. Zapytania o alias wskazujący na zasoby AWS są **darmowe**. Alias odpowiada jak zwykły rekord A (lub AAAA), więc użytkownik widzi adresy IP.

Do wskazywania na CloudFront używamy więc rekordu **A typu Alias**.

## Polityki routingu

Polityka decyduje, jak Route 53 odpowiada, gdy dla jednej nazwy jest kilka rekordów.

| Polityka | Działanie |
|---|---|
| **Simple** | jedna odpowiedź (lub kilka wartości w jednym rekordzie) |
| **Weighted** | dzieli ruch w zadanych proporcjach, np. 90% i 10% przy testach nowej wersji |
| **Latency** | wybiera region z najmniejszym opóźnieniem dla użytkownika |
| **Failover** | kieruje ruch na zapasowy zasób, gdy główny nie działa |
| **Geolocation** | odpowiada zależnie od kraju lub kontynentu użytkownika |
| **Geoproximity** | odpowiada zależnie od odległości geograficznej |
| **Multivalue answer** | zwraca kilka zdrowych adresów naraz |

W ćwiczeniach używamy polityki **Simple**.

## Ceny

- Hosted zone: stała opłata miesięczna za każdą strefę (około 0,50 USD).
- Zapytania DNS: opłata za milion zapytań (zapytania do aliasów wskazujących na zasoby AWS nie są liczone).
- Health checks: osobna opłata za każdy sprawdzany adres.
- Rejestracja domeny: roczna opłata zależna od rozszerzenia (`.com`, `.pl`…).

Aktualne ceny znajdziesz w [cenniku Route 53](https://aws.amazon.com/route53/pricing/).

!!! info "Nasza domena"

    Domena `chmurownia.org` jest już skonfigurowana. Każdy zespół ma swoją strefę lub poddomenę w formie `<nazwa-zespolu>.chmurownia.org`. Nie rejestrujemy nowych domen. Na następnej stronie utworzysz w niej rekord prowadzący do CloudFront.

[← CloudFront](cloudfront-s3.md){ .md-button }
[Dalej: rekord w Route 53 →](route53-rekord.md){ .md-button .md-button--primary }
