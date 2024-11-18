## Continuación plan de pruebas final

Como estrategia adicional al plan de pruebas definidos en el sprint 1 y 2 se adiciona el perfilamiento de la App en Android, esto con el fin de detectar problemas de consumo de recursos de manera automatizada.

Para el monitoreo de los recursos utilizados por la app, se va a aplicar en los siguientes dispositivos.

## Dispositivos 
| Referencia | CPU | GPU | RAM [GB] | Tipo |
| ---------- | --- | ----| --- |  ---- |
| Moto e13   | ocho núcleos 2xA75.1 + 6xA55.1 de 1,6 GHz    | ARM Mali-G57 MP1 de 650 MHz   | 2   |  Fisico |
| Galaxy S24   | Exynos 2400 1x3.21GHz ARM Cortex + X4 +2x2.9GHz ARM Cortex + A720 +3x2.59GHz ARM Cortex + A720+4x1.96GHz ARM Cortex + A520 | Xclipse 940   | 8   |  Fisico |
| Pixel 9 Pro   | Multi Core CPU - 4 Nucleos    | -----   | 2   |  Virtual |


Para este caso solo se hizo en un dispositivo físico porque el equipo no cuenta con mas equipos Android y los otros dos con dispositivos virtuales. 

## Plan de Pruebas
- Para ambos casos (fisico y virtual) se aplicaría la misma prueba, es decir, a ambos se les va a correr la prueba de monitoreo aplicada desde el IDE de Android Studio.
- Según los resultados de la prueba debe obtener diferentes metricas como batería, procesamiento y memoria. 
- Basado en esto comparamos los resultados.