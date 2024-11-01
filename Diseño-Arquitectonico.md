## Diagrama de Paquetes:
![image](https://github.com/user-attachments/assets/3ea3ec01-5583-4576-9a58-4ce61ebbd4a8)

## Diagrama de Arquitectura:
![image](https://github.com/user-attachments/assets/a50e62ef-9c99-4eae-9ecb-ac943f6e2263)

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

## Pendientes de Implementación

Los elementos representados en color naranja están pendientes de implementación. Actualmente, el **ViewModel se conecta directamente al servicio de red** debido a que no es necesario aún el uso de una fuente de datos local. En etapas futuras, se añadirá esta funcionalidad, integrando la fuente de datos local a través del repositorio para almacenar y recuperar datos de manera eficiente y fuera de línea cuando sea necesario.
