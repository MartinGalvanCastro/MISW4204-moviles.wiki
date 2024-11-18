## Aplicación Bajo Pruebas
- Nombre App: Vinilos App
- Versión: 2.0.0
- Descripción: 

Vinilos es una aplicación que permite compartir información relacionada con álbumes musicales y los artistas musicales. En esta los usuarios pueden interactuar para completar la información de un álbum específico, guardar sus álbumes favoritos, y dar su opinión sobre diferentes álbumes

### Funcionalidades Core:
  - Ingresar como un invitado a la aplicación
  - Visualizar el listado de álbumes
  - Ver la información detallada de un álbum
  - Visualizar listado de artistas y bandas
  - Visualizar detalle de artistas y bandas
  - Visualizar listado de coleccionistas
 

### Diagrama de Arquitectura:
![image](https://github.com/user-attachments/assets/43368083-7224-4726-827f-1673232fcffb)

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
* Semana 5 - 6
    * Tareas:
      Generar nuevos escenarios de pruebas E2E para las nuevas historias. Generar pruebas de rendimiento de la aplicación para identificar cuellos de botella, manejo de ANRs y manejo adecuado de memoria
    * Esfuerzo Humano: 24 horas (6 horas/persona) en la implementación y ejecución de pruebas automatizadas

## Continuación plan de pruebas

Adicional al plan de pruebas diseñado anteriormente, se agregaron las siguientes pruebas:

## TNT
| Nivel    | Tipo                     | Técnica             | Objetivo                                                                                   |
|----------|--------------------------|---------------------|-------------------------------------------------------------------------------------------|
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel actualiza el listado de artistas, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario | Funcional - Negativa     | API Automatización  | Validar que el ViewModel deja el listado de artistas vacío, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel actualiza la info detallada de bandas, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario | Funcional - Negativa     | API Automatización  | Validar que el ViewModel actualiza la info detallada de bandas, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel obtiene datos del caché correctamente para el listado de artistas |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel toma datos de la fuente remota si el caché está invalidado para el listado de artistas |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel obtiene datos del caché correctamente para la info detallada de bandas |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel toma datos de la fuente remota si el caché está invalidado para la info detallada de bandas |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel de coleccionista actualiza el listado y gestiona correctamente las variables de error y carga |
| Unitario | Funcional - Negativa     | API Automatización  | Validar que el ViewModel de coleccionista deja el listado vacío y gestiona correctamente las variables de error y carga ante fallos |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel de coleccionista obtiene datos del caché correctamente |
| Unitario | Funcional - Positiva     | API Automatización  | Validar que el ViewModel de coleccionista toma datos de la fuente remota si el caché está invalidado |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el listado de artistas se muestra correctamente y se puede interactuar con este |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el detalle de un artista se muestra correctamente |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el listado de bandas se muestra correctamente y se puede interactuar con este |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el detalle de una banda se muestra correctamente |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el filtrado por artista funciona correctamente |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el filtrado por banda funciona correctamente |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el listado de coleccionistas se muestra correctamente y permite interactuar con este |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el detalle de un coleccionista se muestra correctamente |
| E2E      | Funcional - Positiva     | API Automatización  | Validar que el filtrado por coleccionista funciona correctamente |

## Resultados de las Pruebas

### Pruebas E2E:

https://github.com/user-attachments/assets/26c45b3c-033d-4f26-b58d-0d45371ef82d


### Pruebas Unitarias:
![image](https://github.com/user-attachments/assets/f730c537-8484-4fbb-85e5-b89efb4da004)
