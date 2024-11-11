## Continuación plan de pruebas

Adicional al plan de pruebas diseñado anteriormente, se agregaron las siguientes pruebas:

## TNT
| Nivel | Tipo | Técnica | Objetivo |
|-------|------|---------|----------|
| Unitario | Funcional - Positiva | API Automatización | Validar que el ViewModel actualiza el listado de artistas, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario | Funcional - Negativa | API Automatización | Validar que el ViewModel deja el listado de artistas vacío, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos  |
| Unitario | Funcional - Positiva | API Automatización | Validar que el ViewModel actualiza la info detallada de bandas, y las variables de error y carga en caso de obtener los datos correctamente |
| Unitario | Funcional - Negativa | API Automatización | Validar que el ViewModel actualiza la info detallada de bandas, le da un valor a la variable de error y la variable de carga en caso de tener un error al obtener los datos  |
| E2E | Funcional - Positiva | API Automatización | Validar que el listado de artistas se muestra correctamente y se puede interactuar con este |
| E2E | Funcional - Positiva | API Automatización | Validar que el listado de bandas se muestra correctamente y se puede interactuar con este |
| E2E | Funcional - Positiva | Manual | Validar que el filtrado por artista funciona correctamente |
| E2E | Funcional - Positiva | Manual | Validar que el filtrado por banda funciona correctamente |