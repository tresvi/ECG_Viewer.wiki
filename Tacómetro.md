# Descripción
Este ejemplo muestra la implementación de un tacómetro. El circuito está reducido a un pulso recibido por un sensor colocado dentro del motor, pero simplemente puede ser reemplazado por un A3144 leyendo un iman en un rotor de un motor.
El circuito del ejemplo puede encontrarse dentro de la carpeta de ejemplos descomprimida en  Hard\4-Tacometro\Tacometro.pdsprj

# Operación
El modelo de motor de Proteus irá incrementando sus RPM con respecto a sus parametros fisicos simulados. El programa de arduino correspondiente, calcula las RPM en base a los pulsos recibidos por el encoder interno y lo envia por puerto serie.

![image](https://github.com/user-attachments/assets/687d9fbc-16a3-4799-a1d3-c9b8f716c627)

## Calibración y ajustes
Calibración: **Usar valores en crudo recibidos por el puerto**
Unidad eje Y: **RPM**  
