# FastAPI Framework - Архитектурный анализ

## 1. Общая информация о проекте

| Параметр | Описание |
|----------|----------|
| **Название** | FastAPI |
| **Ссылка на репозиторий** | https://github.com/tiangolo/fastapi |
| **Назначение** | Современный высокопроизводительный веб-фреймворк для построения API на Python |
| **Язык программирования** | Python 3.8+ |
| **Ключевые зависимости** | Starlette (ASGI-фреймворк), Pydantic (валидация данных) |
| **Лицензия** | MIT |

### Что делает проект?

FastAPI — это веб-фреймворк для создания RESTful API и микросервисов. Ключевые возможности :
- **Автоматическая генерация документации** OpenAPI (Swagger UI и ReDoc) на основе аннотаций типов
- **Валидация данных** через Pydantic-модели
- **Встроенная система Dependency Injection**
- **Поддержка асинхронного программирования** (async/await)
- **Высокая производительность** — сопоставима с Node.js и Go

### Архитектура верхнего уровня

FastAPI построен по архитектурному шаблону **клиент-сервер** и является **монолитным фреймворком** с четким разделением на слои. Однако сам фреймворк спроектирован как **композиция существующих библиотек**, а не монолитная кодовая база :

```
┌─────────────────────────────────────────────────┐
│                   FastAPI App                     │
├─────────────────────────────────────────────────┤
│               Dependency Injection                │
├─────────────────────────────────────────────────┤
│    Pydantic Models    │    Path Operations       │
│   (Data Validation)   │   (Routing Handlers)     │
├─────────────────────────────────────────────────┤
│                   Starlette                       │
│         (Routing, Middleware, Requests)          │
├─────────────────────────────────────────────────┤
│                     ASGI                          │
│                (Uvicorn/Hypercorn)                │
└─────────────────────────────────────────────────┘
```

FastAPI выступает как "тонкий слой" над Starlette и Pydantic, добавляя :
- Систему Dependency Injection
- Автоматическую генерацию OpenAPI-схемы
- Удобный API для создания эндпоинтов с аннотациями типов

## 2. Модульная организация и виды архитектуры

### Модульный вид (Module View)

Исходный код FastAPI организован в виде набора Python-модулей с четким разделением ответственности:

```
fastapi/
├── __init__.py          # Публичное API фреймворка
├── applications.py      # Класс FastAPI и управление приложением
├── routing.py           # APIRouter и операции маршрутизации
├── params.py            # Параметры запросов (Path, Query, Body, etc.)
├── dependencies/
│   ├── __init__.py
│   └── utils.py         # Система внедрения зависимостей (Depends)
├── encoders.py          # JSON-сериализация
├── exception_handlers.py # Обработчики исключений
├── middleware/
│   ├── __init__.py
│   ├── cors.py          # CORS middleware
│   ├── gzip.py          # GZip-компрессия
│   └── trustehost.py    # Проверка заголовка Host
├── openapi/
│   ├── __init__.py
│   ├── docs.py          # Генерация Swagger UI и ReDoc
│   └── utils.py         # Утилиты для OpenAPI-схемы
├── security/
│   ├── __init__.py
│   ├── oauth2.py        # OAuth2 утилиты
│   ├── api_key.py       # API Key аутентификация
│   └── http.py          # HTTP Basic аутентификация
├── websockets.py        # Поддержка WebSocket
├── testclient.py        # Тестовый клиент (на базе Starlette)
└── types.py             # Внутренние типы
```

**Разделение по функциональным группам:**
- **Core**: `applications.py`, `routing.py` — ядро фреймворка
- **Request Handling**: `params.py`, `encoders.py` — обработка параметров запросов
- **Dependency Injection**: `dependencies/` — система внедрения зависимостей
- **Security**: `security/` — компоненты аутентификации и авторизации
- **OpenAPI**: `openapi/` — генерация документации
- **Middleware**: `middleware/` — промежуточные обработчики

### Вид компонентов-и-коннекторов (C&C View)

На уровне фреймворка взаимодействие происходит через четко определенные интерфейсы:

