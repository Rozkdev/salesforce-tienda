# Tienda en Salesforce: proyecto de práctica de Admin

Proyecto de práctica en una org Developer Edition de Salesforce que simula la gestión de una tienda de ropa, calzado y accesorios. Cubre modelado de datos, interfaz, automatización con Flow y un proceso de aprobación.

**Autor:** Oscar Jael Quintana Morelo · www.linkedin.com/in/oscar-jael-quintana-morelo-51743b34b · [Trailblazer] (https://www.salesforce.com/trailblazer/n2nvw3d6x7f944duur)

---

## Qué resuelve

Una tienda necesita llevar su catálogo, registrar pedidos con varias líneas, descontar el stock al confirmar una venta, enterarse cuando un producto se está agotando y controlar los descuentos altos. Este proyecto resuelve esos cuatro puntos con herramientas declarativas (sin código).

## Modelo de datos

| Objeto | Descripción | Campos clave |
|---|---|---|
| **Producto** | Catálogo de la tienda | Precio, Stock, Min Stock, Categoría, Activo, Stock bajo (fórmula checkbox) |
| **Pedido** | Cabecera de la venta | Cliente (lookup a Account), Fecha, Estado, Descuento, Total (roll-up summary) |
| **Línea de pedido** | Detalle de cada producto vendido | Pedido (master-detail), Producto (lookup), Cantidad, Precio unitario, Subtotal (fórmula) |

**Validaciones:** precio mayor a 0, stock no negativo, cantidad mayor a 0 y descuento entre 0% y 50%.

## Automatizaciones

| Automatización | Qué hace |
|---|---|
| **Copy Product Price to Order Line** (Flow) | Al crear una línea sin precio, copia el precio del producto a **Precio unitario** |
| **Reduce Stock on Order Confirmed** (Flow) | Al pasar un pedido a **Confirmado**, recorre sus líneas y descuenta el stock de cada producto |
| **Low Stock Alert** (Flow) | Cuando un producto queda en o bajo su stock mínimo, crea una tarea de alta prioridad |
| **Aprobación de descuento alto** (Approval Process) | Los pedidos con descuento mayor al 20% pasan a *Pendiente aprobación*. Al aprobarse quedan *Confirmado* y se descuenta el stock |

## Capturas

### Fase 1: modelo de datos y validaciones
![Elemento línea de pedido](1-modelo-de-datos/01-linea-de-pedido-elemento.jpg)
![Líneas de pedido](1-modelo-de-datos/02-lineas-de-pedido.jpg)
![Cantidad del pedido](1-modelo-de-datos/03-cantidad-del-pedido.jpg)
![Error con cantidad cero](1-modelo-de-datos/04-error-cantidad-cero.jpg)
![Error de precio](1-modelo-de-datos/05-error-precio.jpg)
![Error de stock](1-modelo-de-datos/06-error-stock.jpg)
![Prueba de descuento](1-modelo-de-datos/07-prueba-descuento.jpg)
![Descuento aplicado](1-modelo-de-datos/08-descuento-aplicado.jpg)
![Prueba válida](1-modelo-de-datos/09-prueba-valida.jpg)

### Fase 2: interfaz
![Barra de navegación](2-interfaz/01-barra-de-navegacion.jpg)
![Productos](2-interfaz/02-productos.jpg)
![Pedidos y estados](2-interfaz/03-pedidos-estados.jpg)
![Detalle del pedido](2-interfaz/04-pedido-descripcion.jpg)
![Nuevo pedido](2-interfaz/05-nuevo-pedido.jpg)
![Detalles del pedido nuevo](2-interfaz/06-detalles-pedido-nuevo.jpg)

### Fase 3: automatización

**Flow de precio**
![Línea sin precio unitario](3-automatizacion/01-pedido-sin-precio-unitario.jpg)
![Flow de precio](3-automatizacion/02-flow-precio.jpg)


**Flow de stock**
![Flow de stock](3-automatizacion/flow-stock/01-flow-stock.jpg)
![Stock del producto](3-automatizacion/flow-stock/02-stock-producto.jpg)
![Producto sin stock](3-automatizacion/flow-stock/03-sin-stock.jpg)

**Alerta de stock bajo**
![Stock bajo](3-automatizacion/alerta-stock-bajo/01-stock-bajo.jpg)
![Alerta de stock bajo](3-automatizacion/alerta-stock-bajo/02-alerta-stock-bajo.jpg)

**Proceso de aprobación**
![Proceso, parte 1](3-automatizacion/aprobacion/01-proceso-parte-1.jpg)
![Proceso, parte 2](3-automatizacion/aprobacion/02-proceso-parte-2.jpg)
![Envío con comentario](3-automatizacion/aprobacion/03-envio-comentario.jpg)
![Pedido pendiente](3-automatizacion/aprobacion/04-pendiente.jpg)
![Pendiente de aprobación](3-automatizacion/aprobacion/05-pendiente-aprobacion.jpg)
![Comentario de aprobación](3-automatizacion/aprobacion/06-aprobacion-comentario.jpg)
![Comentario del administrador](3-automatizacion/aprobacion/07-comentario-admin.jpg)
![Pedido aprobado](3-automatizacion/aprobacion/08-aprobado.jpg)

**Control adicional: regla de validación**

Los pedidos con descuento mayor al 20% no se pueden confirmar a mano; solo pasan por el proceso de aprobación.

![Regla de validación](3-automatizacion/aprobacion/09-regla-validacion.jpg)

![Confirmar a mano bloqueado](3-automatizacion/aprobacion/10-confirmar-manual-bloqueado.jpg)

![Aprobación con la regla activa](3-automatizacion/aprobacion/11-aprobacion-con-regla-activa.jpg)


### Fase 4: seguridad

Dos roles (**Gerente** y **Vendedor**), un permission set `Vendedor Tienda` y acceso base privado para los pedidos. El vendedor ve el catálogo pero no lo edita, crea sus propios pedidos y no puede modificar el precio unitario. El gerente ve todos los pedidos por la jerarquía de roles.

![Jerarquía de roles](4-seguridad/01-jerarquia-de-roles.jpg)

![Sharing Settings](4-seguridad/02-sharing-settings.jpg)

![Permisos de objeto: líneas de pedido](4-seguridad/03-permission-set-objetos-lineas-de-pedidos.jpg)

![Permisos de objeto: productos](4-seguridad/03-permission-set-objetos-productos.jpg)

![Permisos de objeto: pedidos](4-seguridad/03-permission-set-objetos-pedidos.jpg)

![Precio unitario solo lectura](4-seguridad/04-permission-set-precio-unitario.jpg)

![Usuarios](4-seguridad/05-usuarios.jpg)

![Vendedor: pedidos vacío](4-seguridad/06-vendedor-pedidos-vacio.jpg)

![Vendedor: pedido creado](4-seguridad/07-vendedor-pedido-creado.jpg)

![Vendedor: producto solo lectura](4-seguridad/08-vendedor-producto-solo-lectura.jpg)

![Vendedor: precio unitario bloqueado](4-seguridad/09-vendedor-precio-unitario-bloqueado.jpg)

![Gerente ve todos los pedidos](4-seguridad/10-gerente-ve-todos-los-pedidos.jpg)


### Fase 5: reportes y dashboard

Tres reportes (productos con stock bajo, clientes top y ventas por producto) y un dashboard que los reúne. Las ventas por producto usan un tipo de reporte personalizado que relaciona productos con líneas de pedido.

![Stock bajo: filtros](5-reportes/01-stock-bajo-filtros.jpg)

![Stock bajo: outline](5-reportes/02-stock-bajo-outline.jpg)

![Clientes top: filtros](5-reportes/03-clientes-top-filtros.jpg)

![Clientes top: outline](5-reportes/04-clientes-top-outline.jpg)

![Tipo de reporte personalizado](5-reportes/05-tipo-de-reporte-personalizado.jpg)

![Ventas por producto](5-reportes/06-ventas-por-producto.jpg)

![Dashboard](5-reportes/07-dashboard.jpg)



## Aprendizajes

- Diferencia entre una relación **master-detail** y un **lookup**, y por qué el roll-up del Total exige la primera.
- Los Flows de tipo *record-triggered* y cómo depurarlos leyendo el log de Debug.
- Por qué guardar el **precio unitario** en la línea y no leerlo siempre del producto.
- Cómo se encadenan un proceso de aprobación y un Flow.

## Mejoras pendientes

- [ ] Reportes y dashboard (stock bajo, clientes top, ventas por producto)
- [ ] Seguridad: roles y permission sets
- [ ] Regla de validación que impida confirmar a mano un pedido con descuento alto sin pasar por la aprobación
- [ ] Segundo proyecto: gestión de una clínica
