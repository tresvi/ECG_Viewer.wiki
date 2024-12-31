# Descripción
En el siguiente ejemplo se partirá desde una señal inventada en un archivo de excel a gusto del usuario, y finalmente se construirá un dispositivo para generar la misma. Se utilizará la plataforma Arduino, **pero puede utilizarse cualquier tipo de Microcontrolador que se pueda programar en C o C++, como PICs, ESP32, etc.**  


# Procedimiento 

## Paso 1. Crear la señal deseada
Abrir el programa Microsoft Excel, crear una tabla donde **en la primer columna esten los datos de tiempo, y en la segunda los datos del valor de la señal**. Por consistenacia de la información, los intervalos de tiempo entre fila y fila, deberían ser identicos. En caso de no serlos, el programa adoptará como intervalo de tiempo la diferencia de tiempo entre la primera y segunda muestra.  
Se adjunta un ejemplo del mismo en la carpeta de ejemplos: **Hard\10-Sintesis_Desde_Excel\Senal Inventada.xlsx**   
Cabe destacar que no importa el valor numérico que se utiliza, solo la proporcion y la forma de la señal, ya que luego el programa ECG Viewer lo reescalará para hacer una aprovechamiento óptimo de la resolucion

![image](https://github.com/user-attachments/assets/354662b7-6967-4be5-92e6-197b1e8904bb)

## Paso 2 (Opcional) Graficarla para verificar su aspecto
Graficar la señal para ver su forma, suele ser de suma importancia, por lo cual se recomienda hacerlo para hacer ajustes en los datos en caso de ser requerido. Dicho esto, **solo hay que concentrarse en lograr la forma de onda deseada**.  
Guardar el archivo.

![image](https://github.com/user-attachments/assets/51c6d0c5-ccf2-4b1b-9d84-abc0f2994896)

## Paso 3. Abrir el archivo xlsx y exportarlo a tabla C++
Desde el programa ECG Viewer, utilizar la función de importar desde XLSX para abrir el archivo creado en el paso anterior.
Una vez abierto dirigirse a la opcion **"Exportar a tabla lenguaje de Prog."** y exportar la tabla a un archivo con los parametros por default (estilo C/C++, salto de linea c/10 valores y escalar para 10 bits), y exportar los datos.
Al exportar, el programa mostrará una ventana indicando que el proceso finalizó correctamente.

![image](https://github.com/user-attachments/assets/e66f9eba-7e6d-4e8b-a5ea-56f230ea6ac9)

**Atencion:** Al exportarse la señal, no importa la calibración ni el periodo de muestreo ya que el programa re-escalar buscará una amplitud perfecta para aprovechar al maximo toda la resolución pedida, conservando toda la claridad de la señal original.

## Paso 4. Crear el programa.
Crear el programa para el proyecto en el IDE de Arduino (o el que corresponda). Tomar el archivo generado en el paso anterior, abrirlo, copiar la tabla y pegarla al comienzo del mismo.
Para este ejemplo se utilizó una tabla muy pequeña (32 valores), lo cual es lo mas comun en las tablas de señales "generadas a mano", pero en caso de que la misma posea alguna de las siguientes caracteristicas:
* Escalada a 8 bits y con un nro. de filas cercano a la memoria RAM del dispositivo (un 80% de la RAM o mas)
* Escalada a 10 bits y con un nro. de filas cercano a la mitad de la memoria RAM (un 40% de la RAM o mas)
Se deberá usar la directiva PROGMEM y leer con la función _**pgm_read_byte()**_ en el primer caso y _**pgm_read_word()**_ en el segundo. Ver ejemplo de [Sintesis desde captura - Simulador ECG](https://github.com/tresvi/ECG_Viewer/wiki/S%C3%ADntesis-desde-captura-%E2%80%90-Simulador-ECG)  


```cpp
const unsigned char tabla[32] PROGMEM = {0 ,85 ,170 ,255 ,0 ,85 ,170 ,255 ,0 ,8 ,17 ,20 ,21 ,21 ,21 ,20 ,17 ,8 ,255 ,255
	 ,255 ,255 ,255 ,255 ,255 ,255 ,255 ,255 ,0 ,0 ,0 ,0
};
```

Esta directiva en los vectores, hace que dicho vector se almacene en memoria flash de programa, dado que de manera contraria, tal cantidad de datos no podria almacenarse en RAM. Por esto, cuando haga falta acceder a dicho contenido del vector, se hará por medio de la función **pgm_read_word(&tabla[i]);**

A continuación del vector tabla pegado, colocar el resto del código fuente  

```cpp
const unsigned char tabla[32] PROGMEM = {0 ,85 ,170 ,255 ,0 ,85 ,170 ,255 ,0 ,8 ,17 ,20 ,21 ,21 ,21 ,20 ,17 ,8 ,255 ,255
	 ,255 ,255 ,255 ,255 ,255 ,255 ,255 ,255 ,0 ,0 ,0 ,0
};

#include <avr/pgmspace.h>

const int pwmPin = 9;

void setup() {
  pinMode(pwmPin, OUTPUT);

  // Seteo Timer1 para tener la
  // frec. maxima de PWM (62.5 kHz)
  TCCR1A = _BV(COM1A1) | _BV(WGM11); 
  TCCR1B = _BV(WGM13) | _BV(CS10);  
}

void loop() {
  for (int i = 0; i < 10; i++) {
    analogWrite(pwmPin, tabla[i]);
    //Delay para tiempo de muestreo
    delayMicroseconds(10000);
  }
}

```

## Paso 4. Circuito en Proteus

![image](https://github.com/user-attachments/assets/f129078c-16ff-4297-be4d-916d5e9c740c)

El circuito en proteus es un filtro pasa bajo de 2do orden, el cual como principal función tiene filtrar los 62,5KHz de la frecuencia base del PWM. Una vez cargado el programa, comenzar la simulación. Podré visualizarce la señal dibujada en excel

# Resultados

En el osciloscopio de proteus pueden verse 3 señales:
* Canal A (amarillo): Señal ECG Original, la cual fue capturada para luego ser sintetizada
* Canal B (azul): Señal sintetizada en PWM y filtrada. 
* Canal c (bordó): Señal a la salida del dispoisitivo, luego de pasar por el atenuador/amplificador de salida.  

Comparando visualmente puede verse la perfecta similitud de la señal filtrada y su gran calidad.
![image](https://github.com/user-attachments/assets/6a340463-8896-4dc2-8c16-a64569f6c09e)

## Simulando Taquicardia

Si elevamos la frecuencia cardiaca desde el potenciometro correspondiente, podemos ver la simulación de una taquicardia con un notable aumento en la frecuencia de la señal sintetizada.  

![image](https://github.com/user-attachments/assets/0e5a9121-06c7-463d-9e1e-70ad3aaf5483)


## Simulando Bradicardia
Si bajamos la frecuencia cardíaca desde el potenciometro correspondiente, podemos ver la simulación de bradicardia con un notable descenso en la frecuencia de la señal sintetizada.  

![image](https://github.com/user-attachments/assets/15360218-aad0-4083-a7d1-768c619160c6)
