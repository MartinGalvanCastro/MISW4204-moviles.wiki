## Operaciones de I/O

Para las operaciones de I/O que se realizaban dentro de las corrutinas en los `ViewModel`. Pasamos a especificarles el contexto de la corrutina, por lo que cada una cuenta con el mejor `Dispatcher` para la situación. En los casos donde se tiene que consultar al repositorio para una fuente de datos, se usa el `Dispatcher.IO`, y en los escenarios donde ocurran computaciones pesadas, como puede ser un filtrado, usamos `Dispatcher.Default`
 
![image](https://github.com/user-attachments/assets/3ac68d30-b979-49a5-bf07-92bcf48ff289)


Adicionalmente, dejamos de lado la actualización directa de los `MutableStateFlow` mediante el acceso al `.value`, y pasamos a usar la función de `.update`. Con esto aseguramos que las actualizaciones son atómicas y que no vamos a encontrar algún problema de condiciones de carrera en acceso a los datos.

## Interfaces Gráficas

### Vistas de Listar

En estas vistas encontramos operaciones redundantes, como se puede ver del código mostrado, se está filtrando dos veces la misma información, primero en el view model cuando se ejecuta el efecto que depende del texto, y segundo cuando se obtiene la varialbe filteredAlbums

![image](https://github.com/user-attachments/assets/0b1cb4be-36c0-4b24-96fd-dd399639e576)

Otra optimización que se realizó fue el uso de las funciones `remember` y `derivedStateOf` para hacer memoization de ciertas funciones y variables. 

Ejemplo de esto se puede ver al momento de crear los ítems de lista o de grid, en donde hacemos memoization de la función de navegación, entonces esta solo va a cambiar si el navController que se inyecta cambia,  y los gridItems van a cambiar de manera eficiente cuando el arreglo de `albums` cambie

![image](https://github.com/user-attachments/assets/9ccf495d-c49e-4cd7-841e-c1c73e579bbd)

### Vistas de Detalle

En las vistas de detalle, primero se refactorizo la lógica para determinar si se debe mostrar una sección específica del contenido. Para esto se aprovechó de las tecnicas de Memoization, como se puede ver en el siguiente ejemplo:
![image](https://github.com/user-attachments/assets/581dfd41-c871-40f5-90a6-fcd3eab46383)


### Componentes:

Para los componentes, nos centramos en componentes que dependieran de un llamado de red para mostrar algo como los son componentes de imágenes, y los componentes que renderizan una lista de items.

#### ArtistSection

En este componente, antes se hacía uso de un `forEachIndexed` para renderizar los items dentro de un componente `Row`, refactorizamos este codigo para hacer uso del componente `LazyRow` y usar la función `itemsIndexed` para lograr el mismo comportamiento pero reduciendo el costo en memoria. Adicionalmente, se define para cada ítem un Key, para poder identificar cambios en elementos específicos y de esta manera actualizarlos de manera eficiente

![image](https://github.com/user-attachments/assets/55fa905a-e57f-4a6b-99e1-01adf95527c2)

#### CancionesSection
En este componente, antes se hacía uso de un `forEach` para renderizar la lista de canciones, ahora se usa un `LazyColum` con la función de `items` para hacerlo de manera eficiente en memoria:

![image](https://github.com/user-attachments/assets/829756d5-e320-4a53-9cae-011bed0264ad)

#### ComentariosSection
En este componente, antes se hacía uso de un `forEach` para renderizar cada comentario, ahora se usa un `LazyColum` con la función de `items` para hacerlo de manera eficiente en memoria:

![image](https://github.com/user-attachments/assets/8baefe11-b6d2-459f-aa4d-243af02ea20f)


#### ImageAndText
En este componente, primero se aplicó una técnica de Memoization para algunas variables estáticas haciendo uso de la función `remember`. Adicional a esto, hacemos uso del Cahcing de la librería `Coil3` para hacer Caching the las imágenes que se necesitan mostrar, además de usar la función `rememberAsyncImagePainter` para cachear la imagen por default en caso de que algún llamado de red falle 

![image](https://github.com/user-attachments/assets/a9e4687e-f688-43f8-b5ff-180fe2763a2d)


#### ListItemValue
En este componente, antes se hacía uso de un `forEach` para renderizar cada item de la lista, ahora se usa un `LazyColumn` con la función de `items` para hacerlo de manera eficiente en memoria:

![image](https://github.com/user-attachments/assets/cf7c0797-5611-48fb-80a8-bc8d1531fb95)



#### Uso de Cache & Local Storage