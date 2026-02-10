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