```
┌──────────────┐      HTTP Request      ┌──────────────┐
│   Uvicorn    │ ─────────────────────► │   Starlette  │
│  (ASGI Server)│                        │   (ASGI App) │
└──────────────┘                        └──────┬───────┘
                                               │
                                               ▼
┌──────────────┐     Dependency Graph   ┌──────────────┐
│  Dependency  │ ◄────────────────────► │   FastAPI    │
│   Injection  │                        │     App      │
└──────────────┘                        └──────┬───────┘
                                               │
                                               ▼
┌──────────────┐     Validate/Parse     ┌──────────────┐
│   Pydantic   │ ◄────────────────────► │    Router    │
│    Models    │                        │   (APIRouter)│
└──────────────┘                        └──────────────┘
```

**Основные коннекторы:**
1. **ASGI Interface** — стандартный интерфейс между сервером и приложением
2. **Dependency Injection** — механизм разрешения зависимостей через `Depends()`
3. **Pydantic Integration** — валидация через наследование от `BaseModel`

### Вид размещения (Deployment View)

Развертывание FastAPI-приложения описано в документации и типовых шаблонах :

```
┌─────────────────────────────────────────────────────────────┐
│                    Production Environment                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                 │
│  │   Load Balancer │───►│  Uvicorn Worker │                 │
│  │   (Nginx/Traefik)│    │   (Process 1)   │                 │
│  └─────────────────┘    └────────┬────────┘                 │
│         │                        │                           │
│         │              ┌─────────▼─────────┐                │
│         └──────────────┤  Uvicorn Worker   │                │
│                        │   (Process 2..N)  │                │
│                        └─────────┬─────────┘                │
│                                  │                           │
│                        ┌─────────▼─────────┐                │
│                        │   FastAPI App     │                │
│                        │   (ASGI App)      │                │
│                        └─────────┬─────────┘                │
│                                  │                           │
│         ┌────────────────────────┼────────────────────┐      │
│         │                        │                     │      │
│  ┌──────▼──────┐          ┌──────▼──────┐      ┌──────▼──────┐
│  │  PostgreSQL │          │    Redis    │      │  External   │
│  │   Database  │          │   (Cache)   │      │    APIs     │
│  └─────────────┘          └─────────────┘      └─────────────┘
└─────────────────────────────────────────────────────────────┘
```

**Особенности развертывания :**
- **Контейнеризация** через Docker (Dockerfile + docker-compose.yaml)
- **ASGI-сервер**: Uvicorn как основной сервер (возможно использование Gunicorn с Uvicorn workers)
- **Переменные окружения**: `.env` файл через `pydantic-settings`
- **Масштабирование**: горизонтальное через увеличение количества workers

## 3. Детальный анализ модуля: `dependencies` (Dependency Injection)

### Обзор модуля

Модуль `dependencies/` реализует систему внедрения зависимостей — одну из ключевых особенностей FastAPI. Он позволяет объявлять зависимости для эндпоинтов, которые автоматически разрешаются и внедряются при обработке запросов .

### Классы и объекты

#### 3.1 Иерархия классов

```
                                ┌─────────────────────┐
                                │     Callable        │
                                │   (протокол/ABC)    │
                                └──────────┬──────────┘
                                           │
                         ┌─────────────────┴─────────────────┐
                         │                                   │
                ┌────────▼────────┐                 ┌────────▼────────┐
                │   Depends       │                 │  Security(...)  │
                │  (класс-маркер) │                 │   (фабрики)     │
                └────────┬────────┘                 └─────────────────┘
                         │
         ┌───────────────┼───────────────────────────────┐
         │               │                               │
┌────────▼────────┐ ┌────▼─────┐ ┌──────────────┐ ┌─────▼──────┐
│ get_dependency  │ │  Depend  │ │DependantInfo │ │DependsItem │
│   (функция)     │ │ (внутр.) │ │  (dataclass) │ │ (внутр.)   │
└─────────────────┘ └──────────┘ └──────────────┘ └────────────┘
```

#### 3.2 Основные классы

