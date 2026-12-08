# 15. CI/CD: GitHub Actions → S3

*AWS, część 9.* Zautomatyzuj publikację strony: po każdym `git push` GitHub Actions skopiuje pliki do S3 i odświeży cache w CloudFront.

## Co zbudujemy

Do tej pory pliki wgrywałeś do S3 ręcznie w konsoli. Teraz repozytorium na GitHubie samo je wyśle:

**push do `main`** → GitHub Actions → **kopiowanie plików do S3** → **invalidation w CloudFront** → nowa wersja strony.

To zadanie łączy dwie rzeczy z poprzednich lekcji: workflow z GitHub Actions i bucket S3 z dystrybucją CloudFront.

## Jak GitHub dostaje dostęp do AWS

GitHub Actions musi mieć uprawnienia do Twojego konta AWS. Są dwa sposoby:

| Sposób | Opis | Ocena |
|---|---|---|
| **Klucze dostępu IAM** (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) | długo ważne hasło zapisane w sekretach GitHub | niezalecany: klucz może wyciec i działa, dopóki go nie usuniesz |
| **OIDC** (OpenID Connect) | GitHub przy każdym uruchomieniu dostaje tymczasowe uprawnienia do wskazanej roli IAM | **zalecany: nie ma żadnego klucza do zapisania ani wycieku** |

Użyjemy OIDC. Rola IAM ufa tokenowi z GitHuba tylko wtedy, gdy pochodzi z **Twojego repozytorium i gałęzi `main`**. Tokeny są ważne krótko (domyślnie godzinę).

!!! warning "Nie zapisuj kluczy AWS w repozytorium"

    Klucze dostępu w kodzie lub w pliku `.env` trafiają do historii gita i mogą zostać wykryte przez boty w ciągu minut. Tak jak w przypadku tokenów GitHub nie zapisuj ich w żadnym pliku.

## Zanim zaczniesz

Potrzebujesz:

- repozytorium GitHub ze stroną (`index.html` w katalogu głównym), np. z lekcji o GitHub Pages,
- bucketu S3 i dystrybucji CloudFront z [poprzednich stron](cloudfront-s3.md),

Zapisz sobie: **nazwę bucketu**, **ID dystrybucji CloudFront**, **numer konta AWS**, **region bucketu**, **login lub organizację na GitHubie** i **nazwę repozytorium**.

## Krok 1. Dodaj dostawcę tożsamości GitHub (jeden raz na konto)

1. Zaloguj się przez [malek.awsapps.com/start](https://malek.awsapps.com/start/) i otwórz konsolę AWS.
2. Otwórz usługę **IAM** → **Identity providers**.
3. Jeśli na liście jest już `token.actions.githubusercontent.com`, przejdź do kroku 2.
4. Kliknij **Add provider**.
5. W *Provider type* wybierz **OpenID Connect**.
6. W *Provider URL* wpisz `https://token.actions.githubusercontent.com`.
7. W *Audience* wpisz `sts.amazonaws.com`.
8. Kliknij **Add provider**.

## Krok 2. Utwórz politykę z minimalnymi uprawnieniami

Rola ma dostać tylko to, co jest potrzebne: zapis do jednego bucketu i odświeżanie jednej dystrybucji.

1. W IAM wybierz **Policies** → **Create policy**.
2. Przełącz się na zakładkę **JSON** i wklej poniższą treść. Podmień `NAZWA-BUCKETU`, `NUMER-KONTA` i `ID-DYSTRYBUCJI`.

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "ListBucket",
          "Effect": "Allow",
          "Action": "s3:ListBucket",
          "Resource": "arn:aws:s3:::NAZWA-BUCKETU"
        },
        {
          "Sid": "ReadWriteObjects",
          "Effect": "Allow",
          "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"],
          "Resource": "arn:aws:s3:::NAZWA-BUCKETU/*"
        },
        {
          "Sid": "InvalidateCloudFront",
          "Effect": "Allow",
          "Action": "cloudfront:CreateInvalidation",
          "Resource": "arn:aws:cloudfront::NUMER-KONTA:distribution/ID-DYSTRYBUCJI"
        }
      ]
    }
    ```

3. Kliknij **Next**, jako nazwę wpisz np. `github-deploy-strona` i kliknij **Create policy**.

## Krok 3. Utwórz rolę dla GitHub Actions

1. W IAM wybierz **Roles** → **Create role**.
2. W *Trusted entity type* wybierz **Web identity**.
3. W *Identity provider* wybierz `token.actions.githubusercontent.com`, a w *Audience* `sts.amazonaws.com`.
4. W polach GitHub podaj: *GitHub organization* (Twój login lub organizacja), *GitHub repository* (nazwa repozytorium) i *GitHub branch* `main`.
5. Kliknij **Next** i dołącz politykę `github-deploy-strona` z kroku 2.
6. Jako nazwę roli wpisz np. `github-deploy-strona-rola` i kliknij **Create role**.
7. Otwórz utworzoną rolę i skopiuj jej **ARN** (np. `arn:aws:iam::123456789012:role/github-deploy-strona-rola`).

Kreator tworzy politykę zaufania podobną do tej. Sprawdź zakładkę **Trust relationships**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::NUMER-KONTA:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:LOGIN/REPOZYTORIUM:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Linia `sub` sprawia, że **tylko Twoje repozytorium i gałąź `main`** mogą użyć tej roli. Nie zmieniaj jej na wzorzec z gwiazdką.

## Krok 4. Zapisz ustawienia w repozytorium

ARN roli, nazwa bucketu i ID dystrybucji nie są tajne, więc zapisujemy je jako **zmienne** (*Variables*), a nie sekrety.

1. W repozytorium wejdź w *Settings → Secrets and variables → Actions*.
2. Otwórz zakładkę **Variables** i dla każdej pozycji kliknij **New repository variable**:

| Nazwa zmiennej | Wartość |
|---|---|
| `AWS_ROLE_ARN` | ARN roli z kroku 3 |
| `AWS_REGION` | region bucketu, np. `us-east-2` |
| `S3_BUCKET` | nazwa bucketu |
| `CLOUDFRONT_DISTRIBUTION_ID` | ID dystrybucji CloudFront |

## Krok 5. Dodaj workflow

1. W repozytorium utwórz plik `.github/workflows/deploy.yml` (*Add file → Create new file*, wpisz całą ścieżkę z ukośnikami) z poniższą treścią:

    ```yaml title=".github/workflows/deploy.yml"
    name: Publikacja do S3

    on:
      push:
        branches: [main]    # uruchom po każdym pushu na main
      workflow_dispatch:     # opcjonalnie: ręczne uruchomienie

    permissions:
      id-token: write        # potrzebne do OIDC
      contents: read

    concurrency:
      group: deploy
      cancel-in-progress: false

    jobs:
      deploy:
        runs-on: ubuntu-latest
        steps:
          - name: Pobierz kod
            uses: actions/checkout@v7

          - name: Zaloguj się do AWS przez OIDC
            uses: aws-actions/configure-aws-credentials@v6
            with:
              role-to-assume: ${{ vars.AWS_ROLE_ARN }}
              aws-region: ${{ vars.AWS_REGION }}

          - name: Skopiuj pliki do S3
            run: |
              aws s3 sync . "s3://${{ vars.S3_BUCKET }}" \
                --delete \
                --exclude ".git/*" \
                --exclude ".github/*" \
                --exclude "README.md"

          - name: Odśwież cache CloudFront
            run: |
              aws cloudfront create-invalidation \
                --distribution-id "${{ vars.CLOUDFRONT_DISTRIBUTION_ID }}" \
                --paths "/*"
    ```

2. Zatwierdź plik (**Commit changes**) na gałęzi `main`. To uruchomi pierwsze wdrożenie.

!!! warning "Opcja `--delete`"

    `--delete` usuwa z bucketu pliki, których nie ma w repozytorium. Dzięki temu bucket jest dokładnym odbiciem repozytorium, ale pliki wgrane ręcznie do S3 znikną. Nie używaj tego na bucketach, w których trzymasz inne dane.

!!! note "Wersje akcji"

    Nazwy i wersje akcji (`actions/checkout@v7`, `aws-actions/configure-aws-credentials@v6`) mogą być nowsze. Sprawdź ich strony w GitHub Marketplace.

## Krok 6. Sprawdź działanie

1. W repozytorium otwórz zakładkę **Actions** i otwórz uruchomiony workflow. Wszystkie kroki powinny mieć zielone znaczniki ✅.
2. W konsoli S3 otwórz bucket i sprawdź, czy pliki są na liście, a kolumna *Last modified* ma świeżą datę.
3. Zmień treść w `index.html` w repozytorium i zatwierdź zmianę na `main`.
4. Poczekaj na zakończenie workflow, a potem odśwież stronę `https://<imie>.<nazwa-zespolu>.chmurownia.org`. Zmiana powinna być widoczna.

