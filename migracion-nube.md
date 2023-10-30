# Arquitectura


## Arquitectura de despliegue (original con Docker)

![image](https://github.com/sneiderV/cloud_conversion_tool/assets/1879188/b99e44a2-34c3-44e6-9437-d50bea6c1ea5)


## Arquitectura de despliegue con servicios de GCP (Google Cloud Platform)

![image](https://github.com/sneiderV/cloud_conversion_tool/assets/1879188/e46ef462-3647-436e-b260-00170943d063)


## Consideraciones para escalar el sistema

Con la arquitectura de software planteada para el sistema Cloud Conversion Tool (CCT), se evidencia que es un buen inicio de una arquitectura que soporta los usuarios mencionados en los escenarios de pruebas en comparación con el despliegue On Site; todo el sistema en una sola máquina.

Consideramos que la arquitectura es la adecuada hasta el momento, dado que cada instancia realiza una única acción a nivel del sistema, sin contar la instancia que contiene el servidos de encolamiento. Podríamos, considerar que el contenedor de Redis puede ser excluido de la instancia de la aplicación y migrar a un servicio en la nube o a una instancia dedicada al manejo de mensajes al igual que el servidor de archivos; que no sea una instancia, sino un servicio en la nube que nos permita auto escalar y que los archivos tengan un TTL de almacenamiento en nuestro recurso computacional.

Una de las limitaciones o cuello de botella de esta prueba es el espacio en disco en el servidor de archivos, por la funcionalidad de nuestro sistema; si un usuario carga un archivo en formato MP4 de 2.4 MB y lo convierte en formato AVI, la calidad aumenta, dando como resultado un recurso AVI de 840MB. Ahora asumamos que el usuario hace 20 peticiones con esta configuración y son procesadas exitosamente por nuestro sistema:


`(2.4MB) (20) + (840MB) (20) = (20) (860MB) = 17200MB = 17.2GB`


Como se puede evidenciar en el calculó anterior, con 20 peticiones debemos contar con 17.2GB en nuestro servidor de archivos como mínimo, sin embargo, esto no es escalable.
