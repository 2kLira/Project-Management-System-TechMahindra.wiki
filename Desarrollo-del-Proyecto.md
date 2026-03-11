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

Cada integrante puede trabajar en su propia rama sin afectar directamente el código del resto del sistema.

Cuando una funcionalidad está terminada se abre un Pull Request para integrar los cambios a la rama develop.

---

# Pull Requests

Los **Pull Requests** se utilizan para revisar cambios antes de integrarlos al repositorio principal.

Esto permite que otros miembros del equipo puedan ver qué archivos fueron modificados, comentar cambios o detectar posibles problemas antes de hacer el merge.

GitHub facilita bastante este proceso porque muestra las diferencias entre versiones del código, lo que ayuda a revisar modificaciones de forma más clara.

En general tratamos de mantener los Pull Requests relativamente pequeños para que la revisión sea más sencilla.

---

# CI/CD

El proyecto incluye un pipeline básico de **CI/CD (Continuous Integration / Continuous Deployment)** que permite automatizar algunas tareas cuando se realizan cambios en el repositorio.

La idea principal es evitar integrar código que pueda romper el funcionamiento del sistema.

El pipeline se ejecuta automáticamente cuando se realiza un push o un Pull Request en el repositorio.

Entre las tareas que se pueden ejecutar dentro del pipeline se encuentran:

- instalación de dependencias del proyecto
- ejecución de pruebas básicas
- verificación de compilación del proyecto
- validación de estructura del código

Esto permite detectar errores antes de que los cambios se integren completamente en la rama principal.

---

# Deploy del Sistema

El sistema puede desplegarse utilizando una arquitectura web estándar.

El frontend desarrollado en **React** puede desplegarse como una aplicación web estática en un servicio de hosting o plataforma cloud.

El backend desarrollado con **Node.js y Express** puede ejecutarse en un servidor que permita correr aplicaciones JavaScript.

La base de datos se encuentra alojada en **Supabase**, que utiliza **PostgreSQL** como motor de base de datos y proporciona una infraestructura cloud administrada.

Una vez desplegados estos componentes, el frontend se comunica con el backend mediante una API y el backend se conecta a la base de datos para gestionar la información de los proyectos.

---

# Integraciones externas

El sistema también utiliza algunos servicios externos que forman parte de la arquitectura general del proyecto.

Entre ellos se encuentra:

**Supabase**
Utilizado como plataforma de base de datos basada en PostgreSQL.

**Servicio de Inteligencia Artificial en la nube**
Utilizado para analizar indicadores de proyectos y ayudar a detectar posibles riesgos de forma temprana.

Estos servicios permiten simplificar la infraestructura del sistema y concentrar el desarrollo principalmente en la lógica de la aplicación.

---

# Problemas frecuentes

Durante el desarrollo del proyecto algunos problemas comunes que pueden aparecer incluyen:

**Dependencias no instaladas**

Si el proyecto no inicia correctamente, normalmente es necesario verificar que las dependencias del frontend o backend estén instaladas.

**Problemas de conexión con la base de datos**

Si el backend no puede conectarse a Supabase, es necesario revisar las credenciales o las variables de entorno utilizadas para la conexión.

**Errores de compilación en React**

En algunos casos errores de sintaxis o dependencias faltantes pueden impedir que el frontend compile correctamente.

Generalmente revisar los mensajes de error en la consola permite identificar el problema con relativa facilidad.

---

Esta sección de la wiki busca documentar de forma general cómo se organiza el desarrollo del proyecto y cómo se integran los cambios dentro del repositorio.
