# Tech Mahindra – Project Management System

## Equipo
**TechVision Solutions**

| Nombre | Matrícula |
|---|---|
| Roberto Diego Peiro Loera | A00839309 |
| Patricio Flores García | A00837334 |
| Enrique Antonio Pires Rodríguez | A01424547 |
| Mario Eduardo Burgos Castro | A00838607 |
| Guillermo Lira Sánchez | A00838139 |

---

## Objetivo del Sistema

Diseñar un **Sistema de Gestión de Proyectos** estructurado y centralizado para el monitoreo, control y supervisión interna de proyectos dentro de **Tech Mahindra**.

La plataforma busca mejorar la claridad operativa, el control administrativo y la visibilidad en tiempo real del estado de los proyectos.

---

## Problema

La gestión simultánea de múltiples proyectos dentro de la organización genera varios problemas operativos:

- Visibilidad limitada del estado real de los proyectos
- Retrasos en entregables
- Identificación tardía de riesgos
- Monitoreo ineficiente
- Supervisión fragmentada entre responsables y áreas

Estas situaciones reducen la eficiencia operativa y dificultan la toma de decisiones estratégicas.

---

## Solución Propuesta

Se propone el desarrollo de un **Sistema Web de Gestión de Proyectos** que centralice la información relevante de cada proyecto y facilite su seguimiento de forma clara, estructurada y visual.

El sistema contempla los siguientes componentes principales:

### 1. Acceso Seguro
Inicio de sesión mediante autenticación basada en credenciales para garantizar acceso controlado a la información.

### 2. Dashboard Central
Vista general de los proyectos activos con indicadores clave de estado, avance y seguimiento.

### 3. Sistema de Clasificación de Estado
Monitoreo visual mediante semáforo:

| Estado | Significado |
|---|---|
|  Verde | Proyecto en tiempo |
|  Amarillo | Proyecto en riesgo |
|  Rojo | Proyecto crítico |

Este esquema permite identificar de forma inmediata la salud general de cada proyecto.

### 4. Monitoreo de Fechas Límite
Sistema de alertas para tareas y entregables próximos a vencer o vencidos.

### 5. Módulo de Detalle del Proyecto
Cada proyecto puede incluir:

- Descripción
- Equipo asignado
- Línea de tiempo
- Estado del presupuesto
- Nivel de avance
- Entregables parciales

---

## Requerimientos Considerados

Durante la fase actual del proyecto se trabajó en:

- Requerimientos funcionales
- Requerimientos no funcionales
- Vista general de la arquitectura del sistema
- Mockups de UI (Login y Dashboard)
- Wireframes
- Prototipo inicial en HTML/CSS
- Estructura del repositorio

---

## Stack Tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | React |
| Backend | Express.js |
| Base de datos | PostgreSQL |

---

## Alcance de la Fase 1

La primera fase del proyecto contempla:

- Definición conceptual del sistema
- Estructuración de requerimientos
- Prototipado de interfaces
- Configuración inicial del repositorio

**Importante:** esta etapa corresponde a un **prototipo funcional inicial**, por lo que todavía **no contempla despliegue a producción**.

---

## ¿Cómo funciona el sistema?

El flujo general del sistema es el siguiente:

1. El usuario inicia sesión con sus credenciales.
2. El sistema valida la autenticación en el backend.
3. Una vez dentro, el usuario accede al dashboard principal.
4. El dashboard muestra los proyectos activos y sus indicadores de estado.
5. El usuario puede seleccionar un proyecto para revisar su información detallada.
6. El sistema permite monitorear avances, fechas límite, entregables y estado general.

En esta etapa, el sistema está orientado a centralizar la información del proyecto y hacer más clara su supervisión.

---

## ¿Cómo ejecutar el sistema localmente?

> Estas instrucciones pueden ajustarse según la estructura final del repositorio. Se presentan como base formal para el wiki técnico.

### 1. Clonar el repositorio

```bash
git clone https://github.com/2kLira/Project-Management-System-TechMahindra
---
```

## Plan de Proyecto y Documento de Requerimientos

Plan de Pruebas  
https://docs.google.com/document/d/1xS40M7Bbykmf3WY88Rx_C7ULIJbEWnXWg2FPkgzDUuA/edit?tab=t.0  

Documento de Administración  
https://docs.google.com/document/d/1QnhQOD2MY3egkMplY7OGg5I2mqk3cotl_Y8lFvnvPAk/edit?usp=sharing  

Documento SRS  
https://docs.google.com/document/d/1q0suL3sIyVnFmyvDb8CXy2_ZpmI6thqmAuCOivzd8iQ/edit?usp=sharing  