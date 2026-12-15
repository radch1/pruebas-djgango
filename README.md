# Django en Docker

Para instrucciones independientes de cada servicio, consulta la
[guía de servicios Docker](./README.Docker.md).

Docker Compose ejecuta Django con Python 3.14 y PostgreSQL. `uv` instala las
dependencias dentro de la imagen, por lo que no necesitas crear un entorno
`.venv` local.

## Configurar e iniciar el proyecto

Desde la raíz del repositorio, prepara `.env` y genera una clave:

```powershell
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(50))"
```

Pega la clave generada en `DJANGO_SECRET_KEY` y establece una contraseña propia
en `DB_PASSWORD` dentro de `.env`. Luego construye la imagen e inicia Django y
PostgreSQL:

```powershell
docker compose up --build
```

Abre <http://localhost:8000>. Aunque Django muestre `0.0.0.0:8000` en la
terminal, esa dirección solo indica dónde escucha dentro del contenedor; en el
navegador usa `localhost:8000`. Django aplica las migraciones al iniciar. El
código se monta desde la carpeta local para que los cambios se recarguen
automáticamente; el entorno de Python permanece dentro de la imagen.

## Usar solo el contenedor interactivo de Python y uv

Si prefieres entrar a un contenedor Python sin iniciar la imagen de Django,
ejecuta desde la raíz:

```powershell
docker compose --profile devshell run --rm --service-ports python-dev
```

Dentro del contenedor, instala/sincroniza dependencias y usa Django:

```sh
uv sync
uv run python manage.py check
uv run python manage.py runserver 0.0.0.0:8000
```

El código y `pyproject.toml`/`uv.lock` se comparten con el host; el entorno virtual
se guarda en el volumen Docker `python_dev_venv` y persiste entre sesiones. Para
conectar este contenedor con PostgreSQL, inicia antes `db` con
`docker compose up -d db`.

Para ver los registros:

```powershell
docker compose logs -f web
```

Para detener los contenedores sin borrar los datos:

```powershell
docker compose down
```

Para eliminar también los datos persistidos de PostgreSQL, ejecuta
`docker compose down -v`.