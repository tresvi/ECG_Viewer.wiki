# Descripción



En el siguiente ejemplo se partirá desde la captura de la señal trabajada en el ejemplo del ECG para generar un sintetizador de señal ECG de calidad profesional con posibilidad de variar la frecuencia cardíaca. Se utilizará la plataforma Arduino, **pero puede utilizarse cualquier tipo de Microcontrolador que se pueda programar en C o C++, como PICs, ESP32, etc.**  

# Procedimiento 
## Paso 1. Elegir la señal
Se deberá abrir el archivo .csv capturado que se desee sintetizar, o bien alguno de los ejemplos en la carpeta:
* Hard\7-ECG_Basico\ECG_20_Seg_FILTRADO.txt
* Hard\7-ECG_Basico\ECG_20_Seg_NO_FILTRADO.txt

## Paso 2. Exportar la señal a una tabla del tipo C/C++
En este caso se usará ECG_20_Seg_FILTRADO.txt, el cual posee contine una señal correctamente capturada de ECG real de un paciente sano.
Una vez abierto dirigirse a la opcion **"Exportar a tabla lenguaje C"** y exportar la tabla a un archivo con los parametros por default (estilo C/C++, salto de linea c/10 valores y escalar para 10 bits).
**Atencion:** El ejemplo que muestra el programa en la pantalla de exportación, es para escalados de 8 bits de tablas que entren en RAM del dispositivo (menos de 2KB). El procedimiento que se realiza a continuacion, es para resoluciones mayores (hasta 16 bits) y de tablas grandes que entren en la memoria de programa del dispositivo (32 KB en este caso).

**Atencion:**Al exportarse la señal, no importa la calibración ni el periodo de muestreo ya que el programa re-escalar buscará una amplitud perfecta para aprovechar al maximo toda la resolución pedida, conservando toda la claidad de la señal original.

## Paso 3. Crear el programa.
Como primer paso, al crear el programa de arduino, 

 se realiza una lectura de un termómetro basado en un sensor tipo PT100, el cual ofrece una resistencia de 100ohms a 0ªC y un incremento de resistencia de 0.385 Ohm/ºC. Se utiliza excitación con fuente de corriente con conexión a 4 hilos para compensar la variación de resistencia que pudiera ofrecer un cable de conexión muy largo. Este circuito es ideal para instalaciones industriales cuyo instrumento se situe muy lejos del sensor.  

### Calibración y ajustes
|          |  Valor bits |  Mapea con Valor   |
|----------|-------------|-------------|
|**Minimo**|  633         | 0         |
|**Maximo**|  874         | 100       |

Unidad eje Y: **ºC**  
T.Muestreo[ms]: **100**

![image](https://github.com/user-attachments/assets/f7b6c420-6081-4252-8f23-a83300a482a6)

![image](https://github.com/user-attachments/assets/f453b07c-8754-4991-bee6-d2d23ee66175)
