# Descripción
En el siguiente ejemplo se partirá desde una señal inventada en un archivo de excel a gusto del usuario, y finalmente se construirá un dispositivo para generar la misma. Se utilizará la plataforma Arduino, **pero puede utilizarse cualquier tipo de Microcontrolador que se pueda programar en C o C++, como PICs, ESP32, etc.**  
El archivo de proteus y el correspondiente programa del ejemplo se encuentra en la carpeta **Hard\10-Sintesis_Desde_Excel\Sintesis_Desde_Excel.pdsprj**


# Procedimiento 

## Paso 1. Crear la señal deseada
Abrir el programa Microsoft Excel, crear una tabla donde **en la primer columna esten los datos de tiempo, y en la segunda los datos del valor de la señal**. Por consistenacia de la información, los intervalos de tiempo entre fila y fila, deberían ser identicos. En caso de no serlos, el programa adoptará como intervalo de tiempo la diferencia de tiempo entre la primera y segunda fila.  
Se adjunta un ejemplo del mismo en la carpeta de ejemplos: **Hard\10-Sintesis_Desde_Excel\Senal Inventada.xlsx**   
Cabe destacar que no importa el valor numérico que se utiliza, solo la proporcion y la forma de la señal, ya que luego el programa ECG Viewer lo reescalará para hacer una aprovechamiento óptimo de la resolucion. Dicho esto, **solo hay que concentrarse en lograr la forma de onda deseada**.  

![image](https://github.com/user-attachments/assets/aaa4fefa-4778-4927-943c-49cb5326f063)

## Paso 2 (Opcional) Graficarla para verificar su aspecto
Graficar la señal para ver su forma suele ser de suma importancia, por lo cual se recomienda hacerlo para hacer ajustes en los datos en caso de ser requerido.  
En la imagen se muestra una forma sencilla de insertar un gráfico, usando el boton "Graficos recomendados" y luego la opcion "Dispersión con lineas rectas y marcadores". **Se recuerda que esto no es necesario para el proceso de sintesis, solo es para poder verificar la forma de onda**.  
**No olvidar guardar el archivo y luego cerrarlo, ya que el Excel no permite que dos aplicaciones abran el mismo archivo**

![image](https://github.com/user-attachments/assets/856206b7-1165-45bc-b296-ec1d28977295)


## Paso 3. Abrir el archivo xlsx y exportarlo a tabla C++
Desde el programa ECG Viewer utilizar la función de importar desde XLSX para abrir el archivo creado en el paso anterior. Deberá ver claramente la forma de onda creada en Excel.  

![image](https://github.com/user-attachments/assets/5af8e3c5-ccc2-42ea-b7a2-5b4be5e63924)

Una vez abierto dirigirse a la opcion **"Exportar a tabla lenguaje de Prog."** y exportar la tabla a un archivo con los parametros por default (estilo C/C++, salto de linea c/10 valores y escalar para 10 bits), y exportar los datos.
Al exportar, el programa mostrará una ventana indicando que el proceso finalizó correctamente.  

![image](https://github.com/user-attachments/assets/1e8cfe47-cdc4-4a36-93e4-4e0ddbd17d8e)

## Paso 4. Crear el programa.
Crear el programa para el proyecto en el IDE de Arduino (o el que corresponda). Tomar el archivo generado en el paso anterior, abrirlo, copiar la tabla y pegarla al comienzo del mismo, y luego copiar y pegar el codigo que sugirió la pantalla de exportación de Arduino.
Para este ejemplo se utilizó una tabla muy pequeña (32 valores), lo cual es lo mas comun en las tablas de señales "generadas a mano", ir a la ultima sección de tablas muy grandes.


```cpp

// Tabla de valores exportada desde Excel
const unsigned char tabla[34] = {0 ,16 ,32 ,49 ,65 ,81 ,98 ,81 ,65 ,49
   ,32 ,16 ,0 ,15 ,24 ,30 ,33 ,35 ,35 ,33
   ,30 ,24 ,15 ,0 ,220 ,237 ,247 ,253 ,255 ,253
   ,247 ,237 ,220 ,0
};

const int pwmPin = 9;

void setup() {
  // Configurar el pin 9 como salida
  pinMode(9, OUTPUT);
  
  // Configuración del modo PWM rápido de 8 bits
  TCCR1A = _BV(WGM10) | _BV(COM1A1); // WGM10 = 1 (PWM rápido, 8 bits), COM1A1 =  1(alida en pin 9)
  TCCR1B = _BV(WGM12) | _BV(CS10);   // WGM12 = 1 (PWM rápido) y CS10 = 1 (sin prescaler)
}

void loop() {
  for (int i = 0; i < 34; i++) {
    //Asignar a OCR1A es mas eficiente que analogWrite(pwmPin, tabla[i]);
    OCR1A = tabla[i]; 
    //Delay para tiempo de muestreo
    delayMicroseconds(100);
  }  
}
```

## Paso 4. Circuito en Proteus
Si bien en la pantalla de exportación de la tabla se muestra un circuito mucho mas sencillo de solo una resistencia y 1 capacitor, se recomienda que a fines de lograr una buena calidad en la señal sintetizada de salida, se utilicen al menos 2 etapas de filtrado como se muestran a continuación.

![image](https://github.com/user-attachments/assets/4472f301-43af-4f6d-811d-dcc3de8dd1dd)

El circuito en proteus es un filtro pasa bajo de 2do orden, el cual como principal función tiene filtrar los 62,5KHz de la frecuencia base del PWM. Una vez cargado el programa, comenzar la simulación. Podrá visualizarse la señal dibujada en excel

# Resultados

En el osciloscopio de proteus pueden verse 3 señales:
* Canal A (amarillo): Señal PWM Original.
* Canal C (bordó): Señal a la salida del dispoisitivo, luego de pasar por la segunda etapa de filtro

Comparando visualmente puede verse la perfecta gran similitud entre la señal dibujada en Excel y la señal del Canal C, incluso sintetizando en una calidad baja de 8 bits y utilizando 2 etapas de filtrado basico.  

![image](https://github.com/user-attachments/assets/bf51ec4f-f7ed-4a77-892a-ff19310a7f86)

Si bien la calidad obtenida es buena, para aplicaciones mas profesionales, pueden pretenderse calidades mayoresm o bien numeros de muestras muy superiores. En estos casos se recomienda ver la siguiente aplicación [Sintesis desde captura - Simulador ECG](https://github.com/tresvi/ECG_Viewer/wiki/S%C3%ADntesis-desde-captura-%E2%80%90-Simulador-ECG)  
