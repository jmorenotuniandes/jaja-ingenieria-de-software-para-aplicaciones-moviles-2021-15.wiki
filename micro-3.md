# Micro Optimizaciones y Optimizaciones de Rendimiento gestión de memoria

En el siguiente documento se encuentran descritas las micro-optimizaciones que se aplicaron al código de la aplicación. Entre los refactors se encuentran actividades como:

## Micro optimizaciones

* Eliminar `imports` sin utilizar
* Eliminar dependencias sin implementar
* Aplicar refactoring sugeridos por el Linter de Android Studio, como eliminar constructores redundantes en la clase NetworkServiceAdapter
* Cambiar nombres de métodos y variables
* Refactorizar asignamiento de variables el los ciclos for

## Refactor para mejorar consumo de memoria, evitar ANR y mejorar accesibilidad

* Implementar co-rutinas para evitar errores ANR
* Validación de respuesta del servidor para evitar excepciones no controladas cuando hay fallas en el servidor
* Carga de datos temporales y carga de datos en background para mejorar la experiencia de usuario

## Resumen de Cambios
[Documento de Refactoring](https://docs.google.com/document/d/1ifzTne4ppGicmSp8I7u7lARrYOzWxO8--byrh_x3ATE/edit?usp=sharing)