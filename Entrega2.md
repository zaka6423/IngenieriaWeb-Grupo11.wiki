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
        %% Estados principales
        Registrado_NoVerificado: is_active=True\nemail_verified=False
        Verificada: is_active=True\nemail_verified=True
        Suspendida: is_active=False

        %% Sub-estados para no verificado
        state Registrado_NoVerificado {
            [*] --> Normal
            Normal --> Normal: Código incorrecto\n(tries &lt; MAX_TRIES)
            Normal --> Cooldown: tries ≥ MAX_TRIES\nreset tries=0; cooldown 60s (REENVIAR)
            Cooldown --> Normal: vence cooldown
        }
    }

    %% Transiciones
    Anonimo --> Cuenta.Registrado_NoVerificado: Registro OK
    Anonimo --> Cuenta.Verificada: Login (ya verificado)
    Anonimo --> Cuenta.Registrado_NoVerificado: Login (no verificado)
    Cuenta.Registrado_NoVerificado --> Cuenta.Verificada: Verificación exitosa
    Cuenta.Registrado_NoVerificado --> Cuenta.Suspendida: Admin desactiva
    Cuenta.Verificada --> Cuenta.Suspendida: Admin desactiva
    Cuenta.Suspendida --> Anonimo: No puede iniciar sesión

```
