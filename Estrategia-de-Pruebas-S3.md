## Aplicación Bajo Pruebas
- Nombre App: Vinilos App
- Versión: 3.0.0
- Descripción: 

Vinilos es una aplicación que permite compartir información relacionada con álbumes musicales y los artistas musicales. En esta los usuarios pueden interactuar para completar la información de un álbum específico, guardar sus álbumes favoritos, y dar su opinión sobre diferentes álbumes

### Funcionalidades Core:
  - Ingresar como un invitado a la aplicación
  - Visualizar el listado de álbumes
  - Ver la información detallada de un álbum
  - Visualizar listado de artistas y bandas
  - Visualizar detalle de artistas y bandas
  - Visualizar listado de coleccionistas
  - Visualizar Detalle Coleccionistas
  - Crear un álbum
  - Añadir una canción al álbum
 

### Diagrama de Arquitectura:

![Diagrama en blanco - Página 1 (2)](https://github.com/user-attachments/assets/3da5f255-85bc-4434-8308-4b2be11cbc33)

### Diagrama de Contexto:

  - Actores: Usuario Invitado
  - Sistemas Externos: No se cuenta con ningún sistema externo

![image](https://github.com/user-attachments/assets/89607b8d-0e93-4b3e-bef7-2b99f0e37fbc)

### Modelo de Datos
![image](https://github.com/user-attachments/assets/88567d59-cdcb-45ae-9afc-224ab1994bb9)
### Modelo de GUI:

El modelo de GUI de la app completa es este:
[Modelo GUI](https://www.figma.com/design/AweiNGdEKjYWpv6YchuQDU/VinilosApp?node-id=23-233&node-type=frame&t=MsyrKxRqkf1XsG16-0)

## Presupuesto de pruebas
Para el presupuesto, se cuentan con 300 créditos mensuales de la plataforma Bitrise para ejecutar las pruebas. Para hacer uso de los creditos se definio el siguiente flujo de trabajo:
| Rama Origen | Rama Destino | Test Ejecutados |
| ----------- | ------------ | --------------- |
| Rama de Desarollo | Rama Develop | Test Unitarios |
| Rama Develop | Rama Master | Test E2E |

## Distribución de Esfuerzo
* Semana 7 - 8

| Tarea | Esfuerzo |
|-------|----------|
| Implementar nuevos escenarios de prueba E2E | 8 Horas (2 horas/persona)|
| Perfilamiento de desempeño de la App para nuevos escenarios de prueba | 8 Horas (2 horas/persona) |
| Analisis de Accesibilidad | 8 horas (2 horas/persona) |

## Plan De Pruebas:
| Nivel        | Tipo                     | Técnica                       | Objetivo                                                                                   |
|--------------|--------------------------|-------------------------------|-------------------------------------------------------------------------------------------|
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel retorna la información detallada de un coleccionista             |
| Unitario     | Funcional - Negativa     | API Automatización            | Validar que el ViewModel maneja correctamente el caso de error al obtener información de un coleccionista |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel crea correctamente un álbum                                      |
| Unitario     | Funcional - Negativa     | API Automatización            | Validar que el ViewModel maneja correctamente el error al crear un álbum                  |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel puede asociar un track a un álbum                                |
| Unitario     | Funcional - Negativa     | API Automatización            | Validar que el ViewModel maneja correctamente el error al asociar un track a un álbum     |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel obtiene la información detallada de un coleccionista desde el caché correctamente |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel toma la información de la fuente remota si el caché está invalidado para el detalle de un coleccionista |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel actualiza el listado de artistas, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario     | Funcional - Negativa     | API Automatización            | Validar que el ViewModel deja el listado de artistas vacío, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel actualiza la info detallada de bandas, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario     | Funcional - Negativa     | API Automatización            | Validar que el ViewModel actualiza la info detallada de bandas, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel obtiene datos del caché correctamente para el listado de artistas |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel toma datos de la fuente remota si el caché está invalidado para el listado de artistas |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel obtiene datos del caché correctamente para la info detallada de bandas |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel toma datos de la fuente remota si el caché está invalidado para la info detallada de bandas |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel de coleccionista actualiza el listado y gestiona correctamente las variables de error y carga |
| Unitario     | Funcional - Negativa     | API Automatización            | Validar que el ViewModel de coleccionista deja el listado vacío y gestiona correctamente las variables de error y carga ante fallos |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel de coleccionista obtiene datos del caché correctamente            |
| Unitario     | Funcional - Positiva     | API Automatización            | Validar que el ViewModel de coleccionista toma datos de la fuente remota si el caché está invalidado |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que se puede ver la información detallada de un coleccionista                     |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que se puede crear un álbum correctamente                                         |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que se puede crear una canción correctamente                                      |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el detalle de un coleccionista se muestra correctamente en modo offline       |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el listado de artistas se muestra correctamente y se puede interactuar con este |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el detalle de un artista se muestra correctamente                             |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el listado de bandas se muestra correctamente y se puede interactuar con este |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el detalle de una banda se muestra correctamente                              |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el filtrado por artista funciona correctamente                                |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el filtrado por banda funciona correctamente                                  |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el listado de coleccionistas se muestra correctamente y permite interactuar con este |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el detalle de un coleccionista se muestra correctamente                       |
| E2E          | Funcional - Positiva     | API Automatización            | Validar que el filtrado por coleccionista funciona correctamente                          |
| E2E          | No funcional            | Herramienta de análisis estático (Accessibility Scanner) | Validar que las pantallas cumplen con los criterios de contraste adecuados entre texto y fondo. |
| E2E          | No funcional            | Herramienta de análisis estático (Accessibility Scanner) | Validar que todos los elementos interactivos en las pantallas tienen etiquetas accesibles para lectores de pantalla. |
| E2E          | No funcional            | Herramienta de análisis estático (Accessibility Scanner) | Validar que las pantallas se pueden navegar completamente utilizando tecnologías de asistencia como TalkBack. |
| E2E          | No funcional            | Herramienta de análisis estático (Accessibility Scanner) | Validar que el tamaño del texto y los elementos interactivos cumplen con los estándares de accesibilidad. |
| E2E          | No funcional            | Herramienta de análisis estático (Accessibility Scanner) | Validar que las jerarquías de la interfaz (layout) son compatibles con herramientas de accesibilidad. |
| E2E          | No funcional            | Pruebas manuales con herramientas de perfilamiento | Validar que no se producen ANRs durante la navegación por las principales pantallas y flujos de la aplicación. |
| E2E          | No funcional            | Pruebas manuales con herramientas de perfilamiento | Identificar y corregir problemas de **Memory Leaks** en componentes o actividades que permanecen en memoria después de ser descartados. |
| E2E          | No funcional            | Pruebas manuales con herramientas de perfilamiento | Validar que el tiempo de respuesta de las pantallas cumple con los criterios de desempeño aceptables. |
| E2E          | No funcional            | Pruebas manuales con herramientas de perfilamiento | Evaluar el consumo de CPU y GPU durante operaciones intensivas, como animaciones o procesos largos. |
| E2E          | No funcional            | Pruebas manuales con herramientas de perfilamiento | Validar que la aplicación gestiona correctamente el consumo de batería durante sesiones largas. |
| E2E          | No funcional            | Monkey | Prueba de Exploracion Aleatoria para identificar errors |
| E2E          | No funcional            | Firebase Test Lab | Prueba de Exploracion Sistematica para identificar errores |
| Integración  | No funcional            | Pruebas manuales con herramientas de perfilamiento | Identificar oportunidades de micro-optimización en componentes individuales, como reducir llamadas innecesarias o mejorar bucles de procesamiento. |




## Resultados 

## Prubas Unitarias y E2E

### Prubas Unitarias
![image](https://github.com/user-attachments/assets/18f34dda-f289-47e4-bb57-ac451e5e2f84)


### Pruebas E2E
![image](https://github.com/user-attachments/assets/da58fca0-4d45-40a1-81f5-a2d51c4517ae)
