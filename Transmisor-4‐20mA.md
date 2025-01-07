# Descripción
Este ejemplo muestra la implementación de la lectura de un transmisor 4-20mA (reemplazado por su modelo equivalente). Los transmisores de 4-20mA son ampliamente utilizados para transmitir señales analógicas sensibles al ruido eléctrico o bien a la impedancia de los cables de transmisión. En la industria los usos mas comunes son para transmitir variables como temperatura, PH, peso, humedad y presión.
En el ejemplo actual,  se muestran varias formas de ajustarlo para poder prepararlo para la señal deseada.  
El circuito del ejemplo puede encontrarse dentro de la carpeta de ejemplos descomprimida en  **Hard\3-Transmisor_4_20mA\Transmisor_4_20mA.pdsprj**

# Operación
Para controlar el modelo equivalente del transmisor, alcanza con variar el potenciometro RV1 que controla una fuente de corriente. En la parte mas baja de su escala, generará 4mA, mientras que en la mas alta, generará 20mA. Dicha corriente al pasar por la resistencia de 250 Ohms, causará una caida de entre 1 y 5 Volts como máximo.  

![image](https://github.com/user-attachments/assets/687d9fbc-16a3-4799-a1d3-c9b8f716c627)

## Calibración y ajustes

### Mili-Amperimetro 4-20mA
|          |  Valor bits |  Mapea con Valor   |
|----------|-------------|-------------|
|**Minimo**|  205         | 4         |
|**Maximo**|  1023        | 20       |  

Unidad eje Y: **mA**  
T.Muestreo [ms]: **100**


### Transmisor de temperatura 4-20mA -> 0-200ºC
|          |  Valor bits |  Mapea con Valor   |
|----------|-------------|-------------|
|**Minimo**|  205         | 0         |
|**Maximo**|  1023        | 200       |  

Unidad eje Y: **ªC**  

### Transmisor de PH de 4-20mA -> 4-14
|          |  Valor bits |  Mapea con Valor   |
|----------|-------------|-------------|
|**Minimo**|  205         | 4         |
|**Maximo**|  1023        | 14       |  

Unidad eje Y: **PH**  

### Transmisor de peso 4-20A -> 0-500 Kg
|          |  Valor bits |  Mapea con Valor   |
|----------|-------------|-------------|
|**Minimo**|  205         | 0         |
|**Maximo**|  1023        | 500       |  

Unidad eje Y: **Kg**  
