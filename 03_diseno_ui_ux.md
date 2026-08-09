# Diseño e Interfaz UI/UX - Pana y Olé

## 1. Identidad de Marca

### 1.1 Concepto

Fusión de la calidez venezolana y la tradición española. La interfaz debe transmitir calidad, cercanía y apetitosidad, destacando productos estrella como empanadas, tostadas y café.

### 1.2 Logotipo

Representación posicional: El logo incluye una taza de café en tonos dorados con el mapa de Venezuela en el centro, sobre fondo blanco.

## 2. Design Tokens y Paleta de Colores

| Token | Valor Hexadecimal | Uso Principal en UI (Angular) |
| --- | --- | --- |
| **primary-gold** | `#C59B27` 🟡 <svg width="14" height="14" style="vertical-align: middle"><rect width="14" height="14" rx="2" fill="#C59B27" stroke="#ccc" stroke-width="1"/></svg> | Botones principales (Checkout, Pagar), iconos activos. |
| **primary-dark** | `#4A2C11` 🟤 <svg width="14" height="14" style="vertical-align: middle"><rect width="14" height="14" rx="2" fill="#4A2C11" stroke="#ccc" stroke-width="1"/></svg> | Texto principal, títulos, bordes de alto contraste. |
| **secondary-gold** | `#E6C875` 🟡 <svg width="14" height="14" style="vertical-align: middle"><rect width="14" height="14" rx="2" fill="#E6C875" stroke="#ccc" stroke-width="1"/></svg> | Hover states, fondos de tarjetas seleccionadas. |
| **background** | `#FDFBF7` ⚪ <svg width="14" height="14" style="vertical-align: middle"><rect width="14" height="14" rx="2" fill="#FDFBF7" stroke="#ccc" stroke-width="1"/></svg> | Fondo principal de la PWA (blanco cálido/crema). |
| **surface** | `#FFFFFF` ⚪ <svg width="14" height="14" style="vertical-align: middle"><rect width="14" height="14" rx="2" fill="#FFFFFF" stroke="#ccc" stroke-width="1"/></svg> | Tarjetas de menú, modales, carrito. |
| **success** | `#2E7D32` 🟢 <svg width="14" height="14" style="vertical-align: middle"><rect width="14" height="14" rx="2" fill="#2E7D32" stroke="#ccc" stroke-width="1"/></svg> | Confirmación de pago, estado "Completado". |
| **danger** | `#D32F2F` 🔴 <svg width="14" height="14" style="vertical-align: middle"><rect width="14" height="14" rx="2" fill="#D32F2F" stroke="#ccc" stroke-width="1"/></svg> | Cancelaciones, alertas, mensajes de error. |

## 3. Catálogo y Arquitectura de Pantallas (Vistas UI/UX)

### 3.1 Vistas de Cliente (PWA)

- **C0 - Login:** Google, Teléfono (OTP) o Invitado.
- **C1 - Menú Principal:** Catálogo general.
- **C2 - Detalle y Modificadores:** Configuración de un producto antes de agregar al carrito.
- **C3 - Carrito de Compras:** Resumen de compra y desglose.
- **C4 - Checkout Exprés:** Selección de método de pago y datos de envío.
- **C5 - Seguimiento en Vivo:** Pantalla de rastreo del pedido según estados operativos.
- **C6 - Historial / Repetir Pedido:** Pedidos pasados y botón de re-orden.
- **C7 - Mi Perfil y Direcciones:** Gestión de cuentas de usuario.

### 3.2 Vistas de Cocina (KDS - Kitchen Display System)

- **K1 - Acceso Seguro:** Login para personal de cocina.
- **K2 - Tablero KDS (Kanban):** Columna de tickets PAID, IN_PREPARATION y READY.
- **K3 - Gestión de Inventario Híbrido:** Panel de ajuste rápido para modificar `inVitrineQty` y `onDemandQty`.

### 3.3 Vistas de Repartidor

- **D1 - Lista de Repartos:** Pedidos asignados en estado READY u ON_THE_WAY.
- **D2 - Navegación y Confirmación:** Conexión con Google Maps y confirmación de entrega (DELIVERED) y cobro en efectivo.

### 3.4 Vistas de Soporte

- **S1 - Centro de Mando:** Supervisión global del sistema de pedidos.
- **S2 - Ficha de Resolución:** Detalles para atender quejas o modificar datos del cliente.
- **S3 - Reembolsos:** Gestión de devoluciones (Stripe o manuales).

### 3.5 Vistas de Administración

- **A1 - Dashboard:** Métricas generales, ventas y rendimiento operativo.
- **A2 - Gestión del Menú:** CRUD del catálogo, configuración de lotes mínimos y precios.
- **A3 - Gestión de Equipo:** Alta y baja de usuarios con rol KITCHEN, DRIVER, SUPPORT.
- **A4 - Configuración de Reglas:** Ajuste de envíos, costos por KM, tiempos base, etc.
