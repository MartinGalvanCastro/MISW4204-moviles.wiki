## Aplicación Bajo Pruebas
- Nombre App: Vinilos App
- Versión: 1.0.0
- Descripción: 

Vinilos es una aplicación que permite compartir información relacionada con álbumes musicales y los artistas musicales. En esta los usuarios pueden interactuar para completar la información de un álbum específico, guardar sus álbumes favoritos, y dar su opinión sobre diferentes álbumes

### Funcionalidades Core:
  - Ingresar como un invitado a la aplicación
  - Visualizar el listado de álbumes
  - Ver la información detallada de un álbum
 

### Diagrama de Arquitectura:

![image](https://github.com/user-attachments/assets/f0fc6b7b-07f4-4c8d-9c54-807c80087d26)

Este diagrama de contexto contempla solo las funcionalidades con las que cuenta esta versión de la App. La explicación detalla del diagrama se encuentra en [Diseño Arquitectonico](Diseño-Arquitectonico)

### Diagrama de Contexto:

  - Actores: Usuario Invitado
  - Sistemas Externos: No se cuenta con ningún sistema externo

![image](https://github.com/user-attachments/assets/89607b8d-0e93-4b3e-bef7-2b99f0e37fbc)

### Modelo de Datos
![image](https://github.com/user-attachments/assets/6cfa72a4-4df6-4c0f-8017-81cfce355b8d)
Este diagrama de datos contempla solo las funcionalidades con las que cuenta esta versión de la App.

### Modelo de GUI:

El modelo de GUI de la app completa es este:
[Modelo GUI](https://www.figma.com/design/AweiNGdEKjYWpv6YchuQDU/VinilosApp?node-id=23-233&node-type=frame&t=MsyrKxRqkf1XsG16-0)

## Contexto de la estrategia de pruebas
El objetivo principal de estas pruebas es realizar verificación y validación sobre la aplicación de Vinilos App. Específicamente nos centraremos en las funcionalidades core implementadas en el sistema. Para esto se desarrollarán pruebas unitarias y pruebas E2E.

## Presupuesto de pruebas
Para el presupuesto, se cuentan con 300 créditos mensuales de la plataforma Bitrise para ejecutar las pruebas. Para hacer uso de los creditos se definio el siguiente flujo de trabajo:
| Rama Origen | Rama Destino | Test Ejecutados |
| ----------- | ------------ | --------------- |
| Rama de Desarollo | Rama Develop | Test Unitarios |
| Rama Develop | Rama Master | Test E2E |

## TNT
| Nivel | Tipo | Técnica | Objetivo |
|-------|------|---------|----------|
| Unitario | Funcional - Positiva | API Automatización | Validar que el ViewModel actualiza el listado de albumes, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario | Funcional - Negativa | API Automatización | Validar que el ViewModel deja el listado de álbumes vacío, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos  |
| Unitario | Funcional - Positiva | API Automatización | Validar que el ViewModel actualiza la info detallada de un álbum, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario | Funcional - Negativa | API Automatización | Validar que el ViewModel actualiza la info detallada de un álbum, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos  |
| E2E | Funcional - Positiva | API Automatización | Validar que el listado de álbumes se muestra correctamente y se puede interactuar con este |
| E2E | Funcional - Positiva | API Automatización | Validar que la información detallada de un álbum se muestra correctamente  |
| E2E | Funcional - Positiva | Manual | Validar que el filtrado por nombre funciona correctamente |


