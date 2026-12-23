# Estado de la implementación

El resto de `Documentation/` describe el diseño completo del producto. Esta página dice qué parte existe hoy en el código.

## Funciona

- Cuenta con correo y contraseña (Firebase Authentication): registro, verificación, recuperación, cambio de datos y eliminación.
- Planes de comida: una vez, todos los días o ciertos días.
- Registro de comidas en cuatro pasos, con foto opcional, alimentos y cantidades.
- Mapa de constancia del último año, rachas y logros.
- Historial, perfil, tema y unidad por defecto.
- Datos y fotos guardados en el teléfono con SwiftData.

## Diseñado, sin programar

- **Recordatorios:** existe `NotificationSchedulerProtocol`, sin implementación. Por eso la app no muestra la opción.
- **Sincronización:** existe `SyncEngineProtocol`, sin implementación. La app no usa Firestore ni Firebase Storage.

## Limitaciones

- En el simulador se usa `SimulatorAuthService`, que imita el inicio de sesión. El código real de Firebase solo se compila para un iPhone.
