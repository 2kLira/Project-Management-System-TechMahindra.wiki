Durante el desarrollo del sistema tuvimos que tomar varias decisiones sobre qué tecnologías usar. Algunas estaban condicionadas por la clase y otras fueron decisiones del equipo según lo que nos parecía más viable para el proyecto.

No buscamos necesariamente la arquitectura más compleja o avanzada, sino algo que pudiéramos implementar correctamente dentro del tiempo del proyecto.

---

## Frontend con React

Para la interfaz del sistema utilizamos **React**.

Principalmente porque es el framework que ya habíamos utilizado en otros proyectos de la carrera y el que mejor manejamos dentro del equipo. También en la clase se nos sugirió trabajar con React para aplicaciones web.

Otra razón es que el sistema que estamos construyendo es básicamente un **dashboard de gestión de proyectos**, y React facilita mucho construir interfaces modulares con componentes reutilizables (por ejemplo tarjetas de proyectos, tablas, indicadores, etc).

Además la integración con APIs REST es bastante directa, lo cual simplifica la comunicación con el backend.

---

## Backend con Express.js

El backend se implementó con **Node.js y Express**.

No necesitábamos un framework demasiado pesado porque la lógica del sistema es relativamente clara: autenticación, gestión de proyectos, registro de riesgos y consulta de información para el dashboard.

Express permite crear APIs de forma bastante directa y nos dio suficiente control para estructurar las rutas del sistema.

También ayudó que todo el stack se mantenga en **JavaScript**, lo que evita estar cambiando de lenguaje entre frontend y backend.

---

## Uso de Supabase como base de datos

La base de datos del sistema está alojada en **Supabase**, que utiliza **PostgreSQL**.

Decidimos usar Supabase principalmente porque nos permite trabajar con PostgreSQL sin tener que configurar manualmente un servidor de base de datos.

En proyectos anteriores nos había pasado que configurar la base de datos en servidores propios consumía bastante tiempo, especialmente con temas de conexión, seguridad o migraciones.

Supabase ya incluye varias herramientas útiles como:

- administración de tablas
- APIs automáticas
- autenticación integrada
- hosting en cloud

Eso simplificó bastante la parte de infraestructura para el proyecto.

---

## Uso de inteligencia artificial en la nube

Para el análisis de riesgo de los proyectos decidimos integrar un **servicio de inteligencia artificial en la nube**.

La intención es utilizar la IA para detectar posibles problemas en los proyectos antes de que se vuelvan críticos. Por ejemplo cuando el avance real empieza a desviarse demasiado del avance esperado o cuando se acumulan riesgos registrados.

El backend envía ciertos indicadores del proyecto al servicio de análisis y recibe una clasificación de riesgo.

Con base en ese resultado el sistema puede actualizar el **estado del proyecto y el semáforo (verde, amarillo o rojo)** que se muestra en el dashboard.

Decidimos usar un servicio en la nube porque implementar y entrenar un modelo propio dentro del proyecto hubiera sido demasiado complejo para el alcance actual del sistema.