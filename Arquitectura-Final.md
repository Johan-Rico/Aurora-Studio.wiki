# Aurora Studio - Resumen temporal de arquitectura

Este documento es una base temporal para la wiki del proyecto. Resume la arquitectura actual del sistema y deja espacios reservados para diagramas.

## 1. Vista general

Aurora Studio está organizado como una solución híbrida:

- Un monolito principal en Django para la web, la API principal y la lógica de negocio.
- Un microservicio en Flask para la funcionalidad estrangulada de notificaciones.
- Nginx como punto único de entrada y reverse proxy.
- Redis como broker y backend de resultados para Celery.
- Docker Compose como orquestador local y base de despliegue.
- Despliegue pensado para AWS, normalmente sobre una instancia EC2 con Docker.

## 2. Componentes

### Django

- Ubicación: raíz del proyecto Django en `aurora_studio/` y `aurora_studio_app/`.
- Rol: web principal, API v1, lógica de negocio, acceso a datos y orquestación de notificaciones.
- Ejecución: Gunicorn en el puerto interno `8000`.

### Flask

- Ubicación: `microservices/flask_funcionalidad/`.
- Rol: API v2 de notificaciones y funcionalidad estrangulada.
- Ejecución: Gunicorn en el puerto interno `5001`.
- Configuración: usa su propio `.env` con `NOTIFICATION_SENDER`, SMTP y variables de Flask.

### Nginx

- Ubicación: `nginx/nginx.conf`.
- Rol: gateway de entrada, routing y proxy inverso.
- Funciones principales:
  - Sirve archivos estáticos desde el volumen `staticfiles`.
  - Envía `/api/v2/funcionalidad/` a Flask.
  - Reescribe `/api/v1/*` hacia Django.
  - Envía el resto del tráfico a Django.

### Broker (Redis)

- Rol: broker de mensajes y backend de resultados para Celery (usar Redis).
- Uso: cola de tareas asíncronas y almacenamiento temporal de resultados, principalmente para notificaciones y trabajos en segundo plano.
- Implementación en este proyecto: servicio `redis` levantado por Docker Compose (imagen `redis:7-alpine`).
- Recomendación AWS: considerar usar un servicio gestionado como **ElastiCache (Redis)** en producción en lugar de exponer una instancia Redis en EC2.

### Celery

- Ubicación: `aurora_studio/celery.py`.
- Rol: procesamiento asíncrono de tareas desde Django.
- Integración: usa Redis como broker/backend.
- Uso principal: envío de notificaciones cuando `NOTIFICATIONS_ASYNC=1`.

### Base de datos

- Por defecto: SQLite con `db.sqlite3`.
- Opción alternativa: PostgreSQL si `USE_POSTGRES=1`.
- En el entorno actual, el proyecto monta `db.sqlite3` como volumen.

## 3. Enrutamiento

- `/` y rutas generales: Django.
- `/api/v1/*`: Django, con reescritura a `/api/*`.
- `/api/v2/funcionalidad/*`: Flask.
- `/static/*`: Nginx sirve directamente los estáticos.

## 4. Flujo de notificaciones

1. Django recibe la solicitud de reserva o notificación.
2. Según la configuración, la notificación puede enviarse de forma síncrona o asíncrona.
3. Si `NOTIFICATIONS_ASYNC=1`, Django delega la tarea a Celery.
4. Celery usa Redis como broker/backend.
5. El envío real puede pasar por Flask y SMTP o quedar en modo `mock`.

## 5. Despliegue en AWS

- Escenario previsto: una instancia EC2 con Docker y Docker Compose.
- Exposición pública recomendada: solo Nginx.
- Puertos internos:
  - Django: `8000`
  - Flask: `5001`
  - Redis: `6379`
- Recomendación: mantener `DEBUG=0`, usar secretos reales y restringir Security Groups.

## 6. Configuración clave

### Variables Django

