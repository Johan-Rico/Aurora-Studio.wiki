# Implementación del Patrón Creacional

Implementación del Patrón Creacional  
Módulo: Crear Reserva

Problema:  
En Aurora Studio, crear una reserva no es una inserción simple. El flujo debe validar datos del cliente, calcular duración total según servicios, validar disponibilidad en agenda, construir la entidad `Reserva` con sus `DetalleCita`, persistir todo en una sola operación y enviar confirmación.

Si esta lógica se coloca en la vista HTTP, el sistema queda acoplado y difícil de mantener.

Solución Arquitectónica:

Service Layer: usamos `ReservaService` como orquestador del caso de uso en `crear_reserva_completa(...)`. Coordina `ClienteService`, `ServicioService`, `DisponibilidadService`, repositorio de reserva, builder y notificación.  
Factory: usamos `FactoriaNotificacion` para instanciar `EnviadorNotificacionEmail` o `EnviadorNotificacionMock` según `NOTIFICATION_SENDER`.  
Builder: usamos `ConstructorReserva` para construir en memoria `Reserva + [DetalleCita]` con validaciones antes de persistir.

Snipet Clave:

```python
# services.py
constructor = ConstructorReserva(generador_codigo=self.generador_codigo)
reserva, detalles = (
	constructor
	.para_cliente(cliente)
	.para_fecha_hora(datos['fecha'], datos['hora'])
	.agregar_servicios(servicios)
	.construir()
)
reserva = self.repositorio_reserva.guardar_reserva_con_detalles(reserva, detalles)
```

```python
# infra/factories.py
if tipo == "email":
	return EnviadorNotificacionEmail()
elif tipo == "mock":
	return EnviadorNotificacionMock()
```

Interacción Vista, Servicio, Builder

<img width="949" height="859" alt="image" src="https://github.com/user-attachments/assets/7192c983-17d2-48de-b011-7f6ca67805d5" />

El usuario envía la solicitud `POST /api/reservas/` a `ReservaCreateAPIView`.  
La vista no contiene lógica de negocio: valida entrada y delega al servicio.  
`ReservaService` ejecuta reglas de negocio y llama al Builder para crear el agregado de reserva.  
`ConstructorReserva` garantiza consistencia (campos requeridos, duración válida y código de reserva).  
El servicio persiste usando repositorio y devuelve respuesta HTTP `201` desde la vista.

Justificación de decisiones de diseño

Se aplicó Service Layer para centralizar reglas de negocio y mantener la capa HTTP delgada.  
Se usó Builder para construcción paso a paso de la entidad más compleja (`Reserva` con `DetalleCita`), evitando estados parciales.  
Se implementó Factory para desacoplar la notificación y permitir cambiar proveedor (`mock`/`email`) sin tocar `ReservaService`.  
Se mantiene separación clara de responsabilidades: Vista = transporte HTTP, Servicio = caso de uso, Builder = construcción, Repositorio = persistencia, Factory = selección de infraestructura.  
Se persiste el agregado de reserva con `guardar_reserva_con_detalles(...)`, manteniendo consistencia transaccional.

**Diagrama De Clases**

<img width="1492" height="708" alt="image" src="https://github.com/user-attachments/assets/1aebbdba-4c73-46cb-a8e2-19f9dba801eb" />

