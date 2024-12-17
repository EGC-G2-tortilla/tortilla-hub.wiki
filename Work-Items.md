## Multiple Login


## Discord Bot Integration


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