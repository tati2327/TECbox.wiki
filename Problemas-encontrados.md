descripción detallada, intentos de solución sin éxito, soluciones encontradas con su descripción detallada, recomendaciones, conclusiones y bibliografía consultada para este problema específico.

Entre los problemas encontrados durante el desarrollo de la tarea se pueden encontrar los siguiente:

* Node_modules: El paquete node modules se subió a github, por lo que al momento de que otra persona descargara la nueva versión surgieron muchos problemas con paquetes que aparentemente no se encontraban al momento de la compilación. Se intentó instalar algunos módulos que parecían hacer falta, sin embargo lo único que mostró buenos resultados fue eliminar el paquete completo de node_modules y posteriormente usar el comando npm install. Se concluye que lo mejor es no subir el paquete node_modules a github.      

* Datepicker: La función datepicker al inicio no funcionó debido a que el navegador no estaba “agarrando” los links de las dependencias necesarias para su funcionamiento. Se intentó utilizar varios métodos de instalación de la dependencias necesarias, sin embargo lo único que funcionó fue poner los links necesarios en el archivo index.html

* Bootstrap: Se tuvieron algunos problemas relacionados con su instalación. Se pudo arreglar copiando el link en el index.html

* Transferir información: Se presentaron inconveniente en el proceso de pasar información de una vista de la página web a otra. Se intento manejar párametros para los componentes y utilizar estos como datos de entrada mas no funciono. La solución correcta fue hacer uso de localStorage para guardar algunas variables con su respectivo label.

* Obtener el valor de un input: Se presentaron problemas para obtener el valor de un campo de texto, ya que en muchos lugares lo hacían con _ngModules_ , pero no permitía pasar la información, así que se probó con asignar el id a los input de la siguiente manera _#id_ y pasar el dato a través del evento de click de algún botón.

* Dropdown menu: Al intentar implementar el componente dropdown se encontraron muchos inconvenientes. Inicialmente 
