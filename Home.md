# POP - Wiki

Monorepo z dwoma niezależnymi pakietami:

| Katalog     | Technologia                                    | Instrukcja            |
|-------------|------------------------------------------------|-----------------------|
| `frontend/` | React + TypeScript (Vite), czysty CSS          | [Frontend](Frontend)  |
| `backend/`  | Python + FastAPI, SQLAlchemy, SQLite (uv)      | [Backend](Backend)    |
| `diagrams/` | Diagramy PlantUML (źródło + wyrenderowany SVG) | [Diagramy](Diagramy)  |

## Architektura

![Model struktury logicznej](https://raw.githubusercontent.com/Igor-Ochocki/POP-2026Z/main/diagrams/rendered/logic_structure_model.svg)

```
Frontend:  View -> IXxxActions -> useXxx -> IXxxApi (apiClient) -> httpClient
Backend:   IXxxApi (REST /api/v1) -> Controller -> IXxxService -> Service -> SQLite
```

Spis wszystkich diagramów (komponenty, wdrożenie, interfejsy, PU, sekwencje): [Diagramy](Diagramy).

## Szybki start (dwa terminale)

```bash
# terminal 1
cd backend && cp .env.example .env && uv sync && uv run fastapi dev app/main.py

# terminal 2
cd frontend && cp .env.example .env && npm install && npm run dev
```

Otwórz http://localhost:5173 - strona główna pokazuje status backendu (`/api/v1/health`).

## Zasady wspólne (iteracja 2)

- **PU = issue z 4 sub-issues** (diagram BE, BE, diagram FE, FE), **1 PR = 1 sub-issue** ([Praca z PR i issues](Praca-z-PR)). Przed wystawieniem: [Checklista PR](Checklista-PR).
- Nowa funkcjonalność = nowa gałąź + PR powiązany z issue ([Praca z PR i issues](Praca-z-PR)); PR przegląda Architekt.
- Scenariusze PU są w komentarzach do issues - kod i diagramy odwzorowują kroki scenariusza 1:1 (krok -> metoda `onXxx`).
- Interfejsy zawsze od `I`, te same nazwy portów API na froncie i backendzie (`IGamesApi`, `IScenariosApi`, ...).
- Front: DTO w camelCase, backend: schematy w snake_case - mapowanie tylko w modułach API frontendu.
- `user_id` w query do czasu logowania (front: `VITE_DEV_USER_ID`).
- Diagramy tylko w PlantUML, aktualizowane razem z kodem. Wszystko dla PU w diagramie PU - diagramy wspólne uzupełnia Architekt na koniec ([Diagramy](Diagramy)).
- Nie commitujemy plików `.env` ani bazy `*.db` - tylko `.env.example`.
- Wiki edytujemy w katalogu `wiki/` w repo (przez PR) - nie bezpośrednio na GitHubie, bo przy publikacji zmiany zostaną nadpisane.
