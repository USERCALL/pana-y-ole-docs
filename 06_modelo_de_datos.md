# Especificación Técnica del Modelo de Datos (Firestore) - Pana y Olé

Este documento define la estructura estricta de las colecciones en Cloud Firestore. Se utiliza sintaxis TypeScript para definir los esquemas (tipos y campos requeridos/opcionales) de forma técnica, seguido de ejemplos JSON reales para ilustrar cómo se almacenan los datos.

---

## 1. Colección: `products` (Menú e Inventario Híbrido)

Define los artículos vendibles, su categorización, gestión de inventario y opciones de personalización (modificadores).

### 1.1. Esquema Técnico (TypeScript)

```typescript
interface Product {
  id: string; // Autogenerado o slug manual (ej. 'emp-carne')
  name: string;
  description?: string;
  imageUrl: string; // URL de la imagen del producto
  allergens: string[]; // Lista de alérgenos (ej. ["Gluten", "Lácteos", "Frutos secos"])
  price: number; // Precio base en Euros (ej. 3.50)
  categoryId: string; // Referencia a la colección 'categories'
  displayOrder: number; // Para ordenar dentro de su categoría
  
  // Control de Inventario Híbrido
  inVitrineQty: number; // Stock principal (listo para servir). Int >= 0
  onDemandQty: number; // Stock secundario (congelado/crudo). Int >= 0
  minOnDemandQty: number; // Lote mínimo obligatorio si inVitrineQty = 0. Int >= 1
  lowStockThreshold: number; // Umbral para disparar alerta a Cocina/Admin
  
  // Reglas Logísticas
  requiresAdvanceNotice: boolean; // true para tartas, cumpleaños, etc.
  minAdvanceHours?: number; // Requerido si requiresAdvanceNotice es true (ej. 24)
  
  // Modificadores (Opciones de personalización)
  modifiers: ProductModifier[];
  
  isActive: boolean; // Borrado lógico
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

interface ProductModifier {
  id: string;
  title: string; // Ej. "Elige tu bebida" o "Extras"
  required: boolean; // Si es true, minSelections > 0
  minSelections: number; // Mínimo de opciones a elegir (usualmente 0 o 1)
  maxSelections: number; // Límite máximo de opciones combinadas
  options: ModifierOption[];
}

interface ModifierOption {
  id: string;
  name: string; // Ej. "Con extra de queso"
  priceDelta: number; // Incremento sobre el precio base (ej. +0.50). Puede ser 0.
  isAvailable: boolean; // Control de disponibilidad temporal de esta opción
}
```

### 1.2. Ejemplo JSON (`products`)

```json
{
  "id": "bol-croissant-01",
  "name": "Croissant de Mantequilla",
  "description": "Croissant horneado del día",
  "price": 1.80,
  "categoryId": "cat-bolleria",
  "displayOrder": 1,
  "inVitrineQty": 5,
  "onDemandQty": 12,
  "minOnDemandQty": 4,
  "lowStockThreshold": 10,
  "requiresAdvanceNotice": false,
  "modifiers": [
    {
      "id": "mod-relleno-1",
      "title": "Relleno",
      "required": false,
      "minSelections": 0,
      "maxSelections": 1,
      "options": [
        { "id": "opt-choco", "name": "Chocolate", "priceDelta": 0.50, "isAvailable": true },
        { "id": "opt-mixto", "name": "Jamón y Queso", "priceDelta": 0.80, "isAvailable": true }
      ]
    }
  ],
  "isActive": true,
  "createdAt": "2026-08-01T10:00:00Z",
  "updatedAt": "2026-08-01T10:00:00Z"
}
```

---

## 2. Colección: `orders` (Comandas y Flujo Financiero)

Esta es la colección transaccional principal. Se divide en estado operativo (para cocina/logística) y estado de pago (financiero).

### 2.1. Esquema Técnico (TypeScript)

