# Presupuesto de Desarrollo - Pana y Olé

> [!NOTE]
> Este documento estima el **costo de construcción del software**
> para presentar como cotización al cliente (dueño del negocio).
> Incluye dos perfiles de tarifa: **Senior** y **Junior**.
> Todos los precios están en **Euros (€)** y reflejan tarifas de
> mercado para desarrollo freelance en España (2026).

---

## 1. Tarifas de Referencia

| Perfil | Tarifa/hora | Contexto |
| --- | ---: | --- |
| Junior (sin experiencia demostrable) | 10 € – 15 €/h | Primer proyecto profesional |
| **Junior (con portafolio básico)** | **15 € – 20 €/h** | **Perfil Junior de este presupuesto** |
| Mid-level (1-3 años exp.) | 25 € – 35 €/h | Referencia de mercado |
| **Senior (3+ años exp.)** | **30 € – 40 €/h** | **Perfil Senior de este presupuesto** |
| Agencia / Estudio pequeño | 55 € – 80 €/h | Referencia agencia |

> [!WARNING]
> Un developer junior **puede tardar más horas** que un senior en
> completar las mismas tareas. Las horas del perfil Junior incluyen
> un margen adicional del ~20-30% para reflejar esa curva de
> aprendizaje.

---

## 2. Desglose Técnico por Componente

### Backend API (NestJS + Fastify + Firestore)

| Módulo | Tareas incluidas | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Configuración inicial | NestJS, Fastify, Firebase Admin SDK, Docker, env | 8 | 12 |
| Autenticación y RBAC | Guards por rol, Firebase Auth, middleware JWT | 16 | 24 |
| Catálogo e Inventario | CRUD productos, Vitrina/Congelador, lotes mínimos | 24 | 30 |
| Módulo de Pedidos | Creación, validación stock, estados, idempotencia, **pedidos programados** | 36 | 44 |
| Cálculo de ETA | Google Maps Distance Matrix, penalización onDemand | 12 | 16 |
| Integración Stripe | PaymentIntents, Webhooks, flujo Bizum manual | 20 | 26 |
| Configuración dinámica | Tarifas envío, propinas, umbral envío gratis | 10 | 14 |
| Notificaciones Push | Firebase Cloud Messaging, eventos por estado | 10 | 14 |
| **Subtotal Backend** | | **132 h** | **176 h** |

### Frontend PWA (Angular)

| Módulo | Tareas incluidas | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Configuración inicial | Angular, PWA, Service Worker, Design Tokens | 8 | 10 |
| Sistema de diseño | Componentes reutilizables (botones, tarjetas, modales) | 20 | 28 |
| C0 - Login | Google Auth, OTP por teléfono, modo Invitado | 10 | 14 |
| C1 - Catálogo / Menú | Listado por categorías, badges, scroll fluido | 16 | 20 |
| C2 - Detalle y Modificadores | Vista producto, extras, validación lotes | 12 | 14 |
| C3 - Carrito | Resumen, cantidades, subtotales, alertas stock | 14 | 16 |
| C4 - Checkout Exprés | Tipo pedido, **selector fecha/hora**, dirección, propina, Stripe Elements | 22 | 26 |
| C5 - Seguimiento en Vivo | Tracking tiempo real, estados animados | 14 | 18 |
| C6 - Historial / Repetir | Pedidos pasados, botón re-orden | 8 | 10 |
| C7 - Perfil y Direcciones | Edición datos, direcciones guardadas | 8 | 10 |
| Responsive y pulido | Optimización móvil, micro-animaciones, PWA install | 12 | 14 |
| **Subtotal Frontend** | | **142 h** | **178 h** |

### Paneles Operativos (Cocina, Repartidor, Admin, Soporte)

| Módulo | Tareas incluidas | h Senior | h Junior |
| --- | --- | ---: | ---: |
| K1-K2 - KDS Cocina (Kanban) | Tablero tiempo real, sonido, transiciones | 24 | 30 |
| K3 - Inventario rápido | Panel Vitrina/Congelador desde tablet | 8 | 10 |
| D1-D2 - Panel Repartidor | Asignaciones, navegación Maps, confirmar entrega | 16 | 20 |
| S1-S3 - Panel Soporte | Centro de mando, resolución, reembolsos | 16 | 20 |
| A1 - Dashboard Admin | Métricas de ventas, gráficos | 16 | 20 |
| A2 - Gestión del Menú | CRUD catálogo, precios, lotes | 12 | 16 |
| A3 - Gestión de Equipo | Alta/baja usuarios, roles | 8 | 10 |
| A4 - Configuración de Reglas | Envío, propinas, tiempos, zona | 8 | 10 |
| **Subtotal Paneles** | | **108 h** | **136 h** |

