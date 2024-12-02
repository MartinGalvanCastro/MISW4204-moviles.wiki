## Entrada de datos de la app
Con el fin de optimizar el uso de red y mejorar el desempeño de la aplicación, se decidió usar un LRU Cache para disminuir el tiempo de carga en algunas pantallas, disminuir el consumo de CPU y habilitar escenarios offline para las vistas mas visitadas.


## Dispositivos 
| Referencia | CPU | GPU | RAM [GB] | Tipo |
| ---------- | --- | ----| --- |  ---- |
| Moto e13   | ocho núcleos 2xA75.1 + 6xA55.1 de 1,6 GHz    | ARM Mali-G57 MP1 de 650 MHz   | 2   |  Fisico |
| Galaxy S24   | --- |  ---  | 8   |  Virtual|
| Pixel 9 Pro   | Multi Core CPU - 4 Nucleos    | -----   | 2   |  Virtual |



## Perfilamiento Antes de las Micro Optimizaciones

Para realizar el perfilamiento, se hizo un recorrido por la app usando todas las funcionalidades que se tienen hasta el momento y el filtrado en cada una de las vistas de varios ítems

### Moto e13

### Profiler
![image](https://github.com/user-attachments/assets/2c1d97fe-15a0-465b-b35a-0b31ff970643)


### Galaxy S24

### Profiler
![image](https://github.com/user-attachments/assets/10d35994-66c7-4e39-9e54-68ba910bd19b)


### Pixel 9 Pro

### Profiler
![Screenshot 2024-12-01 at 8 10 32 PM](https://github.com/user-attachments/assets/c67a6dc6-24e2-4908-8fbc-37b6d7e38653)

## Perfilamiento Después de las Micro Optimizaciones

### Moto e13
![image](https://github.com/user-attachments/assets/c7679691-89e9-48e0-9730-cb06af30a05b)


### Galaxy S24
![image](https://github.com/user-attachments/assets/9ad2a811-aa4a-47d7-b7c5-3791b19359d2)


### Pixel 9 Pro
![Screenshot 2024-12-01 at 8 26 23 PM](https://github.com/user-attachments/assets/0738e0e9-2e1b-4d2d-95bf-8a2fe4a47f95)

## Resultados de los perfilamientos

Haciendo la comparativa entre las diferencias antes y después de las micro optimizaciones, no se aprecia mayores cambios debido a que la mayoría de optimizaciones se realizaron antes. Las nuevas funcionalidades no requerían del renderizado de una cantidad espeficia de ítems, si se aprecia que se sube un poco el consumo de memoria, pero esto es debido a que tenemos más información que guardar en el caché como es el detalle de los coleccionistas, y un aumento en el uso del CPU pero esto es debido a las operaciones de crear por lo que es esperado

