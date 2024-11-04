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
![image](https://github.com/user-attachments/assets/88567d59-cdcb-45ae-9afc-224ab1994bb9)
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

## Distribución de Esfuerzo
* Semana 3 - 4
    * Tareas:
      Configuración inicial del proyecto para realizar las pruebas, creación y ejecución de pruebas unitarias y creación y ejecución de pruebas E2E para las historias de usuario asignadas al sprint
    * Esfuerzo Humano: 24 horas (6 horas/persona) en la implementación y ejecución de pruebas automatizadas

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

## Resultados de las Pruebas

Tanto de las pruebas automatizadas E2E como de las manuales E2E que se llevaron a cabo se obtuvieron los resultados esperados, por tanto, no hay issues que reportar. Sin embargo, cabe destacar que las pruebas automatizadas solo se pueden ejecutar con una API de Android mayor o igual a la 26, por tanto, para simular las pruebas E2E automatizadas para Android Lollipop (API 21-22) se tuvieron que realizar de forma manual.

A continuación se muestra un pequeño detalle de los resultados de las pruebas:

![image](https://github.com/user-attachments/assets/dc72257f-7376-4f25-9f18-ce2a6f3bbf3e)

## Pruebas E2E manuales
Se realizaron pruebas manueles desde la API 22 hasta la API 26 desde el IDE de Android Studio, haciendo uso de emuladores virtuales. Como resultado todas las APIs funcionaran de manera correcta en cuanto a flujo y redireccionamiento entre Entities, los únicos casos en los que se pudo encontrar algo extraño fueron en las APIs 22 y 23 en las cuales algunas imágenes no se visualizaron correctamente por lo que se generaba una imagen por defecto, esto según la documentación oficial se debe a que para las APIs mencionadas se requieren de permisos para algunas imagenes contenidas en respuestas del back, de resto todo se ejecutó correctamente. A continuación se comparte las evidencias generadas para cada prueba.

NOTA: La marca de agua CLIP.COM de los videos se debe a que se debieron comprimir para poder ser cargados en la Wiki


  ## API 22

https://github.com/user-attachments/assets/601b8d81-21fc-4275-9c59-3a1478a265c7

  ## API 23

https://github.com/user-attachments/assets/c0b656fa-d969-4d9c-bc67-d1f86ad713e6

  ## API 24

https://github.com/user-attachments/assets/2c1651ea-c930-4cdf-a730-807359fa0e5f


  ## API 25

https://github.com/user-attachments/assets/b033bfec-77b3-43d3-87b7-04fea0f06860


  ## API 26

https://github.com/user-attachments/assets/3812b678-3e19-4988-b90e-360188920b87





