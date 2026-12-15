# Django con PostgreSQL

La base de datos de desarrollo se ejecuta en PostgreSQL mediante Docker Compose.
La aplicación conserva SQLite como valor predeterminado cuando `DB_HOST` no está
configurado.

## Iniciar PostgreSQL

Desde la raíz del repositorio, crea tu archivo de variables local y levanta la
base de datos:

```powershell
Copy-Item .env.example .env
uv run --project appprueba python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Pega la clave generada en `DJANGO_SECRET_KEY` y establece una contraseña propia
en `DB_PASSWORD` dentro de `.env`. Luego inicia PostgreSQL:

```powershell
docker compose up -d db
```

El contenedor publica el puerto solo en `localhost` y conserva los datos en el
volumen `postgres_data`.

## Conectar Django

Desde `appprueba`, ejecuta los comandos normalmente. Django carga `.env` desde la
raíz del repositorio:

```powershell
uv sync
uv run python manage.py migrate
uv run python manage.py runserver
```

Las variables definidas directamente en el entorno tienen prioridad sobre `.env`.
No compartas ni subas ese archivo.

Para detener PostgreSQL sin borrar los datos:

```powershell
docker compose down
```

Para eliminar también los datos persistidos, ejecuta `docker compose down -v`.