# Guía de servicios Docker

Esta guía explica cómo levantar cada servicio por separado. Ejecuta los comandos
desde la raíz del repositorio, donde se encuentra `compose.yaml`.

## Preparación inicial

Si todavía no tienes `.env`, créalo desde la plantilla:

```powershell
Copy-Item .env.example .env
```

En `.env`, configura una clave secreta propia para Django y una contraseña para
PostgreSQL. No compartas ni subas ese archivo.

El proyecto usa Python 3.14 y `uv`. El shell de desarrollo guarda su entorno
virtual en un volumen Docker, no en una carpeta `.venv` del host.

## Solo PostgreSQL

Levanta y verifica únicamente la base de datos:

```powershell
docker compose up -d db
docker compose ps db
```

Cuando el estado aparezca como `healthy`, PostgreSQL está listo. Para ver sus
registros:

```powershell
docker compose logs -f db
```

## Solo Django

Este servicio se conecta al host `db`, así que primero levanta PostgreSQL y
espera a que esté `healthy`. Después construye e inicia únicamente Django:

```powershell
docker compose up -d --no-deps --build web
```

La imagen inicia las migraciones y luego el servidor de desarrollo. Está
disponible en <http://localhost:8000>. Si la terminal muestra
`http://0.0.0.0:8000`, abre `http://localhost:8000` en el navegador; `0.0.0.0`
es la dirección de escucha del contenedor, no la dirección que debes visitar.
Para ver sus registros:

```powershell
docker compose logs -f web
```

## Solo el shell interactivo de Python y uv

Este modo inicia un contenedor Python 3.14 con `uv`, pero no inicia Django ni la
base de datos:

```powershell
docker compose --profile devshell run --rm --service-ports python-dev
```

Dentro del contenedor puedes sincronizar o agregar dependencias:

```sh
uv sync
uv add requests
```

Los cambios a `pyproject.toml` y `uv.lock` se guardan en el repositorio. El
entorno virtual se conserva en el volumen `python_dev_venv` al salir y volver a
entrar. Si quieres ejecutar Django desde este shell, levanta PostgreSQL primero
en otra terminal con `docker compose up -d db`, y luego, dentro del shell:

```sh
uv run python manage.py migrate
uv run python manage.py runserver 0.0.0.0:8000
```

El puerto 8000 se publica para este modo. No ejecutes al mismo tiempo el
`python-dev` con `runserver` y el servicio `web`, porque ambos usan ese puerto.
Abre <http://localhost:8000> en el navegador, no `http://0.0.0.0:8000`.

## Todos los servicios

Para construir e iniciar PostgreSQL y Django juntos:

```powershell
docker compose up --build -d
```

## Detener y limpiar

Detener y quitar los contenedores conserva los datos y el entorno virtual:

```powershell
docker compose down
```

Para borrar también los datos de PostgreSQL y el entorno virtual persistente:

```powershell
docker compose down -v
```
