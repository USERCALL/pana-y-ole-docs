# Roles y Permisos (RBAC) - Pana y Olé

El sistema basa su seguridad y operabilidad en un control de acceso estricto basado en roles (Role-Based Access Control - RBAC).

## 1. Matriz de Roles y Permisos

| Rol | Identificador | Permisos Clave |
| --- | --- | --- |
| **Cliente** | `CUSTOMER` | Leer menú activo. Crear pedidos. Modificar su perfil y direcciones. |
| **Cocina** | `KITCHEN` | Leer pedidos activos. Cambiar estados a `READY` o `OUT_FOR_DELIVERY`. Gestión rápida de inventario (KDS). |
| **Repartidor** | `DRIVER` | Ver pedidos asignados. Acceder a direcciones del cliente. Cambiar estado a `COMPLETED` y cobrar efectivo. |
| **Soporte** | `SUPPORT` | Modificar datos de entrega de un pedido en curso. Gestionar cancelaciones y reembolsos. |
| **Administrador** | `ADMIN` | Acceso total (CRUD de catálogo, métricas, reglas de configuración global y gestión de usuarios/roles). |

## 2. Reglas de Seguridad Base (Firestore Security Rules)

La primera línea de defensa del sistema radica en la validación directa en la base de datos para prevenir accesos no autorizados, incluso si alguien descubre el endpoint del proyecto.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Función auxiliar para validar tokens de autorización
    function hasRole(role) {
      return request.auth != null && request.auth.token[role] == true;
    }

    match /products/{productId} {
      allow read: if true; // Todos pueden leer el catálogo
      allow write: if hasRole('admin') || hasRole('kitchen'); // Solo cocina y admin lo actualizan
    }

    match /users/{userId} {
      // El cliente edita su perfil. Soporte/Admin pueden asistir.
      allow read, write: if request.auth.uid == userId || hasRole('admin') || hasRole('support');
    }

    match /orders/{orderId} {
      // El usuario solo ve sus pedidos. Los operativos ven todos.
      allow read: if (request.auth != null && resource.data.userId == request.auth.uid) 
                   || hasRole('admin') || hasRole('kitchen') 
                   || hasRole('driver') || hasRole('support');
      
      // Creación del pedido inicial por el cliente (valida monto)
      allow create: if request.resource.data.totalAmount is number;
      
      // Modificaciones de estado solo por personal interno
      allow update: if hasRole('admin') || hasRole('kitchen') || hasRole('driver') || hasRole('support');
    }
  }
}
```
