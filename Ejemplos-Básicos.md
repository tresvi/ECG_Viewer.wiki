# Ejemplos Básicos (EN CONSTRUCCION)

## Lectura de potenciómetro
En este ejemplo se podrá ver el funcionamiento básico del una captura. En este ejemplo se elije no usar calibración y dejar los valores en crudo del ADC del microcontrolador del arduino nano utilizado (valores de 0 a 1023 para una entrada de 0 Volt a 5 Volt respectivamente).
Setear el programa como se muestra a continuación.
El archivo de proteus del ejemplo se encuentra en la carpeta Hard\1-DisenosBasicos\Potenciometro.pdsprj

### Configuración de calibración.

|Circuito  | Calibración|
|----------|------------|
|  ![image](https://github.com/user-attachments/assets/94fa03fd-d323-4d02-9767-6cf5ea7363c9)  | ![image](https://github.com/user-attachments/assets/41670f0e-d9ca-4c1c-b223-fb3dcb2da1e9)    |

Si se desea usar de voltimetro graficador, puede cambiarse la calibración antes expuesta desactivando el check **"Usar valores en crudo recibidos por el puerto"** y seteando los siguientes valores.

|        | Valores en Bits  | Mapean con valores|
|--------|------------------|--------------|
| Mínimo | 0                | 0.000        |
| Máximo | 1023             | 5.000        |

Unidad del eje Y: **Volts**

### Configuración del puerto y del tiempo de captura.

| Configuración del puerto de ECG Viewer  | Configuración del puerto en Proteus|
|-----------------------------------------|-----------------------------------|
| ![image](https://github.com/user-attachments/assets/c8693faa-6bdf-4ff4-a13f-49882d83612a) | ![image](https://github.com/user-attachments/assets/86e1009f-1277-4a1c-b4da-587e19184a24)        |


## Lectura de carga de Capacitor

En el circuito actual se realiza la captura de la carga de un capacitor. A continuación se muestran los valores de calibración y tiempos.
El archivo de proteus del ejemplo se encuentra en la carpeta Hard\1-DisenosBasicos\Capacitor.pdsprj  

T.Muestreo[ms]: **100.0**  
Unidad del eje Y: **Volts**

|Circuito  | Calibración|
|----------|------------|
| ![image](https://github.com/user-attachments/assets/5173b8f1-9ddb-4645-acd4-51699fbd73c4)  | ![image](https://github.com/user-attachments/assets/bad1ed5a-3f27-4f92-9163-f2994de3ec25) |


![image](https://github.com/user-attachments/assets/73e4d539-3dae-4114-b53f-1761c067649c)
