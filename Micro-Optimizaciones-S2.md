El detalle completo de las micro optimizaciones se encuentra en el siguiente PR: https://github.com/MartinGalvanCastro/MISW4204-moviles/pull/72/files

## Operaciones de I/O

Para las operaciones de I/O que se realizaban dentro de las corrutinas en los `ViewModel`. Pasamos a especificarles el contexto de la corrutina, por lo que cada una cuenta con el mejor `Dispatcher` para la situación. En los casos donde se tiene que consultar al repositorio para una fuente de datos, se usa el `Dispatcher.IO`, y en los escenarios donde ocurran computaciones pesadas, como puede ser un filtrado, usamos `Dispatcher.Default`
 
![image](https://github.com/user-attachments/assets/3ac68d30-b979-49a5-bf07-92bcf48ff289)

## ViewModels

- Se abstrajo la lógica de los view models para tener la lógica unificada en una clase abstracta
- Para evitar demasiadas actualizaciones en los `MutableStateFlow`, se unificó el estado en una sola variable tipo `ViewModelState`


## Interfaces Gráficas

Para encontrar las oportunidades de mejora en las interfaces gráficas se usó análisis estático de código con Android Lint en conjunto con `Spotless` además de hacer uso de IA.

### Vistas de Listar

En estas vistas encontramos operaciones redundantes, como se puede ver del código mostrado, se está filtrando dos veces la misma información, primero en el view model cuando se ejecuta el efecto que depende del texto, y segundo cuando se obtiene la varialbe filteredAlbums

![image](https://github.com/user-attachments/assets/0b1cb4be-36c0-4b24-96fd-dd399639e576)

### Mejoras en los Layouts

Otra optimización que se hizo fue el uso de los Lazy Layouts como `LazyColumn` y `LazyRow`, que están optimizadas para el uso de memoria para grandes listas de datos


### Uso de Cache & Local Storage
Se definió el uso de un LRU Cache para almacenar la información más usada por los usuarios. Esto beneficia el desempeño y la experiencia de usuario en general, ya la mayoría de navegación es de una vista de catálogo a una vista de detalle, por lo que en algunas transiciones el caché maneja ya la información actualizada.


### Uso de Memoria
Para reducir el uso de memoria, primero se identificó los usos de los métodos `.map` y `.forEach` y se evaluó en cada caso si estos ciclos se pueden reemplazar con un ciclo `for` indexado. Ejemplo de esto se puede ver en la refactorización que se le hizo al componente `GridLayout`, donde previamente se hacía un `.map` para transformar los datos a un `GridItemProps` y después sé el `LazyVerticalGrid` volvía a iterar sobre los elementos con la función `items` y después de la refactorización ahora se pasa la lista de elementos sin transformar y la función a aplicar como parámetro, y la función `items` itera sobre la colección