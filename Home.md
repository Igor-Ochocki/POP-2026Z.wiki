# POP - Wiki

Monorepo z dwoma niezależnymi pakietami:

| Katalog     | Technologia                                    | Instrukcja            |
|-------------|------------------------------------------------|-----------------------|
| `frontend/` | React + TypeScript (Vite), czysty CSS          | [Frontend](Frontend)  |
| `backend/`  | Python + FastAPI, SQLAlchemy, SQLite (uv)      | [Backend](Backend)    |
| `diagrams/` | Diagramy PlantUML (źródło + wyrenderowany SVG) | -                     |

## Architektura

![Model struktury logicznej](https://raw.githubusercontent.com/Igor-Ochocki/POP-2026Z/main/diagrams/rendered/logic_structure_model.svg)

Szczegóły: [interfejsy frontendu](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/frontend/interfaces.md),
[interfejsy backendu](https://github.com/Igor-Ochocki/POP-2026Z/blob/main/diagrams/backend/interfaces.md).

## Szybki start (dwa terminale)

```bash
# terminal 1
cd backend && cp .env.example .env && uv sync && uv run fastapi dev app/main.py

# terminal 2
cd frontend && cp .env.example .env && npm install && npm run dev
```

Otwórz http://localhost:5173 - strona główna pokazuje status backendu (`/api/v1/health`).

## Zasady wspólne

- Diagramy tylko w PlantUML.
- Nowa funkcjonalność = nowa gałąź + PR powiązany z issue ([Praca z PR i issues](Praca-z-PR)); PR przegląda Architekt.
- Nie commitujemy plików `.env` ani bazy `*.db` - tylko `.env.example`.
- Wiki edytujemy w katalogu `wiki/` w repo (przez PR) - nie bezpośrednio na GitHubie, bo przy publikacji zmiany zostaną nadpisane.
