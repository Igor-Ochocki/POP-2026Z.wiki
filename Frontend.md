# Frontend

React 19 + TypeScript (Vite), stylowanie **czystym CSS**. Pakiety pomocnicze:
`react-router` (nawigacja), `@mui/icons-material` (tylko ikony - komponentów MUI nie używamy), `axios` (HTTP).

## Instalacja i uruchomienie

Wymagane: Node.js 22+.

```bash
cd frontend
cp .env.example .env   # Windows PowerShell: Copy-Item .env.example .env
npm install
npm run dev            # http://localhost:5173
```

| Komenda           | Opis                                   |
|-------------------|----------------------------------------|
| `npm run dev`     | serwer deweloperski z hot reload       |
| `npm run build`   | sprawdzenie typów (`tsc`) + build      |
| `npm run lint`    | lint (oxlint)                          |
| `npm run preview` | podgląd builda                         |

`.env`: `VITE_API_URL` - adres backendu (domyślnie `http://localhost:8000`). Po zmianie `.env` zrestartuj `npm run dev`.

## Architektura (MVP)

```
View (komponent)  ->  Presenter (hook)  ->  apiClient.<moduł>  ->  httpClient (axios)  ->  backend
```

- **View** - tylko renderuje. Dostaje `state` i `actions` z hooka; **nie** woła API i nie trzyma logiki.
- **Presenter (hook)** - właściciel stanu widoku (`useState`), implementuje interfejs akcji `I...Actions`.
- **API proxy** - jeden klient `apiClient`, do którego każdy dopina swój moduł. Hooki używają wyłącznie `apiClient`.
- **httpClient** - jedyna instancja axios (baseURL, interceptory). Nigdzie indziej nie importujemy `axios`.

Stan **nie** jest częścią interfejsu akcji - interfejs `I...Actions` zawiera tylko metody.

## Struktura

```
src/
  api/
    httpClient.ts        # jedyna instancja axios
    apiClient.ts         # rejestr modułów API
    modules/xxxApi.ts    # moduł API dla zasobu backendu
  hooks/useXxx.ts        # presentery
  types/xxx.ts           # DTO, ViewModel, I...Actions
  views/XxxView/         # XxxView.tsx + XxxView.css
  components/            # współdzielone komponenty (np. Layout)
  styles/global.css      # zmienne CSS (kolory) i style globalne
  router.tsx             # rejestr tras
  config/env.ts          # odczyt zmiennych VITE_*
```

Wzorzec do skopiowania: `types/health.ts` -> `api/modules/healthApi.ts` -> `hooks/useHealth.ts` -> `views/HomeView/`.

## Jak dodać funkcjonalność (np. gry)

1. **Typy** - `src/types/game.ts`: DTO, ViewModel, interfejs akcji (same metody).
2. **Moduł API** - `src/api/modules/gamesApi.ts`:
   ```ts
   export const createGamesApi = (http: AxiosInstance) => ({
     saveGame: async (dto: GameMetadataDTO, asDraft: boolean) =>
       (await http.post<GameMetadataDTO>('/games', dto, { params: { asDraft } })).data,
   })
   ```
3. **Rejestracja** - w `src/api/apiClient.ts`: `games: createGamesApi(httpClient),`
4. **Hook** - `src/hooks/useGameDefinition.ts`: trzyma stan, woła `apiClient.games.saveGame(...)`, zwraca `{ state, actions }`.
5. **Widok** - `src/views/GameDefinitionView/` (`.tsx` + `.css`), używa tylko hooka.
6. **Trasa** - dodaj wpis w `src/router.tsx`.

## Konwencje

- Importy przez aliasy, bez `../../`. Względnie importujemy tylko pliki z tego samego katalogu (`./XxxView.css`).

  | Alias            | Katalog            | Przykład                                              |
  |------------------|--------------------|-------------------------------------------------------|
  | `@api/*`         | `src/api/`         | `import { apiClient } from '@api/apiClient'`          |
  | `@hooks/*`       | `src/hooks/`       | `import { useHealth } from '@hooks/useHealth'`        |
  | `@views/*`       | `src/views/`       | `import { HomeView } from '@views/HomeView/HomeView'` |
  | `@components/*`  | `src/components/`  | `import { Layout } from '@components/Layout/Layout'`  |
  | `@app-types/*`   | `src/types/`       | `import type { HealthStatusDTO } from '@app-types/health'` |
  | `@config/*`      | `src/config/`      | `import { env } from '@config/env'`                   |
  | `@styles/*`      | `src/styles/`      | `import '@styles/global.css'`                         |
  | `@/*`            | `src/`             | reszta, np. `import { router } from '@/router'`       |

  `@app-types` zamiast `@types`, bo `@types/...` to pakiety npm z typami (`@types/react`).
  Aliasy są zdefiniowane w `tsconfig.app.json` (`paths`) i `vite.config.ts` (`aliases`) - nowy alias dodajemy w obu miejscach.
- Każdy widok/komponent ma własny plik `.css` obok `.tsx`; klasy w stylu BEM: `blok__element--modyfikator`.
- Kolory i odstępy przez zmienne z `styles/global.css` (`var(--color-primary)`).
- Ikony: `import HomeIcon from '@mui/icons-material/Home'` (import pojedynczej ikony, nie z indeksu).
- Nazwy: komponenty `PascalCase`, hooki `useXxx`, moduły API `xxxApi`, DTO `XxxDTO`.
