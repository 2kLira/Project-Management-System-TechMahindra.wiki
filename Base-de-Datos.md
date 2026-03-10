
---

# ¿Cómo funciona el sistema?

El sistema funciona como una plataforma centralizada para la gestión de proyectos.  
Los usuarios ingresan al sistema mediante un inicio de sesión y acceden a un dashboard donde se visualizan los proyectos activos.

Cada proyecto cuenta con información relevante como descripción, equipo asignado, fechas importantes, estado del avance y entregables.  
El sistema utiliza un modelo visual de semáforo para indicar el estado de cada proyecto, permitiendo identificar rápidamente si un proyecto se encuentra en tiempo, en riesgo o en estado crítico.

A través de esta estructura, los responsables pueden monitorear el progreso de los proyectos y tomar decisiones de seguimiento cuando sea necesario.

---

# ¿Cómo lo ejecuto localmente?

El sistema puede ejecutarse localmente instalando las dependencias del proyecto y ejecutando el frontend y el backend.

Primero se deben instalar las dependencias necesarias del proyecto. Posteriormente se ejecuta el backend para iniciar el servidor de la aplicación y después se ejecuta el frontend para iniciar la interfaz web.

Una vez que ambos componentes están en ejecución, el sistema puede abrirse desde el navegador accediendo a la dirección local correspondiente, lo que permite visualizar el dashboard y navegar entre los diferentes proyectos.

---

# ¿Cómo despliego el sistema?

El sistema puede desplegarse en una arquitectura web estándar utilizando un servicio de hosting o una plataforma cloud.

El backend puede desplegarse en un servidor que ejecute Node.js, mientras que el frontend puede desplegarse como una aplicación web estática o mediante servicios especializados de despliegue para aplicaciones React.

La base de datos PostgreSQL puede alojarse en un servicio administrado o en un servidor dedicado.  
Una vez configurados estos componentes, el frontend se conecta al backend y este a su vez se conecta a la base de datos para gestionar la información de los proyectos.

---

# ¿Por qué se tomaron ciertas decisiones?

Se decidió utilizar **React** para el frontend debido a su enfoque basado en componentes, lo cual facilita la construcción de interfaces dinámicas y reutilizables como dashboards y módulos de gestión.

Para el backend se eligió **Express.js** porque permite desarrollar APIs de forma ligera y estructurada, facilitando la organización de la lógica del sistema.

La base de datos seleccionada fue **PostgreSQL** debido a su estabilidad, robustez y capacidad para manejar relaciones entre entidades como usuarios, proyectos y tareas.

La arquitectura separada en frontend, backend y base de datos permite que el sistema sea más fácil de mantener, escalar y modificar en el futuro.

---

# ¿Cómo soluciono errores comunes?

Algunos problemas comunes pueden estar relacionados con la instalación de dependencias, la configuración del entorno o la conexión con la base de datos.

Si el sistema no inicia correctamente, es importante verificar que todas las dependencias del proyecto estén instaladas y que el entorno de ejecución esté configurado correctamente.

También es necesario confirmar que la base de datos esté activa y que los parámetros de conexión estén configurados adecuadamente.  
En caso de problemas de ejecución del servidor o de la interfaz web, reiniciar los servicios o revisar los mensajes de error del sistema suele permitir identificar la causa del problema.

---
