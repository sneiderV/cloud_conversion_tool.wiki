## ▶️ Ejecutando los componentes

1. Descargar o clonar el repositorio
2. Abrir una terminal de comandos y dirigir el apuntamiento a la carpeta del proyecto
   
    `cd cloud_conversion_tool`
   
4. Crear un nuevo ambiente virtual `python3 -m venv nuevo_ambiente`, activarlo `source nuevo_ambiente/bin/activate`.

5. Instalar dependencias `pip install flask` , `pip install flask-restful`, `pip install flask-marshmallow`

6. Configurar variables de entorno `export FLASK_APP=app.py`, `export FLASK_DEBUG=1`, `export FLASK_ENV=development`

7. Localizar el archivo que tiene por nombre `docker-compose.yml` y ejecutar el comando `docker-compose up` y esperar mientras se descargan las imagenes de los recursos y se construyen los contenedores.

   <img width="300" alt="image" src="https://github.com/sneiderV/cloud_conversion_tool/assets/20799651/a8bc8aca-27a5-416b-a2db-0003a5eea03b">

 
8. Visualizar la creación y ejecución activa de 4 contenedores.
   
   <img width="1326" alt="image" src="https://github.com/sneiderV/cloud_conversion_tool/assets/20799651/2722c756-1fc5-4401-a884-8650fb12b6e6">
   <img width="566" alt="image" src="https://github.com/sneiderV/cloud_conversion_tool/assets/105640955/23d345ee-fa35-4bb6-b9a7-4a5a348b87d9">


9. En el folder `/collections` se encuentrar dos archivos `.json` que puede importar directamente en la aplicación Postman.

   También, tiene a disposición la [documentación](https://documenter.getpostman.com/view/30660012/2s9YRCVqp2) de la Api en el siguiente [link](https://documenter.getpostman.com/view/30660012/2s9YRCVqp2).

   <img width="300" alt="image" src="https://github.com/sneiderV/cloud_conversion_tool/assets/20799651/23e2cb9f-cd75-4cb2-94cd-971a6db2effd">

   Colección importada en Postman:
   
   <img width="209" alt="image" src="https://github.com/sneiderV/cloud_conversion_tool/assets/20799651/b0daf9f2-f996-4ee0-b7e3-8b26a7f08e60">

   Recomendamos el siguiente orden de ejecución, para probar el sistema:
   
   | Paso  | Descripcion | Nombre Request |
   | :---: | :---------: | :--------------:|
   | 1 | Crear el usuario. | `signup` |
   | 2 | Realizar login. | `login` |
   | 3 | Crear tarea. | `task` |
   | 4 | Listar tareas del usuario. | `tasks` |
   | 5 | Buscar tarea por id del usuario. | `task by id` |
   | 6 | Eliminar tarea. | `delete` |
   

______