# Implementación del Patrón Creacional

### Módulo: Crear Pedido

**Problema:** En nuestro negocio, los usuarios pueden realizar un pedido, lo que incluye una cierta cantidad de productos, el pago y la información para el envío. En este caso, nos enfocamos en la creación del pedido, la elección de los productos y en la existencia un método de pago.

**Solución Arquitectónica:** 
* **Service Layer:** Creamos el servicio `CreateOrderService` para manejar la lógica para agregar o quitar productos al carrito, y de realizar el pedido y el pago.
* **Factory:** Creamos `PaymentFactory` para instanciar los métodos de pago. Usamos `MockPaymentProcessor` para realizar pruebas, usando la variable de entorno `PAYMENT_PROVIDER="MOCK"`.
* **Builder:** Usamos `OrderBuilder` para construir el pedido con todos sus atributos y verificando que todo este correcto antes de crearlo. Usamos `OrderItemBuilder` para crear los productos con su respectiva cantidad dentro del pedido.

**Snipet Clave:**

```
# services.py
from_cart(cart).build()

# builders.py
OrderItemBuilder() \
        .set_order(order) \
        .set_product(product) \
        .set_quantity(quantity) \
        .build()
```
**Interacion Vista, Servicio, Builder**

<img width="942" height="498" alt="image" src="https://github.com/user-attachments/assets/d0f992dc-e236-4c0f-bdfb-ee3998051a66" />


- El Usuario envia la solicitud `POST /create_order` a la Vista.
- La Vista no tiene logica de negocio: solo delega al Servicio.
- El Servicio llama al Builder para construir el pedido desde el carrito.
- El Builder crea el `Order` y los `OrderItem` , garantizando que los datos sean validos.
- El Servicio devuelve el pedido a la Vista, y la vista responde con un `redirect/home`.

**Justificacion de decisiones de diseño**


1. Se aplico una Service Layer para concentrar la logica de negocio y mantener la Vista ligera y enfocada en HTTP. Esto facilita pruebas y mantenimiento.
2. Se uso un Builder para construir pedidos y sus items paso a paso, asegurando validez (cantidades > 0, productos existentes) y evitando errores durante la creacion.
3. Se implemento una Factory para desacoplar el procesamiento de pago y permitir cambiar el proveedor por variable de entorno (MOCK vs BANK) sin modificar el Service.
4. Se mantuvo una separacion clara de responsabilidades: **Vista** = interfaz, **Servicio** = reglas de negocio, **Builder** = construccion de objetos, **Factory** = infraestructura.
5. Se uso `OrderItem` con `quantity` para representar multiples unidades de un producto en una sola fila, evitando duplicados y simplificando reportes.

**Diagrama De Clases**

<img width="1404" height="1004" alt="image" src="https://github.com/user-attachments/assets/9d55c9ef-8056-4d07-969b-02f7fbb56062" />


