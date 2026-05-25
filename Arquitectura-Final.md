# Aurora Studio

## 1. Vista general

Aurora Studio está organizado como una solución híbrida:

* Un monolito principal en Django para la web, la API principal y la lógica de negocio.
* Un microservicio en Flask para la funcionalidad de notificaciones.
* Nginx como punto único de entrada y reverse proxy.
* Redis como broker y backend de resultados para Celery.
* Docker Compose como orquestador local y base de despliegue.
* Despliegue pensado para AWS, normalmente sobre una instancia EC2 con Docker.

---

## 2. Componentes

### Django

* Ubicación: `aurora_studio/` y `aurora_studio_app/`
* Rol: web principal, API v1, lógica de negocio y orquestación de notificaciones
* Ejecución: Gunicorn en el puerto interno `8000`

### Flask

* Ubicación: `microservices/flask_funcionalidad/`
* Rol: API de notificaciones
* Ejecución: Gunicorn en el puerto interno `5001`
* Configuración: usa su propio `.env` con variables SMTP y de notificaciones

### Nginx

* Ubicación: `nginx/nginx.conf`
* Rol: gateway de entrada y reverse proxy
* Funciones:

  * Sirve archivos estáticos (`staticfiles`)
  * Redirige `/api/v2/funcionalidad/` a Flask
  * Redirige `/api/v1/*` a Django
  * Envía el resto del tráfico a Django

### Redis

* Rol: broker y backend de resultados para Celery
* Uso: colas de tareas asíncronas y almacenamiento temporal
* Implementación: servicio `redis:7-alpine` en Docker Compose
* Recomendación AWS: usar ElastiCache en producción

### Celery

* Ubicación: `aurora_studio/celery.py`
* Rol: procesamiento asíncrono de tareas
* Integración: Redis como broker/backend
* Uso principal: envío de notificaciones

### Base de datos

* Por defecto: SQLite (`db.sqlite3`)
* Alternativa: PostgreSQL si `USE_POSTGRES=1`

---

## 3. Enrutamiento

* `/` y rutas generales → Django
* `/api/v1/*` → Django (reescritura desde `/api/*`)
* `/api/v2/funcionalidad/*` → Flask
* `/static/*` → Nginx

---

## 4. Flujo de notificaciones

1. Django recibe una solicitud.
2. Decide si el envío es síncrono o asíncrono.
3. Si `NOTIFICATIONS_ASYNC=1`, delega a Celery.
4. Celery usa Redis como broker/backend.
5. El envío final puede pasar por Flask o SMTP, o ejecutarse en modo mock.

---

## 5. Despliegue en AWS

* Escenario: EC2 con Docker + Docker Compose
* Punto de entrada público: Nginx
* Puertos internos:

  * Django: `8000`
  * Flask: `5001`
  * Redis: `6379`
* Recomendaciones:

  * `DEBUG=0`
  * uso de secretos reales
  * Security Groups restringidos

---

## 6. Configuración clave

### Variables Django

* `DJANGO_SECRET_KEY`
* `DJANGO_ALLOWED_HOSTS`
* `DJANGO_CSRF_TRUSTED_ORIGINS`
* `USE_POSTGRES`
* `NOTIFICATION_SENDER`
* `NOTIFICATIONS_SERVICE_URL`
* `NOTIFICATIONS_ASYNC`
* `CELERY_BROKER_URL`
* `CELERY_RESULT_BACKEND`

### Variables Flask

* `NOTIFICATION_SENDER`
* `SMTP_HOST`
* `SMTP_PORT`
* `SMTP_USER`
* `SMTP_PASSWORD`
* `SMTP_FROM_EMAIL`
* `SMTP_USE_TLS`
* `SMTP_USE_SSL`
* `PORT`
* `FLASK_DEBUG`

---

## 7. Archivos de referencia

* `docker-compose.yml`
* `nginx/nginx.conf`
* `aurora_studio/settings.py`
* `aurora_studio/celery.py`
* `Dockerfile`
* `microservices/flask_funcionalidad/Dockerfile`
* `microservices/flask_funcionalidad/run.py`
* `README.md`

---

## 8. Patrones de diseño aplicados

* **Adapter**: desacopla el envío de notificaciones (`infra/servicios.py`)
* **Repository**: encapsula acceso a datos (`infra/repositories.py`)
* **Service (Application Service)**: orquesta casos de uso (`services.py`)
* **Builder**: construcción de objetos complejos (`domain/builders.py`)
* **Factory**: selección de implementaciones en runtime (`infra/factories.py`)
* **Strategy**: intercambio de comportamientos (mock / smtp / celery)
* **Composition Root**: ensamblaje de dependencias (`infra/composition.py`)
* **Command / Worker**: tareas asíncronas con Celery (`tasks.py`, `celery.py`)

---

## 9. Diagramas

### Arquitectura general

<img width="600" src="https://github.com/user-attachments/assets/15d97520-d1d0-4b93-a46f-4e055f1609af" />

### Flujo de notificaciones

<img width="600" src="https://github.com/user-attachments/assets/c3fd2059-2931-42ac-abf3-091601062b8f" />

### Despliegue en AWS

<img width="600" src="https://github.com/user-attachments/assets/b7560fe1-c5aa-4a00-bb4e-b42e8e09acfc" />
