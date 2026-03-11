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
