# Frontend

React 19 + TypeScript (Vite), stylowanie **czystym CSS**. Pakiety pomocnicze:
`react-router` (nawigacja), `@mui/icons-material` (tylko ikony - komponentów MUI nie używamy), `axios` (HTTP), `@fullcalendar/react` (kalendarz PU1).

## Instalacja i uruchomienie

Wymagane: Node.js 22+.

```bash
cd frontend
cp .env.example .env   # Windows PowerShell: Copy-Item .env.example .env
npm install
npm run dev            # http://localhost:5173
```

| Komenda                | Opis                                   |
|------------------------|----------------------------------------|
| `npm run dev`          | serwer deweloperski z hot reload       |
| `npm run build`        | sprawdzenie typów (`tsc`) + build      |
| `npm run lint`         | lint (oxlint)                          |
| `npm run format`       | formatowanie (Prettier)                |
| `npm run format:check` | sprawdzenie formatowania               |
| `npm run preview`      | podgląd builda                         |

`.env` (po zmianie zrestartuj `npm run dev`):
- `VITE_API_URL` - adres backendu (domyślnie `http://localhost:8000`).
- `VITE_DEV_USER_ID` - tymczasowy identyfikator użytkownika wysyłany jako `user_id` (do czasu logowania).

## Architektura (MVP)

```
View  ->  IXxxActions  ->  Presenter (useXxx)  ->  IXxxApi (apiClient.xxx)  ->  httpClient (axios)  ->  backend
                           Presenter  ->  IXxxWindows  ->  View / dialogi
```

- **View** - tylko renderuje `state` i woła `actions`. Nie woła API, nie używa `navigate`, `useParams` ani logiki.
- **Presenter (hook `useXxx`)** - właściciel stanu `XxxViewModel`, realizuje `IXxxActions`, zmienia widoki i dialogi przez `IXxxWindows` (`createXxxWindows(setState, navigate)`).
- **API proxy** - moduł `xxxApi` z jawnym interfejsem `IXxxApi`, zarejestrowany w `apiClient`. Hooki używają wyłącznie `apiClient.xxx`.
- **httpClient** - jedyna instancja axios. Interceptor zamienia każdy błąd na `ApiError` (`status: number | null`), więc hooki nie importują axios.

Diagramy i zasady nazewnictwa: [Diagramy](Diagramy).

## Kluczowe ustalenia (iteracja 2)

- **Nazwy:** jeden przedrostek na PU - `XxxView`, `XxxViewModel`, `IXxxActions`, `IXxxWindows`, `XxxWindows`, `useXxx`. Interfejsy zawsze od `I`.
- **DTO w camelCase.** Mapowanie na snake_case backendu tylko w module API: prywatne `XxxPayload` + `toCreatePayload` / `fromResponsePayload`.
- **Porty API mają te same nazwy co na backendzie:** `IGamesApi` (`apiClient.games`), `IScenariosApi` (`apiClient.scenarios`), `IActionsApi` (`apiClient.actions`), `ICalendarApi` (`apiClient.calendar`), `IReservationsApi` (`apiClient.reservations`, PU2).
- **`user_id`** - parametr metod API (`saveGame(userId, ...)`), hook bierze go z `env.devUserId`.
- **Przejście do innego PU = wywołanie jego prezentera z widoku**, np. kafelek w `GameDefinitionView` woła `useScenarioEditor().actions.onOpenScenarioEditor(gameId)`, a "Zamknij" w edytorze `useGameDefinition().actions.onOpenGame(gameId)`.
- **Hook używany przez inne widoki nie woła API przy montowaniu.** Dane wczytuje tylko:
  - na swojej trasie (`useMatch('/creator/games/:gameId/scenario')`),
  - gdy przyszły dane w nawigacji (`GameListNavigationState`),
  - albo po zdarzeniu z własnego widoku (`onChangeMonth` z kalendarza).
- **Błędy:** `e instanceof ApiError && e.status === 422` -> dialog niepoprawnych danych, `409` -> konflikt, inny -> dialog błędu zapisu. Niepełny formularz sprawdzamy przed wysłaniem.
- **Gra (PU49)** - zapis parametrów od razu tworzy szkic (`as_draft = true`), gra dostaje `gameId`. Od tego momentu działają PU wymagające `gameId` (scenariusz, akcje).
- **Statusy gry** w UI przez `gameStatusLabel(status)` (`Draft` -> "W edycji", `Submitted` -> "Oczekuje na weryfikację").

## Trasy

| Trasa | Widok | PU |
|---|---|---|
| `/` | `HomeView` (status backendu, poza systemem) | - |
| `/calendar` | `CalendarView` | PU1 |
| `/creator` | `CreatorPanelView` | PU49 |
| `/creator/games` | `GameListView` | PU25 |
| `/creator/games/:gameId` (`new` = nowa gra) | `GameDefinitionView` | PU49 |
| `/creator/games/:gameId/actions/new` | `ActionDefinitionView` | PU51 |
| `/creator/games/:gameId/scenario` | `ScenarioEditorView` | PU56 |
| `/creator/games/:gameId/scenario/new-task` | `NewTaskView` | PU57 |

