<div align="center">

# Savra 🥗

**Planea tus comidas, regístralas y mira tu constancia. Sin contar calorías.**

![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0A84FF?style=for-the-badge&logo=swift&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Auth-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)
![iOS 17+](https://img.shields.io/badge/iOS_17+-000000?style=for-the-badge&logo=apple&logoColor=white)

<img src="docs/capturas.png" alt="Inicio con las comidas del día y la racha, registro de alimentos y pantalla de logros" width="820">

</div>

> **Estado:** en pausa. La app compila y funciona, y el repo queda como muestra de arquitectura en iOS.

## Qué hace

- 🗓️ **Planes de comida** de una vez, diarios o para ciertos días.
- 📸 **Registro en cuatro pasos**, con foto opcional, alimentos y cantidades.
- 🟩 **Mapa de constancia** del último año, al estilo de GitHub.
- 🔥 **Rachas y logros** por mantener el hábito.
- 🔒 **Tus datos se quedan en el teléfono.** Firebase solo se usa para iniciar sesión.

Los recordatorios y la sincronización entre dispositivos están diseñados, pero no programados. El detalle está en [Estado de la implementación](Documentation/IMPLEMENTATION_STATUS.md).

## Cómo está hecha

```mermaid
flowchart LR
    F["Features<br/>SwiftUI y view models"] --> D["Domain<br/>modelos, reglas y casos de uso"]
    R["Data<br/>SwiftData"] --> D
    I["Infrastructure<br/>Firebase, fotos, preferencias"] --> D
```

`Domain` no depende de Firebase, SwiftData ni SwiftUI. Así, el cálculo de rachas y constancia se prueba sin abrir la app.

| Para saber | Lee |
| --- | --- |
| Qué problema resuelve | [Visión del producto](Documentation/00-PRODUCT-VISION.md) |
| Cómo se divide el código | [Arquitectura](Documentation/06-APPLICATION-ARCHITECTURE.md) |
| Por qué se eligió cada pieza | [Decisiones (ADR)](Documentation/) |
| Cómo se cuidan los datos | [Seguridad y privacidad](Documentation/11-SECURITY-AND-PRIVACY.md) |

## Abrirla en tu Mac

1. Abre `Savra/Savra.xcodeproj` en Xcode.
2. Elige un simulador de iPhone con iOS 17 o superior.
3. Ejecuta con <kbd>⌘R</kbd> y prueba con <kbd>⌘U</kbd>.

En el simulador el inicio de sesión es simulado: sirve cualquier correo y contraseña. Para un iPhone real, usa tu propio proyecto de Firebase y reemplaza `GoogleService-Info.plist`.

## Seguridad

`GoogleService-Info.plist` está en el repo a propósito: identifica la app ante Firebase y [no es un secreto](https://firebase.google.com/docs/projects/api-keys). Si encuentras una falla, repórtala en privado desde la pestaña [Security](https://github.com/Addydx/savra/security).

---

Hecha por [Alex Méndez](https://addydx.com). Código con licencia [MIT](LICENSE).
