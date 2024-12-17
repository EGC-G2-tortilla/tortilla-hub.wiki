# Miembros del grupo:
- [Barcia Jiménez, Manuel Francisco](https://github.com/manbarjim2)
- [Carmona Sicre, Alberto](https://github.com/albcarsic)
- [Fernandez Caballero, Daniel](https://github.com/DaniFdezCab)
- [Gavira Sánchez,Ramón](https://github.com/rgavira123)
- [Pulido Cifuentes, Rafael](https://github.com/rafpulcif)
- [Ruiz Lopez, Daniel](https://github.com/Danielruizlopezcc)

# Resumen de total de reuniones empleadas en el equipo
- Total de reuniones: 6
- Total de reuniones presenciales: 4
- Total de reuniones virtuales: 2
- Total de tiempo empleado en reuniones presenciales: 5 horas
- Total de tiempo empleado en reuniones virtuales: 2 horas
## ACTA 2024-01
- **Asistentes**:
    - Daniel Fernández Caballero
    - Ramón Gavira Sánchez
    - Daniel Ruiz López
    - Rafael Pulido Cifuentes
    - Alberto Carmona Sicre
    - Manuel Francisco Barcia Jiménez
- **Fecha**: 24/10/2024

**Acuerdos tomados**

- **Acuerdo 01-01**: Metodología de trabajo

    - Puesta en común de lo establecido en el acta fundacional, creamos un compromiso como equipo y elegimos todos los Work Item (WI) que se elaborarán como mínimo en el proyecto. Utilizaremos la metodología de Pair Programming adaptada a los medios que tenemos disponibles. Se eligieron 2 WIs por pareja con dificultad equilibrada (1H+1L o 2M) que serán desarrollados de manera conjunta y equitativa por ambos miembros de la pareja. Usaremos Clockify para la imputación de horas.

## ACTA 2024-02
- **Asistentes**:
    - Daniel Fernández Caballero
    - Ramón Gavira Sánchez
    - Daniel Ruiz López
    - Rafael Pulido Cifuentes
    - Alberto Carmona Sicre
    - Manuel Francisco Barcia Jiménez
- **Fecha**: 28/10/2024

**Acuerdos tomados**

- **Acuerdo 02-01**: Uso de Clockify

    - Se acordó utilizar Clockify para el seguimiento de horas trabajadas en el proyecto. Cada miembro del equipo deberá registrar sus horas diarias y asignarlas a las tareas correspondientes. 
    - Objetivo: Mejorar la gestión del tiempo y la planificación de tareas futuras.

## ACTA 2024-03
- **Asistentes**:
    - Daniel Fernández Caballero
    - Ramón Gavira Sánchez
    - Daniel Ruiz López
    - Rafael Pulido Cifuentes
    - Alberto Carmona Sicre
    - Manuel Francisco Barcia Jiménez
- **Fecha**: 16/11/2024

**Acuerdos tomados**

- **Acuerdo 03-01**: Aumento de CI/CD

    - Se acordó ser más conscientes de la cantidad de CI/CD que se realiza, proponiendo hacer más workflows debido a la diferencia que existía entre los dos grupos de tortilla. 
    - Objetivo: Agregar más workflows útiles y funcionales para mejorar la eficiencia del equipo.

## ACTA 2024-04
- **Asistentes**:
    - Daniel Fernández Caballero
    - Ramón Gavira Sánchez
    - Daniel Ruiz López
    - Rafael Pulido Cifuentes
    - Alberto Carmona Sicre
    - Manuel Francisco Barcia Jiménez
- **Fecha**: 28/11/2024

**Acuerdos tomados**

- **Acuerdo 04-01**: Servidor de Prueba

    - Se acordó establecer un servidor de prueba con datos de prueba para realizar las pruebas necesarias antes de desplegar en producción. 
    - Objetivo: Asegurar la calidad y funcionalidad del software antes de su lanzamiento.

## ACTA 2024-05
- **Asistentes**:
    - Daniel Fernández Caballero
    - Ramón Gavira Sánchez
- **Fecha**: 12/12/2024

**Acuerdos tomados**

- **Acuerdo 05-01**: Rate Limit de Discord

    - Se discutió el problema del rate limit de Discord y se acordó buscar alternativas para evitar superar los límites impuestos. Se encontró la solución de unificar los tests de Selenium de Discord para reducir el número de inicios de sesión en la plataforma. 

    - Objetivo: Mantener la comunicación fluida y evitar interrupciones en el uso de Discord.

- **Acuerdo 05-02**: Tests de Selenium para Multiple Login

    - Se identificó que al iniciar sesión con Google y GitHub se requieren autenticaciones externas que Selenium no puede manejar. Por lo tanto, se decidió que los tests deben llegar como mínimo hasta la redirección de la pantalla de inicio de sesión del servicio correspondiente, siendo el caso de ORCID el único test que permite completar la operación de inicio de sesión y registro sin verificaciones externas. 
    - Objetivo: Asegurar la coherencia entre los distintos tests del Work Item de multiple login.