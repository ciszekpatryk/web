# Stan po laboratorium 6

Referencyjny stan projektu TaskBoard po zakończeniu części głównej laboratorium 6. Zadania z sekcji „Dla chętnych” nie są tu uwzględnione, bo nie są wymagane na kolejnych zajęciach.

Ten katalog jest jednocześnie katalogiem `starter/` laboratorium 7.

## Co zmieniło się względem laboratorium 5

| Element | Mechanizm z wykładu 6 |
|---|---|
| `sqlalchemy`, `alembic`, `psycopg[binary]` w `pyproject.toml` | ORM, migracje, sterownik PostgreSQL |
| `app/config.py`: `database_url`, `database_echo` | adres bazy ze środowiska, podgląd SQL |
| `app/models.py`: `Base`, `User`, `Project`, `Task` | tabela, klucz główny, klucz obcy, `UNIQUE`, relacja 1:N |
| `app/db.py`: `engine`, `get_session()` | engine i pula połączeń na proces, sesja na żądanie |
| `app/dependencies.py`: `SessionDep` zamiast `StorageDep` | sesja jako zależność z `yield` |
| `app/services.py`: sesja zamiast słowników, `commit` w metodach zapisujących | ORM, transakcja zamykana w serwisie |
| `app/schemas.py`: `from_attributes=True` w `UserOut` i `TaskOut` | odczyt pól z obiektu ORM |
| `app/routers/`: `.id` zamiast `["id"]`, `offset` w `GET /tasks`, sesja w `users.py` | paginacja `limit`/`offset` |
| `alembic.ini`, `migrations/` | migracje, pierwsza rewizja |
| `app/seed.py` | dane startowe poza migracjami |
| `check-api.sh`: dwa sprawdzenia `offset` | weryfikacja paginacji |
| usunięty `app/storage.py` | |

Zmiany w routerach ograniczają się do trzech linii `Location` (obiekt zamiast słownika), parametru `offset` i przepisania `users.py` z magazynu na sesję. Schematy dostały wyłącznie `from_attributes=True`. Jest to wynik podziału z laboratorium 5.

`ProjectService` zwraca `ProjectOut`, a `TaskService` obiekty `Task`. `task_count` nie jest kolumną tabeli: lista projektów wylicza go jednym zapytaniem z `LEFT OUTER JOIN` i `GROUP BY`, pojedynczy projekt osobnym `SELECT count(*)`.

## Pliki wygenerowane

`alembic.ini` i `migrations/script.py.mako` pochodzą z `uv run alembic init migrations` (szablon `generic`). W `alembic.ini` usunięto linię `sqlalchemy.url` wraz z komentarzem, bo adres bazy dostarcza `env.py` z `Settings`. `migrations/env.py` zastąpiono krótką wersją z instrukcji.

`migrations/versions/37c52ff7c673_create_users_projects_and_tasks.py` wygenerowano przez `alembic revision --autogenerate`. Usunięto z niego wyłącznie komentarze generatora (`### commands auto generated ...`, `revision identifiers`). Studenci otrzymają inny identyfikator rewizji i inną datę, treść `upgrade()` i `downgrade()` będzie taka sama.

## Zweryfikowane zachowanie

Środowisko: kontener `postgres:18` (PostgreSQL 18.7) uruchomiony poleceniem z instrukcji, wolumen `taskboard-pgdata` montowany w `/var/lib/postgresql`.

| Sprawdzenie | Wynik |
|---|---|
| `alembic upgrade head --sql` | `CREATE TABLE` dla `alembic_version`, `projects`, `users`, `tasks`, całość w `BEGIN`/`COMMIT` |
| `alembic upgrade head`, `alembic current` | `37c52ff7c673 (head)` |
| `python -m app.seed` dwukrotnie | pierwszy raz 3 użytkowników, 2 projekty, 4 zadania z `id` takimi jak w laboratorium 5, drugi raz „seed pominięty” |
| `check-api.sh` z laboratorium 5 na `starter/` (pamięć) i `solution/` (PostgreSQL) | 34 zgodne, wynik linia po linii identyczny |
| 28 żądań na świeżych danych (wszystkie zasoby, ścieżki błędów 404, 409, 422) | status, nagłówki (poza `date`, `content-length`, `server`) i ciało identyczne w obu wersjach |
| `check-api.sh` z tego katalogu | 36 zgodnych, 0 niezgodnych |
| `GET /tasks?limit=2&offset=2` | zadania 3 i 4, `total` 4 |
| `GET /tasks?limit=2&offset=10` | `items` puste, `total` 4 |
| `GET /tasks?offset=-1` | 422 |
| zadanie utworzone przez `POST`, restart serwera, `docker restart taskboard-db` | zadanie nadal zwracane przez `GET` |
| `docker rm -f taskboard-db` i ponowny `docker run` z tym samym wolumenem | dane zachowane |
| frontend z laboratorium 5 | `GET /tasks?project_id=1` z `X-Total-Count`, preflight `POST` z `Access-Control-Allow-Origin: http://127.0.0.1:5500` |
| `TASKBOARD_DATABASE_ECHO=true`, `POST /tasks` | `BEGIN`, trzy `SELECT` reguł, `INSERT ... RETURNING tasks.id`, `COMMIT`, `SELECT` odświeżający obiekt, `ROLLBACK` zamykający sesję po linii `201 Created` |