**`Depends`** — основной класс-маркер для объявления зависимостей:
```python
class Depends(Generic[_T]):
    """Маркер для FastAPI, указывающий, что параметр является зависимостью."""
    def __init__(self, dependency: Optional[Callable[..., _T]] = None, *, use_cache: bool = True):
        self.dependency = dependency
        self.use_cache = use_cache
```

**Хранит**:
- `dependency: Optional[Callable]` — вызываемый объект (функцию или класс), который будет разрешен
- `use_cache: bool` — флаг кэширования результата в рамках одного запроса

**`DependantInfo`** — внутренний dataclass с метаинформацией о зависимости:
```python
@dataclass
class DependantInfo:
    """Информация о разрешенной зависимости."""
    name: Optional[str]           # Имя параметра
    type_: Any                    # Аннотация типа
    default: Any                  # Значение по умолчанию
    call: Optional[Callable]      # Функция-зависимость
    path_params: List[ModelField] # Параметры пути
    query_params: List[ModelField] # Параметры запроса
    header_params: List[ModelField] # Заголовки
    cookie_params: List[ModelField] # Cookie
    body_params: List[ModelField]  # Тело запроса
    dependencies: List["Dependant"] # Вложенные зависимости
    security_requirements: List[SecurityRequirement] # Требования безопасности
    # ... другие поля
```

**`get_dependency`** — основная функция разрешения зависимостей:
```python
async def get_dependency(
    *, 
    dependant: Dependant,
    values: Dict[str, Any],
    dependency_cache: Dict[Tuple[Callable, Tuple[str]], Any]
) -> Any:
    """Рекурсивно разрешает дерево зависимостей."""
    # 1. Проверяем кэш если use_cache=True
    # 2. Рекурсивно разрешаем вложенные зависимости
    # 3. Вызываем функцию-зависимость с разрешенными параметрами
    # 4. Возвращаем результат
```

### Связи между объектами

```python
# Пример композиции зависимостей
def get_db():
    """Создает сессию БД."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def get_user_repository(db: Session = Depends(get_db)):
    """Зависит от get_db — композиция."""
    return UserRepository(db)

def get_current_user(
    token: str = Depends(oauth2_scheme),
    repo: UserRepository = Depends(get_user_repository)
):
    """Зависит от token и repo — агрегация нескольких зависимостей."""
    return repo.get_by_token(token)

@app.get("/users/me")
async def read_users_me(current_user: User = Depends(get_current_user)):
    """Использует разрешенную зависимость."""
    return current_user
```

**Типы связей:**

| Связь | Описание | Пример |
|-------|----------|--------|
| **Композиция** | Зависимость создает и управляет жизненным циклом другого объекта | `get_user_repository` создает `UserRepository` и зависит от `get_db` |
| **Агрегация** | Эндпоинт использует несколько независимых зависимостей | `read_users_me` использует `current_user`, но не управляет его жизненным циклом |
| **Граф зависимостей** | Зависимости могут образовывать направленный ациклический граф | `get_current_user` → `get_user_repository` → `get_db` |

### Наследование и интерфейсы

FastAPI использует **утиную типизацию** вместо явных интерфейсов (ABC):

```python
# Любой callable может быть зависимостью
def simple_dependency():
    return {"message": "Hello"}

class ClassDependency:
    """Класс тоже может быть зависимостью."""
    def __init__(self, param: str = "default"):
        self.param = param
    
    def __call__(self):
        return self.param

async def async_dependency():
    """Асинхронная функция-зависимость."""
    await asyncio.sleep(0.1)
    return {"async": True}

# Генератор для ресурсов с очисткой
def generator_dependency():
    resource = acquire_resource()
    try:
        yield resource
    finally:
        release_resource(resource)
```

**Отсутствие формальных интерфейсов** компенсируется:
- **Протоколами типов** (`typing.Protocol` в новых версиях)
- **Проверкой сигнатуры** функции во время выполнения
- **Аннотациями типов** для статического анализа

**Перегрузка (overloading)** не используется в классическом смысле (`@overload`), вместо этого:
- Зависимости принимают параметры через `Depends()`
- Разрешение происходит динамически на основе аннотаций

### Организация контроля доступа

FastAPI реализует многоуровневую систему контроля доступа через зависимости :

