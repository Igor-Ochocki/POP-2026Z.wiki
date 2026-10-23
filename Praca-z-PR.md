# Praca z PR i issues

Każdy PR musi być powiązany z issue z tablicy projektu - dzięki temu na tablicy widać, kto nad czym pracuje i co jest w review.

## 1. Zacznij od issue

Weź issue z tablicy projektu i przypisz siebie (**Assignees**, jeśli nie przypisany).

Najprościej utworzyć gałąź z poziomu issue: **Development → Create a branch** - gałąź (i późniejszy PR z niej) jest od razu powiązana z issue.

## 2. Powiąż PR z issue

W **opisie PR** (nie w tytule) dodaj słowo kluczowe i numer issue:

```
Closes #12
```

- Działają: `Closes`, `Fixes`, `Resolves` (też `close`, `fixed` itd.).
- Kilka issues: `Closes #12, closes #15` - słowo kluczowe przed **każdym** numerem.
- Po merge do `main` issue zamknie się automatycznie, a karta na tablicy przejdzie do *Done*.
- PR tylko częściowo realizuje zadanie? Użyj `Part of #12` - to zwykła wzmianka, bez powiązania i bez zamykania issue.

Zapomniałeś? W otwartym PR: panel boczny **Development → ⚙ → wybierz issue**.

## 3. Sprawdź

- W PR, w panelu **Development**, widać powiązane issue.
- W issue, w panelu **Development**, widać PR.
- Na tablicy projektu pole **Linked pull requests** pokazuje PR przy karcie issue
  (jeśli kolumny nie widać: menu widoku → **Fields** → zaznacz *Linked pull requests*).

## Konwencje

- Gałąź: `<typ>/<nr-issue>-<krótki-opis>`, np. `feature/12-game-metadata-form`, `fix/31-cors-origin`.
- Tytuł PR: krótko, co zmienia, np. `Formularz metadanych gry`.
- Recenzent: Architekt (**Reviewers**).
