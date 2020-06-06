Como no hemos podido usar la librería _<windows.h>_ en la que se incluyen las funciones:

`systems("cls") ` que la usamos para limpiar la pantalla de la consola;
`system("CHCP 1252")` que la usamos para que se muestren tildes y ñ;
`Sleep(500)` que la usamos para que el programa se pause durante 500 mS y 
`system ("COLOR F0")` que la usamos para cambiar el color del fondo y texto de la consola, 
hemos introducido la libreria _<unistd.h>_ para poder usar funciones que hagan la misma labor.Estos cambios afectan a su compilación en ordenadores con sistema operativo Windows ya que esta librería se incluye para códigos que se ejecuten en compiladores de Ubuntu.

Hemos sustituido : 
`systems("cls") ` por `systems("clear") `  y `Sleep(500)` por `sleep(1)` la cual funciona con segundos en vez de milisegundos por eso hemos cambiado a 1s.