```python
# 1. Уровень HTTP-аутентификации
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# 2. Уровень извлечения пользователя
async def get_current_user(token: str = Depends(oauth2_scheme)):
    """Извлекает пользователя по токену."""
    payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    user_id = payload.get("sub")
    if user_id is None:
        raise HTTPException(status_code=401, detail="Invalid token")
    return await get_user_by_id(user_id)

# 3. Уровень проверки активности
async def get_current_active_user(
    current_user: User = Depends(get_current_user)
):
    """Проверяет, что пользователь активен."""
    if current_user.disabled:
        raise HTTPException(status_code=400, detail="Inactive user")
    return current_user

# 4. Уровень RBAC
class RoleChecker:
    """Проверка ролей пользователя."""
    def __init__(self, allowed_roles: List[str]):
        self.allowed_roles = allowed_roles
    
    def __call__(self, user: User = Depends(get_current_active_user)):
        if user.role not in self.allowed_roles:
            raise HTTPException(status_code=403, detail="Operation not permitted")
        return user

# Использование в эндпоинтах
@app.get("/admin")
async def admin_panel(
    user: User = Depends(RoleChecker(["admin"]))
):
    return {"message": f"Welcome, admin {user.username}!"}
```

**Иерархия контроля доступа:**
```
HTTP Request
     │
     ▼
┌────────────────────┐
│ OAuth2/Bearer/JWT  │ ← Извлечение токена
└─────────┬──────────┘
          ▼
┌────────────────────┐
│  get_current_user  │ ← Валидация токена, поиск пользователя
└─────────┬──────────┘
          ▼
┌────────────────────┐
│ get_active_user    │ ← Проверка статуса (is_active, is_verified)
└─────────┬──────────┘
          ▼
┌────────────────────┐
│   RoleChecker      │ ← RBAC: проверка ролей и разрешений
└─────────┬──────────┘
          ▼
┌────────────────────┐
│   Endpoint Logic   │ ← Бизнес-логика эндпоинта
└────────────────────┘
```

### Дополнительные архитектурные особенности

#### Кэширование зависимостей
```python
# В рамках одного запроса результат кэшируется
def expensive_computation():
    print("Вычисляю...")
    return {"result": 42}

@app.get("/a")
async def endpoint_a(data = Depends(expensive_computation)):
    return data  # "Вычисляю..." выведется

@app.get("/b")
async def endpoint_b(data = Depends(expensive_computation)):
    return data  # Будет использован кэш, "Вычисляю..." не выведется

# Отключение кэша
@app.get("/c")
async def endpoint_c(data = Depends(expensive_computation, use_cache=False)):
    return data  # Вычисление выполнится заново
```

#### Вложенные зависимости и графы
```python
# FastAPI строит граф зависимостей и разрешает в правильном порядке
def a(): return "a"
def b(a = Depends(a)): return f"b({a})"
def c(b = Depends(b), a = Depends(a)): return f"c({a}, {b})"

@app.get("/test")
async def test(result = Depends(c)):
    return result  # "c(a, b(a))"
```

#### Интеграция с OpenAPI
```python
# Зависимости автоматически документируются
@app.get("/items")
async def read_items(
    q: str | None = Query(None, description="Search query"),
    skip: int = 0,
    limit: int = 100,
    db: Session = Depends(get_db)  # Не отображается в документации
):
    """Параметр db не появляется в OpenAPI схеме."""
    return db.query(Item).offset(skip).limit(limit).all()
```

## Заключение

FastAPI демонстрирует образцовую архитектуру современного веб-фреймворка:

1. **Модульность**: четкое разделение на независимые компоненты
2. **Композиция над наследованием**: использование существующих библиотек (Starlette, Pydantic)
3. **Dependency Injection**: мощная и гибкая система разрешения зависимостей
4. **Асинхронность**: полная поддержка async/await на всех уровнях
5. **Автоматическая документация**: генерация OpenAPI из кода без дублирования

Система зависимостей FastAPI — элегантный пример того, как простая концепция (функции, возвращающие значения) может быть расширена до полноценного контейнера внедрения зависимостей с поддержкой кэширования, вложенных графов, асинхронности и управления ресурсами через генераторы.
