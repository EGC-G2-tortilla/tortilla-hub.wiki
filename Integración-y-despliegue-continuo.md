## Doble Despliegue en Render 

**Realizado por**:
- Ramón Gavira Sánchez
- Daniel Fernández Caballero

**Contexto del cambio**:
El equipo se vio en la necesidad de tener datos para probar los Work Item antes de desplegar a una versión en producción. Por tanto se propuso disponer de dos servidores desplegados, uno de pre-producción o desarrollo y otro en producción. En concreto en el servidor de desarrollo se decidió poblar la datos con datos de prueba cada vez que se desplegaba, para que la persona que fusionara a la rama _develop_ pudiera comprobar sus cambios con datos reales, ya que la versión en producción debe estar vacía.


**Descripción del cambio**:
- Se creo un nuevo Docker file `Dockerfile.render-dev` en el que se instalaba el paquete _rosemary_ para poder utilizarlo en el contenedor
- Se creo un nuevo entrypoint `development_render_entrypoint.sh` en el que hacíamos los comandos `seed` y `reset` para asegurarnos de limpiar y llenar la base de datos en cada despliegue

**Resultados**:
#### **Servidor de Producción**  [Acceder al servidor de producción](https://tortilla-hub-production.onrender.com/)
#### **Servidor de Desarrollo**  [Acceder al servidor de desarrollo con datos de prueba](https://tortila-hub-development.onrender.com/)



## Lighthouse Audit

**Realizado por**:  
- Ramón Gavira Sánchez  

**Contexto del cambio**:  
El equipo necesitaba garantizar la **accesibilidad** de la plataforma, además de validar que no existieran regresiones en este aspecto al desplegar cambios en la rama principal (_main_). Para ello, se implementó un proceso automatizado utilizando **Lighthouse**, que genera informes cada vez que se realiza un **merge** a la rama principal (_main_).  

Se decidió que los informes generados debían estar accesibles como **artefactos** dentro del apartado **Actions** de GitHub, facilitando su descarga y análisis.

---

**Descripción del cambio**:  
- Se creó un nuevo **workflow de GitHub Actions** (`lighthouse-audit.yml`) que ejecuta auditorías automatizadas con **Lighthouse**.  
- El workflow realiza los siguientes pasos:  
  1. Ejecuta un script utilizando **Puppeteer** para iniciar sesión en el servidor con credenciales almacenadas como **GitHub Secrets**.  
  2. Analiza las **rutas privadas** primero, estando autenticado.  
  3. Navega a la ruta de **logout** para cerrar sesión.  
  4. Analiza las **rutas públicas**, como las páginas de inicio de sesión y registro.  
- Los resultados de cada auditoría se generan como archivos **HTML** dentro de un directorio `reports/`.  
- Finalmente, los informes se suben como **artefactos** accesibles desde el apartado **Actions** de GitHub.

---

**Resultados**:  
- Los informes generados permiten evaluar las métricas de **accesibilidad** y detectar problemas en las rutas tanto públicas como privadas de la aplicación.  
- Los artefactos son accesibles cada vez que se realiza un **merge** a la rama **main**.  
- Un ejemplo de los informes generados se puede ver en el siguiente repositorio:  
  [Ver informes Lighthouse generados](https://github.com/rgavira123/claves-tortilla-hub/blob/main/lighthouse-reports.zip)


## Workflow Daily Dependency Check and Graph Generation

**Realizado por**:
- Daniel Ruíz López

**Contexto del cambio**: Es la primera vez que trabajábamos con tantas dependencias, lo cual despertó la necesidad de saber cuales podrían ser las posibles causas de errores originados por dependencias del proyecto.


**Descripción del cambio**:
Este workflow asegura que las dependencias del proyecto sean seguras y estén actualizadas. Genera un informe con posibles vulnerabilidades detectadas en las librerías utilizadas, indicando su gravedad y cómo corregirlas. Además, organiza esta información en un reporte claro para que el equipo pueda tomar medidas rápidas y efectivas. También ayuda a visualizar las relaciones entre las dependencias para una mejor comprensión del proyecto y facilita el mantenimiento proactivo, evitando problemas futuros.

**Resultados**: Dos artefactos. El primero consiste en un grafo de dependencias directas e indirectas del repositorio. El segundo consiste en un archivo .md en el cual se registran las dependencias que son vulnerables a nivel de seguridad del repositorio, indicando su severidad y una url que redirige al apartado Security de GitHub.
