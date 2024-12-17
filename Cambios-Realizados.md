## Multiple Login

### **Realizado por**
- Ramón Gavira Sánchez
- Daniel Fernández Caballero

### **Descripción**

El login múltiple tiene como objetivo facilitar a los usuarios el acceso a UvlHub, permitiendo tanto el inicio de sesión como el registro mediante servicios de autenticación externos. En las interfaces de inicio de sesión y registro, se incluyen tres botones que corresponden a los siguientes proveedores: **Google**, **GitHub** y **ORCID**. Al hacer clic en cualquiera de estos botones, el usuario es redirigido al servicio correspondiente para completar la autenticación, simplificando así el acceso a la plataforma.

---

### **Consideraciones para poder probarlo**

Todas las pruebas deben realizarse en el [entorno de producción](https://tortilla-hub-production.onrender.com), ya que la aplicación OAuth de GitHub únicamente permite redirecciones hacia una URL específica. Además, ORCID requiere que las solicitudes se realicen a través de servicios HTTPS. Debido a estas dos restricciones, el Work Item de Multiple Login solo puede probarse correctamente en el entorno de producción.

---

**Pruebas de Interfaz**

Para probar los tests con Selenium, habrá que definir las variables de entorno `CREDENTIALS_USERNAME` y `CREDENTIALS_PASSWORD` con los datos presentes en este repositorio privado.Sin estas configuraciones, las pruebas fallarán, ya que están diseñadas para trabajar con una cuenta de prueba configurada previamente.

[Enlace al Repositorio](https://github.com/rgavira123/claves-tortilla-hub/blob/main/claves.txt)

---

## Discord Bot Integration

### **Realizado por**
- Ramón Gavira Sánchez
- Daniel Fernández Caballero

### **Descripción**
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


De este modo, los usuarios pueden acceder a **toda la funcionalidad clave** de la plataforma web sin salir de Discord, mejorando la accesibilidad y la experiencia del usuario.

---
### **Consideraciones para poder probarlo**

Para verificar este Work Item fue necesario disponer de datos de prueba, es por ello que siguiendo el Doble despliegue en Render, se utilizó el servidor de desarrollo con datos de prueba, y solamente funciona si este servidor está activo, ya que se despliegan a la vez en Render.

Se podría haber configurado en el servidor de producción, pero al no tener datos, el bot no mostraba datos relevantes.

- **Servidor de Desarrollo**: [Enlace](https://tortilla-hub-development.onrender.com)  
- **Ver también**: [Doble Despliegue Render](./Integración-y-despliegue-continuo#doble-despliegue-en-render)

---

**Limitaciones de Render**

Somos conscientes de las **limitaciones** inherentes a Render, como los periodos de inactividad donde la página no carga si no se realiza una petición previa. Por ello, es fundamental:

1. **Forzar la carga de la página** antes de probar cualquier funcionalidad.  
   - Esto puede llevar un tiempo considerable debido a los recursos del servidor en Render.

2. **Invitar el Bot a un Servidor**:  
   - En la **sidebar** de la página web siempre se encuentra disponible el botón para **invitar al bot de Discord** a un servidor.

**Pruebas de Interfaz**

Para probar los tests con Selenium, habrá que definir las variables de entorno `CREDENTIALS_USERNAME` y `CREDENTIALS_PASSWORD` con los datos presentes en este repositorio privado. Si no se utilizan estos datos las pruebas fallarán, esto se debe a que están preparadas para que exista una cuenta de discord asociada y un canal en el que probar los comandos.

[Enlace al Repositorio](https://github.com/rgavira123/claves-tortilla-hub/blob/main/claves.txt)

---

Al probar el bot en Discord, siempre se debe tener en cuenta la dependencia de la página web. Si el servidor no está activo, los datos no estarán disponibles y, por lo tanto, las funcionalidades del bot no podrán ser evaluadas correctamente. Al igual que si probamos los tests y no hemos configurado nuestro `.env` con las claves que se indican tampoco podrán ser evaluadas correctamente.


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