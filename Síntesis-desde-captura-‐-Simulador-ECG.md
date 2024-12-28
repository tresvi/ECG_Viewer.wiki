# Descripción
En el siguiente ejemplo se partirá desde la captura de la señal trabajada en el ejemplo del ECG para generar un sintetizador de señal ECG de calidad profesional con posibilidad de variar la frecuencia cardíaca. Se utilizará la plataforma Arduino, pero puede utilizarse cualquier tipo de Microcontrolador que se pueda programar en C o C++, como PICs, ESP32, etc.
**El circuito completo con la simulacion

#Procedimiento
## Paso 1. Elegir la señal
Se deberá abrir el archivo .csv capturado que se desee sintetizar, o bien alguno de los ejemplos en la carpeta:
* Hard\7-ECG_Basico\ECG_20_Seg_FILTRADO.txt
* Hard\7-ECG_Basico\ECG_20_Seg_NO_FILTRADO.txt  

![image](https://github.com/user-attachments/assets/5fc49c53-f775-4cb0-a9bc-9d27fa75559e)

## Paso 2. Exportar la señal a una tabla del tipo C/C++
En este caso se usará ECG_20_Seg_FILTRADO.txt, el cual posee contine una señal correctamente capturada de ECG real de un paciente sano. Una vez abierto dirigirse a la opcion "Exportar a tabla lenguaje C" y exportar la tabla a un archivo con los parametros por default (estilo C/C++, salto de linea c/10 valores y escalar para 10 bits). Atencion: El ejemplo que muestra el programa en la pantalla de exportación, es para escalados de 8 bits de tablas que entren en RAM del dispositivo (menos de 2KB). El procedimiento que se realiza a continuacion, es para resoluciones mayores (hasta 16 bits) y de tablas grandes que entren en la memoria de programa del dispositivo (32 KB en este caso, es decir como máximo 16.000 muestras de 10 bits).
Al exportar, el programa mostrará una ventana indicando que el proceso finalizó correctamente.

![image](https://github.com/user-attachments/assets/9fd0a26f-5554-44af-86aa-6d243ea98643)

**Atención**: Al exportarse la señal, no importa la calibración ni el periodo de muestreo ya que el programa re-escalar buscará una amplitud perfecta para aprovechar al maximo toda la resolución pedida, conservando toda la claidad de la señal original.