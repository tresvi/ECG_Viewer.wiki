# Ejemplos Básicos (EN CONSTRUCCION)

## Lectura de potenciómetro
En este ejemplo se podrá ver el funcionamiento básico del una captura. En este ejemplo se elije no usar calibración y dejar los valores en crudo del ADC del microcontrolador del arduino nano utilizado (valores de 0 a 1023 para una entrada de 0 Volt a 5 Volt respectivamente).
|Circuito  | Calibracion|
|----------|------------|
|          |            |

Si se desea usar de voltimetro graficador, puede calibrarse de la siguiente manera

|        | Valores en Bits  | Mapean con valores|
|--------|------------------|--------------|
| Mínimo | 0                | 0.000        |
| Máximo | 1023             | 5.000        |

Unidad del eje Y: **Volts**

## Lectura de carga de Capacitor