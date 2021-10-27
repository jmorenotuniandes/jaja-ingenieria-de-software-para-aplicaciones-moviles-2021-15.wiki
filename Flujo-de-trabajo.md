## GitFlow

### Flujo



***
![Flujo de trabajo](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo25/blob/main/wiki-images/gitflow.png)

---
### Repositorios

| Nombre | Ubicación (url/directorio) | Propósito | 
|------------------------|--------------|-----------------|
|jaja-ingenieria-de-software-para-aplicaciones-moviles-2021| https://github.com/jmorenotuniandes/jaja-ingenieria-de-software-para-aplicaciones-moviles-2021-15.git | Repositorio principal del proyecto que contiene las funcionalidades del proyecto Vinilos. | 

---
### Ramas

| Nombre rama | Propósito | 
|------------------------|--------------|
|main | Rama principal del proyecto con el fin de integrar y desplegar en producción el código desarrollado por todos los integrantes. |
|hotfix | Rama que contiene una versión de producción con un error que se desea arreglar urgentemente. Una vez arreglado el error, se incluye el contenido de esta rama en las ramas master y develop para subsanar el error. |
|release | Rama que es copia exacta de Develop, que esta lista o casi lista para ser subida a producción. | 
|develop | Rama que contiene los feature a incluir en un próximo reléase que se enviara a Master. |
|feature/nombre_funcionalidad | Rama que es copia exacta del contenido de develop. El propósito de las feature es desarrollar nuevas funcionalidades del proyecto en un ambiente controlado, de forma tal de que una vez esté listo para agregarse a una futura versión, se agregue a develop. | 

---
### Acuerdos

| Acción | Quién | Cuándo | Dónde |
|------------------------|--------------|-----------------| -----------------|
| Integrar los cambios en la rama “Main”. | Todos los integrantes. | Continuamente durante la etapa de desarrollo. | Repositorio remoto. |
| Comentarios en los commits acorde a las funcionalidades desarrolladas. | Todos los integrantes | En cada commit. | En cada rama creada por el integrante. |
| Crear rama con la siguiente nomenclatura _**feature/historia_usuario_funcionalidad**_ | Todos los integrantes. | Cada semana al iniciar el desarrollo de cada funcionalidad.  | En cada rama creada por el integrante. |