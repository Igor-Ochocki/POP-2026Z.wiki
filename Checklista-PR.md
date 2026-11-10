# Checklista przed wystawieniem PR

Przejdź listę przed kliknięciem **Create pull request**. Punkty pogrubione najczęściej wracały w review.

## Zakres i opis
- [ ] **1 PR = 1 sub-issue** (diagram BE, BE, diagram FE albo FE jednego PU). Zmiany innego PU albo innej części (nawet "przy okazji") - osobny PR.
- [ ] Opis PR nie jest pusty: co zmienia, `Closes #nr-sub-issue` ([Praca z PR](Praca-z-PR)), co zostaje na później.
- [ ] Commity z sensownymi nazwami (nie `fix`, `fix 2`).

## Aktualność
- [ ] **Gałąź zawiera aktualny `main`** (merge albo rebase) i nie ma konfliktów.
- [ ] Po scaleniu `main` jeszcze raz sprawdzone, że nic się nie zdublowało (np. dwa słowniki, dwa importy, stare TODO).
- [ ] Brak zdublowanych modułów, typów i DTO - najpierw sprawdź, czy coś już nie istnieje na `main` (np. `scenariosApi`, `TaskDTO`).

## Kontrakt front - backend
- [ ] **Ścieżka, metoda, parametry i pola zgodne z diagramem backendu tego PU** (np. `GET /games/{id}/scenario`, nie `/scenario/{id}`).
- [ ] `user_id` w query przy zasobach użytkownika, z `env.devUserId` (do czasu logowania).
- [ ] Front: DTO w camelCase, mapowanie na snake_case **tylko w module API** (prywatne `XxxPayload`, `toCreatePayload`, `fromResponsePayload`).
- [ ] Wartości enumów takie jak na backendzie (np. `useItem`, nie `USE_ITEM`).
- [ ] Moduł API ma jawny interfejs `IXxxApi`, jest dopisany do `apiClient`, a w kodzie nie ma `throw response.status` - błędy przychodzą jako `ApiError`.

## Frontend (MVP)
- [ ] Widok tylko renderuje i woła akcje. Brak `navigate`, `useParams`, `useEffect` z API i logiki w widoku.
- [ ] **Przejście do innego PU = wywołanie prezentera tego PU** (`useGameDefinition().actions.onOpenGame(gameId)`), nie `navigate` ani link.
- [ ] **Hook nie woła API przy samym montowaniu**, jeśli używają go inne widoki - wczytuje dane tylko na swojej trasie (`useMatch`), z danych nawigacji albo po zdarzeniu z własnego widoku.
- [ ] Stan zmieniany przez `setState((prev) => ...)`, nie przez `{ ...state }` po `await`.
- [ ] Dialogi błędów dla każdej ścieżki (422, 409, inny błąd) - nic nie znika po cichu.
- [ ] Importy przez aliasy (`@api`, `@hooks`, `@app-types`...), bez rozszerzeń `.ts` / `.tsx`.
- [ ] Brak zmian globalnych spoza PU (`global.css`, `Layout`, `HomeView`, `favicon`) i brak niezdefiniowanych zmiennych CSS.
- [ ] Trasa dopisana w `router.tsx`, jeśli jest nowy widok.

## Backend
- [ ] Kontroler: `IXxxApi(ABC)` + `router`, serwis wstrzykiwany jako `IXxxService` przez `Depends`, **bez `try/except`**.
- [ ] Błędy domenowe jako `NotFoundError` / `ConflictError` / `ForbiddenError` / `AppError` z `core/exceptions` - obsługuje je jeden handler.
- [ ] Nowy model zaimportowany w `app/models/__init__.py` i dopisany do `__all__` (kod, nie docstring).
- [ ] Testy także dla błędów (404, 409, 422, cudzy zasób), nie tylko happy path.
- [ ] `GET` nie zapisuje do bazy (wyjątek: świadomie opisany na diagramie).

## Diagramy
- [ ] Diagramy PU zaktualizowane razem z kodem i **zgodne 1:1** (nazwy metod, parametry, pola, trasy).
- [ ] Zasady z [Diagramy](Diagramy): interfejsy z `I`, metody tylko na interfejsie, pola ViewModelu tylko na presenterze.
- [ ] **Diagramy wspólne nietknięte** - nowe DTO, schematy i encje są w diagramie PU, istniejące wstawione jako puste klasy.
- [ ] Format: `<div hidden>`, `@startuml <nazwa pliku>`, `title`, wspólny styl. SVG przerenderowany (`puml <plik>.md`) i dodany do PR.

## Uruchom przed wystawieniem
```bash
# frontend
npm run build && npm run lint && npm run format:check
# backend
uv run pytest
```
- [ ] Przeklikany scenariusz główny i alternatywne w przeglądarce (z działającym backendem).
