# Módulo Estrangulado: Notificaciones de Reserva

## Matriz de Decisión

| Módulo | Carga CPU/Recursos | Frecuencia de Cambio | Acoplamiento | Decisión |
|---|---|---|---|---|
| Autenticación/Clientes | Baja | Baja | Alta (usa datos core) | Mantener en Django |
| Catálogo de Servicios | Baja-Media | Baja | Media | Mantener en Django |
| Reservas y Disponibilidad | Media | Media | Muy Alta (centro del negocio) | Mantener en Django |
| API REST de consultas | Media | Media-Alta | Media | Mantener en Django (por ahora) |
| Notificaciones (Email/WhatsApp) | Media-Alta en picos, I/O externo | Alta (plantillas, canales, reglas) | Baja-Media | Estrangular (Flask) |

**Justificación:**
El módulo de notificaciones es buen candidato para estrangular porque depende de servicios externos, puede tener reintentos y picos de envío, y no debería bloquear el flujo de creación de reservas. Al separarlo, Django se enfoca en la lógica principal de negocio (reservas/disponibilidad) y las notificaciones se procesan de forma aislada y escalable.

## Diagrama de Arquitectura

<img width="1500" alt="mermaid" src="https://github.com/user-attachments/assets/739e7d95-df09-459f-af44-74bde0211da2" />


## Solución Arquitectónica (Snippet Nginx)

```
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    sendfile on;
    keepalive_timeout 65;

    upstream django_app {
        server django:8000;
    }

    upstream flask_app {
        server flask:5001;
    }

    server {
        listen 80;
        server_name _;

        # Regla 1: archivos estaticos servidos por nginx.
        location /static/ {
            proxy_pass http://django_app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            expires 7d;
            add_header Cache-Control "public";
        }

        # Regla 2: ruta estrangulada de notificaciones a Flask.
        location = /api/v2/funcionalidad {
            return 301 /api/v2/funcionalidad/;
        }

        location ^~ /api/v2/funcionalidad/ {
            proxy_pass http://flask_app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Rutas antiguas v1 a Django.
        location ^~ /api/v1/ {
            rewrite ^/api/v1/(.*)$ /api/$1 break;
            proxy_pass http://django_app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Regla 3: fallback al monolito.
        location / {
            proxy_pass http://django_app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}

```
