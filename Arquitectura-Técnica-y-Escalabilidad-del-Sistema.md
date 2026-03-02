# Arquitectura Técnica y Escalabilidad del Sistema

## 1. Justificación de la estructura de carpetas

Esta estructura se eligió para responder una pregunta simple: **"cuando quiera cambiar algo, ¿dónde debo tocar sin romper todo?"**.

La idea es dividir el sistema por responsabilidades:
- una parte para configurar,
- una parte para reglas del negocio,
- una parte para casos de uso,
- una parte para detalles técnicos,
- y una parte para entrada/salida (web/API).

### 1.1 `aurora_studio/` (configuración global)

Aquí vive la configuración del proyecto Django:
- `settings.py`
- `urls.py`
- `wsgi.py` / `asgi.py`

**Qué se cambia aquí:** variables de entorno, apps instaladas, rutas principales.
**Qué NO debería ir aquí:** reglas de negocio de reservas.

> Ejemplo: activar DRF o cambiar configuración de correo es de esta carpeta.

### 1.2 `aurora_studio_app/models.py` + `aurora_studio_app/domain/` (núcleo del negocio)

Aquí está el "qué es" el sistema:
- Modelos de datos (`Cliente`, `Servicio`, `Reserva`, `DetalleCita`, `Disponibilidad`).
- Contratos (`domain/interfaces.py`) para no depender directo de tecnología concreta.
- Builder (`domain/builders.py`) para construir reservas de forma controlada.

**Por qué así:** el negocio (citas, horarios, duración, código) debe mantenerse estable aunque cambie la API o la base de datos.

> Si mañana cambias de Django ORM a otra tecnología, la idea del negocio sigue igual.

### 1.3 `aurora_studio_app/services.py` (casos de uso)

Aquí está el "cómo funciona" el negocio:
- crear reserva completa,
- validar disponibilidad,
- consultar horarios disponibles,
- cancelar por correo + código.

**Por qué así:** para que la lógica no quede repartida en views o serializers.

> Resultado: es más fácil probar, mantener y explicar el sistema (SRP).

### 1.4 `aurora_studio_app/infra/` (detalles técnicos)

Esta carpeta contiene implementaciones concretas:
- `repositories.py`: acceso real a BD con Django ORM.
- `factories.py`: decide qué notificador usar (`email` o `mock`).
- `servicios.py`: clases concretas (notificación, generador de código).
- `gateaways.py`: adaptadores para integraciones externas.

**Por qué así:** si cambia la tecnología (proveedor email, forma de persistir), no tienes que reescribir reglas de negocio.

### 1.5 `aurora_studio_app/views.py` + `aurora_studio_app/api/` (entrada/salida)

Esta capa recibe peticiones y entrega respuestas:
- `views.py`: flujo web con plantillas.
- `api/serializers.py`: valida y transforma datos.
- `api/views.py`: endpoints con APIView y status HTTP.
- `api/urls.py`: define rutas del API.

**Por qué así:** se separa la lógica de transporte (HTTP, JSON, formularios) del negocio.

---

### Resumen simple de la estructura

- **Config (`aurora_studio/`)**: cómo arranca el sistema.
- **Dominio (`models.py` + `domain/`)**: qué entidades y reglas existen.
- **Servicios (`services.py`)**: cómo se ejecutan los casos de uso.
- **Infra (`infra/`)**: con qué tecnología se conecta (BD, notificaciones).
- **Presentación (`views.py` + `api/`)**: cómo entra/sale la información.

Esta separación fue elegida porque reduce acoplamiento, mejora legibilidad y permite escalar el proyecto sin mezclar responsabilidades.

---

## 2. Preparación para API Gateway (visión de escalabilidad)

El sistema ya está diseñado para funcionar detrás de un API Gateway por estas razones:

1. **Rutas API claras y versionables**
   - Endpoints actuales:
     - `GET /api/servicios/`
     - `POST /api/reservas/`
     - `POST /api/reservas/cancel/`
     - `GET /api/disponibilidad/?fecha=YYYY-MM-DD&duracion_horas=1.00`

2. **Desacoplamiento por capas**
   - El negocio está en `services.py`, no en controladores HTTP.
   - Esto facilita enrutar desde gateway sin reescribir casos de uso.

3. **Extensibilidad de infraestructura**
   - Notificación con Factory + interfaces, permitiendo cambiar proveedor sin tocar reglas de negocio.

4. **Escalado horizontal**
   - Al exponer API stateless y separar persistencia en repositorios, se pueden correr múltiples instancias detrás de balanceador/gateway.

5. **Políticas transversales delegables al gateway**
   - Rate limiting, autenticación centralizada, trazabilidad, versionado, CORS y métricas.

---

## 3. Diagrama de secuencia (solo funcionalidad más compleja)

### Funcionalidad elegida: **Crear Reserva Completa** (`POST /api/reservas/`)

Es la más compleja porque integra validación, cálculo de duración, disponibilidad, construcción de entidad compleja, persistencia y notificación.

<img width="1529" height="830" alt="image" src="https://github.com/user-attachments/assets/4f637643-f4a5-49c4-9db2-ddfb595dba11" />


## 4. Decisiones técnicas clave
- Service Layer obligatorio: implementado.
- Builder para `Reserva`: implementado.
- Factory de notificaciones: implementado.
- APIView + Serializers + códigos HTTP (`201/400/404/409`): implementado.
- Cancelación por correo + código: implementado.
