# MSApparkCar

[![Python](https://img.shields.io/badge/Python-3776ab?style=for-the-badge&labelColor=1e3a8a&logo=python&logoColor=white)](https://www.python.org)
[![Django](https://img.shields.io/badge/Django-092e20?style=for-the-badge&labelColor=052e16&logo=django&logoColor=white)](https://www.djangoproject.com)
[![Django REST](https://img.shields.io/badge/Django%20REST-092e20?style=for-the-badge&labelColor=052e16&logoColor=white)](https://www.django-rest-framework.org)
[![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=for-the-badge&labelColor=0c2a4a&logo=mysql&logoColor=white)](https://www.mysql.com)
[![Docker](https://img.shields.io/badge/Docker-2496ed?style=for-the-badge&labelColor=0c2a4a&logo=docker&logoColor=white)](https://www.docker.com)

API REST de ejemplo para gestión de **productos** (CRUD) construida con
**Django + Django REST Framework**, documentada con Swagger (`drf-yasg`) y
pensada para ejecutarse con **MySQL** y **Docker**.

## Stack

- Django 3.2 · Django REST Framework 3.12 · drf-yasg (Swagger)
- MySQL (`mysqlclient`)
- Docker / docker-compose (`.docker/`)

## Estructura

```
APIRESTdjangoCRUD/   Configuración del proyecto (settings, urls, wsgi/asgi)
crudrest/            App REST: modelos, serializers, vistas y rutas
web/                 App web: modelos y vistas
.docker/             Dockerfile, docker-compose.yaml y variables de entorno
requirements.txt     Dependencias de Python
```

## Modelo principal

`Productos`: `nombre`, `precio`, `stock`, `created_at`, `updated_at`.

## Ejecución

Con Docker:

```sh
cd .docker
docker compose up --build
```

Sin Docker (requiere Python 3 y MySQL):

```sh
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