### Testing, Despliegue y Documentación

| Tarea | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Testing E2E y unitarios | Flujo completo, lógica crítica | 30 | 38 |
| Despliegue producción | Cloud Run, Firebase Hosting, DNS, SSL, Scheduler | 8 | 10 |
| Optimización | Performance, bundle size, lazy loading | 8 | 10 |
| Documentación técnica | README, guía de despliegue, manual operativo | 8 | 8 |
| Capacitación al cliente | Sesiones para cocina, admin y repartidores | 4 | 4 |
| Ajustes finales | Correcciones post-testing, pulido | 8 | 10 |
| **Subtotal Cierre** | | **66 h** | **80 h** |

### Horas Totales

| Componente | Senior | Junior |
| --- | ---: | ---: |
| Backend API | 132 h | 176 h |
| Frontend PWA | 142 h | 178 h |
| Paneles Operativos | 108 h | 136 h |
| Testing y Cierre | 66 h | 80 h |
| **TOTAL** | **448 h** | **570 h** |

---

## 3. Plan de Desarrollo por Fases (Pagos Incrementales)

El proyecto se divide en **7 fases independientes y funcionales**.
Cada fase entrega valor real al negocio y puede facturarse por
separado. El cliente decide cuándo avanzar a la siguiente.

---

### 🟢 FASE 1A — Infraestructura y Backend Base

> **Los cimientos técnicos del proyecto.**
> Se construye el backend, la base de datos, la autenticación y
> toda la lógica de inventario híbrido.

| Módulo | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Configuración proyecto | NestJS + Fastify, Firebase Admin SDK, Docker, env | 8 | 12 |
| Auth básica | Login Google + Invitado, Guards RBAC por rol | 6 | 8 |
| Catálogo e Inventario | CRUD productos, Vitrina/Congelador, lotes mínimos | 24 | 30 |
| Pedidos (core) | Creación, validación stock, estados, idempotencia, **pedidos programados** | 24 | 30 |
| Integración Stripe | PaymentIntent + Webhook (solo tarjeta) | 12 | 16 |
| **TOTAL FASE 1A** | | **70 h** | **92 h** |

| | Senior | Junior |
| --- | ---: | ---: |
| **Precio** | **2.000 – 2.500 €** | **1.380 – 1.840 €** |
| **Plazo** | 2 – 3 semanas | 3 – 4 semanas |

**Resultado:** ✅ API Backend funcional · ✅ Inventario híbrido · ✅ Stripe listo · ❌ Sin interfaz visual

---

### 🟢 FASE 1B — PWA del Cliente (Interfaz Visual)

> **El cliente ya puede pedir desde su móvil.**
> Se construye la PWA con catálogo, carrito, checkout y
> confirmación de pedido.

| Módulo | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Configuración Angular | PWA, Service Worker, Manifest, Design Tokens | 8 | 10 |
| Sistema de diseño | Componentes reutilizables (botones, tarjetas, modales) | 12 | 16 |
| Login (C0) | Pantalla acceso Google + Invitado | 4 | 6 |
| Catálogo (C1) | Listado por categorías, badges de disponibilidad | 12 | 16 |
| Detalle y Modificadores (C2) | Vista producto, extras, validación lotes | 8 | 10 |
| Carrito (C3) | Resumen, cantidades, subtotales, alertas stock | 10 | 12 |
| Checkout (C4) | Tipo pedido, **fecha/hora**, Stripe Elements, confirmación | 16 | 20 |
| Despliegue v1 | Cloud Run + Firebase Hosting + dominio + SSL | 6 | 8 |
| **TOTAL FASE 1B** | | **74 h** | **96 h** |

| | Senior | Junior |
| --- | ---: | ---: |
| **Precio** | **2.200 – 2.800 €** | **1.440 – 1.920 €** |
| **Plazo** | 2 – 3 semanas | 3 – 4 semanas |

**Resultado:** ✅ PWA instalable · ✅ Catálogo visual · ✅ Checkout con Stripe · ❌ Sin pantalla de cocina

