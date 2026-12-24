<div align="center">

# ci-workflows

**Gotowe sprawdzenia GitHub Actions wspólne dla wszystkich moich repozytoriów, żeby nie kopiować tego samego CI do każdego z nich.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/ci-workflows/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/ci-workflows/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/pi0trdotsys/ci-workflows)](https://github.com/pi0trdotsys/ci-workflows/releases/latest)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-reusable_workflows-2088FF?logo=githubactions&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/ci-workflows)](LICENSE)

[**Lista workflow**](#lista-workflow) · [Wydania](https://github.com/pi0trdotsys/ci-workflows/releases) · [Zgłoś problem](https://github.com/pi0trdotsys/ci-workflows/issues)

</div>

Każde repozytorium potrzebuje tych samych porządków: sprawdzania workflow i linków, pilnowania dziurawych zależności, scalania
bezpiecznych aktualizacji, publikowania wydań. Tutaj każda z tych rzeczy jest napisana raz jako workflow wielokrotnego użytku
(`on: workflow_call`), a repozytorium wywołuje ją kilkoma wierszami. Poprawka zrobiona tutaj trafia do każdego repozytorium jako mała
aktualizacja od Dependabota.

## Funkcje

- **[dependabot-automerge](#dependabot-automerge)**: scala bezpieczne aktualizacje od Dependabota, gdy wszystkie inne sprawdzenia są zielone.
- **[lint-workflows](#lint-workflows)**: znajduje błędy i luki bezpieczeństwa w `.github/workflows`.
- **[links](#links)**: znajduje zepsute linki w plikach Markdown i HTML.
- **[dependency-review](#dependency-review)**: zatrzymuje pull request, który dodaje zależność z poważną znaną luką.
- **[osv-scanner](#osv-scanner)**: szuka luk w plikach lock; stare zgłasza, a pull request blokują tylko nowe.
- **[android-release](#android-release)**: buduje, podpisuje i publikuje aplikację na Androida, a wydania, które telefony by odrzuciły, nie wypuszcza.
- **Przypięte i ostrożne**: każda akcja w środku jest przypięta do pełnego SHA commita (albo skrótu obrazu), a każdy workflow prosi o najmniejsze możliwe uprawnienia.

## Jak zacząć

### Instalacja

Dodaj plik do `.github/workflows/` w swoim repozytorium. Ten sprawdza same workflow:

```yaml
name: Lint workflows
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  lint:
    uses: pi0trdotsys/ci-workflows/.github/workflows/lint-workflows.yml@<pełne sha> # vX.Y.Z
```

W miejsce `<pełne sha>` i `vX.Y.Z` wpisz najnowszą wersję. To polecenie wypisuje wszystkie:

```bash
git ls-remote https://github.com/pi0trdotsys/ci-workflows 'v*'
```

Pełnego SHA nie da się później przestawić na inny kod, więc to bezpieczny wybór. Działa też tag `v1`, jeśli wolisz dostawać każdą nową
wersję bez pull requesta.

### Aktualizacja

Włącz ekosystem `github-actions` w `.github/dependabot.yml`. Gdy pojawi się nowy tag `vX.Y.Z`, Dependabot otworzy pull request, który
zmienia razem SHA i komentarz z wersją, uruchomią się na nim twoje własne sprawdzenia, a
[dependabot-automerge](#dependabot-automerge) scali go, gdy będą zielone.

## Lista workflow

Wywołany workflow nigdy nie ma większych uprawnień niż ten, który go wywołuje, więc trzeba je nadać tak, jak w tabeli.

| Workflow | Kiedy go uruchamiać | Uprawnienia w wywołującym | Czego jeszcze potrzebuje |
|---|---|---|---|
| [dependabot-automerge](#dependabot-automerge) | `pull_request` | `contents: write`, `pull-requests: write`, `actions: read` | |
| [lint-workflows](#lint-workflows) | `push`, `pull_request` | `contents: read` | |
| [links](#links) | `push`, `pull_request` | `contents: read` | |
| [dependency-review](#dependency-review) | `pull_request` | `contents: read` | włączonego grafu zależności (dependency graph) w repozytorium |
| [osv-scanner](#osv-scanner) | `pull_request`, `schedule` | `actions: read`, `contents: read`, `security-events: write` | |
| [android-release](#android-release) | `workflow_dispatch` | `contents: write` | czterech sekretów do podpisu i pliku `CHANGELOG.md` |

### dependabot-automerge

[`dependabot-automerge.yml`](.github/workflows/dependabot-automerge.yml) scala pull request od Dependabota, gdy wszystkie pozostałe
workflow na nim są zielone:

- **aktualizacje GitHub Actions**: zawsze, także do nowej wersji major
- **aktualizacje npm i bun**: tylko bez zmiany wersji major
- **cała reszta** (pip, Gradle, Docker i inne): zostaje do ręcznego przejrzenia

Jeśli któreś sprawdzenie się nie uda albo nie skończy na czas, pull request zostaje otwarty. Zadanie nigdy nie pobiera ani nie uruchamia
kodu z pull requesta.

```yaml
name: Dependabot auto-merge
on: pull_request
permissions: {}
jobs:
  automerge:
    permissions:
      contents: write
      pull-requests: write
      actions: read
    uses: pi0trdotsys/ci-workflows/.github/workflows/dependabot-automerge.yml@<pełne sha> # vX.Y.Z
```

Użyj zwykłego zdarzenia `pull_request`; `pull_request_target` jest ograniczone w publicznych repozytoriach.

| Parametr | Domyślnie | Znaczenie |
|---|---|---|
| `merge-method` | `squash` | `squash`, `merge` albo `rebase` |
| `max-polls` | `160` | ile razy sprawdzić pozostałe uruchomienia, co 30 sekund |

### lint-workflows

[`lint-workflows.yml`](.github/workflows/lint-workflows.yml) sprawdza `.github/workflows` w dwóch osobnych zadaniach:
[actionlint](https://github.com/rhysd/actionlint) szuka błędów w składni, wyrażeniach i skryptach, a [zizmor](https://docs.zizmor.sh)
luk bezpieczeństwa. Przykład jest w części [Instalacja](#instalacja).

| Parametr | Domyślnie | Znaczenie |
|---|---|---|
| `args` | puste | dodatkowe argumenty dla actionlint |
| `zizmor` | `true` | `false` pomija zadanie zizmor |
| `zizmor-min-severity` | `medium` | najniższy zgłaszany poziom; `low` zgłasza też uwagi o stylu, takie jak `self-repository` |

zizmor korzysta z domyślnego tokena tylko do odczytu, razem ze sprawdzeniami online (podstawione commity, akcje ze znanymi lukami),
a wynik podaje jako zwykły tekst i adnotacje w pull requeście. Nie wysyła wyników do code scanning, bo to wymaga `security-events: write`
w wywołującym workflow; jeśli chcesz, dodaj to samodzielnie. Sprawdzane są tylko workflow, bez `dependabot.yml`. Zaakceptowane uwagi
wpisz do `.github/zizmor.yml` w swoim repozytorium, każdą z komentarzem, który mówi dlaczego:

```yaml
rules:
  cache-poisoning:
    ignore:
      - release.yml:42:9 # release build may read the build cache; only runs on tags, no cache is ever written from PRs
```

### links

[`links.yml`](.github/workflows/links.yml) sprawdza linki programem [lychee](https://github.com/lycheeverse/lychee-action). Domyślnie działa
bez internetu i sprawdza tylko linki między plikami w repozytorium.

```yaml
name: Links
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  links:
    uses: pi0trdotsys/ci-workflows/.github/workflows/links.yml@<pełne sha> # vX.Y.Z
    # with:
    #   args: --no-progress --max-retries 2 --accept 200,204,429 README.md   # sprawdza też adresy zewnętrzne
```

| Parametr | Domyślnie | Znaczenie |
|---|---|---|
| `args` | `--offline --no-progress '**/*.html' '**/*.md'` | argumenty dla lychee; `--root-dir` dodaje się samo |
| `fail` | `true` | zepsuty link kończy zadanie błędem |

### dependency-review

[`dependency-review.yml`](.github/workflows/dependency-review.yml) odrzuca pull request, który dodaje zależność ze znaną luką o wysokiej lub
krytycznej wadze. Nie sprawdza licencji i nie komentuje pull requesta; wynik jest w podsumowaniu zadania.

```yaml
name: Dependency review
on: pull_request
permissions:
  contents: read
jobs:
  dependency-review:
    uses: pi0trdotsys/ci-workflows/.github/workflows/dependency-review.yml@<pełne sha> # vX.Y.Z
```

| Parametr | Domyślnie | Znaczenie |
|---|---|---|
| `fail-on-severity` | `high` | najniższa waga, która kończy sprawdzenie błędem: `low`, `moderate`, `high` albo `critical` |

### osv-scanner

[`osv-scanner.yml`](.github/workflows/osv-scanner.yml) uruchamia [OSV-Scanner](https://github.com/google/osv-scanner-action) na plikach lock.
W pull requeście błędem kończą się tylko luki, które ten pull request wprowadza. Przy każdym innym zdarzeniu skanuje całość, wysyła wyniki
do code scanning i nigdy nie kończy się błędem, więc starsze problemy nikogo nie blokują.

```yaml
name: OSV-Scanner
on:
  pull_request:
  schedule:
    - cron: "23 5 * * 1"
permissions:
  contents: read
jobs:
  osv-scanner:
    permissions:
      actions: read
      contents: read
      security-events: write
    uses: pi0trdotsys/ci-workflows/.github/workflows/osv-scanner.yml@<pełne sha> # vX.Y.Z
```

| Parametr | Domyślnie | Znaczenie |
|---|---|---|
| `scan-args` | `-r ./` | argumenty dla osv-scanner, po jednym w wierszu |

### android-release

[`android-release.yml`](.github/workflows/android-release.yml) buduje aplikację na Androida, podpisuje ją i publikuje jako wydanie na GitHubie,
gotowe do aktualizacji z wnętrza aplikacji. Jest nowszy niż v1.1.0. Nie opublikuje wydania, gdy:

- w `CHANGELOG.md` nie ma listy zmian dla tej wersji
- ta wersja jest już opublikowana albo `versionCode` nie jest wyższy niż w poprzednim wydaniu
- klucz podpisu jest inny niż w poprzednim wydaniu, bo telefony odrzuciłyby taką aktualizację

```yaml
name: Release
on: workflow_dispatch
permissions: {}
jobs:
  release:
    permissions:
      contents: write
    uses: pi0trdotsys/ci-workflows/.github/workflows/android-release.yml@<pełne sha> # vX.Y.Z
    with:
      name: my-app
      # tylko aplikacje z Capacitorem: najpierw buduje część webową
      web-build: bun install --frozen-lockfile && bun run build && bunx cap sync android
    secrets:
      keystore: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
      keystore-password: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      key-alias: ${{ secrets.ANDROID_KEY_ALIAS }}
      key-password: ${{ secrets.ANDROID_KEY_PASSWORD }}
```

Żeby wydać wersję, podnieś `versionName` i `versionCode`, dodaj do `CHANGELOG.md` sekcję `## <wersja>` ze zmianami, scal i uruchom workflow.
Ta sekcja staje się opisem wydania, a aplikacja pokazuje ją przed aktualizacją. Gradle nie musi podpisywać APK: workflow robi to
w osobnym zadaniu, więc samo budowanie nigdy nie widzi klucza.

| Parametr | Domyślnie | Znaczenie |
|---|---|---|
| `name` | wymagany | początek nazwy pliku APK, na przykład `push-pal` |
| `working-directory` | `android` | folder z `gradlew` |
| `web-build` | puste | polecenie, które najpierw buduje część webową; Bun instaluje się tylko wtedy, gdy je podasz |
| `gradle-tasks` | `:app:testDebugUnitTest :app:assembleRelease` | zadania, które testują aplikację i budują APK |
| `apk` | `app/build/outputs/apk/release/*.apk` | gdzie jest zbudowany APK; musi pasować dokładnie jeden plik |
| `java-version` | `21` | wersja Javy |
| `changelog` | `CHANGELOG.md` | plik z listą zmian |
| `allow-new-key` | `false` | publikuje mimo innego klucza podpisu; każdy musi wtedy raz odinstalować aplikację i traci jej dane |

Nie ma wspólnego workflow do testowania pull requestów na Androida. Zadania Gradle w moich repozytoriach za bardzo się różnią (warianty,
konfiguracja SDK i NDK, testy na emulatorze), więc wspólne byłoby tylko cienką nakładką. Publikowanie wszędzie wygląda tak samo, dlatego ta
część jest wspólna.

## Technologie

- **Platforma**: GitHub Actions, workflow wielokrotnego użytku
- **Sprawdzenia**: actionlint, zizmor, lychee, dependency-review-action, OSV-Scanner
- **Wydania na Androida**: Gradle, `zipalign` i `apksigner`, GitHub CLI
- **Wersje**: release-please; to repozytorium sprawdza CodeQL

## Dla deweloperów

To repozytorium sprawdza się własnymi plikami: [`ci.yml`](.github/workflows/ci.yml) wywołuje `lint-workflows.yml`,
a [`dependency-checks.yml`](.github/workflows/dependency-checks.yml) wywołuje `osv-scanner.yml`, gdy zmienia go pull request.
`dependency-review.yml` nie jest tu testowany, bo graf zależności jest w tym repozytorium wyłączony.

Nowe wersje tworzy [release-please](https://github.com/googleapis/release-please) na podstawie tytułów scalonych pull requestów.
[docs/releasing.pl.md](docs/releasing.pl.md) opisuje, które tytuły dają nową wersję, co jest zmianą niezgodną wstecz i co zrobić, gdy pull
request z wydaniem nie pokazuje sprawdzeń.

## Status projektu

Projekt jest aktywny i używany w moich repozytoriach. W ramach `v1` parametry, uprawnienia i nazwy zadań pozostają zgodne; zmiana
niezgodna wstecz dostaje nową wersję major.

## Licencja

MIT, zobacz [LICENSE](LICENSE).
