# Captura
La captura se realizará desde el puerto serie. Los datos que se capturarán del puerto deberán ser enviados como numeros enteros con un salto de linea despues del mismo (en arduino con Serial.println(valorEntero)) el valor no necesita tener ningun formato especial.
## Configuración del puerto
Antes de realizar la captura, deberá configurarse el puerto serie desde donde se realizará la misma. Para ello, debajo a la izquierda, se observará la sección de configuración de puerto. En ella se podrá seleccionar cualquier puerto disponible en Windows, seleccionar la velocidad de transmisión y seleccionar el intervalo de muestreo con el cual se enviará la muestra. Este ultimo es sumamente importante, porque en base a este intervalo de muestreo, el sistema calculará los valores de tiempo mostrados en el eje X.  

![image](https://github.com/user-attachments/assets/d08283cc-c22a-463c-a5c5-537e52fa6244)

Luego, para poder visualizar el valor que se envie por el puerto, entrar al menú de **"Ajustes de captura"**  

![image](https://github.com/user-attachments/assets/4f69051a-d7ba-46e6-95ba-c6933a456a9b) 

Y asegurarse que la opción **"Usar valores en crudo recibidos por el puerto"** se encuentre activada  
 
![image](https://github.com/user-attachments/assets/4e845791-7860-48c7-aed2-5c4c200ffeac)

## Ejemplo de código básico para Arduino
Se muestra a continuación la forma básica de enviar datos al programa. Este ejemplo esta pensado para compilar en el IDE de Arduino, pero basicamente puede ser replicado en cualquier plataforma siempre y cuando se respete el formato de los datos: NroEntero, seguido de un salto de línea.
Obserbar como el valor de la función delay() coincide con el valor configurado en el programa como T.Muestreo.

```cpp
long valor=0;

void setup() {
    Serial.begin(115200);
}

void loop() {
 valor = analogRead(A0);
 
  //Imprimimos por el monitor serie
  Serial.println(valor);
  delay(100);
}
```


## Inicio de captura
Para iniciar la lectura, presionar el boton "Iniciar Lectura". En ese momento, se borrará cualquier grafico presente en la grafica, y se comenzará a registrar los valores leidos por el puerto, utilizando la escala de eje Y que se haya elegido. Se recomienda utilizar al menos el principio, la escala automatica.
La visualizacion durante la captura solo mostrará un numero fijo maximo de muestras en pantalla (4000 por default), que iran avanzando conforme avance la captura. Durante la captura también podrá colocar marcadores (click derecho sobre el punto de interes) e ir guardando la captura si asi lo desea.

## Fin de captura
Para finalizar la captura, presionar el botón "Finalizar Lectura".


# Herramientas Básicas

## Zoom Horizontal
El sistema cuenta unicamente con zoom horizontal y se encuentra habilitado por default. Para realizar zoom sobre una señal, alcanza situarse sobre el lugar donde se quiere empezar a hacer zoom, presionar el boton izquierdo del mouse y sin soltar, desplazar hasta el final de la seccion a hacer zoom y soltar. 

## Marcadores
Para colocar marcas en el gráfico, dar **clic derecho** en la gráfica sobre el punto deseado. Esto colocará una linea punteada vertical marcando el lugar, y habilitará la posibilidad de ingresar un texto descriptivo sobre la marca.  
![image](https://github.com/user-attachments/assets/ad59da51-0a16-465e-859c-da38e1c15b4f)  
Dichos puntos quedarán fijos a la gráfica en la coordenada en la cual se creó, con el comentario resumido al costado.

# Herramientas de visualización
Son las herramientas de mayor utilidad a la hora de analizar y modificar la gráfica.  

![image](https://github.com/user-attachments/assets/06d7dfd6-4223-42a7-a0be-cc5db6639db3)


## 1. Reset Zoom  ![image](https://github.com/user-attachments/assets/6dd52b90-8507-48d4-b9d8-9a10314dfbe8)  
Para deshacer el zoom, puede presionar el botón "Reset Zoom".  Permite deshacer el zoom, y mostrar toda la gráfica en una pantalla.

## 2. Regla y cursor  ![image](https://github.com/user-attachments/assets/7fb7332f-d755-4ac5-902b-708468a40f0d)
Para activar la regla, deberá presionar el boton "Regla" en la barra de herramientas. El botón quedará presionado y mientras esté presionado, **la funcionalidad de Zoom permanecerá desactivada** para dejar paso a la de la regla.  
De manera similar al zoom, podrá seleccionar un area sobre el gráfico, en ella se visualizará un recuadro en donde se detallará con presición los valores del segmento de tiempo (horizontal) y de amplitud (vertical) encuadrada. Esta herramienta permitirá medir con mucha mayor precisión y rapidez estas variables que si se tratara de usar la escala del gráfico.
![image](https://github.com/user-attachments/assets/0bcbce39-1190-45cf-b2bc-47c223f85105)  

## Cursor
Con la función de regla, también se activa la función de Cursor. Si en lugar de seleccionar un area con el mouse, simplemente se hace clic en un punto de la gráfica, dicho punto de marcará con una interseccion de líneas y el valor exacto de dicho punto (tiempo y amplitud) se mostrará en la barra de herramientas.  

![image](https://github.com/user-attachments/assets/131a1514-c0f1-4bbd-8ac8-7f68dbb0f37a)  

## 3. Configuración de grilla  ![image](https://github.com/user-attachments/assets/81e72c74-7296-485f-9dbe-b438ff619a40)
Establece la grilla con las divisiones estandar de un ECG

## 4. Tijera  ![image](https://github.com/user-attachments/assets/6082341e-4795-4124-9d0f-89619bfb6c74)
La herramienta tijera sirve para recortar el gráfico en caso de querer conservar solo algun segmento de él. El recorte se hará en la porción visualizada del mismo, es decir, se deberá hacer zoom sobre la parte que se desee conservar, luego presionar el boton de la tijera para solo conservar dicha parte y descartar el resto. Al recortarlo, se preguntará si se desea reiniciar el tiempo a 0 en el comienzo del gráfico.

## 5. Administrar Marcadores  ![image](https://github.com/user-attachments/assets/9c67a816-13e7-416f-9676-26b90065fd17)
Permite abrir la lista de marcadores colocados en el gráfico y editarlos/eliminarlos.

## 6. Ajustes de Captura  ![image](https://github.com/user-attachments/assets/4a65be8d-e887-42f9-a6ee-0dd9f86ac84c)
Permite configurar los parámetros relacionados a la captura como la calibración. Debido a su importancia, se tratará en una sección dedicada.

## 7. Configuración de Ejes  ![image](https://github.com/user-attachments/assets/96656b0b-ad9d-482e-bc01-cf4044c2b79f)
Permite configurar si la escala en Y se configurará de manera automática, o bien, que escala se desea utilizar.  

![image](https://github.com/user-attachments/assets/bbddad3f-95af-430a-9fc0-cb6c06f2693b)  

# Herramientas de Análisis y Filtrado de Señal
En la parte inferior de la pantalla se encuentra la sección de "Análisis y filtrado de señal". En ellas se encuentran las herramientas fundamental para el estudio y el acondicionamiento de las mismas.  

![image](https://github.com/user-attachments/assets/1e518222-cd75-4fc9-916a-9eac1e60a267)

## 1. Filtro Pasabajo de 50Hz
Dado que las frecuencias que mayor interferencias causan son las de red, las cuales normalmente suelen ser de 50Hz o 60Hz según el país, se dejan un acceso directo a un filtro pasa bajo de 49Hz, el cual descartará las frecuencias mayores a 49Hz, incluidas las mencionadas frecuencias.

## 2. Filtros Avanzados
Permite acceder a la consola de filtros personalizados que se verá mas adelante.

## 3. Vista de espectro
Permite visualizar el espectro de la señal, lo cual es de una gran utilidad para identificar señales de ruido que contaminan la señal original a analizar. A continuación se muestra el espectro de una señal ECG en la cual se observa una componente de 50Hz la cual es un claro ruido sobre la misma.
![image](https://github.com/user-attachments/assets/a70626df-9218-434a-adb7-cd47caf80782)  
