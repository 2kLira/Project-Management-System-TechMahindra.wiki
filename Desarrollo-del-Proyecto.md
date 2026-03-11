Esta sección describe cómo se organiza el trabajo dentro del repositorio del proyecto. Incluye la forma en que utilizamos las ramas de Git, el uso de Pull Requests y la manera en que se integran los cambios al sistema.

La intención fue mantener un flujo de trabajo relativamente simple que permitiera que todos los integrantes del equipo pudieran trabajar en paralelo sin generar demasiados conflictos en el código.

---

# Flujo de Ramas

Para el desarrollo del proyecto utilizamos un flujo de ramas sencillo basado en tres tipos principales de ramas.

No seguimos exactamente GitFlow completo porque para el tamaño del proyecto no era necesario, pero sí utilizamos una estructura que permitiera mantener estabilidad en el repositorio.

## Rama main

La rama **main** contiene la versión más estable del sistema.

Aquí se integran únicamente cambios que ya fueron revisados o que el equipo considera suficientemente estables para formar parte de la versión principal del proyecto.

La idea es que el código en main siempre pueda ejecutarse sin romper funcionalidades importantes del sistema.

## Rama develop

La rama **develop** funciona como una rama intermedia donde se integran nuevas funcionalidades antes de pasar a main.

En esta rama se combinan los cambios que vienen de diferentes integrantes del equipo. Aunque puede contener código en desarrollo, normalmente debería seguir siendo funcional.

Una vez que las funcionalidades han sido probadas dentro de develop, se pueden integrar posteriormente en main.

## Ramas de feature

Para trabajar en funcionalidades específicas se utilizan ramas del tipo: feature/nombre-funcionalidad


Por ejemplo:


feature/dashboard
feature/auth-system
feature/project-module
feature/risk-analysis


Cada quien trabajaba en su propia rama y cuando una funcionalidad ya estaba más o menos lista se hacía un **Pull Request** para integrarla con el resto del código.

En algunos casos usamos también una rama intermedia llamada **develop** para juntar cambios antes de pasarlos a main, sobre todo cuando varias personas estaban modificando partes del backend o del frontend al mismo tiempo.

## Pull Requests

Los Pull Requests nos ayudaron principalmente para revisar cambios antes de integrarlos al proyecto principal.

Cuando alguien terminaba una parte del sistema abría un PR y ahí los demás podían ver qué archivos cambiaron. GitHub muestra bastante claro las diferencias entre versiones del código, así que era relativamente fácil detectar si algo podía romper otra parte del sistema.

No hicimos un proceso de revisión extremadamente formal, pero sí tratamos de no subir cambios muy grandes de golpe porque eso luego genera más conflictos.

## CI/CD

El repositorio incluye un pipeline básico de CI/CD. No es algo demasiado complejo, pero sirve para verificar que el proyecto al menos pueda ejecutarse después de ciertos cambios.

Cuando se hace push al repositorio o se abre un Pull Request se pueden ejecutar algunas verificaciones automáticas, por ejemplo instalación de dependencias o revisión básica del proyecto.

La idea es que si algo rompe la aplicación se detecte antes de que el cambio llegue a la rama principal.

## Deploy del sistema

El sistema está pensado para ejecutarse como una aplicación web tradicional.

El frontend está hecho en **React**, por lo que puede desplegarse como una aplicación web estática en algún servicio de hosting.

El backend está desarrollado con **Node.js y Express**, así que simplemente necesita un entorno donde se pueda ejecutar el servidor.

Para la base de datos usamos **Supabase**, que en realidad funciona sobre **PostgreSQL**. Esto facilitó bastante el proyecto porque no tuvimos que configurar manualmente servidores de base de datos ni infraestructura adicional.

Una vez desplegados estos componentes el flujo es bastante directo: el frontend hace solicitudes al backend mediante la API y el backend se encarga de consultar o actualizar información en la base de datos.

## Integraciones externas

Además del sistema principal, el proyecto utiliza algunos servicios externos.

Uno de ellos es **Supabase**, que usamos como plataforma de base de datos en cloud. Nos permitió trabajar con PostgreSQL sin tener que administrar servidores propios.

También existe una integración con un servicio de **inteligencia artificial en la nube**. Este servicio analiza algunos indicadores de los proyectos (avance, fechas, riesgos registrados) y devuelve una clasificación que ayuda a determinar el estado del proyecto dentro del dashboard.

## Problemas frecuentes

Durante el desarrollo nos encontramos con algunos problemas bastante comunes.

Uno de los más frecuentes es que el proyecto no inicia porque faltan dependencias del frontend o del backend. En esos casos normalmente basta con volver a instalar las dependencias del proyecto.

Otro problema típico aparece cuando el backend no logra conectarse correctamente con Supabase. Generalmente esto se debe a credenciales mal configuradas o variables de entorno incorrectas.

También pueden aparecer errores en React cuando alguna dependencia falta o existe un problema de sintaxis. En esos casos revisar la consola suele indicar bastante claro dónde está el error.