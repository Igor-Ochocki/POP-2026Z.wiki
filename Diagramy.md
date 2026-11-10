# Diagramy

Diagramy są tylko w PlantUML, w katalogu `diagrams/` repozytorium. Źródło jest w pliku `.md` (blok `<div hidden>`), a obok w `rendered/` leży wyrenderowany SVG.

## Zasady (iteracja 2)

**Format pliku**
- `@startuml <nazwa>` - nazwa = nazwa pliku (`game-list-view.md` -> `@startuml game-list-view`), wtedy SVG trafia do `rendered/<nazwa>.svg`, do którego odwołuje się markdown.
- Wspólny styl na początku diagramu (`skinparam classAttributeIconSize 0`, `packageStyle rectangle`, `shadowing false`, `roundcorner 4`, `linetype polyline`, `hide empty members`) i `title PUxx Nazwa - presenter / widok / backend`.
- Render jednego pliku: `puml <plik>.md` z folderu, w którym leży. Commitujemy `.md` i `.svg`.

**Nazewnictwo** (to samo w kodzie i na diagramach)

| Element | Wzór | Przykład |
|---|---|---|
| Interfejs | zawsze `I` + PascalCase | `IGameDefinitionActions` |
| Widok | `XxxView` (+ `XxxPanel`, `XxxDialog`) | `GameDefinitionView` |
| Presenter | `useXxx` realizuje `IXxxActions`, używa `IXxxWindows` | `useGameDefinition` |
| Okna | `IXxxWindows` + klasa `XxxWindows` | `GameDefinitionWindows` |
| Stan widoku | `XxxViewModel` `<<State>>` | `GameDefinitionViewModel` |
| Port API frontu | `IXxxApi`, moduł `xxxApi`, `apiClient.xxx` | `IScenariosApi`, `scenariosApi` |
| Port REST backendu | `IXxxApi(ABC)` w kontrolerze | `IGamesApi` |
| Serwis | `IXxxService(ABC)` + `XxxService` | `IGamesService` |
| DTO / schemat | `XxxDTO` (camelCase) / `XxxSchema` (snake_case) | `GameCreateDTO` / `GameCreateSchema` |

Jeden przedrostek na cały PU (`GameDefinitionView`, `IGameDefinitionActions`, `GameDefinitionWindows`, `useGameDefinition`).
Porty API mają te same nazwy na froncie i backendzie (`IGamesApi`, `IScenariosApi`, `IActionsApi`, `ICalendarApi`, `IReservationsApi`).

**Bez powtórzeń**
- Metody tylko na interfejsie. Implementacja (hook, serwis, kontroler) pokazuje tylko swój stan i metody prywatne.
- Pola `XxxViewModel` tylko na diagramie presentera. Na diagramie widoku ViewModel to pusta klasa.
- Element, który już jest na diagramie wspólnym (`frontend/interfaces`, `backend/interfaces`, `backend/data-model`), wstawiamy jako pustą klasę z odwołaniem.
- Nowe DTO, schematy, encje i enumy rysujemy **w diagramie swojego PU** (wszystko w jednym diagramie, z polami) - **diagramów wspólnych nie edytujemy**. Na koniec iteracji Architekt przenosi je do diagramów wspólnych, żeby uniknąć konfliktów przy równoległej pracy.
- Przejścia do innych PU: na diagramie widoku strzałka do `IYyyActions` innego PU z podpisem metody, np. `onOpenGame (PU49)`.
- Rzeczy jeszcze niezaimplementowane: `<<planned>>` albo notka "w przygotowaniu".

**Diagramy sekwencji**
- *Realizacja przypadku użycia* (`use-case-realization/`) - jeden na PU, poziom komponentów i interfejsów, frontend i backend razem. Interfejs to osobna linia życia (port): `View -> IXxxActions -> useXxx -> IXxxApi -> xxxApi -> IXxxApi (REST) -> Controller -> IXxxService -> Service -> SQLite`. Scenariusz główny + alternatywne w `alt` / `opt`, inne PU przez `ref`.
- *Realizacja interfejsu* (`interface-realization/`) - wnętrze komponentu na poziomie obiektów (stan, prywatne funkcje, sesja bazy, encje). Tylko dla nietrywialnych metod.

## Architektura