- `DJANGO_SECRET_KEY`
- `DJANGO_ALLOWED_HOSTS`
- `DJANGO_CSRF_TRUSTED_ORIGINS`
- `USE_POSTGRES`
- `NOTIFICATION_SENDER`
- `NOTIFICATIONS_SERVICE_URL`
- `NOTIFICATIONS_ASYNC`
- `CELERY_BROKER_URL`
- `CELERY_RESULT_BACKEND`

### Variables Flask

- `NOTIFICATION_SENDER`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASSWORD`
- `SMTP_FROM_EMAIL`
- `SMTP_USE_TLS`
- `SMTP_USE_SSL`
- `PORT`
- `FLASK_DEBUG`

## 7. Archivos de referencia

- Orquestación: `docker-compose.yml`
- Nginx: `nginx/nginx.conf`
- Django settings: `aurora_studio/settings.py`
- Celery: `aurora_studio/celery.py`
- Docker Django: `Dockerfile`
- Docker Flask: `microservices/flask_funcionalidad/Dockerfile`
- Arranque Flask: `microservices/flask_funcionalidad/run.py`
- Documentación base: `README.md`

## 8. Patrones de diseño aplicados

El proyecto aplica varios patrones para mantener el código modular y testeable. A continuación se listan los patrones usados, su propósito corto y archivos donde se encuentran ejemplos.

- Adapter: adapta la interfaz de envío de notificaciones para que la lógica de negocio no dependa de la implementación concreta (ej.: delegar a Flask o a un `mock`). Ejemplo: `aurora_studio_app/infra/servicios.py`.
- Repository: encapsula el acceso a la base de datos / ORM para facilitar pruebas y cambios de persistencia. Ejemplo: `aurora_studio_app/infra/repositories.py`.
- Service (o Application Service): contiene la lógica orquestadora y casos de uso de alto nivel. Ejemplo: `aurora_studio_app/services.py`.
- Builder: construye objetos complejos (reservas, bloques) paso a paso evitando constructores gigantes. Ejemplo: `aurora_studio_app/domain/builders.py`.
- Factory: decide qué implementaciones concretas usar en tiempo de ejecución (p. ej. tipo de notificator). Ejemplo: `aurora_studio_app/infra/factories.py`.
- Strategy: permite intercambiar algoritmos o comportamientos (p. ej. modo de envío `mock` vs `smtp` vs `celery`) sin cambiar la lógica llamante. Implementado junto con el Factory y los adaptadores.
- Composition Root: punto central donde se ensamblan dependencias y se elige la configuración concreta (en entorno Docker/Compose). Ejemplo: `aurora_studio_app/infra/composition.py`.
- Command / Worker (Patrón de tareas): encolar y procesar trabajos asíncronos con Celery (ejemplo: `aurora_studio/tasks.py` y workers definidos por `aurora_studio/celery.py`).

Estas abstracciones permiten cambiar la implementación (ej. pasar de `mock` a `smtp` o a un servicio externo) sin afectar las capas superiores.

## 8. Espacios para diagramas

### Diagrama general de arquitectura

<img width="800" alt="image" src="https://github.com/user-attachments/assets/15d97520-d1d0-4b93-a46f-4e055f1609af" />

### Diagrama de flujo de notificaciones

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c3fd2059-2931-42ac-abf3-091601062b8f" />

### Diagrama de despliegue en AWS

<img width="800" alt="image" src="https://github.com/user-attachments/assets/b7560fe1-c5aa-4a00-bb4e-b42e8e09acfc" />

## 9. Texto corto para la wiki

Aurora Studio utiliza una arquitectura híbrida donde Django concentra la lógica principal, Flask expone la funcionalidad estrangulada de notificaciones y Nginx actúa como gateway unificado. Celery y Redis se usan para procesamiento asíncrono, mientras que Docker Compose coordina los servicios. El despliegue está pensado para AWS sobre EC2, exponiendo solo Nginx hacia Internet y manteniendo el resto de servicios aislados.

