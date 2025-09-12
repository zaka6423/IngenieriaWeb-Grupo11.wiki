# Flujo de páginas de usuarios

## Registro sin activación por email

flowchart LR
    %% Navegación básica
    A[Home /] -->|Ir a privada| P[/Privada /privada/]
    P -->|no logueado| L[Login /accounts/login/?next=/privada/]
    L -->|login OK| P

    %% Registro
    A --> S[Registro /accounts/signup/]
    S -->|form válido| V{¿email y usuario libres?}
    V -- No --> S[Mostrar errores<br/>(email o username en uso)]
    V -- Sí --> C[Crear User: is_active=True<br/>email_verified=False<br/>Crear UserProfile + set_new_code()]
    C --> VE[/Verificar email /verificar-email/]

    %% Verificar email
    VE -->|Enviar código| CK{¿Código válido y vigente?}
    CK -- Sí --> OK[Marcar email_verified=True<br/>limpiar code/expira/tries]
    OK --> LG[Redirigir a Login /accounts/login/]

    CK -- No (incorrecto) --> INC[tries += 1; mostrar<br/>"Código incorrecto"]
    INC -->|tries < MAX_TRIES| VE
    INC -->|tries >= MAX_TRIES| CD[Reset tries=0; iniciar cooldown 60s<br/>Mostrar "Esperá 1 min para reenviar"]
    CD --> VE

    CK -- No (expirado) --> EXP[Mostrar "Código expiró"]
    EXP --> VE

    %% Reenviar código (botón)
    VE -->|Reenviar| RB{¿Bucket y cooldown OK?}
    RB -- No --> VE[Mostrar segundos restantes]
    RB -- Sí --> ROK[Generar nuevo código; tries=0;<br/>enviar email]
    ROK --> VE

    %% Acceso con cuenta no verificada
    C -.-> MP[/Mi Perfil/]
    MP -->|email_verified=False| BAN[Mostrar banner<br/>"Verificá tu correo" + CTA]
    BAN --> VE


---

# Flujo de estados de usuarios

Este diagrama muestra los posibles estados de un usuario en el sistema
y las transiciones entre ellos.

stateDiagram-v2
    [*] --> Anonimo

    %% Estados de cuenta
    state "Cuenta" as Cuenta {
        state Registrado_NoVerificado {
            [*] --> Normal
            Normal --> Normal: Código incorrecto (tries < MAX_TRIES)
            Normal --> Cooldown: tries >= MAX_TRIES\n(reset tries=0, cooldown 60s para reenviar)
            Cooldown --> Normal: Vence cooldown
        }
        Registrado_NoVerificado: is_active=True,\nemail_verified=False
        Verificada: is_active=True,\nemail_verified=True
        Suspendida: is_active=False
    }

    %% Transiciones principales
    Anonimo --> Cuenta.Registrado_NoVerificado: Registro OK
    Anonimo --> Cuenta.Verificada: Login (si ya estaba verificada)
    Anonimo --> Cuenta.Registrado_NoVerificado: Login (no verificada)

    Cuenta.Registrado_NoVerificado --> Cuenta.Verificada: Verificación exitosa
    Cuenta.Registrado_NoVerificado --> Cuenta.Suspendida: Admin desactiva
    Cuenta.Verificada --> Cuenta.Suspendida: Admin desactiva
    Cuenta.Suspendida --> Anonimo: No puede iniciar sesión (cuenta inactiva)

    Cuenta.Verificada --> [*]

