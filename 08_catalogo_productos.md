# Catálogo de Productos - Pana y Olé

## 1. Líneas de Producto (Categorías)

| # | Categoría | Descripción | Ejemplos |
| ---: | --- | --- | --- |
| 1 | **Bollería Dulce y Salada** | Piezas de panadería artesanal, croissants, napolitanas, empanadas horneadas | Croissant, Napolitana de chocolate, Empanada horneada |
| 2 | **Confitería** | Dulces, postres y repostería artesanal | Tartas, brownies, galletas, alfajores |
| 3 | **Desayunos** | Combos completos con bebida incluida | Desayuno Olé, Desayuno Pana, Desayuno Nutri Escolar, Desayuno Fit |
| 4 | **Bebidas** | Carta de bebidas frías y calientes | Cafés, Smoothies, Zumos, Infusiones, Refrescos |
| 5 | **Servicios de Cumpleaños** | Packs especiales para celebraciones | Desayuno Sorpresa, Promo Happy Birthday |

---

## 2. Detalle por Categoría

### 🥐 Bollería Dulce y Salada

Piezas individuales de panadería. Aplica inventario híbrido
(Vitrina / Congelador) para productos que se preparan al momento.

| Tipo | Aplica Vitrina/Congelador | Modificadores posibles | Precio Est. |
| --- | --- | --- | ---: |
| Dulce (Croissants, etc.) | ✅ Sí | Relleno extra, sin azúcar | 1.50 € - 2.50 € |
| Salada (Empanadas, etc.) | ✅ Sí | Extra queso, sin gluten (si aplica) | 2.50 € - 3.50 € |

---

### 🍬 Confitería

Productos de repostería y dulces artesanales.

| Tipo | Aplica Vitrina/Congelador | Modificadores posibles | Precio Est. |
| --- | --- | --- | ---: |
| Postres individuales (Brownies) | ✅ Sí | Tamaño, toppings | 2.50 € - 4.00 € |
| Tartas completas | ❌ **Solo Pedido Programado** | Personalización, dedicatoria | 18.00 € - 35.00 € |

> [!WARNING]
> Las **Tartas Completas** requieren mayor anticipación (ej. 24h a 48h) debido a su proceso de elaboración. En el sistema, estos productos bloquearán la opción de envío "Al Momento" (ASAP) y obligarán al usuario a elegir una fecha y hora de entrega/recogida futura válida.

---

### 🍳 Desayunos (Combos)

Packs predefinidos que combinan varios productos. Cada combo
tiene un precio fijo y puede incluir modificadores para
personalizar los componentes.

| Combo | Descripción sugerida | Precio Est. |
| --- | --- | ---: |
| **Desayuno Olé** | Tostada española + café + zumo | 4.50 € - 5.50 € |
| **Desayuno Pana** | Arepa o empanada venezolana + café + jugo natural | 5.50 € - 7.00 € |
| **Desayuno Nutri Escolar** | Pack infantil equilibrado (bocadillo + fruta + bebida) | 3.50 € - 4.50 € |
| **Desayuno Fit** | Opción saludable (bowl/tostada integral + smoothie) | 6.00 € - 8.00 € |

> [!NOTE]
> Los combos se modelan como un producto único con `modifiers`
> para permitir elegir variantes (tipo de pan, tipo de café,
> sabor de zumo, etc.).

---

### ☕ Bebidas

| Subcategoría | Ejemplos | Aplica Vitrina | Precio Est. |
| --- | --- | --- | ---: |
| **Cafés** | Espresso, Cortado, Café con leche, Cappuccino, Latte | ❌ Preparación al momento | 1.20 € - 2.50 € |
| **Smoothies** | Frutas tropicales, Verde detox, Frutos rojos | ❌ Preparación al momento | 3.50 € - 5.00 € |
| **Zumos** | Naranja natural, Mixto, Piña | ❌ Preparación al momento | 2.00 € - 3.50 € |
| **Infusiones** | Manzanilla, Tila, Té verde, Poleo | ❌ Preparación al momento | 1.50 € - 2.00 € |
| **Refrescos** | Coca-Cola, Fanta, Agua, Nestea | ✅ Stock en nevera | 1.50 € - 2.50 € |

> [!TIP]
> Las bebidas de preparación al momento (cafés, smoothies, zumos)
> no utilizan el inventario híbrido. Su stock se controla solo con
> `onDemandQty` (ingredientes disponibles) sin `inVitrineQty`.
> Los refrescos sí tienen stock en nevera (`inVitrineQty`).

---

### 🎂 Servicios de Cumpleaños

Packs especiales para celebraciones. Estos productos pueden
requerir un flujo diferente (reserva anticipada, personalización
avanzada).

| Pack | Descripción sugerida | Precio Est. |
| --- | --- | ---: |
| **Desayuno Sorpresa** | Pack de desayuno para regalar, con presentación especial y dedicatoria | 25.00 € - 40.00 € |
| **Promo Happy Birthday** | Pack festivo con dulces, velas, decoración y bebidas para grupo | 30.00 € - 50.00 € |

