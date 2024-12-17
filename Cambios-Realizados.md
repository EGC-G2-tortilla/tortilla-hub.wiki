## Multiple Login

### **Realizado por**:
- Ramón Gavira Sánchez
- Daniel Fernández Caballero

### **Descripción:**

### **Consideraciones para poder probarlo:**

## Discord Bot Integration

### **Realizado por**:
- Ramón Gavira Sánchez
- Daniel Fernández Caballero

### **Descripción:**
El bot de Discord tiene como objetivo **simular las funcionalidades de la página principal de UVLHUB** dentro de un servidor de Discord. Ofrece una interfaz accesible mediante **comandos slash**, permitiendo a los usuarios interactuar con los datos y servicios de UVLHUB directamente desde Discord.

---

**Principales Funcionalidades**

1. **Consulta de Estadísticas**:
   - Muestra estadísticas sobre **descargas y vistas** de datasets y modelos de características.
   - Ejemplo: `/total_dataset_downloads` devuelve el total de descargas de datasets.

2. **Exploración Interactiva de Datasets**:
   - Permite **navegar** entre datasets con botones interactivos (`Anterior`, `Siguiente`, `Descargar`, etc.).
   - Facilita el acceso rápido a detalles y opciones de descarga.

3. **Listado de Autores Más Populares**:
   - Genera un listado de los autores más destacados en función de las descargas.
   - Ejemplo: `/most_popular_authors` devuelve autores ordenados por popularidad.

4. **Comando de Ayuda**:
   - El comando `/help` organiza y muestra todas las funcionalidades disponibles del bot.
   - Categoriza los comandos para que sean más fáciles de entender y usar.

---

**¿Qué Simula?**
El bot replica las **principales características** de la homepage de UVLHUB:
- Consulta de datos y estadísticas.
- Visualización de información ordenada y categorizada.
- Interactividad mediante botones y navegación.

De este modo, los usuarios pueden acceder a **toda la funcionalidad clave** de la plataforma web sin salir de Discord, mejorando la accesibilidad y la experiencia del usuario.


### **Consideraciones para poder probarlo:**


## Descarga de todos los modelos y sus conversiones

Esta implementación ofrece al usuario, incluso sin haber iniciado sesión, la posibilidad de descargar todos los modelos de los datasets presentes en el sistema además de, para cada modelo, una versión convertida a Glencoe, CNF y SPLOT. Esto facilita la tarea de descarga al evitar que el usuario tenga que ir dataset por dataset convirtiendo y descargando cada modelo.


## Subida de modelos a dataset desde archivo ZIP
Esta funcionalidad ofrece al usuario al posibilidad de añadir uno o varios modelos en formato UVL a los diferentes datasets desde un archivo comprimido. Esta funcionalidad solo se permite en usuarios autenticados para evitar el manejo malicioso de datasets. 

## Subida de modelos a dataset desde repositorio GitHub
Esta funcionalidad ofrece al usuario la posibiliad de introducir el .git de un repositorio público, del cual podrá seleccionar uno o varios modelos UVL presentes en el mismo. Esta funcionalidad solo se permite en usuarios autenticados para evitar el manejo malicioso de datasets. Además permite al usuario el almacenamiento y subida de modelos a gran escala.

## Ver el perfil y sus datasets de otro usuario
Esta permite que al clickar en el nombre de un usuario accedamos a su perfil, en este perfil apareceran sus datos y los datasets subidos por ese usuario. Además se ha implementado la paginación entre los datasets.

## FM-Fact-Label de modelos y dataset
Esta funcionalidad se aplica a la hora de en la pestaña de la información de un dataset aparezcan en un desplegable las Fm-Fact-Label de cada modelos las cuales se calculan automáticamente. También aparecen las Fm-Fact-Label del dataset.