Ostatni wiersz potwierdza decyzję o `commit` w serwisie: kod po `yield` w `get_session` wykonuje się po wysłaniu odpowiedzi (FastAPI 0.141, domyślny `scope="request"` zależności).

Zadania „Dla chętnych” sprawdzone na kopii katalogu:

| Zadanie | Wynik |
|---|---|
| `priority` i `sort` w `GET /tasks` | `sort=-title` porządkuje malejąco według tytułu, `priority=high&sort=-id` zwraca `[4, 1]`, `sort=status` daje 422 |
| indeks `tasks.assignee_id`, 200 000 dodatkowych wierszy | bez indeksu `Seq Scan`, około 6 ms, `Rows Removed by Filter: 199804`; po migracji `Index Scan using ix_tasks_assignee_id`, około 0,6 ms. Autogenerate wykrywa `ix_tasks_assignee_id` |
| N+1 w `GET /projects` przy 10 projektach | `len(project.tasks)`: 11 zapytań na żądanie; `selectinload`: 2; wersja z `GROUP BY` z rozwiązania: 1 |
| `session.flush()` zamiast `session.commit()` w `create_task` | 201 z `id` 8 i nagłówkiem `Location: /tasks/8`, następnie `GET /tasks/8` 404, w tabeli 0 wierszy; identyfikator 8 nie zostaje użyty ponownie |

`ruff check --select E,F,I --line-length 130 app` bez uwag. W pliku migracji ruff zgłasza kolejność importów wygenerowaną przez szablon Alembic, plik pozostawiono w postaci z generatora.

## Wersje użyte przy weryfikacji

| Komponent | Wersja |
|---|---|
| Python | 3.14.10 |
| uv | 0.13.7 |
| FastAPI | 0.141.1 |
| Pydantic | 2.13.5 |
| pydantic-settings | 2.15.0 |
| SQLAlchemy | 2.1.9 |
| Alembic | 1.20.1 |
| psycopg | 3.3.9 |
| PostgreSQL (obraz `postgres:18`) | 18.7 |
| Docker Engine | 29.9.3 |

PostgreSQL 19 jest w listopadzie 2026 dostępny wyłącznie jako wydanie kandydujące (`19rc2`), dlatego kurs używa wersji 18.

## Uwagi dla prowadzącego

**`SERIAL` zamiast `IDENTITY`.** SQLAlchemy 2.1 dla kolumny `Integer` z `primary_key=True` generuje w PostgreSQL `SERIAL`. Dokumentacja PostgreSQL zaleca dziś kolumny `GENERATED ... AS IDENTITY`, które SQLAlchemy obsługuje przez `mapped_column(Identity(), primary_key=True)`. Różnica nie ma znaczenia dla zajęć, a domyślny model jest krótszy. Można o tym powiedzieć w odpowiedzi na pytanie, bez zmiany kodu.

**Statusy i priorytety jako `VARCHAR(20)`.** Zbiór wartości pilnuje `Literal` w schemacie Pydantic. Ograniczenie `CHECK` albo typ `ENUM` w bazie byłby dodatkową linią obrony, ale zmiana listy wartości wymagałaby wtedy migracji. Decyzja świadomie zostawiona prosta.

**Brak obsługi `IntegrityError`.** Serwis sprawdza unikalność przed zapisem. Dwa równoległe żądania z tym samym tytułem mogą oba przejść sprawdzenie, a drugie zakończy się błędem `UNIQUE` w bazie i odpowiedzią 500. Jest to wyścig opisany na wykładzie 14. Baza nie dopuszcza do niespójnych danych, co jest celem ograniczenia.

**Sesja synchroniczna.** Endpointy pozostają `def`, więc FastAPI uruchamia je w puli wątków i blokujące zapytania nie zatrzymują event loop. `AsyncSession` nie wnosi nic dydaktycznie na tym etapie.

**`app/seed.py` używa engine aplikacji.** Seed respektuje `TASKBOARD_DATABASE_URL`, więc działa także z bazą na porcie 5433 albo z bazą z załącznika A laboratorium 1.