---

### 🟢 FASE 1C — KDS Cocina y Panel Admin Mínimo

> **La cocina y el dueño ya controlan el negocio.**
> Tablero de comandas en tiempo real y panel básico de
> administración.

| Módulo | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| KDS Cocina (K1-K2) | Tablero Kanban en tiempo real, sonido, estados | 18 | 24 |
| Panel Admin básico | Gestión menú (CRUD) + listado de pedidos del día | 14 | 18 |
| **TOTAL FASE 1C** | | **32 h** | **42 h** |

| | Senior | Junior |
| --- | ---: | ---: |
| **Precio** | **1.000 – 1.400 €** | **630 – 840 €** |
| **Plazo** | 1 – 2 semanas | 1 – 2 semanas |

**MVP completo (1A + 1B + 1C):** ✅ Clientes piden por móvil · ✅ Stripe · ✅ KDS Cocina · ✅ Admin · ✅ **Negocio operativo**

---

### 🟡 FASE 2 — Experiencia del Cliente Completa

> **Mejor experiencia para el cliente.**
> Seguimiento en vivo, historial, repetir pedidos, perfil y
> notificaciones push.

| Módulo | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Auth OTP (SMS) | Firebase Phone Auth | 6 | 8 |
| Seguimiento en vivo (C5) | Tracking tiempo real (SSE/Firestore) | 14 | 18 |
| Historial y Repetir (C6) | Pedidos pasados, botón re-orden | 8 | 10 |
| Perfil y Direcciones (C7) | Datos personales, direcciones guardadas | 8 | 10 |
| Notificaciones Push | Firebase Cloud Messaging por cambio de estado | 10 | 14 |
| Pulido UI/UX | Micro-animaciones, PWA install prompt, responsive | 8 | 10 |
| **TOTAL FASE 2** | | **54 h** | **70 h** |

| | Senior | Junior |
| --- | ---: | ---: |
| **Precio** | **1.800 – 2.500 €** | **1.050 – 1.400 €** |
| **Plazo** | 2 – 3 semanas | 2 – 3 semanas |

**Se añade:** ✅ Login OTP · ✅ Tracking en vivo · ✅ Historial · ✅ Push al móvil

---

### 🟠 FASE 3 — Delivery y Métodos de Pago Avanzados

> **El negocio sale a la calle.**
> Reparto a domicilio, Bizum, efectivo, ETA con Google Maps.

| Módulo | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Cálculo de ETA | Google Maps, penalización onDemand, zona | 12 | 16 |
| Flujo Bizum manual | PENDING hasta validación Admin | 8 | 10 |
| Pago en efectivo | Flujo para Local y al Repartidor | 6 | 8 |
| Propinas (Checkout) | Selector con valores configurables (fijos/%) | 6 | 8 |
| Configuración dinámica | Tarifa fija/variable por KM, envío gratis | 8 | 10 |
| Panel Repartidor (D1-D2) | Asignaciones, navegación Maps, confirmar entrega | 16 | 20 |
| Asignación manual | Admin/Cocina asigna pedidos READY a repartidores | 6 | 8 |
| **TOTAL FASE 3** | | **62 h** | **80 h** |

| | Senior | Junior |
| --- | ---: | ---: |
| **Precio** | **2.000 – 2.800 €** | **1.200 – 1.600 €** |
| **Plazo** | 2 – 3 semanas | 3 – 4 semanas |

**Se añade:** ✅ Delivery · ✅ ETA dinámico · ✅ Bizum/Efectivo · ✅ Propinas · ✅ Tarifas dinámicas

---

### 🔴 FASE 4 — Panel de Soporte y Admin Avanzado

> **Control total del negocio.**
> Soporte, métricas, gestión de equipo y configuración.

| Módulo | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Panel Soporte (S1-S3) | Centro de mando, resolución, reembolsos, notas | 16 | 20 |
| Dashboard Admin (A1) | Métricas de ventas, pedidos del día, gráficos | 16 | 20 |
| Gestión de Equipo (A3) | Alta/baja usuarios, asignación de roles RBAC | 8 | 10 |
| Configuración de Reglas (A4) | Tiempos base, zona de reparto, reglas globales | 8 | 10 |
| Inventario avanzado (K3) | Panel Cocina: ajustar Vitrina/Congelador en tablet | 8 | 10 |
| **TOTAL FASE 4** | | **56 h** | **70 h** |