!!! tip "Invalidation trwa chwilę"

    Po zakończeniu workflow odświeżenie cache w CloudFront może potrwać jeszcze od kilkudziesięciu sekund do kilku minut. Jeśli widzisz starą stronę, odczekaj i odśwież ją, wymuszając pominięcie cache (Ctrl+F5 lub Cmd+Shift+R).

## Najczęstsze problemy

| Objaw | Przyczyna | Co zrobić |
|---|---|---|
| `Credentials could not be loaded` lub `Not authorized to perform sts:AssumeRoleWithWebIdentity` | niezgodność w polityce zaufania | sprawdź w roli wartość `sub`: login, nazwa repozytorium i `main` muszą się zgadzać (wielkość liter ma znaczenie) |
| Brak `permissions: id-token: write` | workflow nie może poprosić o token OIDC | dodaj blok `permissions` jak w przykładzie |
| `AccessDenied` przy `s3 sync` | polityka roli ma złą nazwę bucketu | sprawdź nazwę bucketu w obu liniach `Resource` |
| `AccessDenied` przy `create-invalidation` | zły numer konta lub ID dystrybucji w polityce | popraw wartości w polityce |
| Workflow się nie uruchamia | plik w złym miejscu | ścieżka musi wynosić dokładnie `.github/workflows/deploy.yml` |
| Pliki `.github` lub `README.md` w buckecie | brak opcji `--exclude` | dodaj odpowiednie wyłączenia |
| Zmienna jest pusta | zmienna dodana jako *Secret* albo literówka | użyj zakładki **Variables** i sprawdź nazwy |

## Zadanie

1. Skonfiguruj rolę IAM i workflow według powyższych kroków.
2. Dodaj do strony nowy plik (np. `o-mnie.html`) oraz link do niego w `index.html`.
3. Zatwierdź zmiany na `main` i poczekaj na zielony workflow.
4. Sprawdź, czy nowa strona jest dostępna pod własną domeną.
5. Prześlij link do repozytorium i link do działającej strony.

## Sprzątanie

1. Usuń rolę `github-deploy-strona-rola` i politykę `github-deploy-strona` w IAM, jeśli nie będą już potrzebne.
2. Usuń zmienne w *Settings → Secrets and variables → Actions*.
3. Usuń bucket, dystrybucję CloudFront i rekord Route 53 według instrukcji z poprzednich stron.

[← CloudFront – domena](cloudfront-domena.md){ .md-button }
[Na stronę główną](index.md){ .md-button .md-button--primary }
