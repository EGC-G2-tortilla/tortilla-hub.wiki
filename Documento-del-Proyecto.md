# Indicadores del Proyecto

| Miembro del equipo     |  Horas |  Commits | LoC | Test | Issues | Work Item|
| ---      | ---       | ---       | ---  | --- | --- | ---- |
| [Barcia Jiménez, Manuel Francisco](https://github.com/manbarjim2) | 36 | 22 | YY | 12 (junto a Alberto) | 10 | FM-Fact-Label, View-user-profile |
| [Carmona Sicre, Alberto](https://github.com/albcarsic) | 24 | 16 | YY | 12 (junto a Manuel) | 8 | FM-Fact-Label, View-user-profile |
| [Fernandez Caballero, Daniel](https://github.com/DaniFdezCab) | 35 horas y 40 minutos | 27<sup>[1]</sup><br>28<sup>[2]</sup> | 848<sup>[1]</sup><br>1285<sup>[2]</sup> | 20 juntos<sup>[3]<br></sup> 9 solos | 8 creadas<br>16 asignadas | Multiple Login, Discord Bot Integration |
| [Gavira Sánchez, Ramón](https://github.com/rgavira123) | 37 horas y 25 minutos | 38<sup>[1]</sup><br>32<sup>[2]</sup> | 1498<sup>[1]</sup><br>1874<sup>[2]</sup> |20 juntos<sup>[3]<br></sup> 13 solos | 16 creadas<br>22 asignadas | Multiple Login, Discord Bot Integration |
| [Pulido Cifuentes, Rafael](https://github.com/rafpulcif) | 45 | 23 | 1487 | 12 | 19 | Upload from GitHub or ZIP, Download All Datasets |
| [Ruiz Lopez, Daniel](https://github.com/Danielruizlopezcc) | 45.5 | 21 | 2702 | 11 | 20 | Upload from GitHub or ZIP, Download All Datasets |
| **TOTAL** | 223 horas <br>40 minutos | 55<sup>[1]</sup>, 49<sup>[2]</sup> | 4846<sup>[1]</sup>, 5861<sup>[2]</sup> | 89 | 57 creadas | - |

Los miembros del grupo nos pusimos de acuerdo en emplear Clockify, una herramienta que hemos usado a la hora de medir el tiempo que hemos dedicado al proyecto. [Cambiar con el acuerdo del clocky y poner, ver en el acta](./Diario-del-Equipo#acta-2024-01)

[1]: Datos según el workflow de estadísticas del repositorio
[2]: Datos según _Insights_ de GitHub
[3]: Realizado por la pareja (Ramón Gavira, Daniel Fernández)

---

# Integración con otros equipos
Se ha integrado con el equipo de tortilla-hub-1, hemos trabajado en un repositorio común de forma de atacábamos a los posibles problemas como un único grupo, aunque cada grupo tuviera gestiones diferentes.
- [Tortilla-hub-1](https://github.com/EGC-G2-tortilla/tortilla-hub/): integración completa en un único repositorio.

# Resumen ejecutivo
El proyecto Tortilla Hub, desarrollado por los equipos Tortilla Hub 1 y 2, es una iniciativa colaborativa destinada a mejorar y expandir las capacidades de la plataforma uvlhub.io, consolidándola como un recurso avanzado para la gestión de modelos UVL y alineándola con los principios de la ciencia abierta. Este esfuerzo conjunto ha permitido implementar nuevas funcionalidades clave que optimizan la experiencia del usuario y amplían las posibilidades de integración con herramientas externas, transformando significativamente el alcance y la funcionalidad del sistema. 

Los cambios realizados respecto al proyecto original consisten en la implementación de seis nuevas funcionalidades que incluyen el desarrollo de nuevas vistas y pantallas que presentan información detallada y relevante para los usuarios, optimizadas para mostrar datos útiles en tiempo real y mejorar la interacción con el sistema. Además, se añadió un sistema de integración con bots externos que automatizan procesos y enriquecen las funcionalidades, fortaleciendo la capacidad del sistema para operar en contextos dinámicos. Otra mejora significativa es la implementación de herramientas avanzadas para gestionar el acceso a modelos existentes, permitiendo controlar de manera precisa quién puede editar, visualizar o gestionar estos modelos, lo que asegura una colaboración más segura y eficiente entre los usuarios. Asimismo, se optimizó la edición de modelos UVL con herramientas que facilitan la modificación, exportación y sincronización de datos en diferentes formatos, incrementando la flexibilidad del sistema. Entre las mejoras destacadas, el proyecto también incorpora interoperabilidad con aplicaciones externas como Zenodo, permitiendo la exportación y publicación directa de modelos en plataformas de ciencia abierta, ampliando el alcance del sistema más allá de su entorno original. 

Por último, se realizaron avances en la documentación y trazabilidad del proyecto, con guías detalladas en la sección de `/docs` para garantizar que los usuarios puedan comprender y aprovechar eficazmente las nuevas funcionalidades. En conjunto, el proyecto Tortilla Hub se posiciona como una herramienta esencial para la gestión y publicación de modelos UVL, aportando soluciones innovadoras, mejorando la experiencia del usuario e integrando principios de sostenibilidad y ciencia abierta, lo que refuerza su impacto en el ecosistema tecnológico y científico.


# Descripción del sistema

UVLHub es un repositorio científico diseñado para centralizar y gestionar datasets de diversos dominios, desde datos genómicos hasta series temporales y geoespaciales. Este sistema sigue los principios de Ciencia Abierta, promoviendo la transparencia, reproducibilidad y colaboración científica.

#### _Cambios realizados_
En la siguiente sección se documentan las nuevas funcionalidades.

1. [Multiple Login](./Cambios-Realizados#multiple-login)
2. [Discord Bot Integration](./Cambios-Realizados#discord-bot-integration)
3. [Descarga de todos los modelos y sus conversiones](./Cambios-Realizados#descarga-de-todos-los-modelos-y-sus-conversiones)  
4. [Subida de modelos a dataset desde archivo ZIP](./Cambios-Realizados#subida-de-modelos-a-dataset-desde-archivo-zip)  
5. [Subida de modelos a dataset desde repositorio GitHub](./Cambios-Realizados#subida-de-modelos-a-dataset-desde-repositorio-github)  
6. [Ver el perfil y sus datasets de otro usuario](./Cambios-Realizados#ver-el-perfil-y-sus-datasets-de-otro-usuario)  
7. [FM-Fact-Label de modelos y dataset](./Cambios-Realizados#fm-fact-label-de-modelos-y-dataset)

#### _Integración y despliegue continuo_
En la siguiente sección se documentan los cambios del equipo en términos de integración y despliegue continuo

- [Workflow Daily Dependency Check and Graph Generation](./Integración-y-despliegue-continuo#workflow-daily-dependency-check-and-graph-generation)

# Visión global del proceso de desarrollo

El desarrollo de UVLHub se estructuró en tres fases principales:

1. Análisis y Diseño:

- Identificación de problemas clave en la gestión de datasets mediante un análisis detallado de casos de uso.
- Definición de los requerimientos del sistema basados en principios de Ciencia Abierta.
- Diseño de la arquitectura modular para garantizar la extensibilidad y la eficiencia del sistema.

2. Implementación:

- Capa de autenticación: Desarrollo de un sistema robusto que permite a los usuarios registrarse y acceder al sistema de manera segura.
- Subida y gestión de datasets: Implementación de herramientas que permiten cargar, almacenar y gestionar datos con integridad.
- Visualización y análisis: Creación de gráficos interactivos y herramientas analíticas para explorar los datos almacenados.

3. Pruebas y Despliegue:

- Realización de pruebas unitarias y funcionales para garantizar la calidad del sistema.
- Ajustes en la configuración para optimizar el desempeño y la experiencia del usuario.
- Documentación detallada para facilitar la instalación, uso y mantenimiento del sistema.
# Entorno de desarrollo

El entorno de desarrollo consistió en herramientas y plataformas seleccionadas por su versatilidad y compatibilidad con los objetivos del proyecto:

- Editor de Código: Visual Studio Code fue el entorno estándar utilizado por todo el equipo, ofreciendo extensiones útiles para el desarrollo en Python y Django.
- Control de Versiones: GitHub se utilizó para gestionar el código y facilitar la colaboración entre los miembros del equipo.
- Framework: Django proporcionó una estructura eficiente para el desarrollo del backend, aprovechando su capacidad para gestionar bases de datos y solicitudes HTTP de manera integral.
- Bases de Datos: Se utilizó MariaDB por su robustez y capacidad para manejar datos complejos y de gran volumen.

# Ejercicio de propuesta de cambio

Actualmente, en la página de inicio de sesión, se puede observar una buena distribución de los elementos visuales (botones, formularios, títulos...), en cambio, el equipo ha detectado que esto no se mantiene consistente en la pantalla homóloga de registro. El cambio que se propone desde Tortilla-Hub-2, es la corrección de la estructura visual de la pantalla mencionada.

Para llevar a cabo este cambio, el equipo demostrará una correcta gestión de la configuración del proyecto, de acuerdo con lo establecido en el Acta fundacional, reflejando el proceso real seguido a lo largo del desarrollo del proyecto. Todos los miembros estarán involucrados en diferentes tareas que garantizarán la correcta implementación del cambio propuesto. 

# Conclusiones y trabajo futuro
UVLHub representa un avance significativo en la gestión de datasets científicos. Sin embargo, el proyecto identificó áreas de mejora que servirán como base para futuros desarrollos:

1. Automatización del análisis de datos: Incorporar herramientas que permitan realizar análisis estadísticos básicos directamente en la plataforma.
2. Ampliación del soporte para tipos de datos: Incluir formatos específicos como datos multimedia, simulaciones y series temporales más complejas.
3. Integración con plataformas externas: Conectar UVLHub con otros repositorios y herramientas científicas para mejorar la interoperabilidad.
4. Optimización del sistema de búsqueda: Mejorar la velocidad y precisión del motor de búsqueda para manejar grandes volúmenes de datos.

Este enfoque asegura que UVLHub siga evolucionando como una herramienta líder en el ámbito de la Ciencia Abierta.