| Diagram | Opis |
|---|---|
| [Model struktury logicznej - przegląd](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/logic_structure_model.md) | Warstwy frontendu i backendu oraz interfejsy między nimi (`IXxxActions`, `IXxxWindows`, `IXxxApi`, `IXxxService`) |
| [Komponenty frontendu](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/logic_structure_frontend.md) | Widoki, prezentery i moduły API każdego PU z interfejsami |
| [Komponenty backendu](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/logic_structure_backend.md) | Porty REST, kontrolery, serwisy, ORM i baza każdego PU |
| [Diagram wdrożenia](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/deployment.md) | Węzły i artefakty: przeglądarka (SPA), serwer (FastAPI/Uvicorn), SQLite |

![Diagram wdrożenia](https://raw.githubusercontent.com/Igor-Ochocki/POP-2026Z/main/diagrams/rendered/deployment.svg)

## Frontend

Wspólne: [DTO i porty API](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/interfaces.md).

| PU | Presenter | Widok |
|---|---|---|
| PU1 Wyświetlanie kalendarza | [calendar-presenter](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/calendar-presenter.md) | [calendar-view](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/calendar-view.md) |
| PU2 Rezerwacja czasu dla gry | [reservation-presenter](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/reservation-presenter.md) | [reservation-view](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/reservation-view.md) |
| PU25 Lista gier twórcy | [game-list-presenter](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/game-list-presenter.md) | [game-list-view](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/game-list-view.md) |
| PU49 Zdefiniowanie gry | [game-definition-presenter](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/game-definition-presenter.md) | [game-definition-view](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/game-definition-view.md) |
| PU51 Zdefiniowanie akcji | [action-definition-presenter](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/action-definition-presenter.md) | [action-definition-view](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/action-definition-view.md) |
| PU56 Scenariusz w edytorze | [scenario-editor-presenter](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/scenario-editor-presenter.md) | [scenario-editor-view](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/scenario-editor-view.md) |
| PU57 Projektowanie zadania | [new-task-presenter](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/new-task-presenter.md) | [new-task-view](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/new-task-view.md) |

## Backend

Wspólne: [schematy API i wyjątki](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/interfaces.md), [model danych](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/data-model.md).

| PU | Diagram (port REST, kontroler, serwis) |
|---|---|
| PU1 Wyświetlanie kalendarza | [calendar](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/calendar.md) |
| PU2 Rezerwacja czasu dla gry | [reservation](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/reservation.md) |
| PU25 Lista gier twórcy | [game-list](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/game-list.md) |
| PU49 Zdefiniowanie gry | [game-definition](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/game-definition.md) |
| PU51 Zdefiniowanie akcji | [action-definition](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/action-definition.md) |
| PU56 Scenariusz w edytorze | [scenario-editor](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/scenario-editor.md) |
| PU57 Projektowanie zadania | [new-task](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/new-task.md) |


## Specyfikacja realizacji przypadków użycia

[PU1](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/use-case-realization/pu1-wyswietlanie-kalendarza.md) ·
[PU2](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/use-case-realization/pu2-rezerwacja-czasu.md) ·
[PU25](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/use-case-realization/pu25-lista-gier.md) ·
[PU49](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/use-case-realization/pu49-zdefiniowanie-gry.md) ·
[PU51](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/use-case-realization/pu51-zdefiniowanie-akcji.md) ·
[PU56](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/use-case-realization/pu56-scenariusz-w-edytorze.md) ·
[PU57](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/use-case-realization/pu57-projektowanie-zadania.md)

## Specyfikacja realizacji interfejsów

| Frontend | Backend |
|---|---|
| [IGameDefinitionActions](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/game-definition-actions.md) | [IGamesService](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/backend/games-service.md) |
| [IGameListActions](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/game-list-actions.md) | [IActionsService](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/backend/actions-service.md) |
| [IScenarioEditorActions](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/scenario-editor-actions.md) | [IScenariosService](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/backend/scenarios-service.md) |
| [INewTaskActions](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/new-task-actions.md) | [ICalendarService](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/backend/calendar-service.md) |
| [IActionDefinitionActions](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/action-definition-actions.md) | [IReservationsService](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/backend/reservations-service.md) |
| [ICalendarActions](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/calendar-actions.md) | [Porty REST - kontroler i obsługa błędów](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/backend/controller-pipeline.md) |
| [IReservationActions](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/reservation-actions.md) | |
| [Porty API (moduły API, httpClient)](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/interface-realization/frontend/api-modules.md) | |
