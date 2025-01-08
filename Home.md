# ECG Viewer

ECG Viewer es un software libre para **captura y procesamiento** de señales, puede ser utilizado de manera directa como una alternativa mejorada del [Arduino Serial Plotter](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-serial-plotter/) incluido en el Arduino IDE.  
Inicialmente diseñado para señales **electrocardiográficas y biomédicas**, el proyecto fue evolucionando para aceptar todo tipo de señales, brindando así herramientas para el desarrollo electrónico y la simulación en Proteus.

## Funcionalidades:
* **Captura.** Permite capturar a través del puerto serie (físico o virtualizado) datos enviados para ser graficados en tiempo real.
* **Visualización y Edición.** Permite manipular, editar y realizar métricas e inspección de las señales capturadas.
* **Filtrado.** Mediante algoritmos de filtrado digital permite mejorar las señales por software evitando así tener que realizar filtrado por hardware, lo que complica los circuitos e introduce distorsiones a la señales.
* **Síntesis de señales.** Posee herramientas que facilitan de sobremanera y asisten en la creación de hardware de generacion de señales de baja frecuencia, ya sean capturadas o creadas en herramientas como **Notepad** o **Microsoft Excel**. Pensado para cualquier arquitectura que posea compilador **C o C++** (ATMEGA, ESP32, PIC, etc).


**[Descargar la ultima versión](https://github.com/tresvi/ECG_Viewer/releases )**  

Requerimientos:
* Windows 10 o Superior
* .NET Framework 4.8 [Descargar](https://go.microsoft.com/fwlink/?linkid=2088631)

| Visualizacion y Análisis  | Síntesis de señales |
|----------|----------|
|![image](https://github.com/user-attachments/assets/08d9ec57-3848-43e0-8204-3f5dec5c4f16) | ![image](https://github.com/user-attachments/assets/6a340463-8896-4dc2-8c16-a64569f6c09e) |
|![image](https://github.com/user-attachments/assets/b88d274b-1a6a-4344-96af-301c83bb0863) | ![image](https://github.com/user-attachments/assets/9fd0a26f-5554-44af-86aa-6d243ea98643) |


***


# Uso básico
La captura se realizará desde el puerto serie. Los datos para capturar en el puerto deberán ser enviados como números enteros con un salto de linea despues del mismo (en arduino con Serial.println(valorEntero)) el valor no necesita tener ningun formato especial.
## Configuración del puerto
Antes de realizar la captura, deberá configurarse el puerto serie desde donde se realizará la misma. Para ello, debajo a la izquierda, se observará la sección de configuración de puerto. En ella se podrá seleccionar el puerto (físico o virtual) disponible en Windows en **donde se haya conectado el dispositivo**, en este caso el Arduino (normalmente **COM4**, pero puede variar), seleccionar la velocidad de transmisión (en este ejemplo **115200**) y seleccionar el intervalo de muestreo con el cual se enviará la muestra (en este caso **100mS**). Este ultimo es sumamente importante, porque en base a este intervalo de muestreo, el sistema calculará los valores de tiempo mostrados en el eje X.  

![image](https://github.com/user-attachments/assets/d08283cc-c22a-463c-a5c5-537e52fa6244)

Luego, para poder visualizar el valor que se envie por el puerto, entrar al menú de **"Ajustes de captura"**  

![image](https://github.com/user-attachments/assets/4f69051a-d7ba-46e6-95ba-c6933a456a9b) 

Y asegurarse que la opción **"Usar valores en crudo recibidos por el puerto"** se encuentre activada  
 
![image](https://github.com/user-attachments/assets/4e845791-7860-48c7-aed2-5c4c200ffeac)

## Ejemplo de código básico para Arduino
Se muestra a continuación la forma básica de enviar datos al programa. Este ejemplo esta pensado para compilar en el IDE de Arduino, pero basicamente puede ser replicado en cualquier plataforma siempre y cuando se respete el formato de los datos: NroEntero, seguido de un salto de línea.
Observar como el valor de la función delay() coincide con el valor configurado en el programa como T.Muestreo.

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

 
# Índice de la Wiki

- #### [Home](https://github.com/tresvi/ECG_Viewer/wiki)
- #### [Herramientas Básicas](https://github.com/tresvi/ECG_Viewer/wiki/Herramientas-Basicas)
- #### [Consola de Filtros Avanzados](https://github.com/tresvi/ECG_Viewer/wiki/2%E2%80%90Consola-de-Filtros-Avanzados)
- #### [Herramientas de Importación y Exportación de datos](https://github.com/tresvi/ECG_Viewer/wiki/3%E2%80%90Herramientas-de-Importaci%C3%B3n-y-Exportaci%C3%B3n-de-datos)

***

- #### [Ejemplos de Captura](https://github.com/tresvi/ECG_Viewer/wiki/Ejemplos-de-captura)
  - #### [Ejemplos Básicos](https://github.com/tresvi/ECG_Viewer/wiki/Ejemplos-B%C3%A1sicos)
  - #### [Termómetro con PT100](Termómetro-con-PT100)
  - #### [Transmisor 4-20mA](https://github.com/tresvi/ECG_Viewer/wiki/Transmisor-4%E2%80%9020mA)
  - #### [Tacómetro](https://github.com/tresvi/ECG_Viewer/wiki/Tac%C3%B3metro)
  - #### [Termómetro con LM35](https://github.com/tresvi/ECG_Viewer/wiki/Term%C3%B3metro-con-LM35)
  - #### [Horno](https://github.com/tresvi/ECG_Viewer/wiki/Horno)
  - #### [Electrocardiógrafo de 9 Canales](https://github.com/tresvi/ECG_Viewer/wiki/ECG-de-9-Canales)
- #### [Ejemplos de Síntesis](https://github.com/tresvi/ECG_Viewer/wiki/Ejemplos-de-S%C3%ADntesis)
  - #### [Síntesis desde captura. Simulador ECG](https://github.com/tresvi/ECG_Viewer/wiki/S%C3%ADntesis-desde-captura-%E2%80%90-Simulador-ECG)
  - #### [Síntesis desde Excel](https://github.com/tresvi/ECG_Viewer/wiki/S%C3%ADntesis-desde-Excel)
