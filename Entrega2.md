# Flujo de páginas de usuarios

## Registro sin activación por email

```mermaid
flowchart LR
    A[Home /] -->|Ir a privada| P[/Privada /privada/]
    P -->|no logueado| L[Login /accounts/login/?next=/privada/]
    L -->|login OK| P

    A --> S[Registro /accounts/signup/]
    S -->|form valido| V{email y usuario libres?}
    V -- no --> SErr[Errores: email o username en uso]
    SErr --> S
    V -- si --> C[Crear user activo y no verificado; generar codigo; enviar; guardar email en sesion]
    C --> VE[/Verificar email /verificar-email/]

    VE -->|enviar codigo| CK{codigo valido y vigente?}
    CK -- si --> OK[marcar verificado y limpiar codigo]
    OK --> LG[Login /accounts/login/]

    CK -- no, incorrecto --> INC[sumar intento y mostrar mensaje]
    INC -- restan intentos --> VE
    INC -- llego al maximo --> CD[reset de intentos y cooldown 60s para reenviar]
    CD --> VE

    CK -- no, expirado --> EXP[codigo expirado, pedir reenviar]
    EXP --> VE

    VE -->|Reenviar| RB{bucket y cooldown OK?}
    RB -- no --> WAIT[esperar segundos para reenviar]
    WAIT --> VE
    RB -- si --> ROK[nuevo codigo, intentos en 0 y enviar]
    ROK --> VE

    C -.-> MP[/Mi Perfil/]
    MP -->|no verificado| BAN[banner: verifica tu correo]
    BAN --> VE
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
