# Descripción
En el siguiente ejemplo se partirá desde una señal inventada en un archivo de excel a gusto del usuario, y finalmente se construirá un dispositivo para generar la misma. Se utilizará la plataforma Arduino, **pero puede utilizarse cualquier tipo de Microcontrolador que se pueda programar en C o C++, como PICs, ESP32, etc.**  


# Procedimiento 

## Paso 1. Crear la señal deseada
Abrir el programa Microsoft Excel, crear una tabla donde **en la primer columna esten los datos de tiempo, y en la segunda los datos del valor de la señal**.
Graficarla para ver la forma de la señal. Hacer los ajustes requeridos en los numeros para lograr la señal deseada. Cabe destacar que no importa el valor numérico que se utiliza, solo la proporcion y la forma de la señal, ya que luego el programa ECG Viewer lo reescalará para hacer una aprovechamiento óptimo de la resolucion. Dicho esto, **solo hay que concentrarse en lograr la forma de onda deseada**.  
Guardar el archivo.
Se adjunta un ejemplo del mismo en la carpeta de ejemplos: **Hard\10-Sintesis_Desde_Excel\Senal Inventada.xlsx**   

![image](https://github.com/user-attachments/assets/51c6d0c5-ccf2-4b1b-9d84-abc0f2994896)

## Paso 2. Abrir el archivo xlsx y exportarlo a tabla C++
Desde el programa ECG Viewer, utilizar la función de importar desde XLSX para abrir el archivo creado en el paso anterior.
Una vez abierto dirigirse a la opcion **"Exportar a tabla lenguaje de Prog."** y exportar la tabla a un archivo con los parametros por default (estilo C/C++, salto de linea c/10 valores y escalar para 10 bits), y exportar los datos.
Al exportar, el programa mostrará una ventana indicando que el proceso finalizó correctamente.

![image](https://github.com/user-attachments/assets/e66f9eba-7e6d-4e8b-a5ea-56f230ea6ac9)

**Atencion:** Al exportarse la señal, no importa la calibración ni el periodo de muestreo ya que el programa re-escalar buscará una amplitud perfecta para aprovechar al maximo toda la resolución pedida, conservando toda la claidad de la señal original.

## Paso 3. Crear el programa.
Crear el programa para el proyecto en el IDE de Arduino (o el que corresponda). Tomar el archivo generado en el paso anterior, abrirlo y copiar la tabla y pegarla al comienzo del mismo, en algunos compiladores C, podria ser necesario pegarla despues de las instrucciones #include<>, en el IDE de Arduino no es necesario.  
Luego en la primer línea de la tabla pegada, a continuacion de la declaracion del tamaño que va entre corchetes, agregarle la palabra **PROGMEM**, si esta no la tiene, como se ve a continuación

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
