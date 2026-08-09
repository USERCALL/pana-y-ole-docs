# Plan de Implementación MVP (Pana y Olé) - Detallado

Aprobada la estrategia de usar **Firebase Cloud (Dev)** y **Stripe (Mock)** para el MVP. A continuación, el detalle granular de qué endpoints (Backend) y qué vistas (Frontend) se construirán exactamente en cada Sprint.

## Proposed Changes (Micro-Fases)

### 🟢 Sprints de Backend (NestJS)

#### Sprint 1: Setup y Conexión DB

- **Objetivo:** Preparar el servidor y la conexión a la base de datos.
- **Endpoints:** Ninguno.
- **Entregables:** `firebase.service.ts`, configuración de variables `.env`, y esquema base de validaciones globales (Pipes).

#### Sprint 2: Modelos y Catálogo

- **Objetivo:** Permitir a la PWA leer qué productos están a la venta.
- **Endpoints a crear:**
  - `GET /catalog`: Devuelve todas las categorías y productos activos con su stock.
  - `GET /catalog/:id`: Devuelve el detalle de un producto y sus modificadores.
  - `POST /catalog` (Admin): Crea un nuevo producto (para testing inicial).
- **Entregables:** `CatalogController`, `CatalogService`, DTOs de Productos.

#### Sprint 3: Lógica Core de Inventario

- **Objetivo:** Algoritmo matemático para el inventario híbrido.
- **Endpoints a crear:**
  - `PATCH /catalog/:id/stock` (KDS/Admin): Actualización rápida manual de vitrina o congelador.
- **Entregables:** `InventoryService`. Función interna transaccional para calcular deducciones (Vitrina vs OnDemand) y emitir alertas `lowStockThreshold`.

#### Sprint 4: Creación de Pedidos y Estados

- **Objetivo:** Recibir compras de clientes.
- **Endpoints a crear:**
  - `POST /orders`: Valida el stock, lo reserva matemáticamente y crea el pedido en estado `PENDING`.
  - `GET /orders/my-orders`: Devuelve el historial del usuario.
  - `PATCH /orders/:id/status` (KDS): Avanza el estado operativo a `CONFIRMED`, `IN_PREPARATION`, etc.
  - `POST /orders/calculate-eta`: Consulta a Google Maps y suma las penalizaciones de tiempo.
- **Entregables:** `OrdersController`, `OrdersService`, validación de Lotes Mínimos.

#### Sprint 5: Integración Financiera (Mock Stripe)

- **Objetivo:** Simular cobros para destrabar el paso a cocina.
- **Endpoints a crear:**
  - `POST /orders/checkout-session`: Simula el inicio de pago.
  - `POST /webhooks/mock-payment`: Simula un webhook de Stripe que cambia `payment.status` a `PAID` y mueve el pedido a `CONFIRMED` o `SCHEDULED`.

### 🟢 Sprints de Frontend (Angular 18)

#### Sprint 6: Sistema de Diseño Core y Layout

- **Objetivo:** Implementar la identidad visual hispano-venezolana (colores cálidos, glassmorphism, UI premium).
- **Vistas a crear (Estructura base):**
  - **Layout Principal (App Shell):** Header con logo, acceso al perfil y Tab bar inferior para móviles.
  - Componentes reutilizables: Botones, Tarjetas de producto, Badges de estado, Modales.
- **Entregables:** `styles.css` (Design Tokens). Componentes UI (Dumb Components).

#### Sprint 7: Experiencia de Catálogo y Cliente

- **Objetivo:** Pantalla principal del cliente.
- **Vistas a crear (Rutas de Cliente):**
  - **`/menu` (Catálogo / Home):** Listado completo separado por categorías con badges visuales de "Agotado" o "Poco Stock".
  - **`/menu/:id` (Detalle del Producto):** Vista/Modal para ver la descripción, elegir modificadores obligatorios/opcionales y cantidad.
- **Entregables:** Consumo HTTP de `GET /catalog`. Lógica visual de bloqueo de compras si el stock es cero.

#### Sprint 8: Checkout, Tracking y Cocina

- **Objetivo:** Confirmar la compra, seguir el pedido y gestionar la cocina.
- **Vistas a crear (Rutas Transaccionales y Operativas):**
  - **`/checkout` (Pantalla de Pago):** Resumen de compra, selector de "Cuándo lo quieres" (bloqueo inteligente a fechas futuras si hay tartas) e integración de Stripe Elements.
  - **`/orders/:id` (Seguimiento en Vivo):** Pantalla de estado con barra de progreso visual (Confirmado ➜ En Preparación ➜ Listo ➜ Entregado).
  - **`/kitchen/board` (KDS de Cocina):** Vista tipo Kanban horizontal optimizada para tablets. Muestra pedidos `CONFIRMED` y permite moverlos a `IN_PREPARATION` y `READY`.
- **Entregables:** Manejo del estado global del carrito. Envío de payload a `POST /orders`. Conexión de KDS con `PATCH /orders/:id/status`.

## Verification Plan

### Automated Tests

- NestJS: Pruebas unitarias para verificar que la función de inventario de `InventoryService` no baja el stock a menos de cero.

### Manual Verification

- Levantar backend y frontend simultáneamente. Entrar a `/menu`, pedir una tarta programada para 3 días, verificar que la UI exige seleccionar fecha, y revisar en la consola de Firebase que el `onDemandQty` de la tarta se redujo correctamente.
