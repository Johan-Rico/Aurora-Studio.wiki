# Arquitectura Técnica y Escalabilidad del Sistema

## 1. Justificación de la estructura de carpetas

La organización del proyecto sigue una **arquitectura por capas** y una **separación explícita de responsabilidades**.

El objetivo técnico de esta estructura es:
- reducir acoplamiento entre componentes,
- aislar la lógica de negocio de detalles de infraestructura,
- mejorar mantenibilidad y capacidad de pruebas,
- y permitir escalabilidad horizontal y funcional.

La distribución de carpetas responde a un modelo en cinco bloques: **configuración**, **dominio**, **aplicación**, **infraestructura** y **presentación**.

### 1.1 `aurora_studio/` (configuración global)

Aquí vive la configuración del proyecto Django:
- `settings.py`
- `urls.py`
- `wsgi.py` / `asgi.py`

**Responsabilidad técnica:** inicialización del framework, parámetros globales y enrutamiento raíz.

**Incluye:**
- registro de apps y middleware,
- settings de base de datos y correo,
- bootstrap WSGI/ASGI,
- punto de entrada de URLConf.

No debe contener lógica de dominio ni reglas de negocio.

### 1.2 `aurora_studio_app/models.py` + `aurora_studio_app/domain/` (núcleo del negocio)

Aquí se define el modelo conceptual y los contratos del dominio:
- Modelos de datos (`Cliente`, `Servicio`, `Reserva`, `DetalleCita`, `Disponibilidad`).
- Contratos (`domain/interfaces.py`) para no depender directo de tecnología concreta.
- Builder (`domain/builders.py`) para construir reservas de forma controlada.

**Justificación técnica:**
- concentra invariantes de negocio,
- evita dependencia directa de transporte HTTP,
- habilita inversión de dependencias mediante interfaces.

Esto permite que cambios en API o infraestructura no obliguen a rediseñar reglas del negocio.

### 1.3 `aurora_studio_app/services.py` (casos de uso)

Implementa la **capa de aplicación** y orquesta casos de uso:
- crear reserva completa,
- validar disponibilidad,
- consultar horarios disponibles,
- cancelar por correo + código.

**Justificación técnica:**
- centraliza coordinación entre dominio, repositorios y servicios externos,
- evita lógica de negocio en controladores,
- facilita pruebas unitarias y de integración.

### 1.4 `aurora_studio_app/infra/` (detalles técnicos)

Esta carpeta contiene implementaciones concretas:
- `repositories.py`: acceso real a BD con Django ORM.
- `factories.py`: decide qué notificador usar (`email` o `mock`).
- `servicios.py`: clases concretas (notificación, generador de código).
- `gateaways.py`: adaptadores para integraciones externas.

**Justificación técnica:**
- encapsula implementaciones concretas,
- permite sustituir proveedores o adaptadores sin alterar la capa de aplicación,
- soporta evolución tecnológica con impacto controlado.

### 1.5 `aurora_studio_app/views.py` + `aurora_studio_app/api/` (entrada/salida)

Corresponde a la **capa de presentación** y exposición del sistema:
- `views.py`: flujo web con plantillas.
- `api/serializers.py`: valida y transforma datos.
- `api/views.py`: endpoints con APIView y status HTTP.
- `api/urls.py`: define rutas del API.

**Justificación técnica:**
- desacopla protocolos de entrada/salida de la lógica de negocio,
- permite coexistencia de interfaz web y API REST sobre el mismo núcleo funcional,
- mantiene consistencia de reglas al reutilizar la capa de servicios.

### Resumen técnico de la estructura

- **Config (`aurora_studio/`)**: cómo arranca el sistema.
- **Dominio (`models.py` + `domain/`)**: qué entidades y reglas existen.
- **Servicios (`services.py`)**: cómo se ejecutan los casos de uso.
- **Infra (`infra/`)**: con qué tecnología se conecta (BD, notificaciones).
- **Presentación (`views.py` + `api/`)**: cómo entra/sale la información.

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
