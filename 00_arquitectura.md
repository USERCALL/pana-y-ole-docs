# Arquitectura - Pana y Olé

## 1. Visión General del Proyecto

Plataforma de e-commerce y gestión operativa orientada a una cafetería de fusión hispano-venezolana. Permite a los clientes realizar pedidos para consumir en el local, recoger (Pickup) o entrega a domicilio (Delivery).

## 2. Componentes Principales

1. **Frontend PWA (Cliente):** Aplicación web progresiva desarrollada en Angular, optimizada para móviles.
2. **Backend API:** Monolito desarrollado en NestJS (con Fastify para arranque ultra rápido).
3. **Base de Datos:** Google Cloud Firestore (NoSQL, Serverless, Tiempo Real).
4. **Pasarela de Pagos:** Stripe (Tarjetas, Apple Pay, Google Pay).

## 3. Diagrama de Flujo (Happy Path)

1. Cliente entra a la PWA y arma su pedido.
2. Se registra o hace Guest Checkout.
3. Paga usando Stripe o elige Efectivo.
4. El Backend verifica el pago y actualiza Firestore al estado de pago `PAID` (o `PENDING` para efectivo/bizum). El estado operativo pasa a `CONFIRMED` (o `SCHEDULED` si es para fecha futura).
5. Si es `CONFIRMED`, la pantalla de la cocina (KDS) emite un sonido y muestra la comanda al instante mediante tiempo real. Si es `SCHEDULED`, el sistema espera a la fecha límite para enviarlo al KDS.
6. Cocina avanza el estado a `IN_PREPARATION` y posteriormente a `READY`.
7. Si es Delivery, se asigna al Repartidor, cambia a `ON_THE_WAY` y finalmente `DELIVERED`.

## 4. Control de Concurrencia y Buenas Prácticas

- **IDs Deterministas (Idempotencia):** El `orderId` se genera en el frontend o se usa el `paymentIntentId` de Stripe para evitar pedidos duplicados ante reintentos de red.
- **Bloqueos / Control Optimista:** Al actualizar registros concurrentes, se utilizarán marcas de tiempo (`updatedAt`) para asegurar que no se sobrescriban cambios simultáneos.
- **Operaciones Atómicas:** Uso de `runTransaction()` en Firestore al modificar inventario y estado del pedido simultáneamente.