| | Senior | Junior |
| --- | ---: | ---: |
| **Precio** | **1.800 – 2.500 €** | **1.050 – 1.400 €** |
| **Plazo** | 2 – 3 semanas | 2 – 3 semanas |

**Se añade:** ✅ Panel Soporte · ✅ Dashboard métricas · ✅ Gestión equipo · ✅ Inventario avanzado

---

### ⚫ FASE 5 — Testing Final, Optimización y Capacitación

> **Listo para producción con garantía.**
> Pruebas completas, documentación y formación al equipo.

| Módulo | Detalle | h Senior | h Junior |
| --- | --- | ---: | ---: |
| Testing E2E | Flujo completo (inventario, pagos, estados) | 16 | 20 |
| Tests unitarios | Lógica crítica: inventario, ETA, concurrencia | 10 | 12 |
| Optimización | Performance, bundle size, lazy loading, caching | 8 | 10 |
| Documentación | README, guía despliegue, manual operativo | 6 | 8 |
| Capacitación | Sesiones para cocina, admin y repartidores | 4 | 4 |
| Ajustes finales | Correcciones post-testing, pulido general | 8 | 10 |
| **TOTAL FASE 5** | | **52 h** | **64 h** |

| | Senior | Junior |
| --- | ---: | ---: |
| **Precio** | **1.500 – 2.200 €** | **960 – 1.280 €** |
| **Plazo** | 1 – 2 semanas | 2 – 3 semanas |

**Se añade:** ✅ Testing E2E · ✅ Documentación · ✅ Equipo capacitado

---

## 4. Hoja de Ruta Visual

```
FASE 1A        FASE 1B        FASE 1C        FASE 2         FASE 3         FASE 4         FASE 5
Backend        PWA Cliente    KDS + Admin    UX Completa    Delivery       Admin Avanz.   Testing
│              │              │              │              │              │              │
│  Motor del   │  Clientes    │              │              │              │              │
│  negocio     │  piden por   ├──► OPERAR ◄──┤              │              │              │
│  (API)       │  móvil       │   Local +    ├── FIDELIZAR  │              │              │
│              │              │   Pickup     │   Tracking   ├──► CRECER    │              │
│              │              │   KDS        │   Push       │   Delivery   ├── CONTROLAR  │
│              │              │              │   Historial  │   Bizum      │   Métricas   ├──► LANZAR
▼              ▼              ▼              ▼              ▼              ▼              ▼
```

---

## 5. Resumen Comparativo de Fases

### Perfil Senior (30 – 40 €/h)

| Fase | Nombre | Horas | Precio | Plazo | Acumulado |
| --- | --- | ---: | ---: | --- | ---: |
| **1A** | Backend Base | 70 h | 2.000 – 2.500 € | 2-3 sem | 2.000 – 2.500 € |
| **1B** | PWA Cliente | 74 h | 2.200 – 2.800 € | 2-3 sem | 4.200 – 5.300 € |
| **1C** | KDS + Admin | 32 h | 1.000 – 1.400 € | 1-2 sem | 5.200 – 6.700 € |
| **2** | UX Completa | 54 h | 1.800 – 2.500 € | 2-3 sem | 7.000 – 9.200 € |
| **3** | Delivery | 62 h | 2.000 – 2.800 € | 2-3 sem | 9.000 – 12.000 € |
| **4** | Admin + Soporte | 56 h | 1.800 – 2.500 € | 2-3 sem | 10.800 – 14.500 € |
| **5** | Testing y Cierre | 52 h | 1.500 – 2.200 € | 1-2 sem | 12.300 – 16.700 € |
| | **TOTAL** | **400 h** | | **13-19 sem** | **12.300 – 16.700 €** |

### Perfil Junior (15 – 20 €/h)

