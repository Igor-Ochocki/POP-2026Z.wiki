# Praca z PR i issues

Każdy PR musi być powiązany z issue z tablicy projektu - dzięki temu na tablicy widać, kto nad czym pracuje i co jest w review.

## Podział PU na sub-issues

Każdy przypadek użycia to issue nadrzędne (np. `PU49: Zdefiniowanie gry`) ze scenariuszem w komentarzu i **4 sub-issues**:

| Sub-issue | Zakres PR |
|---|---|
| `PUxx: diagram backend` | `diagrams/backend/<pu>.md` + SVG |
| `PUxx: backend` | kod i testy backendu zgodne z diagramem |
| `PUxx: diagram frontend` | `diagrams/frontend/<pu>-presenter.md`, `<pu>-view.md` + SVG |
| `PUxx: frontend` | kod frontendu zgodny z diagramem |

- **1 PR = 1 sub-issue.** PR zamyka swój sub-issue przez `Closes #nr` - bez `Part of` i bez częściowych zamknięć.
- Najpierw diagram, potem kod tej samej strony. Kontrakt REST (ścieżki, parametry, pola) ustala diagram backendu - frontend z niego korzysta.
- Issue PU zamyka Architekt, gdy wszystkie 4 sub-issues są zamknięte (postęp widać na karcie issue).

## 1. Zacznij od sub-issue

Weź sub-issue z tablicy projektu i przypisz siebie (**Assignees**, jeśli nie przypisany).

Najprościej utworzyć gałąź z poziomu sub-issue: **Development → Create a branch** - gałąź (i późniejszy PR z niej) jest od razu powiązana z sub-issue.

## 2. Powiąż PR z sub-issue

W **opisie PR** (nie w tytule) dodaj słowo kluczowe i numer **sub-issue**:

```
Closes #123
```

- Działają: `Closes`, `Fixes`, `Resolves` (też `close`, `fixed` itd.).
- Po merge do `main` sub-issue zamknie się automatycznie, a karta na tablicy przejdzie do *Done*.
- Nie podawaj numeru issue PU - zamykałby cały przypadek użycia.

Zapomniałeś? W otwartym PR: panel boczny **Development → ⚙ → wybierz sub-issue**.

## 3. Sprawdź

- W PR, w panelu **Development**, widać powiązany sub-issue.
- W sub-issue, w panelu **Development**, widać PR.
- Na tablicy projektu pole **Linked pull requests** pokazuje PR przy karcie
  (jeśli kolumny nie widać: menu widoku → **Fields** → zaznacz *Linked pull requests*).

## 4. Zanim wystawisz PR

Przejdź [Checklistę PR](Checklista-PR) - aktualny `main`, kontrakt front-backend, diagramy 1:1 z kodem, build/lint/testy.

## Konwencje

- Gałąź: `<typ>/<nr-sub-issue>-<krótki-opis>`, np. `feature/123-pu49-backend`, `diagram/124-pu49-frontend`, `fix/31-cors-origin`.
- Tytuł PR: `PUxx: <zakres> - <co zmienia>`, np. `PU49: frontend - zapis szkicu gry`.
- Opis PR wypełniony: co zmienia, `Closes #nr-sub-issue`, co zostaje na później.
- Recenzent: Architekt (**Reviewers**).