> [!WARNING]
> Todos los productos de la categoría **Servicios de Cumpleaños** requieren preparación especial y ensamblaje. Al igual que las tartas, obligan a un **pedido programado**. En el sistema, llevarán el flag `requiresAdvanceNotice: true` con un tiempo mínimo (ej. 24h), asegurando que el cliente seleccione una fecha y hora futura (bloqueando el ASAP).

---

## 3. Estructura de Categorías en Firestore

```json
// Colección: categories
{
  "id": "cat-bolleria",
  "name": "Bollería Dulce y Salada",
  "icon": "🥐",
  "displayOrder": 1,
  "isActive": true
}
```

```json
{
  "id": "cat-confiteria",
  "name": "Confitería",
  "icon": "🍬",
  "displayOrder": 2,
  "isActive": true
}
```

```json
{
  "id": "cat-desayunos",
  "name": "Desayunos",
  "icon": "🍳",
  "displayOrder": 3,
  "isActive": true
}
```

```json
{
  "id": "cat-bebidas",
  "name": "Bebidas",
  "icon": "☕",
  "displayOrder": 4,
  "isActive": true
}
```

```json
{
  "id": "cat-cumpleanos",
  "name": "Servicios de Cumpleaños",
  "icon": "🎂",
  "displayOrder": 5,
  "isActive": true
}
```

---

## 4. Ejemplos de Productos en Firestore

### Ejemplo: Producto de Bollería (con inventario híbrido)

```json
{
  "id": "bol-croissant-01",
  "name": "Croissant de Mantequilla",
  "price": 1.80,
  "categoryId": "cat-bolleria",
  "displayOrder": 1,
  "inVitrineQty": 8,
  "onDemandQty": 12,
  "minOnDemandQty": 4,
  "modifiers": [
    {
      "title": "Relleno",
      "required": false,
      "maxSelections": 1,
      "options": [
        { "name": "Chocolate", "priceDelta": 0.50 },
        { "name": "Jamón y Queso", "priceDelta": 0.80 }
      ]
    }
  ]
}
```

### Ejemplo: Combo Desayuno (con modificadores de personalización)

```json
{
  "id": "des-pana-01",
  "name": "Desayuno Pana",
  "price": 5.50,
  "categoryId": "cat-desayunos",
  "displayOrder": 2,
  "inVitrineQty": 0,
  "onDemandQty": 20,
  "minOnDemandQty": 1,
  "modifiers": [
    {
      "title": "Elige tu base",
      "required": true,
      "maxSelections": 1,
      "options": [
        { "name": "Arepa de Queso", "priceDelta": 0.00 },
        { "name": "Empanada de Carne", "priceDelta": 0.00 },
        { "name": "Cachapa", "priceDelta": 0.50 }
      ]
    },
    {
      "title": "Elige tu bebida",
      "required": true,
      "maxSelections": 1,
      "options": [
        { "name": "Café con leche", "priceDelta": 0.00 },
        { "name": "Zumo de naranja", "priceDelta": 0.00 },
        { "name": "Smoothie tropical", "priceDelta": 1.00 }
      ]
    }
  ]
}
```

### Ejemplo: Bebida (sin inventario de vitrina)

```json
{
  "id": "beb-cappuccino-01",
  "name": "Cappuccino",
  "price": 2.20,
  "categoryId": "cat-bebidas",
  "displayOrder": 1,
  "inVitrineQty": 0,
  "onDemandQty": 50,
  "minOnDemandQty": 1,
  "modifiers": [
    {
      "title": "Leche",
      "required": false,
      "maxSelections": 1,
      "options": [
        { "name": "Leche de Avena", "priceDelta": 0.30 },
        { "name": "Leche sin Lactosa", "priceDelta": 0.20 }
      ]
    },
    {
      "title": "Tamaño",
      "required": true,
      "maxSelections": 1,
      "options": [
        { "name": "Normal", "priceDelta": 0.00 },
        { "name": "Grande", "priceDelta": 0.50 }
      ]
    }
  ]
}
```

### Ejemplo: Servicio de Cumpleaños

```json
{
  "id": "cum-sorpresa-01",
  "name": "Desayuno Sorpresa",
  "price": 25.00,
  "categoryId": "cat-cumpleanos",
  "displayOrder": 1,
  "requiresAdvanceNotice": true,
  "minAdvanceHours": 24,
  "inVitrineQty": 0,
  "onDemandQty": 5,
  "minOnDemandQty": 1,
  "modifiers": [
    {
      "title": "Dedicatoria",
      "required": false,
      "maxSelections": 1,
      "options": [
        { "name": "Tarjeta personalizada", "priceDelta": 2.00 }
      ]
    },
    {
      "title": "Extras",
      "required": false,
      "maxSelections": 3,
      "options": [
        { "name": "Globos", "priceDelta": 3.00 },
        { "name": "Velas", "priceDelta": 1.50 },
        { "name": "Flores", "priceDelta": 5.00 }
      ]
    }
  ]
}
```
