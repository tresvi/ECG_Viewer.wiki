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


