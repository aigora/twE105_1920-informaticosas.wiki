Welcome to the twE105_1920-informaticosas wiki!

# **TEATRO LA ULTIMA**


Durante este cuatrimestre hemos estado trabajando en este programa de informática usando el Visual Studio en lenguaje C.
El programa consiste en un teatro llamadO “LA ULTIMA” , en el que iniciando sesión uno puede ver las obras que se anuncian en el teatro y puede comprar las entradas.
El programa no sigue el  mismo diagrama de flujo qué el que inicialmente estaba previsto, pero esto se debe a que si seguíamos con el diagrama se quedaba un código más engorroso y difícil de entender. Aún así, lo principal sí que lo hemos seguido, son los submenús lo que hemos cambiado respecto del inicial.
## CODIGO: 
En primer lugar hemos introducido las _librerías_ que vamos a usar: 

`#include <stdio.h>` : la libreria estándar del programa.

`#include <string.h>`: la necesitamos para manipular cadenas de caractéres.

`#include <bool.h>` : define los tipos true y false que usaremos para abrir y cerrar el programa.

`#include <windows.h>` :

`#include <stdlib.h>` : contiene protoipos para la utilizacion de memoria dinámica.

También hemos definido _constantes globales_  : `#define MAX_USUARIOS 50` y `#define MAX_OBRAS 10` con las que si en futuro se quiere cambiar los valores, solo hace falta cambiar éstas variables para no tener que  ir cambiándolas por el código.

Tras esto, hemos declarado las _estructuras_ dónde agrupamos los diferentes datos de un elemento:
* usuario_estructura : guardamos todos los datos de un solo usuario
* teatro : guardamos el nombre de la obra y el numero de asientos disponibles. 

A continuación hemos definido las _funciones_:
Primero hemos definido las funciones que nos sirven para simplificar el código :


