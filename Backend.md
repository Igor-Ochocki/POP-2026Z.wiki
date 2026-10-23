# Backend

Python 3.12+ + FastAPI, ORM SQLAlchemy 2.0, jedna wspólna baza SQLite, zależności przez **uv**, testy w **pytest**.

## Instalacja i uruchomienie

Wymagane: [uv](https://docs.astral.sh/uv/getting-started/installation/) (sam pobierze odpowiedniego Pythona).

```bash
cd backend
cp .env.example .env       # Windows PowerShell: Copy-Item .env.example .env
uv sync                    # tworzy .venv i instaluje zależności (z grupą dev)
uv run fastapi dev app/main.py
```

- API: http://localhost:8000/api/v1
- Dokumentacja (Swagger): http://localhost:8000/docs

| Komenda                          | Opis                                  |
|----------------------------------|---------------------------------------|
| `uv run fastapi dev app/main.py` | serwer z auto-reload                  |
| `uv run pytest`                  | testy                                 |
| `uv add <pakiet>`                | nowa zależność (aktualizuje `uv.lock`)|
| `uv add --dev <pakiet>`          | nowa zależność deweloperska           |

`.env`:
- `FRONTEND_URL` - adres frontendu dozwolony w CORS (kilka: po przecinku).
- `DATABASE_URL` - domyślnie `sqlite:///./pop.db`; tabele tworzą się przy starcie aplikacji.

## Architektura

```
Controller (APIRouter)  ->  Service  ->  ORM (SQLAlchemy)  ->  SQLite
```

- **Controller** (`app/api/v1/controllers/`) - tylko routing HTTP: parametry, schematy, kody odpowiedzi. Bez zapytań do bazy.
- **Service** (`app/services/`) - logika biznesowa; dostaje `Session` w konstruktorze i **tylko tu** wykonujemy zapytania ORM.
- **Model** (`app/models/`) - klasy ORM dziedziczące po `Base` z `app/db/database.py`.
- **Schema** (`app/schemas/`) - modele Pydantic (wejście/wyjście API).

## Struktura

```
app/
  main.py                    # create_app(): CORS, routery, tworzenie tabel
  core/config.py             # ustawienia z .env
  db/database.py             # engine, Base, get_db(), create_tables()
  api/v1/router.py           # rejestr kontrolerów (prefiks /api/v1)
  api/v1/controllers/        # xxx_controller.py
  services/                  # xxx_service.py
  models/                    # xxx.py + import w models/__init__.py
  schemas/                   # xxx.py
tests/
  conftest.py                # fixtures: db_session (SQLite w pamięci), client
  test_xxx.py
```

Wzorzec do skopiowania: `health_controller.py` -> `health_service.py` -> `schemas/health.py` -> `tests/test_health.py`.

## Jak dodać funkcjonalność (np. gry)

1. **Model** - `app/models/game.py` (`class Game(Base)`, `Mapped[...]`), dopisz w `app/models/__init__.py` import i nazwę w `__all__` - inaczej `create_tables()` nie utworzy tabeli.
2. **Schematy** - `app/schemas/game.py` (`GameCreateSchema`, `GameResponseSchema`).
3. **Serwis** - `app/services/games_service.py`:
   ```python
   class GamesService:
       def __init__(self, db_session: Session) -> None:
           self.db_session = db_session

       def save_game(self, dto: GameCreateSchema, as_draft: bool) -> GameResponseSchema:
           game = Game(**dto.model_dump())
           self.db_session.add(game)
           self.db_session.commit()
           return GameResponseSchema.model_validate(game, from_attributes=True)
   ```
4. **Kontroler** - `app/api/v1/controllers/games_controller.py`: `router = APIRouter(prefix="/games", tags=["games"])`, serwis wstrzykiwany przez `Depends` (jak w `health_controller.py`).
5. **Rejestracja** - w `app/api/v1/router.py`: `api_router.include_router(games_controller.router)`.
6. **Testy** - `tests/test_games.py`.

## Testy

```bash
uv run pytest                     # wszystkie
uv run pytest tests/test_health.py -k service
```

- Fixture `db_session` - świeża baza SQLite w pamięci na każdy test; do testów jednostkowych serwisów: `GamesService(db_session)`.
- Fixture `client` - `TestClient` z podmienionym `get_db` na bazę testową; do testów endpointów.
- Testy nie dotykają pliku `pop.db`.

## Konwencje

- Pliki/funkcje `snake_case`, klasy `PascalCase`; sufiksy `_controller.py`, `_service.py`, `Schema`.
- Type hints wszędzie; endpointy z `response_model`.
- Zmiany zależności tylko przez `uv add` - commitujemy `pyproject.toml` i `uv.lock`.