## Struktura

```
src/
  api/
    httpClient.ts        # jedyna instancja axios + interceptor ApiError
    apiError.ts          # ApiError(status, message)
    apiClient.ts         # rejestr modułów API
    modules/xxxApi.ts    # IXxxApi + mapowanie DTO <-> payload
  hooks/useXxx.ts        # presentery
  types/xxx.ts           # DTO, XxxViewModel, IXxxActions, IXxxWindows
  views/XxxView/         # XxxView.tsx + XxxView.css
  components/            # współdzielone komponenty (Layout, MessageDialog, ...)
  styles/global.css      # zmienne CSS (kolory) i style globalne
  router.tsx             # rejestr tras
  config/env.ts          # odczyt zmiennych VITE_*
```

Wzorzec do skopiowania (mały, kompletny PU1): `types/calendar.ts` -> `api/modules/calendarApi.ts` -> `hooks/useCalendar.ts` -> `views/CalendarView/`.

## Jak dodać funkcjonalność

1. **Typy** - `src/types/xxx.ts`: DTO (camelCase), `XxxViewModel`, `IXxxActions`, `IXxxWindows`.
2. **Moduł API** - `src/api/modules/xxxApi.ts`:
   ```ts
   export interface IGamesApi {
     saveGame(userId: string, metadata: GameCreateDTO, asDraft: boolean): Promise<GameResponseDTO>;
   }

   interface GameCreatePayload { title: string; min_players: number; /* ... */ }

   export const createGamesApi = (http: AxiosInstance): IGamesApi => ({
     saveGame: async (userId, metadata, asDraft) => {
       const { data } = await http.post<GameResponsePayload>('/games', toCreatePayload(metadata), {
         params: { user_id: userId, as_draft: asDraft },
       });
       return fromResponsePayload(data);
     },
   });
   ```
3. **Rejestracja** - w `src/api/apiClient.ts`: `games: createGamesApi(httpClient),`.
4. **Hook** - `src/hooks/useXxx.ts`: stan (`useState<XxxViewModel>`), `createXxxWindows(...)`, zwraca `{ state, actions }` typowane `IXxxActions`.
5. **Widok** - `src/views/XxxView/` (`.tsx` + `.css`), używa tylko hooków (własnego i - przy przejściach - prezenterów innych PU).
6. **Trasa** - wpis w `src/router.tsx`.
7. **Diagramy** - presenter i widok PU w `diagrams/frontend/`, nowe DTO w diagramie presentera PU; `frontend/interfaces` uzupełnia Architekt ([Diagramy](Diagramy)).

## Konwencje

- Importy przez aliasy, bez `../../` i bez rozszerzeń `.ts`/`.tsx`. Względnie importujemy tylko pliki z tego samego katalogu (`./XxxView.css`).

  | Alias            | Katalog            | Przykład                                              |
  |------------------|--------------------|-------------------------------------------------------|
  | `@api/*`         | `src/api/`         | `import { apiClient } from '@api/apiClient'`          |
  | `@hooks/*`       | `src/hooks/`       | `import { useCalendar } from '@hooks/useCalendar'`    |
  | `@views/*`       | `src/views/`       | `import { HomeView } from '@views/HomeView/HomeView'` |
  | `@components/*`  | `src/components/`  | `import { Layout } from '@components/Layout/Layout'`  |
  | `@app-types/*`   | `src/types/`       | `import type { CalendarEventDTO } from '@app-types/calendar'` |
  | `@config/*`      | `src/config/`      | `import { env } from '@config/env'`                   |
  | `@styles/*`      | `src/styles/`      | `import '@styles/global.css'`                         |
  | `@/*`            | `src/`             | reszta, np. `import { router } from '@/router'`       |

  `@app-types` zamiast `@types`, bo `@types/...` to pakiety npm z typami (`@types/react`).
  Aliasy są zdefiniowane w `tsconfig.app.json` (`paths`) i `vite.config.ts` (`aliases`) - nowy alias dodajemy w obu miejscach.
- Każdy widok/komponent ma własny plik `.css` obok `.tsx`; klasy w stylu BEM: `blok__element--modyfikator`.
- Kolory i odstępy przez zmienne z `styles/global.css` (`var(--color-primary)`) - tylko istniejące zmienne.
- Ikony: `import HomeIcon from '@mui/icons-material/Home'` (import pojedynczej ikony, nie z indeksu).
- Stan zmieniamy funkcyjnie: `setState((prev) => ({ ...prev, ... }))`.
- Przed PR: `npm run build`, `npm run lint`, `npm run format:check` - [Checklista PR](Checklista-PR).
