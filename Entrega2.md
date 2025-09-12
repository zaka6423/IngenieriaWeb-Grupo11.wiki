# Flujo de páginas de usuarios

## Registro sin activación por email

```mermaid
flowchart LR
    %% Acceso a sección privada
    A[Home /] -->|Ir a privada| P[/Privada /privada/]
    P -->|no logueado| L[Login /accounts/login/?next=/privada/]
    L -->|login OK| P

    %% Registro
    A --> S[Registro /accounts/signup/]
    S -->|form valido| V{email y usuario libres?}
    V -- No --> S[Mostrar errores\n(email o username en uso)]
    V -- Si --> C[Crear User: is_active=True\nemail_verified=False\nUserProfile.set_new_code()\nenviar codigo + session[verify_email]]
    C --> VE[/Verificar email /verificar-email/]

    %% Verificacion
    VE -->|Enviar codigo| CK{Codigo valido y vigente?}
    CK -- Si --> OK[Marcar email_verified=True\nlimpiar code/expira/tries]
    OK --> LG[Redirigir a Login /accounts/login/]

    CK -- No (incorrecto) --> INC[tries += 1\n"Codigo incorrecto"]
    INC -->|tries < MAX_TRIES| VE
    INC -->|tries >= MAX_TRIES| CD[reset tries=0\ncooldown 60s para reenviar]
    CD --> VE

    CK -- No (expirado) --> EXP["El codigo expiro"]
    EXP --> VE

    %% Reenvio
    VE -->|Reenviar| RB{Bucket y cooldown OK?}
    RB -- No --> VE["Espera N segundos para reenviar"]
    RB -- Si --> ROK[Generar nuevo codigo\ntries=0; enviar email]
    ROK --> VE

    %% Banner en Mi Perfil para no verificados
    C -.-> MP[/Mi Perfil/]
    MP -->|email_verified=False| BAN[Banner "Verifica tu correo"\n+ boton a verificar]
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
