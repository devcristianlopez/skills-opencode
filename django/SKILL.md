---
name: django
description: >-
  Use when working on Django or Django REST Framework projects. Triggers automatically when the
  orchestrator detects manage.py, settings.py, urls.py, Django app structure, apps/ folders, or
  when the user explicitly mentions Django, DRF, models, serializers, viewsets, or Celery tasks.
---

# Django Skill — Buenas Prácticas

## Project Structure

```python
project/
├── apps/                    # Aplicaciones del proyecto
│   ├── users/
│   ├── products/
│   └── orders/
├── config/                  # Configuración de Django
│   ├── __init__.py
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── local.py
│   │   ├── production.py
│   │   └── test.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── requirements/
│   ├── base.txt
│   ├── local.txt
│   └── production.txt
├── .env
├── .env.example
├── manage.py
└── pyproject.toml
```

- Usar `django-environ` o `python-decouple` para variables de entorno
- `.env` en `.gitignore`, `.env.example` versionado
- Separar settings por entorno: `base.py`, `local.py`, `production.py`, `test.py`
- Preferir carpeta `apps/` para organizar aplicaciones del proyecto

## Apps Organization

- **Apps atómicas**: cada app se enfoca en UNA responsabilidad
- Consistencia en nombres: todo plural o todo singular
- Definir `AppConfig` con `verbose_name`
- Separar apps reutilizables (publicables como paquetes) de apps del proyecto
- Evitar dependencias cruzadas entre apps; usar `signals` o dispatch para desacoplar

```python
# apps/products/apps.py
from django.apps import AppConfig

class ProductsConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.products"
    verbose_name = "Productos"
```

## Models

```python
from django.db import models
from django.utils.translation import gettext_lazy as _

class Product(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", _("Borrador")
        PUBLISHED = "published", _("Publicado")
        ARCHIVED = "archived", _("Archivado")

    name = models.CharField(max_length=255)
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.DRAFT)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]
        verbose_name = _("Producto")
        verbose_name_plural = _("Productos")
        indexes = [models.Index(fields=["name"])]
        constraints = [
            models.UniqueConstraint(fields=["name"], name="unique_product_name"),
            models.CheckConstraint(check=models.Q(status__in=Status.values), name="valid_status"),
        ]

    def __str__(self):
        return self.name

    def get_absolute_url(self):
        from django.urls import reverse
        return reverse("product_detail", kwargs={"pk": self.pk})
```

- `class Meta`: `ordering`, `verbose_name`, `indexes`, `constraints`, `unique_together`
- `__str__` siempre definido
- `get_absolute_url` cuando el modelo tenga URL pública
- `created_at` y `updated_at` automáticos
- `TextChoices` / `IntegerChoices` para choices
- `UniqueConstraint`, `CheckConstraint`, `Index` en Meta
- Soft delete: campo `is_active` o `deleted_at`; hard delete solo si es seguro
- Signals: solo cuando es estrictamente necesario, evitar anidamiento
- Managers personalizados para consultas frecuentes

## Migrations

```bash
python manage.py makemigrations
python manage.py sqlmigrate <app> <migration_id>
python manage.py migrate
```

- Ejecutar `makemigrations` después de cada cambio en modelos
- Revisar SQL generado con `sqlmigrate` antes de migrar
- Squash migrations periódicamente para limpiar el historial
- **Nunca** editar migraciones ya aplicadas en producción
- Migraciones de datos usar `RunPython` con `reverse_code` para ser reversibles

```python
# apps/products/migrations/0002_load_initial_data.py
from django.db import migrations

def load_initial_products(apps, schema_editor):
    Product = apps.get_model("products", "Product")
    Product.objects.create(name="Ejemplo")

def reverse_load(apps, schema_editor):
    Product = apps.get_model("products", "Product")
    Product.objects.filter(name="Ejemplo").delete()

class Migration(migrations.Migration):
    dependencies = [("products", "0001_initial")]
    operations = [migrations.RunPython(load_initial_products, reverse_load)]
```

## Views (CBV vs FBV)

- **CBV** para operaciones CRUD estándar: `CreateView`, `UpdateView`, `DetailView`, `ListView`, `DeleteView`
- **Mixins** para reutilizar lógica común entre vistas
- **FBV** para lógica muy personalizada o endpoints simples sin CRUD

