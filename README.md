# Entorno Controlado con Docker, WSL2 y Docker Compose

Proyecto de la asignatura **Sistemas Operativos / Entorno de desarrollo - Contenedores** (Universidad del Valle, Sede Tuluá). Implementa una arquitectura multicontenedor orquestada con Docker Compose sobre WSL2 (Ubuntu).

## Arquitectura del entorno

~~~text
Windows 11/10
└── WSL2 (Ubuntu)
    └── Docker Engine
        └── Red Docker: entorno_net
            ├── web (Nginx) ──► /api/ ──► api:3000
            │               └──► /monitor/ ──► monitor:5000
            ├── api (Node.js) ──► db:5432
            ├── db (PostgreSQL 16) ── volumen pgdata
            ├── pgadmin (pgAdmin 4) ──► db:5432
            ├── jupyter (Jupyter Lab) ──► db:5432
            └── monitor (Python + Flask + psutil)
~~~

## Requisitos previos

* Windows 10/11 con **WSL2** y distribución **Ubuntu** con `systemd` habilitado.
* **Docker Engine** y plugin **Docker Compose** instalados en Ubuntu.
* **Git** configurado.

## Pasos de instalación

1. Clonar el repositorio:
   ~~~bash
   git clone [https://github.com/karenelizabethberggarcia/Contenedor_SO.git](https://github.com/karenelizabethberggarcia/Contenedor_SO.git)
   cd Contenedor_SO
   ~~~
2. Configurar las variables de entorno:
   ~~~bash
   cp .env.example .env
   ~~~
3. Construir y levantar los servicios:
   ~~~bash
   docker compose up -d --build
   ~~~

## Servicios y URLs

| Servicio | Tecnología | Puerto Host | URL de acceso | Función |
| :--- | :--- | :---: | :--- | :--- |
| **web** | Nginx | `18080` | `http://localhost:18080` | Página principal y proxy inverso (`/api/` y `/monitor/`) |
| **api** | Node.js + Express | `13000` | `http://localhost:18080/api/health` | API REST JSON y prueba de conexión a PostgreSQL |
| **db** | PostgreSQL 16 | *(interno)* | `db:5432` | Base de datos relacional con volumen persistente `pgdata` |
| **pgadmin** | pgAdmin 4 | `5051` | `http://localhost:5051` | Administración gráfica de PostgreSQL |
| **jupyter** | Jupyter Lab | `8889` | `http://localhost:8889` | Notebooks interactivos en Python para consulta de datos |
| **monitor** | Python + Flask + psutil | `5001` | `http://localhost:18080/monitor/` | Monitoreo en tiempo real de CPU, memoria, disco y red |

## Capturas de pantalla

### Contenedores activos (`docker ps`)
![Contenedores activos](docs/capturas/docker-ps.png)

### Página principal (Nginx)
![Página web Nginx](docs/capturas/web.png)

### Monitor de recursos (Flask)
![Monitor del sistema](docs/capturas/monitor.png)

### Administración de base de datos (pgAdmin 4)
![pgAdmin 4](docs/capturas/pgadmin.png)

### Consulta desde Jupyter Lab
![Jupyter Lab](docs/capturas/jupyter.png)

## Comandos principales utilizados

* `docker compose config --quiet` — Valida la sintaxis del archivo YAML.
* `docker compose up -d --build` — Construye las imágenes locales y levanta los servicios en segundo plano.
* `docker ps` — Lista los contenedores activos y verifica su estado (`healthy`).
* `docker exec -it entorno_db psql -U berg -d entorno_db` — Abre la consola interactiva de PostgreSQL.
* `docker compose down` — Detiene y elimina los contenedores manteniendo los volúmenes de datos.

## Documentación

* [Guía técnica original (PDF)](docs/guia.pdf)

## Integrantes

* **Karen Elizabeth Berg García** — Código 2459506
