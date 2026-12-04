# TaskBoard

System zarzadzania projektami i zadaniami rozwijany na laboratoriach przedmiotu
Podstawy programowania aplikacji webowych.

## Uruchomienie

Baza danych PostgreSQL w kontenerze, jednorazowo:

```bash
docker run -d --name taskboard-db \
  -e POSTGRES_USER=taskboard \
  -e POSTGRES_PASSWORD=taskboard \
  -e POSTGRES_DB=taskboard \
  -p 127.0.0.1:5432:5432 \
  -v taskboard-pgdata:/var/lib/postgresql \
  postgres:18
```

Po ponownym uruchomieniu komputera wystarczy `docker start taskboard-db`.

Schemat bazy i dane startowe:

```bash
uv sync
uv run alembic upgrade head
uv run python -m app.seed
```

API:

```bash
uv run fastapi dev app/main.py
```

Frontend, w drugim terminalu:

```bash
uv run python -m http.server 5500 --bind 127.0.0.1 --directory frontend
```

API: http://127.0.0.1:8000, frontend: http://127.0.0.1:5500

Frontend musi byc otwierany pod adresem `http://127.0.0.1:5500`. Ten origin jest
wpisany w konfiguracji CORS. Adres `http://localhost:5500` jest innym origin.

Konfiguracja: zmienne srodowiskowe z prefiksem `TASKBOARD_` albo plik `.env`
(wzor w `.env.example`). Bez konfiguracji obowiazuja wartosci domyslne.

| Zmienna | Domyslnie |
|---|---|
| `TASKBOARD_APP_TITLE` | `TaskBoard` |
| `TASKBOARD_CORS_ORIGINS` | `["http://127.0.0.1:5500"]` |
| `TASKBOARD_DATABASE_URL` | `postgresql+psycopg://taskboard:taskboard@127.0.0.1:5432/taskboard` |
| `TASKBOARD_DATABASE_ECHO` | `false`, `true` wypisuje wysylane zapytania SQL |

Kontrola kontraktu, przy uruchomionym API:

```bash
./check-api.sh
```

Konsola bazy danych:

```bash
docker exec -it taskboard-db psql -U taskboard
```

## Migracje

| Polecenie | Dzialanie |
|---|---|
| `uv run alembic upgrade head` | zastosowanie wszystkich migracji |
| `uv run alembic upgrade head --sql` | SQL migracji bez wykonywania |
| `uv run alembic current` | rewizja zastosowana w bazie |
| `uv run alembic history` | lista rewizji |
| `uv run alembic revision --autogenerate -m "opis"` | nowa migracja z roznicy miedzy modelami a baza |
| `uv run alembic downgrade -1` | cofniecie ostatniej migracji |

## Zasoby

| Metoda | Sciezka | Sukces | Bledy |
|---|---|---|---|
| GET | `/projects` | 200 | |
| POST | `/projects` | 201 | 409, 422 |
| GET | `/projects/{project_id}` | 200 | 404 |
| PATCH | `/projects/{project_id}` | 200 | 404, 409, 422 |
| DELETE | `/projects/{project_id}` | 204 | 404, 409 |
| GET | `/users` | 200 | |
| GET | `/users/{user_id}` | 200 | 404 |
| GET | `/tasks` | 200 | 422 |
| POST | `/tasks` | 201 | 400, 409, 422 |
| GET | `/tasks/{task_id}` | 200 | 404 |
| PATCH | `/tasks/{task_id}` | 200 | 400, 404, 409, 422 |
| DELETE | `/tasks/{task_id}` | 204 | 404 |

Parametry `GET /tasks`: `status`, `project_id`, `assignee_id`, `limit` (1-100, domyslnie 20),
`offset` (od 0, domyslnie 0). Zadania sa zwracane w kolejnosci `id`. Pole `total` i naglowek
`X-Total-Count` podaja liczbe wszystkich zadan spelniajacych filtry.

Pomocnicze: `GET /`, `GET /health`, dokumentacja `GET /docs`.

### Decyzje projektowe

- Zadanie nalezy do projektu. Relacje wyraza filtr `GET /tasks?project_id=1`, a nie zagniezdzenie `/projects/1/tasks`.
- Zadanie zmieniamy przez PATCH. PUT zostal usuniety.
- Uzytkownicy sa tylko do odczytu. Tworzenie kont wymaga rejestracji (zajecia 8).
- Tytul zadania jest unikalny w obrebie projektu. Pilnuje tego serwis (409) i ograniczenie `UNIQUE` w bazie.
- Projektu z zadaniami nie mozna usunac (409). Klucz obcy w bazie rowniez na to nie pozwala.
- Odwolanie w ciele zadania do nieistniejacego projektu lub uzytkownika to 422, a nie 404.
- Wszystkie bledy maja format Problem Details (RFC 9457).
- Transakcja konczy sie `session.commit()` w metodzie serwisu, przed zbudowaniem odpowiedzi.

## Struktura backendu

| Modul | Odpowiedzialnosc | Zalezy od |
|---|---|---|
| `app/main.py` | utworzenie aplikacji, CORS, rejestracja routerow i handlerow | wszystkich |
| `app/routers/` | HTTP: sciezki, statusy, naglowki | `dependencies`, `schemas` |
| `app/schemas.py` | kontrakt danych wejscia i wyjscia | Pydantic |
| `app/services.py` | reguly domeny, zapytania, granice transakcji | `models`, `schemas`, `errors` |
| `app/models.py` | tabele bazy jako klasy SQLAlchemy | SQLAlchemy |
| `app/db.py` | engine, sesja na czas zadania | `config` |
| `app/dependencies.py` | dostarczanie sesji i serwisow endpointom przez `Depends()` | `db`, `services` |
| `app/errors.py` | wyjatki domenowe, Problem Details | `schemas` |
| `app/config.py` | konfiguracja ze zmiennych `TASKBOARD_*` | pydantic-settings |
| `app/seed.py` | dane startowe, uruchamiane recznie | `db`, `models` |
| `migrations/` | historia schematu bazy (Alembic) | `db`, `models` |

Nic nie importuje `app.main`. Serwisy nie importuja FastAPI.

## Frontend

| Plik | Odpowiedzialnosc |
|---|---|
| `frontend/js/api.js` | komunikacja z API |
| `frontend/js/ui.js` | operacje na DOM |
| `frontend/js/main.js` | obsluga zdarzen, polaczenie obu modulow |

## Stan projektu

Po laboratorium 6: dane w PostgreSQL, schemat zarzadzany migracjami Alembic,
serwisy pracujace na sesji SQLAlchemy, paginacja `limit`/`offset` w `GET /tasks`.
Kontrakt API jest taki sam jak po laboratorium 5, z dodanym parametrem `offset`.
Frontend pokazuje zadania projektu 1.
