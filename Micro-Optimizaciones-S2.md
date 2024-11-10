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


#### Uso de Cache & Local Storage