# Entrega 1 - Aplicación para Comedores Comunitarios

## Índice
1. [Justificación del Proyecto](#justificación-del-proyecto)  
2. [Análisis Competitivo](#análisis-competitivo)  
   - [Alternativas Online](#alternativas-online)  
   - [Alternativas Offline](#alternativas-offline)  
3. [Identificación de Usuarios](#identificación-de-usuarios)  
   - [Clases de Usuarios](#clases-de-usuarios)  
   - [Perfiles de Usuario](#perfiles-de-usuario)  
4. [Escenarios de Uso](#escenarios-de-uso)  
   - [Publicar una necesidad de donación (Administrador de comedor)](#publicar-una-necesidad-de-donación-administrador-de-comedor)  
   - [Buscar un evento solidario (Voluntario)](#buscar-un-evento-solidario-voluntario)  
   - [Donar alimentos específicos (Donante)](#donar-alimentos-específicos-donante)  

---

## Justificación del Proyecto
La aplicación para Comedores Comunitarios es una plataforma web que conecta comedores, voluntarios y donantes.

El sistema permite:  
- Publicar necesidades de alimentos o recursos.  
- Cargar menús diarios de cada comedor (opcional).  
- Difundir eventos como ferias, rifas o colectas solidarias.  
- Permitir que donantes y voluntarios encuentren fácilmente dónde colaborar.  

**Objetivos principales:**  
- Mejorar la organización interna de los comedores.  
- Agilizar la comunicación con la comunidad.  
- Aumentar la transparencia y confianza en las donaciones.  
- Centralizar información y evitar la dispersión en múltiples canales.  
- Optimizar tiempo y recursos destinados a la ayuda comunitaria.  

---

## Análisis Competitivo

### Alternativas Online
| Plataforma   | Ventajas | Desventajas |
|--------------|----------|-------------|
| **Facebook** | Gran alcance. Interacción rápida. Herramientas para eventos y grupos. | Información dispersa. Difícil filtrar necesidades. No especializado en comedores. |
| **Instagram** | Alta visibilidad. Uso masivo. Herramientas visuales atractivas. | No organiza información estructurada. Difícil seguimiento de publicaciones. Sin gestión de donaciones. |
| **WhatsApp** | Comunicación directa. Fácil de usar. Grupos y difusión. | No público. Difícil de manejar con muchos usuarios. No organiza info por tipo. |
| **Google Forms** | Gratis, fácil de implementar. Datos ordenados. | No interactivo. No actualiza en tiempo real. Baja visibilidad pública. |

### Alternativas Offline
| Método | Ventajas | Desventajas |
|--------|----------|-------------|
| **Carteles** | Llega a personas sin internet. Bajo costo. Visibilidad local. | No actualizable. Alcance limitado. Puede no ser visto. |
| **Reuniones comunitarias** | Comunicación cara a cara. Fomenta participación. | Requiere tiempo. Asistencia limitada. Sin registro permanente. |
| **Boletines impresos** | Info detallada. Distribución múltiple. Económico. | Actualización lenta. Uso de papel. No garantiza lectura. |
| **Boca a boca** | Sin costo. Cercanía personal. Genera confianza. | Información incompleta. Riesgo de distorsión. Difusión lenta. |

---

## Identificación de Usuarios

### Clases de Usuarios
- **Administrador del sitio**  
  Usuario con rol global. Se encarga de dar de alta y baja comedores, validar la información y supervisar el correcto uso de la plataforma.

- **Administrador de comedor**  
  Responsable de un comedor específico. Puede publicar necesidades de alimentos, cargar menús, organizar eventos y consultar colaboraciones recibidas.

- **Voluntario**  
  Persona interesada en participar en eventos solidarios organizados por los comedores. Puede navegar el listado de actividades, inscribirse y recibir información de contacto.

- **Donante**  
  Usuario que busca necesidades publicadas para colaborar con alimentos o recursos. Puede seleccionar qué productos donar, confirmar la entrega y coordinar con el comedor.

### Perfiles de Usuario
- **María, 45 años**  
  - **Rol:** Administradora de comedor  
  - **Edad:** 45 años  
  - **Ocupación:** Encargada de comedor comunitario  
  - **Nivel técnico:** Medio (maneja redes sociales y formularios online)  
  - **Motivación:** Publicar necesidades y organizar mejor la ayuda recibida  
  - **Dispositivo principal:** Desktop en el comedor  

- **Lucas, 27 años**  
  - **Rol:** Voluntario  
  - **Edad:** 27 años  
  - **Ocupación:** Estudiante universitario  
  - **Nivel técnico:** Alto (usa apps móviles y servicios web con facilidad)  
  - **Motivación:** Participar en eventos solidarios y colaborar en su tiempo libre  
  - **Dispositivo principal:** Mobile (smartphone)  

- **Ana, 52 años**  
  - **Rol:** Donante  
  - **Edad:** 52 años  
  - **Ocupación:** Comerciante  
  - **Nivel técnico:** Básico (usa WhatsApp y correo electrónico)  
  - **Motivación:** Donar excedentes de alimentos de su negocio  
  - **Dispositivo principal:** Mobile (celular del comercio)  

- **Carlos, 38 años**  
  - **Rol:** Administrador del sitio  
  - **Edad:** 38 años  
  - **Ocupación:** Coordinador de programas sociales en una ONG  
  - **Nivel técnico:** Medio-Alto (usa sistemas de gestión y herramientas colaborativas)  
  - **Motivación:** Supervisar que los comedores estén bien registrados y que la plataforma funcione de manera transparente  
  - **Dispositivo principal:** Desktop en la oficina  

---

## Escenarios de Uso

### Publicar una necesidad de donación (Administrador de comedor)
**Necesidad:** un comedor quiere pedir donaciones de arroz y aceite.  

**Pasos:**  
1. El administrador del comedor inicia sesión en la plataforma.  
2. Accede a la sección **“Publicar necesidad”**.  
3. Completa un formulario con: tipo de producto, cantidad solicitada, nivel de urgencia y datos de contacto.  
4. Confirma la publicación.  
5. La necesidad aparece automáticamente en el listado visible para todos los donantes.  

---

### Buscar un evento solidario (Voluntario)
**Necesidad:** un voluntario quiere participar en una actividad solidaria.  

**Pasos:**  
1. El voluntario entra al sitio y selecciona la sección **“Eventos solidarios”**.  
2. Filtra eventos por categoría, ubicación o fecha.  
3. Hace clic en un evento para ver detalles.  
4. El sitio muestra descripción, fecha, lugar y contacto del organizador.  
5. El voluntario hace clic en **“Quiero participar”**.  
6. El sistema lo registra en la lista de participantes y notifica al organizador.  

---

### Donar alimentos específicos (Donante)
**Necesidad:** un comerciante quiere donar productos disponibles.  

**Pasos:**  
1. El donante entra al sitio y accede a la sección **“Necesidades de los comedores”**.  
2. Navega o filtra por tipo de alimento.  
3. Selecciona los productos que quiere donar mediante casillas de verificación.  
4. Hace clic en **“Confirmar donación”**.  
5. El sistema muestra los datos de contacto del comedor y genera un comprobante de la donación.  
6. El donante coordina la entrega directamente con el comedor mediante:  
   - **Mensaje interno en la plataforma** (chat sencillo)  
   - o **teléfono de contacto publicado** por el comedor.  
