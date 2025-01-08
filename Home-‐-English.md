# ECG Viewer

ECG Viewer is a free software for **signal capture and processing**. It can be used directly as an improved alternative to the[Arduino Serial Plotter](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-serial-plotter/) included in the Arduino IDE.  
Initially designed for **electrocardiographic and biomedical signals**, the project has evolved to support all types of signals, providing tools for electronic development and simulation in Proteus.

## Features:
* **Capture.** Allows capturing data sent through the serial port (physical or virtual) to be plotted in real-time.
* **Visualization and Editing.** Enables manipulation, editing, and performing measurements and inspection of captured signals.
* **Filtering.** Uses digital filtering algorithms to enhance signals via software, eliminating the need for hardware filtering, which complicates circuits and introduces signal distortions.
* **Signal synthesis.** Includes tools that greatly assist in the creation of low-frequency signal generation hardware, whether from captured signals or those created using**Notepad** or **Microsoft Excel**. Designed for any architecture with a **C** or **C++** compiler (ATMEGA, ESP32, PIC, etc.).


**[Download the latest version](https://github.com/tresvi/ECG_Viewer/releases )**  

Requirements:
* Windows 10 or later
* .NET Framework 4.8 [Download](https://go.microsoft.com/fwlink/?linkid=2088631)

| Visualization and Analysis  | Signal synthesis |
|----------|----------|
|![image](https://github.com/user-attachments/assets/08d9ec57-3848-43e0-8204-3f5dec5c4f16) | ![image](https://github.com/user-attachments/assets/6a340463-8896-4dc2-8c16-a64569f6c09e) |
|![image](https://github.com/user-attachments/assets/b88d274b-1a6a-4344-96af-301c83bb0863) | ![image](https://github.com/user-attachments/assets/9fd0a26f-5554-44af-86aa-6d243ea98643) |


***


# Basic Use
The capture will be performed from the serial port. The data to be captured on the port must be sent as integers with a newline after them (in Arduino, using(in Arduino, using Serial.println(integerValue)) The value does not need to have any special format.
## Port configuration
Before starting the capture, the serial port from which it will be performed must be configured. To do this, the port configuration section can be found at the bottom left. In this section, you can select the available (physical or virtual) port in Windows where the device is connected, in this case, the Arduino (usually **COM4**, but it may vary), select the baud rate (in this example **115200**), and choose the sampling interval at which the data will be sent (in this case, **100ms**). This last parameter is extremely important because, based on this sampling interval, the system will calculate the time values displayed on the X-axis.  

![image](https://github.com/user-attachments/assets/d08283cc-c22a-463c-a5c5-537e52fa6244)

Then, to visualize the value sent through the port, go to the **"Ajustes de Captura"** menu.    

![image](https://github.com/user-attachments/assets/4f69051a-d7ba-46e6-95ba-c6933a456a9b) 

And make sure that the **"Usar valores en crudo recibidos por el puerto"** option is enabled.
 
![image](https://github.com/user-attachments/assets/4e845791-7860-48c7-aed2-5c4c200ffeac)

## Basic Code Example for Arduino
Below is the basic way to send data to the program. This example is designed to be compiled in the Arduino IDE, but it can be replicated on any platform as long as the data format is respected: an integer number followed by a newline.
Notice how the value of the delay() function matches the sampling time (T.Muestreo) configured in the program.

```cpp
long valor=0;

void setup() {
    Serial.begin(115200);
}

void loop() {
 valor = analogRead(A0);
 
  //Print to the serial monitor
  Serial.println(valor);
  delay(100);
}
```


## Capture Start
To begin the reading, press the "Start Reading" button. At that moment, any existing graph will be cleared, and the values read from the port will start being recorded, using the chosen Y-axis scale. It is recommended to use the automatic scale, at least initially.
During the capture, only a fixed number of samples will be displayed on the screen (4000 by default), which will advance as the capture progresses. During the capture, you can also place markers (right-click on the point of interest) and save the capture if you wish.

## End of capture
To finish the capture, press the "Fin de Captura" button.  


 
# Wiki Index

- #### [Home](https://github.com/tresvi/ECG_Viewer/wiki)
- #### [Basic Tools](https://github.com/tresvi/ECG_Viewer/wiki/Herramientas-Basicas)
- #### [Advanced Filters Console](https://github.com/tresvi/ECG_Viewer/wiki/2%E2%80%90Consola-de-Filtros-Avanzados)
- #### [Data Import and Export Tools](https://github.com/tresvi/ECG_Viewer/wiki/3%E2%80%90Herramientas-de-Importaci%C3%B3n-y-Exportaci%C3%B3n-de-datos)

***

- #### [Capture Examples](https://github.com/tresvi/ECG_Viewer/wiki/Ejemplos-de-captura)
  - #### [Basic Examples](https://github.com/tresvi/ECG_Viewer/wiki/Ejemplos-B%C3%A1sicos)
  - #### [PT100 Thermometer](Termómetro-con-PT100)
  - #### [4-20mA Transmitter](https://github.com/tresvi/ECG_Viewer/wiki/Transmisor-4%E2%80%9020mA)
  - #### [Tachometer](https://github.com/tresvi/ECG_Viewer/wiki/Tac%C3%B3metro)
  - #### [Solid State Thermometer using LM35](https://github.com/tresvi/ECG_Viewer/wiki/Term%C3%B3metro-con-LM35)
  - #### [Oven](https://github.com/tresvi/ECG_Viewer/wiki/Horno)
  - #### [Single Channel Electrocardiograph](https://github.com/tresvi/ECG_Viewer/wiki/ECG-de-9-Canales)
- #### [Synthesis Examples](https://github.com/tresvi/ECG_Viewer/wiki/Ejemplos-de-S%C3%ADntesis)
  - #### [Synthesis from Capture. Electrocardiograph Simulator](https://github.com/tresvi/ECG_Viewer/wiki/S%C3%ADntesis-desde-captura-%E2%80%90-Simulador-ECG)
  - #### [Synthesis from Excel](https://github.com/tresvi/ECG_Viewer/wiki/S%C3%ADntesis-desde-Excel)
