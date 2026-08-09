# Reglas de Negocio - Pana y Olé

## 1. Política Integral de Control de Inventario (Vitrina vs. Congelador)

Para optimizar los tiempos de respuesta y garantizar la rentabilidad operativa, Pana y Olé utiliza un sistema de inventario **Híbrido y Finito** de dos niveles. No se asume que los ingredientes son infinitos.

El inventario de un producto (ej. Empanada de Carne) se divide en dos contadores reales:

- **inVitrineQty (Stock Principal):** Unidades ya cocinadas, calientes y en vitrina, listas para entrega inmediata (0 minutos de preparación extra).
- **onDemandQty (Stock Secundario / Congelador):** Unidades físicas existentes crudas o congeladas que pueden cocinarse en el momento. Este número es limitado.

### 1.1 Reglas de Consumo y Agotamiento

Cuando un cliente agrega un producto al carrito, el sistema consume el inventario siguiendo este orden estricto:

- **Fase 1: Consumo de Vitrina (Prioridad Absoluta).** El sistema siempre venderá primero lo que está en `inVitrineQty`. Si el cliente pide 3 empanadas y hay 3 en vitrina, se venden sin penalización de tiempo.
- **Fase 2: Vaciado y Transición a Bajo Demanda.** Si el cliente pide 5 empanadas pero solo hay 2 en vitrina (`inVitrineQty` = 2), el sistema vende obligatoriamente las 2 de la vitrina dejándola a cero, y busca las 3 restantes en el inventario de crudos/congelados (`onDemandQty`).
- **Fase 3: Regla del Lote Mínimo (minOnDemandQty).** Para la parte del pedido que se toma del `onDemandQty` (en el ejemplo anterior, las 3 empanadas que hay que freír desde cero), el cliente debe cumplir con un lote mínimo de elaboración. Si el `minOnDemandQty` es 3, el pedido procede. Si el cliente solo quería 1 empanada extra pero el mínimo para encender la freidora es 3, el sistema le informará que debe pedir al menos 3 de ese sabor para justificar la preparación, o conformarse con las 2 de la vitrina.
- **Fase 4: Agotamiento Total (OUT_OF_STOCK).** Si el cliente intenta pedir más unidades que la suma de `inVitrineQty` + `onDemandQty` (ej. quiere 20, y la suma de vitrina y congelador es 15), el sistema bloquea la venta del excedente. Cuando ambos contadores llegan a 0, el producto desaparece automáticamente de la PWA hasta que la Cocina o Admin lo reabastezca.
- **Fase 5: Aislamiento de Pedidos Programados (Bajo Encargo).** Si un producto exige anticipación obligatoria (`requiresAdvanceNotice: true`, como una tarta para dentro de 3 días), se asume que la cocina comprará los ingredientes frescos para esa fecha. Por lo tanto, **los pedidos programados no descuentan el stock físico actual (`onDemandQty`) del día a día**. Esto evita el falso negativo de que el sistema diga "Agotado" hoy por culpa de un pedido que es para la semana que viene. (En futuras fases se puede añadir un límite de "Capacidad de Producción Diaria" para estos encargos).

### 1.2 Impacto en el Tiempo Estimado de Entrega (ETA)

El uso del inventario `onDemandQty` afecta dinámicamente la promesa de entrega al cliente:

- Si el pedido se cubre 100% con `inVitrineQty`: Tiempo Mínimo Base (Ej. 15 min) + Viaje.
- Si cualquier producto del carrito requiere usar `onDemandQty`: Tiempo Mínimo Base (15 min) + Penalización de Cocina (Ej. +10 min) + Viaje.

### 1.3 Alertas de Stock Bajo (Reabastecimiento)

Para evitar la interrupción de las ventas, el sistema monitoriza activamente la disminución del inventario:

- **Notificación Automática:** Cuando la suma del stock disponible (`inVitrineQty` + `onDemandQty`) de un producto cae por debajo de un umbral mínimo configurable (`lowStockThreshold`), el backend dispara una alerta automática.
- **Destinatarios:** La alerta se envía en tiempo real (vía Push y/o aviso visual en los paneles) a:
  - **Administrador (Admin):** Para que gestione la compra de insumos a proveedores si es necesario.
  - **Cocina (Kitchen / KDS):** Para que procedan a preparar una nueva tanda (ej. hornear más croissants o freír más empanadas) y reponer la vitrina antes de que se agote.

## 2. Ciclo de Vida del Pedido (Estados Operativos)

Para gestionar correctamente los pagos diferidos (como el pago en Efectivo a la entrega), el sistema separa el **Estado Operativo** (la comanda) del **Estado de Pago**.

### Estados Operativos (`status`):
Cada pedido transitará por un flujo estricto. Cada cambio de estado disparará una notificación Push a la PWA del cliente:

1. **PENDING (Pendiente):** El pedido fue creado. Aún no ha entrado en la cola de cocina porque requiere una validación inicial (ej. un pago por Bizum esperando que el Admin confirme la recepción).
2. **CONFIRMED (Confirmado):** El pedido es válido y entra a la cola de la cocina. Si el cliente paga con Tarjeta (Stripe) o elige "Pago en Efectivo a la entrega", el sistema pasa automáticamente a este estado.
3. **SCHEDULED (Programado):** Si el pedido es para una fecha/hora futura, tras confirmarse su pago (Stripe/Bizum) pasa a este estado de "espera" en lugar de entrar a la cola de cocina. Pasará automáticamente a `IN_PREPARATION` cuando llegue el momento oportuno.
4. **IN_PREPARATION (En Preparación):** El personal de cocina acepta el ticket y comienza a elaborarlo (aquí cuenta el tiempo de ETA).
4. **READY (Listo):** La cocina finaliza la preparación. El pedido espera en mostrador a que llegue el cliente (Pickup) o se le asigne a un repartidor (Delivery).
5. **ON_THE_WAY (En Camino):** El repartidor toma el pedido y sale hacia el domicilio.
6. **DELIVERED (Entregado):** El pedido ha llegado a las manos del cliente. Flujo operativo cerrado.
7. **CANCELLED (Cancelado):** Estado de excepción gestionado solo por Soporte/Admin.

### Estados de Pago (`payment.status`):
El ciclo financiero es independiente para permitir flexibilidad:

- **PENDING (Pendiente):** El dinero no ha sido recibido. Es el estado por defecto para pagos en *Efectivo* (hasta que el repartidor o cajero confirme el cobro) o *Bizum* (hasta que el Admin valide la transferencia).
- **PAID (Pagado):** El dinero ha sido asegurado. Las transacciones con Stripe (Tarjeta/Apple Pay) nacen directamente con este estado.
- **REFUNDED (Reembolsado):** Dinero devuelto total o parcialmente tras una cancelación o queja. Solo accionable por Admin.

## 3. Control de Concurrencia e Idempotencia

- **IDs Deterministas (Idempotencia):** Para evitar que un cliente cree dos veces el mismo pedido por fallos de red o clics repetidos, el `orderId` se genera anticipadamente en el frontend o se reutiliza el `paymentIntentId` de Stripe como ID principal en Firestore.
- **Control Optimista:** Las operaciones concurrentes (como actualizaciones de estado o inventario) emplean marcas de tiempo y transacciones atómicas (`runTransaction()`) en Firestore para evitar sobrescribir estados de forma inconsistente.
- **Validación Estricta:** Las solicitudes son validadas en el Backend mediante DTOs estrictos en NestJS antes de aceptar cualquier pago o modificar inventarios.

## 4. Resoluciones Operativas y Logística

- **Autenticación Multi-canal:** Se soporta acceso como Invitado (Guest), Google Auth y Teléfono (OTP vía SMS).
- **Planificación de Pedidos:** En el MVP (Fase 1), el sistema soporta tanto pedidos "Al Momento" (ASAP) como **Pedidos Programados**. Ciertos productos (como tartas) exigen anticipación obligatoria, bloqueando la opción ASAP. **Importante:** Todos los pedidos programados deben ser pagados obligatoriamente por adelantado (Stripe o Bizum validado). No se permite la opción de "Pago en Efectivo a la entrega" para pedidos programados.
- **Flujo de Pagos y Reembolsos:**
  - *Pasarela Automática (Stripe):* Tarjetas y Apple/Google Pay avanzan el estado operativo a `CONFIRMED` y el de pago a `PAID` automáticamente mediante Webhooks.
  - *Efectivo a la Entrega:* El estado operativo avanza directamente a `CONFIRMED` (el pedido se prepara), pero el estado de pago se mantiene en `PENDING` hasta que el repartidor o el personal de caja lo cobren en mano y marquen como `PAID` en su panel.
  - *Bizum Manual:* El estado operativo y de pago nacen en `PENDING`. Requiere validación y aprobación expresa del Admin para cambiar el pago a `PAID` y liberar el pedido a `CONFIRMED` para que pase a cocina.
  - *Reembolsos:* La gestión de devoluciones está centralizada exclusivamente en el rol de Soporte/Admin.
- **Asignación Logística (Flota Propia):** El sistema no utiliza auto-asignación automatizada. La asignación de pedidos a los repartidores (`DRIVER`) se realiza de forma manual desde el panel de Admin o Cocina.
- **Zonas y Costos de Reparto:** Validación por radio exacto con Google Maps. Existe un módulo de Configuración Dinámica en el Panel Admin para conmutar entre una tarifa de envío fija o variable (por KM), y para establecer un umbral de "envío gratis".
- **Protección de Tiempos (Cocina):** Se aplica un tiempo base incondicional para la preparación, sumando una penalización automática al ETA si el pedido consume stock del congelador.
- **Optimización Comercial:** Cloud Scheduler asegura una instancia encendida (`min-instances = 1`) durante horas operativas de la cafetería.

## 5. Notificaciones y Módulo de Propinas

- **Módulo de Propinas Dinámico (Checkout):**
  - Se puede habilitar/deshabilitar globalmente desde el panel de administración.
  - El administrador personaliza los valores predeterminados sugeridos (ej. fijos como 1 €, 2 €, 5 € o porcentajes). El cliente siempre puede omitirlo o ingresar un monto personalizado.
- **Notificaciones Push y Seguimiento:** El sistema integra Notificaciones Push (vía Firebase) a la PWA para informar cambios de estado, complementado con una vista de seguimiento (Tracking) en tiempo real para el cliente.