```python
# CBV
from django.views.generic import ListView, CreateView
from django.contrib.auth.mixins import LoginRequiredMixin

class ProductListView(LoginRequiredMixin, ListView):
    model = Product
    template_name = "products/list.html"
    paginate_by = 20

# FBV
from django.shortcuts import render, get_object_or_404
from django.contrib.auth.decorators import login_required, permission_required
from django.views.decorators.http import require_http_methods

@login_required
@require_http_methods(["GET", "POST"])
def product_custom_action(request, pk):
    product = get_object_or_404(Product, pk=pk)
    if request.method == "POST":
        # lógica personalizada
        pass
    return render(request, "products/custom.html", {"product": product})
```

Decoradores útiles: `@login_required`, `@permission_required`, `@require_http_methods`, `@require_POST`

## Django REST Framework (DRF)

```python
# serializers.py
from rest_framework import serializers

class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ["id", "name", "status", "created_at"]
        read_only_fields = ["created_at"]

    def validate_name(self, value):
        if len(value) < 3:
            raise serializers.ValidationError("El nombre debe tener al menos 3 caracteres")
        return value

# viewsets.py
from rest_framework import viewsets, permissions

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
    permission_classes = [permissions.IsAuthenticated]
    filterset_fields = ["status"]
    search_fields = ["name"]
    ordering_fields = ["created_at", "name"]
```

- **ModelSerializer** para CRUD estándar; **Serializer** para lógica personalizada
- **ModelViewSet** para CRUD completo; **ReadOnlyModelViewSet** para solo lectura
- **ViewSets** cuando hay múltiples acciones sobre un recurso; **APIViews** para endpoints únicos o muy personalizados
- Permisos: `IsAuthenticated`, `IsAdminUser`, `AllowAny`, permisos personalizados
- Autenticación: `TokenAuthentication`, `JWTAuthentication` (simplejwt), `SessionAuthentication`
- Paginación global vía `DEFAULT_PAGINATION_CLASS` en settings
- Filtrado con `django-filter` (`filterset_fields`), búsqueda (`search_fields`), ordenamiento (`ordering_fields`)
- Throttling: `AnonRateThrottle`, `UserRateThrottle`, throttling personalizado
- Routers automáticos: `DefaultRouter` + `.register()`
- Nested serializers para representar relaciones anidadas

## Settings Management

```python
# config/settings/base.py
import environ

env = environ.Env()
environ.Env.read_env()

SECRET_KEY = env("SECRET_KEY")
DEBUG = env.bool("DEBUG", default=False)
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS", default=[])
DATABASES = {"default": env.db()}
```

```python
# config/settings/local.py
from .base import *

DEBUG = True
ALLOWED_HOSTS = ["*"]
DATABASES = {"default": env.db(default="sqlite:///db.sqlite3")}
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
CACHES = {"default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}}
```

- `django-environ` o `python-decouple` para gestión de settings
- Secretos en variables de entorno, nunca en código
- `DEBUG = True` solo en local
- `ALLOWED_HOSTS`, CORS (`django-cors-headers`), CSRF configurados por entorno
- Base de datos: SQLite en local, PostgreSQL en producción
- Cache, email backend, storage según entorno

## Security

- CSRF, XSS, SQL injection: Django protege por defecto, no desactivar sin entender las consecuencias
- HTTPS siempre en producción (incluir `SECURE_SSL_REDIRECT`)
- Middleware de seguridad: `SecurityMiddleware`, `ContentSecurityPolicyMiddleware`
- `X_FRAME_OPTIONS = "DENY"` para clickjacking protection
- Password validators activos
- Rate limiting: `django-ratelimit` o DRF throttling
- Sanitizar inputs: usar `strip_tags` o bleach si se permite HTML
- Sesiones seguras: `SESSION_COOKIE_SECURE = True`, `SESSION_COOKIE_HTTPONLY = True`
- `SECURE_BROWSER_XSS_FILTER = True`, `SECURE_CONTENT_TYPE_NOSNIFF = True`

## Performance

