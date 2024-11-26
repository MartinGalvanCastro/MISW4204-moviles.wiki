## Diagrama Paquetes:
![image](https://github.com/user-attachments/assets/ee1cff3d-40b2-4fc7-b976-58999d5498bb)


## Diagrama Arquitectura:

![Diagrama en blanco - Página 1 (2)](https://github.com/user-attachments/assets/3da5f255-85bc-4434-8308-4b2be11cbc33)


## Diagrama Clases
![Diagrama en blanco - Página 3](https://github.com/user-attachments/assets/aa0acc64-cc8b-4fd4-afc5-99fea86ab799)



El diseño de la arquitectura sigue el patrón **MVVM (Model-View-ViewModel)**, donde:

- **Vistas**: Representadas como "Screens," que son las pantallas y componentes visuales de la aplicación.
- **ViewModels**: Actúan como mediadores que gestionan la lógica de presentación y la comunicación entre la vista y los datos.
- **Modelo**: Incluye el repositorio y las fuentes de datos, centralizando la lógica de acceso a los datos y proporcionando una fuente única de verdad para el estado de la aplicación.

## Manejo de Estado Global y Dependencias

Para facilitar el manejo del estado global y reducir el acoplamiento en la gestión de dependencias, se ha decidido implementar `CompositionLocalProvider`, permitiendo la provisión de información a nivel global como:

- El tipo de usuario
- El controlador de navegación 
- Otros datos relevantes

Esto evita el paso de parámetros en cascada desde componentes de alto nivel hasta los componentes de bajo nivel, promoviendo un flujo de datos más claro y menos propenso a errores.

## Inyección de Dependencias

La **inyección de dependencias** se maneja mediante **Hilt**, lo que facilita la gestión de dependencias entre módulos. Con Hilt:

- Las dependencias entre las vistas y los ViewModels, y entre estos y los repositorios, están claramente definidas y gestionadas.
- Se garantiza que cada componente esté correctamente inicializado en cualquier punto del ciclo de vida de la aplicación, mejorando la modularidad y escalabilidad.

## Manejo de escenarios fuera de linea

Para el manejo de escenarios fuera de línea, se guardara la información dentro de un Caché ULR. Este tiene una política de retención de 12 horas, o en caso de que se haga un `POST` se invalidan los caches. Se definió como estrategia para data fetching en todos los endpoints de `Cache First`

## Manejo de ANR's

Para evitar errores de ANR's, se decidió usar las cortinas de Kotlin y funciones suspendidas. Dependiendo del tipo de operación se definía un `Dispatcher` específico. En caso se fueran operaciones de consulta al caché o a la API se usaba `Dispatcher.IO`, en caso de que fueran operaciones relacionadas con un cómputo sobre un conjunto de datos como los filtrados se usó el `Dispatcher.Default` 