| Fase | Nombre | Horas | Precio | Plazo | Acumulado |
| --- | --- | ---: | ---: | --- | ---: |
| **1A** | Backend Base | 92 h | 1.380 – 1.840 € | 3-4 sem | 1.380 – 1.840 € |
| **1B** | PWA Cliente | 96 h | 1.440 – 1.920 € | 3-4 sem | 2.820 – 3.760 € |
| **1C** | KDS + Admin | 42 h | 630 – 840 € | 1-2 sem | 3.450 – 4.600 € |
| **2** | UX Completa | 70 h | 1.050 – 1.400 € | 2-3 sem | 4.500 – 6.000 € |
| **3** | Delivery | 80 h | 1.200 – 1.600 € | 3-4 sem | 5.700 – 7.600 € |
| **4** | Admin + Soporte | 70 h | 1.050 – 1.400 € | 2-3 sem | 6.750 – 9.000 € |
| **5** | Testing y Cierre | 64 h | 960 – 1.280 € | 2-3 sem | 7.710 – 10.280 € |
| | **TOTAL** | **514 h** | | **16-23 sem** | **7.710 – 10.280 €** |

---

## 6. Comparativa Directa: Junior vs Senior

| Concepto | Junior (15-20 €/h) | Senior (30-40 €/h) |
| --- | ---: | ---: |
| Horas totales | 514 h | 400 h |
| Plazo total | 16 – 23 semanas | 13 – 19 semanas |
| Precio MVP (1A+1B+1C) | **3.450 – 4.600 €** | **5.200 – 6.700 €** |
| Precio completo | **7.710 – 10.280 €** | **12.300 – 16.700 €** |
| Pago máximo por fase | 1.920 € | 2.800 € |
| Ahorro total | **~37% menos** | Referencia |

> [!IMPORTANT]
> **¿Cuándo usar cada perfil?**
>
> - **Junior:** El cliente tiene presupuesto limitado y puede
>   esperar más tiempo. Ideal si el desarrollador busca construir
>   portafolio con un proyecto real.
> - **Senior:** El cliente necesita rapidez y menor riesgo técnico.
>   Mayor inversión inicial pero entrega más rápida.
> - En ambos casos, la **calidad del producto final debe ser la
>   misma**.

---

## 7. Precios Cerrados Recomendados

Para presentar al cliente sin detallar horas ni tarifa:

| Modalidad | Junior | Senior |
| --- | ---: | ---: |
| Solo MVP (1A + 1B + 1C) | **3.000 – 4.000 €** | **5.000 – 6.500 €** |
| Proyecto completo | **7.000 – 9.000 €** | **12.000 – 15.000 €** |

| Plan de Mantenimiento | Junior | Senior |
| --- | ---: | ---: |
| Básico (bugs, monitoreo) | 100 – 200 €/mes | 150 – 250 €/mes |
| Estándar (+ mejoras menores) | 200 – 300 €/mes | 250 – 400 €/mes |
| Premium (+ funcionalidades nuevas) | 300 – 450 €/mes | 400 – 600 €/mes |

> [!TIP]
> **Consejo para Junior:**
> "El proyecto en una agencia costaría entre 25.000 € y 60.000 €.
> Yo te lo construyo por ~8.000 € porque estoy invirtiendo en mi
> portafolio profesional. Tú obtienes un producto a medida a una
> fracción del precio."
>
> **Consejo para Senior:**
> "Con solo 2.000 € arrancamos el proyecto. El negocio opera con
> ~5.200 € y ningún pago supera los 2.800 €."

---

## 8. Comparativa de Mercado

| Solución | Costo | Limitaciones |
| --- | ---: | --- |
| App por agencia grande (España) | 25.000 – 60.000 € | Plazos largos, sin flexibilidad |
| Plataforma SaaS (Glovo, Pedidos Ya) | 25% – 35% por venta | Dependencia total, sin marca propia |
| Template genérico + plugins | 2.000 – 5.000 € | No cubre inventario híbrido ni KDS |
| **Pana y Olé Junior (MVP)** | **3.000 – 4.000 €** | **Operativo, más plazo** |
| **Pana y Olé Senior (MVP)** | **5.000 – 6.500 €** | **Operativo, entrega rápida** |
| **Pana y Olé Junior (Completo)** | **7.000 – 9.000 €** | **100% propiedad del código** |
| **Pana y Olé Senior (Completo)** | **12.000 – 15.000 €** | **100% propiedad del código** |

> [!IMPORTANT]
> El cliente está **comprando un activo digital** que le pertenece
> al 100%. A diferencia de Glovo (30% de cada venta), esta
> inversión se amortiza en pocos meses. Con un ticket medio de
> 10 € y 300 pedidos/mes, el ahorro frente a Glovo sería de
> ~900 €/mes, amortizando el MVP en menos de 6 meses.
