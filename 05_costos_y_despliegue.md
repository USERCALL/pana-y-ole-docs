# Estimación de Costos - Pana y Olé (Startup)

> [!NOTE]
> Todos los valores están expresados en **Euros (€)**.
> Conversión de referencia: 1 USD ≈ 0.92 €.
> Estimaciones basadas en precios públicos de Google Cloud,
> Firebase, Stripe y dominios a fecha de agosto 2026.

---

## 1. Costos de Infraestructura Mensual (Operación)

Estos son los costos recurrentes para mantener la plataforma
funcionando una vez desplegada.

| Servicio | Detalle | €/mes (Estimado) |
| --- | --- | ---: |
| Google Cloud Run (Backend NestJS) | 1 instancia 512 MB, 8h/día programada con Cloud Scheduler | 2,50 € |
| Firestore (Base de Datos) | Capa gratuita: 50K lecturas, 20K escrituras, 1 GiB almacenamiento/día | 0,00 € |
| Firebase Auth (Google/Guest) | Sin coste para Google Sign-In e Invitados | 0,00 € |
| Firebase Phone Auth (SMS OTP) | ~100 verificaciones/mes estimadas (primeras gratuitas) | 0,00 € – 3,00 € |
| Firebase Hosting (PWA Angular) | Capa gratuita: 10 GB almacenamiento, 360 MB/día transferencia | 0,00 € |
| Google Maps API (ETA/Rutas) | Crédito mensual de ~184 € cubre el uso habitual de una cafetería local | 0,00 € |
| Cloud Scheduler | 3 jobs gratuitos/mes (encender/apagar instancias) | 0,00 € |
| Dominio (.es o .com) | Registro anual ~10-15 €, prorrateado mensual | ~1,00 € |
| **SUBTOTAL INFRAESTRUCTURA** | | **2,50 € – 6,50 €/mes** |

> [!TIP]
> En la práctica, durante los primeros meses de operación con
> volúmenes bajos, el costo de infraestructura será prácticamente
> **0 € gracias a las capas gratuitas** de Google Cloud y Firebase.
> Solo Cloud Run supone un gasto real mínimo (~2,50 €).

---

## 2. Costos Variables por Transacción (Pagos)

Estos costos dependen del volumen de ventas y se descuentan
directamente de cada cobro procesado.

| Concepto | Tarifa | Ejemplo (pedido de 10 €) |
| --- | --- | ---: |
| Stripe (Tarjeta/Apple Pay/Google Pay) | 1,4% + 0,25 € por transacción (Europa) | 0,39 € |
| Bizum Manual | Sin coste de pasarela (transferencia directa) | 0,00 € |
| Efectivo (Local/Repartidor) | Sin coste de pasarela | 0,00 € |

### Proyección mensual de comisiones Stripe

| Escenario | Pedidos con tarjeta/mes | Ticket medio | Comisión Stripe/mes |
| --- | --- | --- | ---: |
| Conservador | 100 pedidos | 8 € | ~36 € |
| Moderado | 300 pedidos | 10 € | ~117 € |
| Optimista | 600 pedidos | 12 € | ~251 € |

> [!IMPORTANT]
> Las comisiones de Stripe no son un "gasto" del proyecto,
> sino un **coste operativo** descontado del ingreso bruto.
> Deben incluirse en el precio de venta para proteger el margen.

---

## 3. Costos Únicos de Puesta en Marcha

Inversiones que se realizan una sola vez antes del lanzamiento.

| Concepto | Detalle | € (Estimado) |
| --- | --- | ---: |
| Dominio web (.es / .com) | Registro inicial del dominio | 10 € – 15 € |
| Cuenta de Stripe | Apertura gratuita, verificación de identidad | 0 € |
| Proyecto Firebase (Blaze) | Plan de pago por uso (se requiere para Cloud Run) | 0 € (sin consumo mínimo) |
| Certificado SSL | Incluido gratis con Firebase Hosting | 0 € |
| Apple Developer (opcional) | Solo si se quiere PWA en App Store futura | 99 €/año |
| Google Play Developer (opcional) | Solo si se quiere PWA en Play Store futura | 25 € (pago único) |
| **SUBTOTAL PUESTA EN MARCHA** | **Sin stores** | **10 € – 15 €** |
| **SUBTOTAL PUESTA EN MARCHA** | **Con stores (futuro)** | **134 € – 139 €** |

---

## 4. Resumen Ejecutivo de Costos Anuales (Año 1)

| Categoría | Costo Año 1 (€) |
| --- | ---: |
| Infraestructura (12 meses × ~5 €) | 30 € – 78 € |
| Dominio | 10 € – 15 € |
| Comisiones Stripe (escenario moderado) | ~1.404 € |
| Publicación en stores (opcional) | 0 € – 124 € |
| **TOTAL AÑO 1 (sin stores)** | **~1.444 € – 1.497 €** |
| **TOTAL AÑO 1 (con stores)** | **~1.568 € – 1.621 €** |

> [!WARNING]
> Esta estimación **NO incluye costos de desarrollo** (horas de
> programación), ya que se asume que el desarrollo lo estamos
> realizando internamente. Si se externalizara, el coste de un
> proyecto de esta envergadura en el mercado español oscilaría
> entre **8.000 € y 20.000 €** dependiendo del equipo y plazos.

---

## 5. Comparativa con Alternativas del Mercado

Para poner en perspectiva lo competitivo que es este stack:

| Alternativa | Costo mensual típico | Limitaciones |
| --- | --- | --- |
| Glovo/Uber Eats (comisiones) | 25% – 35% por pedido | Sin control de marca, dependencia total |
| Shopify + Apps de delivery | 29 € – 79 €/mes + plugins | Poca personalización operativa |
| Solución SaaS específica (ej. Flipdish) | 99 € – 299 €/mes | Sin control de código, funciones limitadas |
| **Pana y Olé (solución propia)** | **~5 €/mes + comisiones Stripe** | **Control total, sin dependencias** |