- **N+1 queries**: detectar con `django-debug-toolbar` o `django-silk`
- `select_related()` para `ForeignKey` y `OneToOneField`
- `prefetch_related()` para `ManyToManyField` y reverse FK
- `only()` y `defer()` para cargar solo columnas específicas
- Indexación de base de datos (campos usados en filtros, ordenamiento, JOIN)
- Caching: Redis en producción, cache de querysets con `cache_page` o `cached_property`
- Paginación en todos los listados
- Consultas pesadas delegar a tareas asíncronas (Celery)

## Testing

```python
# tests/test_models.py
import pytest
from apps.products.models import Product

@pytest.mark.django_db
def test_product_creation(product_factory):
    product = product_factory()
    assert product.pk is not None
    assert str(product) == product.name
```

```python
# tests/test_api.py
from rest_framework import status

def test_list_products(api_client, product_factory):
    product_factory.create_batch(5)
    response = api_client.get("/api/products/")
    assert response.status_code == status.HTTP_200_OK
    assert len(response.data["results"]) == 5
```

- `pytest-django` como framework de testing
- `FactoryBoy` para datos de prueba (evitar fixtures JSON estáticos)
- Fixtures con factories, no JSON
- Tests de: models, views, serializers, URLs, tasks
- **APIClient** de DRF para tests de API
- `TransactionTestCase` cuando se prueba integración con base de datos
- Mock de servicios externos (`unittest.mock` o `pytest-mock`)
- `django-test-migrations` para verificar migraciones
- Cobertura mínima recomendada: 80%

## Admin

```python
from django.contrib import admin
from .models import Product

@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ["name", "status", "created_at"]
    list_filter = ["status", "created_at"]
    search_fields = ["name"]
    readonly_fields = ["created_at", "updated_at"]
    fieldsets = [
        ("Información básica", {"fields": ["name", "status"]}),
        ("Fechas", {"fields": ["created_at", "updated_at"], "classes": ["collapse"]}),
    ]
    actions = ["mark_as_published"]

    @admin.action(description="Marcar como publicados")
    def mark_as_published(self, request, queryset):
        queryset.update(status=Product.Status.PUBLISHED)
```

- `ModelAdmin` personalizado con `list_display`, `list_filter`, `search_fields`
- `Inlines` para relaciones FK y M2M
- Actions personalizadas con `@admin.action`
- `readonly_fields` y `fieldsets` para organizar el formulario
- Permisos personalizados: `has_view_permission`, `has_change_permission`
- Sobrescribir templates del admin solo cuando sea estrictamente necesario

## Signals & Celery

```python
# apps/products/signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver
from .models import Product

@receiver(post_save, sender=Product)
def handle_product_created(sender, instance, created, **kwargs):
    if created:
        # lógica desacoplada
        pass
```

```python
# apps/products/apps.py
from django.apps import AppConfig

class ProductsConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.products"

    def ready(self):
        import apps.products.signals  # noqa
```

```python
# tasks.py
from celery import shared_task

@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def process_product_export(self, product_ids):
    try:
        # lógica pesada
        pass
    except Exception as exc:
        raise self.retry(exc=exc)
```

- Signals: `post_save`, `pre_save`, `post_delete` — usar con moderación, desacoplar lógica
- Colocar signals en `signals.py`, conectar en `apps.py.ready()`
- Celery para operaciones asíncronas lentas (envíos de email, procesamiento de archivos, exports)
- Configurar Celery con `CELERY_BROKER_URL` (Redis/RabbitMQ)
- Tareas con `retry`, `time_limit`, `soft_time_limit`
- Monitoreo con Flower
- `beat` para tareas programadas

## Autenticación

```python
# apps/users/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=20, blank=True)

    class Meta:
        verbose_name = "Usuario"
        verbose_name_plural = "Usuarios"

    def __str__(self):
        return self.email
```

- Usar `AbstractUser` (recomendado) o `AbstractBaseUser` para modelos de usuario personalizados
- Definir `AUTH_USER_MODEL` antes de la primera migración
- `django-allauth` para autenticación social y registro
- JWT con `djangorestframework-simplejwt` para APIs
- `django-guardian` para permisos por objeto
- Grupos y permisos integrados de Django
- Sesiones para apps monolíticas, tokens/JWT para APIs
