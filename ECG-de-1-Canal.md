# Descripción
Circuito de Electrocardiógrafo de 9 entradas canales (6 precordiales + 3 extremidades)
Ejemplo funcional de una electrocardiógrafo. En esta versión se removieron las etapas de filros activos que suelen distorsionar las señales capturadas. De esta manera se reduce ampliamente la complejidad del circuito. Las etapas removidas suelen filtrar las frecuencias de red electrica, las cuales son las principales fuentes de interferencia. Dicho filtrado será reemplazado por filtrado por software mucho mas agudo.  
El circuito del ejemplo puede encontrarse dentro de la carpeta de ejemplos descomprimida en **Hard\7-ECG_Basico\ECG_Basico.pdsprj**

![image](https://github.com/user-attachments/assets/72154544-2654-4edd-bc1a-8ddf8b0bb90f)


# Operación
Mas alla de la aplicación de los electrodos que requiere de un conocimiento especifico ([derivaciones ECG](https://www.youtube.com/watch?v=PjjCsNwuKSY)),
lo importante de este circuito será observar la captura de la señal. Al iniciar la simulación, **asegurarse que la denominada TEST-SWITCH permanezca cerrada para poder inyectar la señal de un ECG real capturado** **y que el canal esté ubicado en DI (derivacion 1)** (el led DI deberá estar encendido). El ECG durará 20 segundos de simulación. Durante el mismo, podrá verse la señal del mismo en los canales del osciloscopio.  Dicha señal será

![image](https://github.com/user-attachments/assets/3370644d-22b0-4fa9-b860-2ca54a8318ea)

Canal A: Señal de ECG real inyectada por el file source.  
Canal B: Señal capturada amplificada.  
Canal C: Señal amplificada y acondicionada a los niveles que el ADC requiere.

![image](https://github.com/user-attachments/assets/254670bd-73bb-4863-9ad1-a94b3e18b928)


## Calibración y ajustes
|          |  Valor bits |  Mapea con Valor   |
|----------|-------------|-------------|
|**Minimo**|  51         | -3.000      |
|**Maximo**|  969        | 3.000       |  

Unidad eje Y: **mV**  
T.Muestreo [ms]: **2.0**

**NOTA:** Los valores de calibración pueden fueron determinados en base al circuito simulado. Al armar el circuito físicamente, los mismos pueden requerir ajuste según lo explicado en la sección de Calibración del Programa.

## Señal capturada
![image](https://github.com/user-attachments/assets/d7e6d785-6727-43c8-9911-a54eef1c0553)

En caso de armar el prototipo con componentes, tener en cuenta utilizar los filtros del programa para mejorar la calidad de la señal.