```typescript
interface Order {
  id: string; // Generado por Firestore o prefijado (ej. ORD-8X9P)
  userId: string; // Referencia a la colección 'users'. 'guest' si no está logueado.
  
  // Clasificación del Pedido
  orderType: 'LOCAL' | 'PICKUP' | 'DELIVERY';
  scheduledAt?: Timestamp; // Fecha futura si el pedido fue programado. Null si es ASAP.
  
  // Estado Operativo (Ciclo de Vida)
  status: 'PENDING' | 'CONFIRMED' | 'SCHEDULED' | 'IN_PREPARATION' | 'READY' | 'ON_THE_WAY' | 'DELIVERED' | 'CANCELLED';
  
  // Tiempos y Logística
  etaMinutes: number; // Tiempo estimado total (Base + Penalización + Viaje)
  hasOnDemandItems: boolean; // true si algún ítem consumió stock 'onDemandQty'
  deliveryAddress?: Address; // Requerido solo si orderType === 'DELIVERY'
  driverId?: string; // ID del repartidor asignado, si aplica
  
  // Subdocumento de Pago (Estado Financiero)
  payment: PaymentDetails;
  
  // Líneas de Pedido
  items: OrderItem[];
  
  // Totales Financieros
  subtotal: number;
  deliveryFee: number;
  tipAmount: number;
  totalAmount: number; // subtotal + deliveryFee + tipAmount
  
  customerNotes?: string;
  supportNotes?: string; // Notas internas de la administración
  
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

interface PaymentDetails {
  provider: 'STRIPE' | 'CASH' | 'BIZUM';
  status: 'PENDING' | 'PAID' | 'REFUNDED';
  paymentIntentId?: string; // Requerido para Stripe
  paidAt?: Timestamp; // Momento en que el status pasó a PAID
}

interface OrderItem {
  productId: string;
  name: string; // Snapshot del nombre para inmutabilidad
  unitPrice: number; // Precio base al momento de la compra
  quantity: number;
  totalPrice: number; // (unitPrice + suma de modificadores) * quantity
  consumedFrom: 'VITRINE' | 'ON_DEMAND'; // Origen del inventario para esta línea
  selectedModifiers: SelectedModifier[];
}

interface SelectedModifier {
  modifierId: string;
  optionId: string;
  optionName: string;
  priceDelta: number;
}
```

### 2.2. Ejemplo JSON (`orders`)

*Ejemplo: Pedido Delivery pagado en efectivo al repartidor (Estado operativo CONFIRMED, pero Pago PENDING).*

```json
{
  "id": "ORD-12345",
  "userId": "usr_987",
  "orderType": "DELIVERY",
  "status": "CONFIRMED",
  "etaMinutes": 35,
  "hasOnDemandItems": true,
  "payment": {
    "provider": "CASH",
    "status": "PENDING"
  },
  "items": [
    {
      "productId": "emp-carne-01",
      "name": "Empanada de Carne Mechada",
      "unitPrice": 3.50,
      "quantity": 3,
      "totalPrice": 10.50,
      "consumedFrom": "ON_DEMAND",
      "selectedModifiers": []
    }
  ],
  "deliveryAddress": {
    "address": "Calle San Miguel 1, El Viso del Alcor",
    "lat": 37.387,
    "lng": -5.718
  },
  "subtotal": 10.50,
  "deliveryFee": 2.50,
  "tipAmount": 0,
  "totalAmount": 13.00,
  "customerNotes": "Timbre roto, llamar al móvil al llegar.",
  "createdAt": "2026-08-08T14:15:00Z",
  "updatedAt": "2026-08-08T14:15:10Z"
}
```

---

## 3. Colección: `users` (Perfiles y RBAC)

Almacena la identidad de los usuarios, sus direcciones guardadas y sus roles en el sistema (Control de Acceso).

### 3.1. Esquema Técnico (TypeScript)

```typescript
interface User {
  uid: string; // Coincide con Firebase Auth UID
  displayName: string;
  email?: string;
  phone?: string;
  
  roles: UserRole[]; // RBAC
  
  savedAddresses: Address[];
  
  stripeCustomerId?: string; // Para guardar métodos de pago futuros
  
  isActive: boolean;
  createdAt: Timestamp;
  lastLoginAt: Timestamp;
}

type UserRole = 'CUSTOMER' | 'ADMIN' | 'SUPPORT' | 'KITCHEN' | 'DRIVER';

interface Address {
  id: string; // Generado localmente
  label: string; // Ej. "Casa", "Trabajo"
  address: string; // Dirección completa en formato texto
  lat: number;
  lng: number;
  doorOrFloor?: string; // Piso, puerta, bloque
}
```

### 3.2. Ejemplo JSON (`users`)

```json
{
  "uid": "usr_987",
  "displayName": "Juan Pérez",
  "phone": "+34600123456",
  "email": "juan@example.com",
  "roles": ["CUSTOMER"],
  "savedAddresses": [
    {
      "id": "addr_1",
      "label": "Casa",
      "address": "Calle San Miguel 10, El Viso del Alcor",
      "lat": 37.387,
      "lng": -5.718,
      "doorOrFloor": "Bajo A"
    }
  ],
  "isActive": true,
  "createdAt": "2026-05-12T09:00:00Z",
  "lastLoginAt": "2026-08-08T14:10:00Z"
}
```

---

## 4. Notas sobre Concurrencia (Backend)

Al interactuar con la colección `products` para descontar inventario o modificar un estado de `orders`:

1. **Uso de Transacciones:** Todas las reservas de inventario (restar `inVitrineQty` o `onDemandQty`) **deben** realizarse mediante `firestore.runTransaction()`.
2. **Inmutabilidad de Precios:** Los `items` dentro del documento `orders` actúan como un *snapshot* inmutable. Cuando el pedido se crea, se copian el nombre y precio del producto desde la colección `products`. Si el administrador cambia el precio de un producto mañana, los pedidos antiguos no se verán afectados.
