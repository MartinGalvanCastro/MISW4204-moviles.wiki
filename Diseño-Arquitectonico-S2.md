## Diagrama de Paquetes:
![diagram-2432566590468241427](https://github.com/user-attachments/assets/831fac39-be95-4058-8a06-77f4d9964eef)

## Diagrama de Arquitectura:
![image](https://github.com/user-attachments/assets/d9fdbc0d-3f93-44d7-8681-0aa86da2fd67)

## Diagrama de Clases:

Para el diagrama de clases, solo se incluyen las estructuras de codigo que sean clases, ya que los `@Composables` son funciones

![image](https://github.com/user-attachments/assets/79cee761-80eb-4b60-b566-0332c19f61bc)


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

Para el manejo de escenarios fuera de línea, se guardaran unas pocas instancias de datos dentro de la base de datos local del teléfono, para asegurar que no se use demasiada memoria y tener una manera de evitar posibles ARN por falta de conexión o vistas vacías
