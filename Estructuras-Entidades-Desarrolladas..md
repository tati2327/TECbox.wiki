Según los requerimientos del software se plantearon las siguientes entidades. 

1. Para la Vista de Administración se creó las entidades: Trabajadores, Roles, Vendedores, Sucursales, Productos y Rutas.
2. Para la Vista de Bodeguero se creó las entidades: Rastreo de Paquetes y Estado de Paquetes. 
3. Para la Vista de Cliente se creó las entidades Clientes, Estado de Paquete y Compra de Productos. 
4. Para la Vista de Reportes la entidades son: Más Vendidos, Paquetes Entregados y Listado de Reparto.

Cada una de las entidades fueron creadas con los atributos que los requerimientos especifican, y fueron creadas en un archivo .json en el API.

Para Administración/Trabajadores los atributos son:
* Número de cédula : Atributo Llave (int)
* Nombre completo : Atributo (string)
*  Fecha de Nacimiento : Atributo (string)
* Sucursal en la que trabaja : Atributo  (string)
* Salario por mes : Atributo (int) 
* Salario por hora : Atributo Derivado (int)

Para Administración/Roles los atributos son:
* Nombre : Atributo Llave (string)
* Descripción : Atributo (string)




Para Administración/Vendedores los atributos son:
* Cédula : Atributo Llave (int)
* Tipo de Cédula : Atributo (string)
* Nombre : Atributo (string)

Para Administración/Sucursales los atributos son:
* Nombre : Atributo Llave (string)
* Encargado : Atributo (string)
* Teléfono : Atributo (int)
* Dirección : Atributo Compuesto (string)
* Provincia : Atributo de Dirección (string)
* Cantón : Atributo de Dirección (string)
* Distrito : Atributo de Dirección (string)
* Señas : Atributo de Dirección (string)

Para Administración/Productos los atributos son:
* Código de barras : Atributo Llave (int)
* Nombre : Atributo (string)
* Descripción : Atributo (string)
* Vendedor : Atributo (string)
* Precio : Atributo (int)
* Descuento : Atributo (int)
* Impuesto : Atributo (int)

Para Administración/Rutas los atributos:
* Código: Atributo Llave (int)
* Ruta : Atributo Multivaluado (string)

Para Bodeguero/Rastreo de Paquetes los atributos:
* Código : Atributo Llave (int)
* Cliente: Atributo (string)
* Descripción: Atributo (string)
* Fecha Estimada: Atributo (string)

Para Bodeguero/Estado de Paquetes los atributos:
* Código : Atributo Llave (int)
* Estado: Atributo (string)

Para Cliente/Clientes los atributos:
* Número de cédula : Atributo Llave (int)
* Nombre completo : Atributo (string)
* Correo electrónico : Atributo (string)
* Número de casillero : Atributo (int)
* Teléfono : Atributo Compuesto
* Celular : Atributo de Teléfono (int)
* Fijo : Atributo de Teléfono (int)
* Usuario : Atributo (string)
* Contraseña : Atributo (string)
* Dirección : Atributo Compuesto (string)
* Provincia : Atributo de Dirección (string)
* Cantón : Atributo de Dirección (string)
* Distrito : Atributo de Dirección (string)
* Señas : Atributo de Dirección (string)

Para Cliente/Estado de Paquete los atributos:
* Código : Atributo Llave (int)
* Estado : Atributo (string)

Para Cliente/Compra de Productos los atributos:
* Código de barras : Atributo Llave (int)
* Nombre : Atributo (string)
* Precio : Atributo (int)
* Descuento : Atributo (int)
* Impuesto : Atributo (int)

Para Reportes/Más Vendidos los atributos:
* Nombre Producto : Atributo Llave (string)
* Veces comprado : Atributo (int)

Para Reportes/Paquetes Entregados los atributos:
* Código : Atributo Llave (int)
* Ruta : Atributo Multivaluado (string)

Para Reportes/Listado de Reparto los atributos:
* Código : Atributo Llave (int)
* Fecha de entrega: Atributo (string)