## Doble Despliegue en Render 

**Realizado por**:
- Ramón Gavira Sánchez
- Daniel Fernández Caballero

**Contexto del cambio**:



**Descripción del cambio**:


**Resultados**:




## Lighthouse Audit


## Workflow Daily Dependency Check and Graph Generation

**Realizado por**:
- Daniel Ruíz López

**Contexto del cambio**: Es la primera vez que trabajábamos con tantas dependencias, lo cual despertó la necesidad de saber cuales podrían ser las posibles causas de errores originados por dependencias del proyecto.


**Descripción del cambio**:
Este workflow asegura que las dependencias del proyecto sean seguras y estén actualizadas. Genera un informe con posibles vulnerabilidades detectadas en las librerías utilizadas, indicando su gravedad y cómo corregirlas. Además, organiza esta información en un reporte claro para que el equipo pueda tomar medidas rápidas y efectivas. También ayuda a visualizar las relaciones entre las dependencias para una mejor comprensión del proyecto y facilita el mantenimiento proactivo, evitando problemas futuros.

**Resultados**: Dos artefactos. El primero consiste en un grafo de dependencias directas e indirectas del repositorio. El segundo consiste en un archivo .md en el cual se registran las dependencias que son vulnerables a nivel de seguridad del repositorio, indicando su severidad y una url que redirige al apartado Security de GitHub.
