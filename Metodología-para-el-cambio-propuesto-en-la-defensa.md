# Fix: Modificar la estructura visual de la pantalla de registro

### **Dificultad**: Low

---

## 1. Definir los requerimientos del cambio

- **Título del Issue**: modificar la estructura visual de la pantalla de registro
- **Descripción**: actualmente, la página de registro no sigue la misma estructura visual que la de la pantalla de inicio de sesión. Se requiere que ambas pantallas tengan un diseño similar para mantener la coherencia visual del sitio web.

- **Criterios de Aceptación**: que siga la misma estructura visual que la pantalla de inicio de sesión.
- **Etiqueta**: N/A
- **Asignado**: X
- **Prioridad**: L Low
- **Fecha Límite**: 18/12/2024 10:30

---

## 2. Pasos para crear un Issue

### 2.1. Clonar el repositorio

```bash
git clone https://github.com/EGC-G2-tortilla/tortilla-hub.git
cd tortilla-hub
```

### 2.2. Crear un nuevo Issue

1. Navegar a la sección **"Issues"** del repositorio en GitHub.
2. Pulsar en **"New Issue"**.
3. Completar el issue siguiendo el formato definido en el archivo de gestión de issues (5.1 del Acta de constitución) y con la información anteriormente mencionada.

---

## 3. Configurar una rama de trabajo

Crear una rama `task/arreglar-visual-signup` a partir de `develop`:

```bash
git checkout -b task/arreglar-visual-signup
```

---

## 4. Implementación

- Desarrollar los cambios requeridos utilizando **Visual Studio Code**.
- Asegurarse de que se han instalado las dependencias necesarias y configurado la base de datos como se indica en el manual de instalación del proyecto.

---

## 5. Subir los cambios a GitHub

Realizar commits atómicos siguiendo las buenas prácticas:

```bash
git add .
git commit -m "fix: Arreglar la estructura visual de la pantalla de registro"
```

**Nota**: También se pueden subir los cambios a traves de la interfaz gráfica de **Visual Studio Code**.

---

## 6. Crear la Pull Request (PR)

La Pull Request debe incluir:

- **Descripción del cambio**: Explicar qué se ha modificado y por qué.
- **Motivación**: Contextualizar por qué el cambio es necesario (nueva funcionalidad, corrección de bug, etc.).
- **Impacto**: Describir las áreas del código que se ven afectadas.
- **Instrucciones**: Indicar si es necesario realizar acciones como migraciones de base de datos o despliegues especiales.

---

## 7. Resolución de problemas en la Pull Request

En caso de que la Pull Request no pase las pruebas o sea rechazada por algún error:

1. Comentar en la Pull Request con los detalles del problema encontrado.
2. Crear un nuevo Issue siguiendo los pasos definidos en el apartado **2.2 Crear un nuevo Issue**.
3. Realizar los ajustes necesarios en el código.
4. Hacer commit de los cambios:

   ```bash
   git add .
   git commit -m "fix: Corrección tras errores en..."
   git push origin task/arreglar-visual-signup
   ```

5. Esperar la nueva revisión y repetir el proceso hasta que la Pull Request sea aprobada.

---

## 8. Fusionar y Documentar el Cambio

Una vez aprobada la Pull Request, fusionar los cambios con la rama `develop` desde la interfaz de **GitHub**:

1. Ir a la Pull Request en la plataforma de GitHub.
2. Pulsar en el botón **"Merge Pull Request"**.
3. Confirmar la acción.

---

## 9. Cerrar el Issue

Una vez que los cambios han sido fusionados con la rama `develop`, cerrar el Issue correspondiente:

1. Navegar a la sección **"Issues"** del repositorio en GitHub.
2. Buscar el Issue creado.
3. Mover el Issue a la columna **"Done"**.
