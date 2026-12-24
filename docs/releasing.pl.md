# Wydanie nowej wersji

[🇬🇧 English](releasing.md) · 🇵🇱 Polski · [← powrót do README](../README.pl.md)

Wersje tworzy [release-please](https://github.com/googleapis/release-please) na podstawie
[Conventional Commits](https://www.conventionalcommits.org) na `main`:

1. Scalaj zmiany z tytułem w formacie Conventional Commits. Przy squash merge tytułem commita zostaje tytuł pull requesta, a formatu pilnuje sprawdzenie `PR title`.
2. release-please utrzymuje jeden otwarty pull request o nazwie `chore(main): release X.Y.Z` z listą zmian. Scal go, żeby wydać wersję.
3. Scalenie tworzy tag `vX.Y.Z` i wydanie na GitHubie, a potem przesuwa tag główny (`v1`) na ten sam commit.

| Tytuł | Skutek |
|---|---|
| `feat: …` | nowa wersja minor |
| `fix: …` | nowa wersja patch |
| `feat!: …` albo stopka `BREAKING CHANGE:` | nowa wersja major |
| `ci: …`, `docs: …`, `chore: …` | nic nie jest wydawane |

Zmiana, która psuje dane wejściowe, wymagane uprawnienia albo nazwy zadań, musi wyjść jako nowa wersja major, nigdy w ramach `v1`.
Repozytoria przypięte do `v1.x` działają wtedy dalej, dopóki same nie przejdą na nową.

## Pull request z wydaniem nie pokazuje sprawdzeń

Pull requesty utworzone domyślnym tokenem nie uruchamiają żadnych workflow. Zwykle robi to zadanie `trigger-checks`, ale można je też
uruchomić ręcznie na gałęzi wydania:

```bash
gh workflow run ci.yml --ref release-please--branches--main--components--ci-workflows
gh workflow run codeql.yml --ref release-please--branches--main--components--ci-workflows
```

To samo robi przycisk „Run workflow” na stronach CI i CodeQL w zakładce Actions, jeśli wybierzesz tę gałąź. Nazwy sprawdzeń są takie
same jak w zwykłym pull requeście, więc ochrona gałęzi je uznaje.
