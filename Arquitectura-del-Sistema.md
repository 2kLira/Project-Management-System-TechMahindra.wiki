El sistema está diseñado utilizando una arquitectura web de tres capas. La idea principal es separar la interfaz de usuario, la lógica del sistema y el almacenamiento de datos. Esto permite que el sistema sea más fácil de mantener y modificar si en el futuro se agregan nuevas funcionalidades o módulos.

La arquitectura general del sistema se divide en tres componentes principales.

---

## Frontend

La interfaz del sistema está desarrollada con **React**.  
En esta capa es donde el usuario interactúa directamente con la plataforma, por ejemplo cuando inicia sesión, consulta el dashboard o revisa la información detallada de un proyecto.

El frontend se encarga principalmente de:

- Mostrar la interfaz del sistema
- Enviar solicitudes al backend mediante la API
- Visualizar la información recibida desde el servidor
- Actualizar el dashboard con los datos de los proyectos

El frontend no tiene acceso directo a la base de datos. Toda la información se obtiene a través del backend, lo cual ayuda a mantener un mejor control y seguridad sobre los datos del sistema.

---

## Backend

El backend está desarrollado utilizando **Express.js sobre Node.js**.  
Esta capa contiene la lógica principal del sistema y expone una API que permite que el frontend interactúe con la información.

Entre sus responsabilidades principales están:

- Autenticación de usuarios
- Validación de credenciales
- Manejo de proyectos
- Cálculo de indicadores de avance
- Gestión de riesgos asociados a proyectos

Cuando el frontend envía una solicitud, el backend procesa la petición, consulta la base de datos y devuelve la respuesta correspondiente.

---

## Base de Datos

La información del sistema se almacena en **PostgreSQL**.  
Aquí se guardan los datos relacionados con:

- Usuarios
- Proyectos
- Avances
- Riesgos
- Fechas límite

PostgreSQL fue seleccionado porque permite manejar relaciones entre entidades de forma estructurada y además es una base de datos bastante robusta para aplicaciones web que requieren integridad de datos.

---

## Flujo general de comunicación

El flujo básico del sistema funciona de la siguiente manera:

1. El usuario interactúa con la interfaz web desarrollada en React.
2. El frontend envía una solicitud al backend mediante la API.
3. El backend procesa la solicitud y consulta la base de datos PostgreSQL.
4. La base de datos devuelve la información solicitada.
5. El backend envía la respuesta al frontend.
6. El frontend actualiza la interfaz y muestra la información al usuario.

Este flujo permite que cada componente del sistema tenga una responsabilidad clara, lo cual facilita el desarrollo, mantenimiento y evolución del proyecto.

# Diagrama de Arquitectura

Para entender mejor cómo interactúan los componentes del sistema, el siguiente diagrama muestra la arquitectura general de la aplicación.

El sistema sigue una arquitectura web donde el usuario interactúa con el frontend, el frontend se comunica con el backend mediante una API y el backend gestiona la información almacenada en la base de datos. Además, se integra un servicio de inteligencia artificial en la nube que analiza los datos de los proyectos para detectar riesgos tempranos y determinar el estado del proyecto.

```mermaid
flowchart LR

User[Usuario]

Frontend[Frontend React]

API[Backend API\nExpress.js]

Auth[Servicio de Autenticación]

Projects[Gestión de Proyectos]

Risk[Gestión de Riesgos]

AI[AI Risk Analysis\nCloud Service]

DB[(PostgreSQL Database)]

User --> Frontend
Frontend -->|HTTPS / REST API| API

API --> Auth
API --> Projects
API --> Risk

Projects --> DB
Risk --> DB
Auth --> DB

API --> AI
AI -->|Clasificación de riesgo\nEstado del proyecto\nSemáforo| API

