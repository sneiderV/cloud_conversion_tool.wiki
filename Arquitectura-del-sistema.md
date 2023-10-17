## Enunciado del proyecto

Una nueva compañía de cloud denominada cloud conversion tool (https://www.online-convert.com/) desea crear una aplicación web que será ofrecida gratuitamente a usuarios de internet para que estos puedan subir abiertamente diferentes formatos multimedia de archivos y cambiarles su formato o realizar procesos de compresión.

Cloud conversion tool tiene como objetivo convertirse en una navaja suiza de la conversión de archivos; la estrategia es desarrollar una aplicación fácil de utilizar, que con acceder a ella y elegir entre las opciones disponibles, en pocos pasos el usuario obtenga el recurso deseado. Por ejemplo, si el usuario requiere convertir un PDF en DOC, simplemente debe click en la opción conversor de documentos, seleccionar Convertir a DOC y nos aparece una página en la que subir el archivo original.

El modelo general de funcionamiento de la aplicación se basa en crear una cuenta en el portal web y acceder al administrador de archivos. Una vez la cuenta ha sido creada, el usuario puede subir archivos y solicitar el cambio de formato de estos para descargarlos. La aplicación web le permite a un usuario convertir archivos multimedia en línea de un formato a otro, seleccionando únicamente el formato destino.

La aplicación permite convertir entre los formatos de video:
* MP4 - WEBM - AVI - MPEG – WMV


Para esto la compañía de cloud debe desarrollar el backend de la aplicación web que les permita a los usuarios interesados utilizar la plataforma. 


## Requerimientos/Criterios de aceptación

1. (5%) Desarrollar y exponer un servicio REST (POST) para crear una cuenta de usuario en la aplicación.
Para crear una cuenta se deben especificar los campos: usuario, correo electrónico y contraseña. El
correo electrónico debe ser único en la plataforma dado que este se usa para la autenticación de los
usuarios en la aplicación.

2. (5%) Desarrollar y exponer un servicio REST (POST) para iniciar sesión en la aplicación web, el usuario
provee el correo electrónico/usuario y la contraseña con la que creó la cuenta de usuario en la
aplicación. La aplicación retorna un token de sesión si el usuario se autenticó de forma correcta, de lo
contrario indica un error de autenticación y no permite utilizar los recursos de la aplicación.
3. (5%) Desarrollar y exponer un servicio REST (GET) para listar todas las tareas de conversión de un
usuario, el servicio entrega el identificador de la tarea, el nombre y la extensión del archivo original,
a qué extensión desea convertir y si está disponible o no. El usuario debe proveer el token de
autenticación para realizar dicha operación.
4. (20%) Desarrollar y exponer un servicio REST (POST) para subir y cambiar el formato de un archivo. El
usuario debe proveer el archivo que desea convertir, el formato al cual desea cambiarlo y el token de
autenticación para realizar dicha operación. El archivo debe ser almacenado en la plataforma, se debe
guardar en base datos la marca de tiempo en el que fue subido el archivo y el estado del proceso de
conversión (uploaded o processed).
5. (10%) Desarrollar y exponer un servicio REST (GET) para obtener la información de una tarea de
conversión específica. El usuario debe proveer el token de autenticación para realizar dicha operación.
Además, el servicio REST (GET) debe permitir recuperar/descargar el archivo que original o el archivo
procesado de un usuario, suministrando una URL para cada archivo.
6. (5%) Desarrollar y exponer un servicio REST (DELETE) para borrar el archivo original y el archivo
convertido de un usuario, si y sólo si el estado del proceso de conversión es Disponible. El usuario
debe proveer el identificador de la tarea y el token de autenticación para realizar dicha operación.
7. (10%) Despliegue de la aplicación (Docker o Maquina Virtual).
8. (10%) Documento de arquitectura de la aplicación.
9. (10%) Colecciones, documentación y escenarios de pruebas en POSTMAN.


## Arquitectura Inicial - Entrega 1

### Modelo de contexto
![modelo-contexto drawio](https://github.com/sneiderV/cloud_conversion_tool/assets/1879188/fac5cc4b-989b-4de9-8fc1-bc89d5983556)

***

### Modelo de clases
![modelo-clases-2 drawio](https://github.com/sneiderV/cloud_conversion_tool/assets/1879188/8c2ba56d-b9b2-4825-bd6e-a55419f1073f)

***

### Modelo
![modelo-despliegue-2 drawio](https://github.com/sneiderV/cloud_conversion_tool/assets/1879188/729c06f9-cc80-46b1-ad21-8f781f358864)
 despliegue

***

### Modelo componentes
![modelo-componentes drawio](https://github.com/sneiderV/cloud_conversion_tool/assets/1879188/d1f23d28-9091-4a74-8b05-8b393b68b704)

