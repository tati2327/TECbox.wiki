
***
Algunos recursos del software necesarios para la ejecución de este proyecto son las siguientes.


### 1. Instalación de Angular 
Para la instalación de Angular vamos a ocupar primero los siguientes requerimientos:

| Elemento  | Descripción |
| ------------- | ------------- |
| Un IDE | Para poder editar el código. En este caso vamos a utilizar Visual Studio Code, pero se puede utilizar cualquier otro |
| Node y npm  | Para poder instalar Angular |
| CLI Angular 8 | Que será lo último que instalaremos |

### 2. Instalación de Bootstrap
Para la instalación de bootstrap en el proyecto se requiere pegar el siguiente codigo en el archivo index.html:


> `<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css">`

> `<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>`

> `<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.16.0/umd/popper.min.js"></script>`

> `<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.4.1/js/bootstrap.min.js"></script>`

### 3. JSON Server
Requerimientos para instalar json server:

| Elemento  | Descripción |
| ------------- | ------------- |
| NodeJS |  Es necesario contar con este entorno ya instalado en tu equipo, si aún no lo instalas, visita su página web y sigue los pasos |
| Cliente REST  | Este en realidad no es un requerimiento, pero es aconsejable para poder probar la API con distintos parámetros y escenarios antes de escribir una línea de código. Yo uso POSTMAN, pero cualquiera puede servir.|

La forma de instalación es corriendo el comando en la terminar (WINDOWS + R):
> `npm install -g json-server`