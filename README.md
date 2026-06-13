# opencode-skills

Skills de **Python** y **Django** con buenas prácticas para tu asistente opencode.

Estos skills se activan automáticamente según el contexto del proyecto en el que trabajes, guiando al orquestador con las mejores prácticas del ecosistema Python.

---

## Skills incluidos

### 🐍 Python

Skill con buenas prácticas generales de Python. Se activa al detectar archivos `.py`, `requirements.txt`, `pyproject.toml`, o cuando mencionas Python o frameworks como FastAPI, Flask, Django, pytest, etc.

**Secciones:**
- **Type Hints** — tipado fuerte, `Optional`, `Union`, `TypedDict`, `dataclasses`, `Protocol`
- **Code Style & PEP 8** — Ruff, Black, isort, docstrings Google/NumPy
- **Project Structure** — organización para librerías y aplicaciones
- **Package Management** — Poetry, uv, pip + requirements
- **Testing** — pytest, fixtures, FactoryBoy, cobertura 80%
- **Logging** — logging estándar, dictConfig, estructura de logs
- **Error Handling** — excepciones del dominio, `raise from`, context managers
- **Async vs Sync** — cuándo usar async/await, FastAPI, httpx
- **Code Quality Tools** — Ruff, mypy, Black, pre-commit
- **SOLID + Clean Code** — aplicados a Python, con tabla de principios

### 🎸 Django

Skill con buenas prácticas de Django y Django REST Framework. Se activa al detectar `manage.py`, `settings.py`, estructura de apps, o cuando mencionas Django, DRF, modelos, serializers, viewsets, etc.

**Secciones:**
- **Project Structure** — organización con apps/, settings por entorno, django-environ
- **Apps Organization** — apps atómicas, AppConfig, desacoplamiento
- **Models** — Meta, choices, índices, constraints, managers personalizados
- **Migrations** — workflow seguro, sqlmigrate, squash, RunPython reversible
- **Views (CBV vs FBV)** — cuándo usar cada enfoque, mixins, decoradores
- **Django REST Framework** — serializers, viewsets, permissions, JWT, filtrado
- **Settings Management** — entornos separados, variables de entorno, secretos
- **Security** — CSRF, XSS, HTTPS, rate limiting, sesiones seguras
- **Performance** — N+1 queries, select_related, prefetch_related, caching
- **Testing** — pytest-django, FactoryBoy, APIClient, cobertura 80%
- **Admin** — personalización de ModelAdmin, inlines, actions
- **Signals & Celery** — signals con moderación, tareas asíncronas con retry
- **Autenticación** — AbstractUser, JWT, allauth, permisos por objeto

---

## Instalación

### Opción 1: Symlinks globales

```bash
# Desde la raíz de este repo
ln -s "$(pwd)/python" ~/.config/opencode/skills/python
ln -s "$(pwd)/django" ~/.config/opencode/skills/django
```

### Opción 2: Ruta personalizada en opencode.json

Agrega en tu `opencode.json`:

```json
{
  "skills": {
    "paths": ["/ruta/a/skills-opencode"]
  }
}
```

### Opción 3: Por proyecto (opencode.jsonc local)

En el `.opencode/opencode.jsonc` de tu proyecto:

```jsonc
{
  "skills": {
    "paths": [".opencode/skills"]
  }
}
```

Y luego copia o crea symlinks dentro de `.opencode/skills/` de tu proyecto.

---

## Estructura del repositorio

```
skills-opencode/
├── python/
│   └── SKILL.md          # Skill de Python (267 líneas)
├── django/
│   └── SKILL.md          # Skill de Django (406 líneas)
└── README.md
```

---

## Desarrollo

Si quieres contribuir o mejorar estos skills:

1. Clona el repo
2. Edita los `SKILL.md` correspondientes
3. Sigue el formato existente: YAML frontmatter + markdown con ejemplos de código
4. Las secciones deben ser prácticas, directas y con ejemplos

---

## Licencia

MIT
