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
