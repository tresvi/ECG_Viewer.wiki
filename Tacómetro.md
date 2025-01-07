# Descripción
Este ejemplo muestra la implementación de un tacómetro. El circuito está reducido a un pulso recibido por un sensor colocado dentro del motor, pero simplemente puede ser reemplazado por un A3144 leyendo un iman en un rotor de un motor. AL graficar las RPM, podrá verse la respuesta de aceleración del motor y determinarse la velocidad instantanea en cualquier segundo.  
El circuito del ejemplo puede encontrarse dentro de la carpeta de ejemplos descomprimida en  **Hard\4-Tacometro\Tacometro.pdsprj**

# Operación
El modelo de motor de Proteus irá incrementando sus RPM con respecto a sus parametros fisicos simulados. El programa de arduino correspondiente, calcula las RPM en base a los pulsos recibidos por el encoder interno y lo envia por puerto serie.

![image](https://github.com/user-attachments/assets/1e66799e-f2a2-4598-8b2b-a4594f39c184)

## Calibración y ajustes
Calibración: **Usar valores en crudo recibidos por el puerto**  
Unidad eje Y: **RPM**  
T.Muestreo[ms]: 1000.0

## Curva de respuesta del ejemplo
![image](https://github.com/user-attachments/assets/a45686aa-8c15-47f0-8b1e-68905c7b0b09)

