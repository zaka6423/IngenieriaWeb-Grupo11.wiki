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
    S -->|form válido| V{¿email y usuario libres?}
    V -- No --> S[Mostrar errores<br/>(email o username en uso)]
    V -- Sí --> C[Crear User: is_active=True<br/>email_verified=False<br/>UserProfile.set_new_code()<br/>enviar código + session['verify_email']]
    C --> VE[/Verificar email /verificar-email/]

    %% Verificación
    VE -->|Enviar código| CK{¿Código válido y vigente?}
    CK -- Sí --> OK[Marcar email_verified=True<br/>limpiar code/expira/tries]
    OK --> LG[Redirigir a Login /accounts/login/]

    CK -- No (incorrecto) --> INC[tries += 1;<br/>"Código incorrecto"]
    INC -->|tries &lt; MAX_TRIES| VE
    INC -->|tries ≥ MAX_TRIES| CD[reset tries=0;<br/>cooldown 60s para reenviar]
    CD --> VE

    CK -- No (expirado) --> EXP["Código expiró"]
    EXP --> VE

    %% Reenvío
    VE -->|Reenviar| RB{¿Bucket y cooldown OK?}
    RB -- No --> VE["Esperá N segundos para reenviar"]
    RB -- Sí --> ROK[Generar nuevo código;<br/>tries=0; enviar email]
    ROK --> VE

    %% Banner en Mi Perfil para no verificados
    C -.-> MP[/Mi Perfil/]
    MP -->|email_verified=False| BAN[Banner "Verificá tu correo"<br/>+ botón a verificar]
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
