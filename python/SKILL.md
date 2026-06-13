---
name: python
description: >-
  Use when working with .py files, when a Python project is detected
  (requirements.txt, pyproject.toml, setup.py, setup.cfg, Pipfile),
  or when the user explicitly mentions Python or a Python framework
  (FastAPI, Flask, Django, pytest, etc.).
---

# Python Skill — Buenas Prácticas

## Type Hints
- Tipado fuerte obligatorio en todas las funciones, métodos y variables públicas
- Usar `Optional`, `Union`, `List`, `Dict` desde `typing` (Python 3.9-) o `|` (Python 3.10+)
- `TypedDict` para dicts con estructura conocida
- `dataclasses` o `NamedTuple` para modelos de datos inmutables/livianos
- `Protocol` para duck typing estático
- `Final` y `TypeAlias` donde aporten claridad

```python
from dataclasses import dataclass
from typing import Protocol


class RepoProtocol(Protocol):
    def get(self, id: int) -> str: ...


@dataclass
class User:
    id: int
    name: str
    email: str | None = None
```

## Code Style & PEP 8
- `snake_case` para funciones, métodos, variables
- `UPPER_CASE` para constantes
- `CamelCase` para clases y excepciones
- Límite de línea 88 (default Black) — 120 si el equipo lo acuerda
- **Ruff** como linter principal (todo-en-uno: pyflakes, pycodestyle, isort)
- **Black** como formateador automático
- **isort** para imports ordenados (incluido en Ruff con `isort` rule)
- Docstrings en formato **Google** o **NumPy**

```python
import logging
import sys
from pathlib import Path
from typing import Final

import httpx
from pydantic import BaseModel

logger = logging.getLogger(__name__)
TIMEOUT: Final[int] = 30
```

## Project Structure

### Librería / Paquete instalable
```
proyecto/
├── src/
│   └── proyecto/
│       ├── __init__.py
│       ├── models.py
│       ├── services/
│       │   ├── __init__.py
│       │   └── auth.py
│       └── config.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_services/
├── pyproject.toml
├── README.md
└── .gitignore
```

### Aplicación / Servicio
```
proyecto/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── routers/
│   ├── models/
│   └── core/
├── tests/
├── pyproject.toml
├── Dockerfile
└── .env.example
```

- `__init__.py` con exports explícitos (`__all__`)
- Separación clara entre dominio, infraestructura y presentación
- Configuración centralizada en `pyproject.toml` (evitar `setup.py` salvo que sea necesario)

## Package Management
- **Poetry** o **uv** como gestores modernos (reproducibilidad + lock file)
- `pip` + `requirements.txt` para proyectos simples o contenedores
- Dependencias de desarrollo separadas (`--dev` en Poetry, `[tool.poetry.group.dev.dependencies]`)
- Lock file versionado (`poetry.lock`, `uv.lock`) para entornos reproducibles

```toml
[tool.poetry.dependencies]
python = "^3.11"
httpx = "^0.27"

[tool.poetry.group.dev.dependencies]
pytest = "^8.0"
ruff = "^0.4"
```

## Testing
- **pytest** como framework estándar
- Tests por módulo o por funcionalidad (ej. `test_services/auth_test.py`)
- `conftest.py` para fixtures compartidas
- **FactoryBoy** para datos de prueba
- Cobertura mínima: **80%**
- Plugins recomendados: `pytest-cov`, `pytest-mock`, `pytest-xdist`, `pytest-asyncio`

```python
# tests/conftest.py
import pytest
from proyecto.models import User


@pytest.fixture
def user() -> User:
    return User(id=1, name="Test", email="test@example.com")
```

## Logging
- `logging.getLogger(__name__)` en cada módulo
- Niveles: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Configuración básica con `basicConfig` o avanzada con `dictConfig`
- Formato: `timestamp | level | module | message`
- **Nunca** usar `print()` para logs

```python
# config logging básico
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)-8s | %(name)s | %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
```

```python
# config avanzada con dictConfig
import logging.config

LOGGING_CONFIG: dict = {
    "version": 1,
    "formatters": {
        "default": {
            "format": "%(asctime)s | %(levelname)-8s | %(name)s | %(message)s",
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "default",
        },
    },
    "root": {"level": "INFO", "handlers": ["console"]},
}

logging.config.dictConfig(LOGGING_CONFIG)
```

## Error Handling
- Excepciones específicas del dominio (heredar de `Exception`)
- **Nunca** `except Exception: pass` sin más
- `try/except/else/finally` correcto uso
- `context managers` (`with`) para recursos
- `raise ... from e` para encadenar excepciones sin perder traza

```python
class DomainError(Exception):
    """Base de todas las excepciones del dominio."""


class UserNotFoundError(DomainError):
    ...


def get_user(user_id: int) -> User:
    try:
        return db.session.query(User).filter_by(id=user_id).one()
    except NoResultFound as e:
        raise UserNotFoundError(f"User {user_id} not found") from e
```

## Async vs Sync

| Escenario | Enfoque |
|-----------|---------|
| APIs, DB, file I/O, network | `async/await` |
| CPU bound, cálculos pesados | Sincrónico + `multiprocessing` |
| Ambos (ej. FastAPI + Celery) | async para web, sync+tareas para CPU |

- Preferir `anyio` o `asyncio` para concurrencia
- `httpx.AsyncClient` para HTTP async
- FastAPI como framework async de referencia
- **Cuidado**: no bloquear el event loop con operaciones síncronas pesadas

```python
import asyncio

import httpx


async def fetch_data(url: str) -> dict:
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)
        resp.raise_for_status()
        return resp.json()
```

## Code Quality Tools

```toml
[tool.ruff]
target-version = "py311"
line-length = 88

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B", "SIM", "ARG"]

[tool.mypy]
python_version = "3.11"
strict = true
warn_unused_configs = true

[tool.black]
line-length = 88
target-version = ["py311"]
```

| Herramienta | Propósito |
|-------------|-----------|
| **Ruff** | Linter ultra rápido (todo-en-uno: pyflakes, pycodestyle, isort) |
| **mypy** | Type checking estático (strict mode) |
| **Black** | Formateador automático (sin discusión de estilo) |
| **pre-commit** | Hooks automáticos antes de cada commit |
| CI | Ejecutar lint + typecheck + tests en cada push/PR |

## SOLID + Clean Code en Python

| Principio | Aplicación |
|-----------|------------|
| **SRP** | Clases/funciones pequeñas con una sola responsabilidad |
| **OCP** | Abstracciones con `Protocol` o `ABC`; extender sin modificar |
| **LSP** | Sustitución mediante duck typing y clases base bien definidas |
| **ISP** | Interfaces pequeñas y específicas con `Protocol` |
| **DIP** | Inyección de dependencias; depender de abstracciones, no de concreciones |

- **DRY**: no repetir lógica; extraer funciones/métodos
- **KISS**: mantenerlo simple; evitar abstracciones prematuras
- **YAGNI**: no agregar funcionalidad hasta que sea necesaria
- **Composición sobre herencia**: favorecer composición frente a jerarquías profundas
- **Nombres descriptivos**: `calculate_total_price` en vez de `calc`; `is_active` en vez de `flag`
