# Flujo de páginas de usuarios

## Registro sin activación por email

```mermaid
flowchart LR
    A[Home /] -->|Ir a privada| P[/Privada /privada/]
    P -->|no logueado| L[Login /accounts/login/?next=/privada/]
    L -->|login OK| P

    A --> S[Registro /accounts/signup/]
    S -->|form válido| NX{¿next?}
    NX -->|sí| R1[Redirect a página original]
    NX -->|no| P
```

---

# Flujo de estados de usuarios

Este diagrama muestra los posibles estados de un usuario en el sistema
y las transiciones entre ellos.

```mermaid
stateDiagram-v2
    [*] --> Anonimo

    state "Cuenta" as Cuenta {
        Inactivo : Creado pero sin activar\n(espera activación)
        Activo : Puede iniciar sesión y acceder
        Suspendido : Bloqueado por administrador
        ResetPendiente : Solicitó reset de contraseña
    }

    Anonimo --> Cuenta.Inactivo : Registro (con activación por email)
    Anonimo --> Cuenta.Activo : Registro (sin activación\nlogin automático)
    Cuenta.Inactivo --> Cuenta.Activo : Activación por email o admin
    Cuenta.Activo --> Cuenta.Suspendido : Suspender (admin)
    Cuenta.Suspendido --> Cuenta.Activo : Rehabilitar (admin)
    Cuenta.Activo --> Cuenta.ResetPendiente : Solicita reset pass
    Cuenta.ResetPendiente --> Cuenta.Activo : Confirma reset
    Anonimo --> Cuenta.Activo : Login
    Cuenta.Activo --> Anonimo : Logout
```
