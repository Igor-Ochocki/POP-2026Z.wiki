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

`uv run` zgłasza brak interpretera (np. `.venv` przeniesiony z innego komputera)? Usuń `backend/.venv` i zrób ponownie `uv sync`.

## Architektura

```
HTTP  ->  IXxxApi (port REST)  ->  Controller  ->  IXxxService  ->  Service  ->  ORM (SQLAlchemy)  ->  SQLite
```

- **Controller** (`app/api/v1/controllers/`) - port `IXxxApi(ABC)` + funkcje `router`: parametry, schematy, kody odpowiedzi. Bez zapytań do bazy i bez `try/except`.
- **Service** (`app/services/`) - interfejs `IXxxService(ABC)` + `XxxService`; dostaje `Session` w konstruktorze i **tylko tu** wykonujemy zapytania ORM.
- **Model** (`app/models/`) - encje ORM dziedziczące po `Base` z `app/db/database.py`.
- **Schema** (`app/schemas/`) - modele Pydantic (wejście/wyjście API), pola w snake_case.
- **Błędy** (`app/core/exceptions.py`) - `AppError` (400) i podklasy `NotFoundError` (404), `ConflictError` (409), `ForbiddenError` (403). Jeden handler zamienia je na `{detail}` z kodem; błędy walidacji schematów FastAPI zwraca jako 422.

Diagramy i zasady nazewnictwa: [Diagramy](Diagramy).

## Kluczowe ustalenia (iteracja 2)

- **Nazwy portów takie same jak na froncie:** `IGamesApi`, `IScenariosApi`, `IActionsApi`, `ICalendarApi`, `IReservationsApi`; serwisy `IXxxService`.
- **`user_id` w query** przy zasobach użytkownika (autor gry, organizator rezerwacji) - do czasu logowania. Cudzy zasób -> 404 (gry, scenariusze) albo 403 (rezerwacje).
- **Zasoby gry pod `/games/{game_id}/...`** (np. `GET /games/{id}/scenario`, `POST /games/{id}/scenario/tasks`).
- **Gra:** `POST /games?as_draft=true` tworzy szkic, `PUT /games/{id}` aktualizuje, `POST /games/{id}/submit` wysyła do recenzji (ponowne wysłanie -> 409).
- **Enumy** zapisujemy wartościami w camelCase (`useItem`, `changeStat`) - front wysyła te same wartości.
- Model musi być zaimportowany w `app/models/__init__.py` i dopisany do `__all__`.

## Struktura

```
app/
  main.py                    # create_app(): CORS, routery, handler wyjątków, tworzenie tabel
  core/config.py             # ustawienia z .env
  core/exceptions.py         # AppError + podklasy, register_exception_handlers
  db/database.py             # engine, Base, get_db(), create_tables()
  api/v1/router.py           # rejestr kontrolerów (prefiks /api/v1)
  api/v1/controllers/        # xxx_controller.py (IXxxApi + router)
  services/                  # xxx_service.py (IXxxService + XxxService)
  models/                    # xxx.py + import w models/__init__.py
  schemas/                   # xxx.py
tests/
  conftest.py                # fixtures: db_session (SQLite w pamięci), client
  test_xxx.py
```

Wzorzec do skopiowania (mały, kompletny PU1): `calendar_controller.py` -> `calendar_service.py` -> `schemas/calendar.py` -> `models/time_slot.py` -> `tests/test_calendar.py`.

## Jak dodać funkcjonalność

1. **Model** - `app/models/xxx.py` (`class Xxx(Base)`, `Mapped[...]`) + import i nazwa w `__all__` w `app/models/__init__.py`.
2. **Schematy** - `app/schemas/xxx.py` (`XxxCreateSchema`, `XxxResponseSchema`).
3. **Serwis** - `app/services/xxx_service.py`:
   ```python
   class IGamesService(ABC):
       @abstractmethod
       def get_game(self, game_id: str, user_id: str) -> GameResponseSchema: ...

   class GamesService(IGamesService):
       def __init__(self, db_session: Session) -> None:
           self.db_session = db_session

       def get_game(self, game_id: str, user_id: str) -> GameResponseSchema:
           game = self.db_session.get(Game, game_id)
           if game is None or game.author_id != user_id:
               raise NotFoundError(f"Game {game_id} not found")
           return self._map_to_response(game)
   ```
4. **Kontroler** - `app/api/v1/controllers/xxx_controller.py`: port `IXxxApi(ABC)`, `router = APIRouter(prefix="/xxx", tags=["xxx"])`, serwis wstrzykiwany jako `IXxxService` przez `Depends`.
5. **Rejestracja** - w `app/api/v1/router.py`: `api_router.include_router(xxx_controller.router)`.
6. **Testy** - `tests/test_xxx.py`: serwis i endpointy, także błędy (404, 409, 422, cudzy zasób).
7. **Diagramy** - diagram PU w `diagrams/backend/` razem z nowymi schematami i encjami; diagramów wspólnych (`backend/interfaces`, `backend/data-model`) nie edytujemy ([Diagramy](Diagramy)).

## Testy

```bash
uv run pytest                     # wszystkie
uv run pytest tests/test_calendar.py -k month
```

- Fixture `db_session` - świeża baza SQLite w pamięci na każdy test; do testów jednostkowych serwisów: `GamesService(db_session)`.
- Fixture `client` - `TestClient` z podmienionym `get_db` na bazę testową; do testów endpointów.
- Testy nie dotykają pliku `pop.db`.

## Konwencje

- Pliki/funkcje `snake_case`, klasy `PascalCase`; sufiksy `_controller.py`, `_service.py`, `Schema`; interfejsy z `I`.
- Type hints wszędzie; endpointy z `response_model`.
- `GET` nie zapisuje do bazy (wyjątek musi być opisany na diagramie).
- Zmiany zależności tylko przez `uv add` - commitujemy `pyproject.toml` i `uv.lock`.
- Przed PR: `uv run pytest` - [Checklista PR](Checklista-PR).
