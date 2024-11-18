## Entrada de datos de la app
Con el fin de optimizar el uso de red y mejorar el desempeño de la aplicación, se decidió usar un LRU Cache para disminuir el tiempo de carga en algunas pantallas, disminuir el consumo de CPU y habilitar escenarios offline para las vistas mas visitadas.


## Dispositivos 
| Referencia | CPU | GPU | RAM [GB] | Tipo |
| ---------- | --- | ----| --- |  ---- |
| Moto e13   | ocho núcleos 2xA75.1 + 6xA55.1 de 1,6 GHz    | ARM Mali-G57 MP1 de 650 MHz   | 2   |  Fisico |
| Galaxy S24   | Exynos 2400 1x3.21GHz ARM Cortex + X4 +2x2.9GHz ARM Cortex + A720 +3x2.59GHz ARM Cortex + A720+4x1.96GHz ARM Cortex + A520 | Xclipse 940   | 8   |  Fisico |
| Pixel 9 Pro   | Multi Core CPU - 4 Nucleos    | -----   | 2   |  Virtual |



## Perfilamiento Antes de las Micro Optimizaciones

Para realizar el perfilamiento, se hizo un recorrido por la app usando todas las funcionalidades que se tienen hasta el momento y el filtrado en cada una de las vistas de varios ítems

### Moto e13

### Profiler
![image](https://github.com/user-attachments/assets/eb389504-a209-43bf-8729-5bf0b8233624)

![image](https://github.com/user-attachments/assets/d9453d9a-1ff1-4e21-a001-63201ae4efec)

### Galaxy S24

### Profiler
![image](https://github.com/user-attachments/assets/10d35994-66c7-4e39-9e54-68ba910bd19b)

### Pixel 9 Pro - Virtual

### Profiler
![image](https://github.com/user-attachments/assets/5f4d640c-6e3a-4076-840c-5dddd811bd67)



### Layout Inspector

| Vista | Inspección |
| ----  | ---------- |
| Listado Álbum | ![image](https://github.com/user-attachments/assets/7b56ba7f-f3b7-40a1-bfed-f9634d014420) |
| Detalle Álbum | ![image](https://github.com/user-attachments/assets/369da743-632a-434e-b305-017483687afa) |
| Listado Artistas| ![image](https://github.com/user-attachments/assets/ce2b1712-6ce2-4e7d-ae68-5e94a8c46b27) |
| Detalle Artistas| ![image](https://github.com/user-attachments/assets/c14de5e2-9ce9-49e8-bb70-6124be8df0b8) |
| Listado Bandas | ![image](https://github.com/user-attachments/assets/1c3debd4-b990-4985-8c29-17c6eb2f1c7a) |
| Detalle Bandas | ![image](https://github.com/user-attachments/assets/9c1fbd12-1c8c-4c2b-a597-17be7804e5ba) |
| Listado Coleccionistas| ![image](https://github.com/user-attachments/assets/08f5f1b2-8f79-4478-98a0-0037c1bfb11e)|

Se puede apreciar del perfilamiento que nuestra aplicación tiene un bajo uso de CPU y batería. En términos de memoria se detectan patrones irregulares cuando se está en la misma vista, además de que se detectan algunos frames que se pierden en transiciones o cargas de datos.

Además de esto, podemos ver que se presentan pocas recomposiciones en las vistas principales de la aplicación, y algunas de estas son esperadas debido a las transiciones durante la carga de datos.

## Perfilamiento Después de las Micro Optimizaciones

### Moto e13
![image](https://github.com/user-attachments/assets/da55c976-8afd-43ae-9cfb-198309af6cbc)


### Galaxy S24
![image](https://github.com/user-attachments/assets/9ad2a811-aa4a-47d7-b7c5-3791b19359d2)

### Pixel 9 Pro - Virtual
![image](https://github.com/user-attachments/assets/85444ad3-7e62-44df-84ac-8e0438a8662f)

## Resultados de los perfilamientos

Haciendo la comparativa entre las diferencias antes y después de las micro optimizaciones, se nota una clara diferencia en el uso del procesador, especialmente cuando inicia la app y cuando se hace alguna petición al backend, dicha diferencia es bastante notoria en el dispositivo virtual que usamos (Pixel 9 Pro), donde se pasó de un pico del 90% al 60% de uso de CPU al iniciar la app, por parte de los dispositivos físicos la diferencia no es tan notoria, pero sí hay una mejora de cerca del 5% que no se puede apreciar muy bien en las gráficas. Por otro lado la carga a la RAM fue bastante similar para ambos casos, sin embargo, si se tuvo una pequeña mejora en el uso de la RAM para el caso de las micro optimizaciones

