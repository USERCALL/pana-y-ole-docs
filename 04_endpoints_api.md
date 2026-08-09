# Endpoints de la API Backend (NestJS) - Pana y Olé

La API sigue una arquitectura REST y las rutas están protegidas mediante Guards de NestJS evaluando el rol del token de Firebase Auth del usuario.

## 1. Endpoints de Cliente (`CUSTOMER` / Invitado)

Usados por el usuario final desde la PWA.

- `GET /catalog`
  - Obtiene las líneas de producto (Desayunos, Cafetería, Escolares) y el stock actual.
- `POST /eta/calculate`
  - Consulta a Google Maps para calcular distancia, verificar si la dirección está dentro de la zona operativa y obtener el tiempo estimado (aplicando penalizaciones si requiere `onDemandQty`).
- `POST /orders/checkout`
  - Crea el pedido, calcula lotes mínimos e inicia el pago o genera el intento (Stripe PaymentIntent).
- `GET /orders/my-orders/:id`
  - Endpoint para consulta del pedido. Para el tiempo real, normalmente se utiliza conexión SSE (Server-Sent Events) o Websockets, o suscripción directa a Firestore desde el frontend.

## 2. Endpoints de Cocina (`KITCHEN`)

Usados desde la Tablet del Kitchen Display System (KDS).

- `GET /orders/active`
  - Obtiene el listado de tickets pagados ordenados por prioridad de tiempo. (Alternativa: Suscripción en tiempo real a Firestore).
- `PATCH /orders/:id/status`
  - Transiciona los pedidos de `CONFIRMED` -> `IN_PREPARATION` -> `READY`. (Los pedidos `SCHEDULED` pasan a `CONFIRMED` automáticamente por un Cronjob/Scheduler interno).
- `PATCH /catalog/:id/stock`
  - Actualización rápida de inventario (Ej. pasar productos a ON_DEMAND o agotar `inVitrineQty` desde la KDS).

## 3. Endpoints de Repartidor (`DRIVER`)

Usados por el equipo logístico de flota propia desde su App.

- `GET /orders/assigned`
  - Lista de pedidos que le han sido asignados para su ruta de reparto.
- `PATCH /orders/:id/status`
  - Transiciona los pedidos de `READY` -> `ON_THE_WAY` -> `DELIVERED`.

## 4. Endpoints de Administrador y Soporte (`ADMIN` / `SUPPORT`)

Panel de Control Maestro.

- `GET /orders/all`
  - Vista global de todos los pedidos, ventas e incidencias.
- `PATCH /orders/:id/payment`
  - Valida manualmente los pagos recibidos por canales alternativos (Bizum manual, efectivo), cambiando el estado a `PAID`.
- `PATCH /orders/:id/assign-driver`
  - Asigna manualmente a qué repartidor de la flota (`DRIVER`) le corresponde un pedido que está `READY`.
- `PATCH /orders/:id/support-details`
  - Permite a Soporte añadir notas operativas a un pedido en curso.
- `PUT /settings`
  - Actualiza configuraciones dinámicas (Costo por KM, envío gratis, tiempo base de preparación mínima, propinas).
- `POST / PUT / DELETE /catalog`
  - Gestión completa de líneas de producto, precios y reglas de lotes mínimos.

## 5. Endpoints Principales Generales

- `POST /orders`: Crea un pedido genérico.
- `POST /orders/calculate-eta`: Calcula `etaMinutes` usando API de Google Maps y las penalizaciones de inventario bajo demanda.
- `GET /orders`: Consulta de pedidos general.
- `GET /orders/kitchen-stream`: Conexión SSE (Server-Sent Events) para actualizar la KDS en tiempo real.
