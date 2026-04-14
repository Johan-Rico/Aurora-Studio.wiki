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

## Solución Arquitectónica (Snippet Nginx)

```
# Código
```

<img width="3679" height="1080" alt="mermaid-diagram-2026-04-13-205041" src="https://github.com/user-attachments/assets/754f3570-4267-404d-a4a6-22999c53d8a2" />
