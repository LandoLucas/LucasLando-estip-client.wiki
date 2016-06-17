Durante el transcurso de esta semana se realizo una reunión con el cliente con el objetivo de revisar en conjunto el progreso obtenido, y realizar ajustes en la aplicación basados en una mejor experiencia de usuario y manejo de negocio.

El resultado de esa reunión fue exitoso, y se resumen los puntos conversados a continuación:

* La sección de compras no se trabajara mas con la carga de ingredientes, sino que se cargara el mercado, la fecha, y el importe total de la compra. Esto permitirá agilizar las compras hechas y la preocupación central del cliente es tener los gastos registrados, por lo que no es necesario llevar un registro muy granular de los mismos.

* Las ventas deben generarse con un identificador incremental. Es deseoso que se puedan contar las ventas.

* En la carga de clientes solo es necesario cargar el nombre y ocasionalmente el teléfono y/o dirección.


Se desarrollo la User Story de historial de compras.La misma consiste en poder cargar las compras que se realizaron en distintos mercados y tener un registro del dinero saliente del negocio.
El usuario debe seleccionar un mercado de la lista, una fecha de compra, y el monto total de la misma.
Las compras se visualizan en una tabla en la misma pantalla, y contiene un filtro y opciones de ordenacion por columna.
Todas las compras se pueden editar y eliminar