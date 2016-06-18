En esta semana se implemento el calendario de ventas, el cual consta de un calendario diario, semanal, y mensual que permite visualizar las ventas cargadas en el sistema.
Para implementar el calendario se decidió utilizar "ui-calendar" (http://angular-ui.github.io/ui-calendar/).
El uso de este modulo no presento complicaciones prolongadas, sino mas bien cierta investigación sobre como se instala adecuadamente, como se instancia, como colocar eventos, configurar el calendario, y como interactuar con el.
Una vez resuelto todos los interrogantes se agrego la funcionalidad de poder ver el detalle de una venta haciendo click en ella en cualquier parte del calendario, lo cual despliega una ventana modal con los detalles de la venta.

Si bien hay mucha funcionalidad interesante que se puede agregar al calendario, se decidió por primero entregar esta implementacion, y crear un issue para agregarle mas features mas adelante. Entre estos features se puede mencionar por ejemplo la posibilidad de modificar la fecha y horario de los eventos con drag and drop, o la posibilidad de cambiar una venta de estado rápidamente.

