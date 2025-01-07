# Descripción
Ejemplo simbólico de captura de variación de temperatura en tiempo real. El ensayo completo de la lectura de como y cuanto varía la temperatura en un horno o camara, recibe el nombre de perfíl térmico y es un ensayo muy comun en laboratorios del ramo alimenticio y farmacéutico (donde se suele realizar con 12 sensores en simultaneo en diferentes ubicaciones del equipo).  
El circuito del ejemplo puede encontrarse dentro de la carpeta de ejemplos descomprimida en **Hard\4-Tacometro\Tacometro.pdsprj**

# Operación
El objeto **Oven** de proteus representa a una recinto que contiene una sustancia (gas/liquido/solido, cualquier cosa) y una resistencia calefactora, mas una salida de tensión que representa la temperatura en su interior. Esto nos permite abstraernos del tipo de sensor enfoncandonos en leer directamente la temperatura como tensión en mV y poder observar el resultado de la simulación de este sistema físico. El comportamiento del sistema depende exclusivamente de los parámetros una sustancia. En este ejemplo, se ajustaron los parámetros de forma que la calefacción se realice en tiempos cortos a fines de no extender la simulación demasiados minutos.  
Al presionar la llave **Switch1** comenzará el proceso de calentamiento del horno.

![image](https://github.com/user-attachments/assets/d69ddff1-22b3-44db-a6e5-e2c7974115a1)


## Calibración y ajustes
Calibración: **Usar valores en crudo recibidos por el puerto**  
Unidad eje Y: **ºC**  
T.Muestreo[ms]: 100.0

## Curva de respuesta del ejemplo
![image](https://github.com/user-attachments/assets/3668c6c6-05fb-4c4f-951f-68c5f5fc0079)

