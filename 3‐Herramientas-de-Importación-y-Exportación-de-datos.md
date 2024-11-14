# Herramientas de Importación y Exportación de datos  
En la barra de herramientas se encuentra la sección de herramientas de Importación y exportación de datos.  

![image](https://github.com/user-attachments/assets/d52e4166-11ff-4610-9b74-a109bb3ee0cd)  

Dichas herramientas se detallan a continuación

## 1-Importación desde archivo XLSX  ![image](https://github.com/user-attachments/assets/468c299d-8b0b-40aa-89e8-49bbd7301a48)  
Permite importar datos desde archivos de Excel formato XLSX. Para que los archivos sean compatibles deben tener un formato determinado. 
* En la 1er columna de la izquierda, se deberán encontrar los valores de tiempo, con intervalos regulares entre celda y celda para que sea correctamente interpretado (es decir por ejemplo 1, 2, 3 o 0.5, 1.0, 1.5, etc).
* En la 2da columna se deberán encontrar los valores del eje Y. No se requiere nada en particular sobre estos valores.
A continuación se muestra un ejemplo.  
![image](https://github.com/user-attachments/assets/70e78bb9-0cd0-4d60-9787-7eca33d306e7)
* Adicionalmente de forma opcional si se desea, se puede poner **solo en cada celda de la primera fila** un titulo en la primer fila de cada columna, como por ejemplo "Tiempo" y "Valores". El programa simplemente los ignorará y cargará el resto de los datos normalmente.
Dicho archivo se interpretará como una señal capturada, lo cual después permitirá exportarla a Proteus para simularla, o bien a una tabla estilo C/C++ o assembler para sintetizarla.

## 2-Exportación a Excel formato XLSX  ![image](https://github.com/user-attachments/assets/be43a744-a37b-4d00-8f8d-65aed3acf82f)  
Permite exportar los datos capturados a formato excel para utilizarlo en otras aplicaciones. El formato de exportación es identico al solicitado en la "Importación de XLSX"

## 3-Exportación a tabla de C/C++  ![image](https://github.com/user-attachments/assets/5bba5c40-512e-44b3-af64-192e9acd400f)
Esta función permite la sintesis de la señal en microcontroladores con compiladores escritos en C/C++ generando una tabla para incluir en el codigo fuente. La amplia mayoria de los microcontroladores comerciales poseen algun compilador en estos lenguajes. Mas adelante se dedicará una sección especial para esta herramienta.

## 4-Exportación a File generator de Proteus  ![image](https://github.com/user-attachments/assets/f64cfa4a-e235-421d-b7a7-7959ccac9236)
Exporta la señal a un archivo compatible con el generador del tipo file de Proteus para poder incluirla en una simulación. Mas adleante se dedicará una sección epsecial a esta funcionalidad.